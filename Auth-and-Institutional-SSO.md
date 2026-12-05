# Auth and Institutional Single Sign-On

## Table of Contents
* [Overview & Architectural Context](#overview--architectural-context)
* [Institutional Identity Verification Sequence](#institutional-identity-verification-sequence)
* [Layered Web Server Implementation](#layered-web-server-implementation)
  * [Controller Layer: Auth Router](#controller-layer-auth-router)
  * [Service Layer: Cryptographic & Domain Verification](#service-layer-cryptographic--domain-verification)
  * [Storage & Data Access Layer](#storage--data-access-layer)
* [Data Models & Endpoint Specifications](#data-models--endpoint-specifications)
* [Security Policies & Token Lifecycle](#security-policies--token-lifecycle)
* [Automated Testing Runbook & Quality Gates](#automated-testing-runbook--quality-gates)
* [Cross-References & Related Specifications](#cross-references--related-specifications)

---

## Overview & Architectural Context

CampusUNSA implements an authentication gateway restricted strictly to verified institutional accounts issued under the `@unsa.edu.pe` domain. Students can authenticate either via federated **Google Workspace OAuth 2.0** (`POST /api/v1/auth/google`) or via institutional **email and password credentials** (`POST /api/v1/auth/login`), paired with a Stitch-first 4-slide onboarding experience (`AuthFlow.tsx`) in the Next.js PWA.

> [!IMPORTANT]
> Non-institutional accounts (such as personal `@gmail.com` or external university domains) are unconditionally rejected across both OAuth and email/password flows with `HTTP 403 Forbidden` and error code `DOMAIN_NOT_ALLOWED`. No user account, session, or profile record is ever generated for non-institutional identities.

Following the Oppia architectural pattern, the authentication system is decoupled into three primary layers:
1. **Controller / Routing Layer (`app.api.v1.auth`):** Exposes `/google`, `/login`, `/me`, `/google/classroom/status`, and `/google/classroom/callback` (which stores encrypted refresh tokens and runs automatic initial Classroom synchronization).
2. **Service / Core Security Layer (`app.core.security`):** Validates cryptographic Google ID tokens, enforces `@unsa.edu.pe` domain constraints (`validate_institutional_email`), verifies PBKDF2 password hashes (`authenticate_or_register_email_user`), and signs HS256/RS256 JSON Web Tokens (JWT).
3. **Storage / Model Layer (`app.models.user`):** Enforces relational persistence in `users` (`email`, `password_hash`, `role`, `inferred_curriculum_year`, encrypted `google_refresh_token` and `moodle_calendar_url`) and `user_profiles` via PostgreSQL 16.

---

## Institutional Identity Verification Sequence

The end-to-end authentication handshake flows securely from the client-side Google Identity Services SDK to the backend authorization engine:

```mermaid
sequenceDiagram
    autonumber
    actor Student as UNSA Student
    participant PWA as Next.js 14 Frontend
    participant GoogleIdP as Google OAuth Server
    participant Router as Auth Router (/api/v1/auth)
    participant SecService as Security Service
    participant Database as PostgreSQL (users, profiles)

    Student->>PWA: Click "Sign in with UNSA Account"
    PWA->>GoogleIdP: Request Google ID Token (GIS SDK)
    GoogleIdP-->>PWA: Return signed ID Token (JWT)
    PWA->>Router: POST /api/v1/auth/google (token)
    Router->>SecService: verify_google_id_token(token)
    SecService->>GoogleIdP: Verify signature against Google Public Keys
    GoogleIdP-->>SecService: Valid Token Payload (email, hd, sub, name)
    Router->>SecService: validate_institutional_email(email)
    alt Non-institutional email (not @unsa.edu.pe)
        SecService-->>Router: Raise HTTPException(403, DOMAIN_NOT_ALLOWED)
        Router-->>PWA: HTTP 403 Forbidden
        PWA-->>Student: Display "Access restricted to @unsa.edu.pe accounts"
    else Valid institutional email
        SecService-->>Router: Domain validated
        Router->>Database: Query user by email (SELECT FROM users)
        alt User does not exist
            Router->>Database: Provision User(role="student") & UserProfile
            Database-->>Router: Created User record
        else User exists
            Database-->>Router: Return existing User entity
        end
        Router->>SecService: create_access_token(sub, email, role)
        SecService-->>Router: Signed Bearer JWT (60m expiry)
        Router-->>PWA: HTTP 200 OK (access_token, token_type, user_info)
        PWA-->>Student: Render authenticated dashboard
    end
```

---

## Layered Web Server Implementation

The authentication subsystem is implemented across the standard layered tiers of the FastAPI backend.

### Controller Layer: Auth Router

Located in `backend/app/api/v1/auth.py`, the routing controller exposes clean endpoints and coordinates user provisioning with database transactions:

```python
@router.post("/google", response_model=TokenResponse)
def login_with_google(
    payload: GoogleAuthRequest,
    db: Session = Depends(get_db),
) -> TokenResponse:
    """Authenticates a user via Google OAuth ID token.
    Enforces institutional domain restriction, provisions user profile,
    and returns a signed JWT access token.
    """
    try:
        google_payload = verify_google_id_token(payload.token)
    except ValueError as exc:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail={"code": "INVALID_CREDENTIALS", "message": "Invalid or expired Google token"},
        ) from exc

    email = google_payload.get("email", "")
    validate_institutional_email(email)
    user = get_or_create_user(db=db, google_payload=google_payload)

    access_token = create_access_token(
        data={"sub": str(user.id), "email": user.email, "role": user.role}
    )
    return TokenResponse(
        access_token=access_token,
        token_type="bearer",
        user=UserResponse.model_validate(user),
    )
```

### Service Layer: Cryptographic & Domain Verification

The core security service module `backend/app/core/security.py` encapsulates cryptographic primitives and institutional boundary checks:

```python
def validate_institutional_email(email: str) -> None:
    """Enforces that the email belongs strictly to the institutional UNSA domain."""
    normalized_email = email.strip().lower()
    if not normalized_email.endswith(f"@{settings.INSTITUTIONAL_DOMAIN}"):
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail={
                "code": "DOMAIN_NOT_ALLOWED",
                "message": f"Only @{settings.INSTITUTIONAL_DOMAIN} accounts are authorized.",
            },
        )
```

### Storage & Data Access Layer

Persisted within PostgreSQL 16 via SQLAlchemy 2.0 ORM (`backend/app/models/user.py`), user entities maintain strict referential integrity with cascading profiles:

```python
class User(Base):
    __tablename__ = "users"

    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True, nullable=False)
    role: Mapped[str] = mapped_column(String(50), default="student", nullable=False)
    is_active: Mapped[bool] = mapped_column(Boolean, default=True, nullable=False)
    profile: Mapped["UserProfile"] = relationship("UserProfile", back_populates="user", uselist=False)
```

---

## Data Models & Endpoint Specifications

### Authentication & Consent Endpoints Matrix

| Method | Endpoint | Access Level | Description | Status Codes |
|---|---|---|---|---|
| `POST` | `/api/v1/auth/google` | Public | Exchanges Google OAuth ID token for JWT session token | `200`, `401`, `403`, `422` |
| `POST` | `/api/v1/auth/login` | Public | Authenticates or registers `@unsa.edu.pe` student with PBKDF2 password hash | `200`, `400`, `401`, `403`, `422` |
| `GET` | `/api/v1/auth/me` | Authenticated | Retrieves current user profile and institutional roles | `200`, `401`, `403` |
| `GET` | `/api/v1/auth/google/classroom/status` | Authenticated | Reports encrypted Classroom refresh token status (`CONNECTED`, `SYNCED`, etc.) | `200`, `401` |
| `POST` | `/api/v1/auth/google/classroom/callback` | Authenticated | Exchanges OAuth code for tokens and triggers initial Classroom sync | `200`, `400`, `401` |

### Core Schema & Frontend Onboarding Assets

* **Backend Schemas (`backend/app/schemas/auth.py`):** `GoogleAuthRequest`, `EmailLoginRequest`, `TokenResponse`, `UserResponse`, `ClassroomConsentRequest`, `ClassroomConsentResponse`, `ClassroomStatusResponse`.
* **Stitch-First Frontend Onboarding (`frontend/src/components/AuthFlow.tsx` & `frontend/src/app/login/page.tsx`):** Implements the 4-slide onboarding carousel backed by Retina WebP assets (`step-1-welcome.webp`, `step-2-courses.webp`, `step-3-schedule.webp`, `step-4-ready.webp`) and SVG mark (`penguin-logo-minimal.svg`), centralized `es-PE` strings (`frontend/src/lib/auth-messages.ts`), and `campusunsa_token` local storage management (`docs/testing/evidence/us02/`).

| Field Name | Type | Model/Schema | Constraint / Validation |
|---|---|---|---|
| `token` | `string` | `GoogleAuthRequest` | Strict non-empty string representing Google ID Token |
| `email` | `string` | `User` / `EmailLoginRequest` | Normalized lowercase, ends with `@unsa.edu.pe`, unique |
| `password` | `string` | `EmailLoginRequest` | Non-empty password hashed via PBKDF2 in `User.password_hash` |
| `role` | `string` | `User` | Enum: `student`, `secretary`, `admin` (default `student`) |
| `access_token` | `string` | `TokenResponse` | Base64URL encoded compact JWT signed with HMAC-SHA256 |
| `token_type` | `string` | `TokenResponse` | Literal `bearer` |

---

## Security Policies & Token Lifecycle

* **Domain Gate:** Hosted domain validation checks both the verified token claim `hd == "unsa.edu.pe"` and case-folded string suffix matching.
* **Token Expiration:** JWT session tokens expire after exactly 60 minutes (`ACCESS_TOKEN_EXPIRE_MINUTES = 60`).
* **Cryptographic Algorithms:** Tokens are signed using `HS256` in development/staging and can be configured for `RS256` asymmetric keys in production.
* **No Client Secrets in Browser:** The frontend Next.js application only receives public client IDs; verification of client authenticity relies exclusively on Google's cryptographically signed assertions.

---

## Automated Testing Runbook & Quality Gates

Verification of the authentication subsystem is automated via Pytest. Unit tests mock external Google OAuth token verification to test institutional validation paths deterministically:

```bash
# Execute isolated authentication test suite
docker compose exec backend python -m pytest tests/test_auth.py -v

# Run coverage audit ensuring the 80% coverage quality gate
docker compose exec backend python -m pytest tests/test_auth.py --cov=app.api.v1.auth --cov=app.core.security --cov-report=term-missing

# Execute static analysis and linting checks
docker compose exec backend ruff check app/api/v1/auth.py app/core/security.py
```

### Coverage Assertions in CI

* `test_login_google_success`: Validates successful user creation and JWT issuance for `@unsa.edu.pe`.
* `test_login_google_invalid_domain`: Verifies that external domains return HTTP 403 `DOMAIN_NOT_ALLOWED`.
* `test_login_google_invalid_token`: Asserts that expired or malformed Google tokens return HTTP 401 `INVALID_CREDENTIALS`.
* `test_get_my_profile_authenticated`: Confirms identity claims deserialization for active users.

---

## Cross-References & Related Specifications

* [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]] — High-level system structure and C4 container design.
* [[Role-Based Access Control|Role-Based-Access-Control-RBAC]] — Authorization rules and permission evaluation.
* [[Backend Tests Guide|Backend-Tests-Guide]] — Comprehensive test suite execution runbooks.
* [[Home|Home]] — CampusUNSA knowledge base index.


---

## Hybrid Onboarding and Production OAuth2 Code Exchange Updates (#138, #147)

* **First-Launch Hybrid Onboarding (`#138`, PR `#139`):** First-time institutional sign-in enforces a guided onboarding flow allowing students to bind a CampusUNSA username/password credential backed by a verified `@unsa.edu.pe` Google identity, with persistent session gating. See [[Hybrid Onboarding and Sign-In|Hybrid-Onboarding-and-Sign-In]].
* **Deterministic OAuth2 Authorization Code Flow (`#147`):** Replaced unreliable Google One Tap (`gsi.prompt()`) with Google Identity Services `oauth2.initCodeClient` popup flow and server-side authorization code exchange on `POST /api/v1/auth/google`.
* **Browser Popup Isolation Headers:** Configured `Cross-Origin-Opener-Policy: same-origin-allow-popups`, removed duplicate GIS script initializations, and added categorical diagnostic logging inside `verify_google_token` for cross-browser production reliability on Vercel.
