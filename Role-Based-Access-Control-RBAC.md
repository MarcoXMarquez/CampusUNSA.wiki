# Role-Based Access Control (RBAC) Architecture

## Table of Contents
* [Overview & Security Principles](#overview--security-principles)
* [Authorization Sequence & Policy Enforcement](#authorization-sequence--policy-enforcement)
* [Layered Web Server Implementation](#layered-web-server-implementation)
  * [Core Layer: Explicit Bitmask Permissions](#core-layer-explicit-bitmask-permissions)
  * [Controller Layer: Dynamic Authorization Guards](#controller-layer-dynamic-authorization-guards)
  * [Storage Layer: Identity & Role Model](#storage-layer-identity--role-model)
* [Permission Matrix & Status Code Specifications](#permission-matrix--status-code-specifications)
* [Adversarial Resilience & Edge Cases](#adversarial-resilience--edge-cases)
* [Automated Testing Runbook & Coverage Standards](#automated-testing-runbook--coverage-standards)
* [Cross-References & Related Documentation](#cross-references--related-documentation)

---

## Overview & Security Principles

CampusUNSA enforces a strict deny-by-default Role-Based Access Control (RBAC) architecture across all API endpoints, controllers, and background operations. Built in accordance with Oppia web server design standards, authorization decisions are decoupled from raw JWT string parsing and always resolved dynamically against the authoritative identity record stored in PostgreSQL.

> [!NOTE]
> Authorization policies evaluate permissions dynamically against the persisted user record rather than relying on claims embedded in the incoming access token. Consequently, role changes, privilege escalations, or account suspensions take effect immediately without requiring token expiration or revocation lists.

The authorization system operates under four core tenets:
1. **Deny-by-Default:** Endpoints require explicit role white-listing and permission masks. Unregistered routes or unauthenticated requests are refused immediately.
2. **Bitwise Permission Flags:** Actions are guarded by integer bitmask flags (`IntFlag`) mapped into immutable role proxies.
3. **Fail-Fast Startup Validation:** Misconfigured route dependencies or unrecognized permission masks raise exceptions during application startup rather than failing open during execution.
4. **Adversarial Tamper Resistance:** Client-supplied role claims (such as spoofed parameters in token payloads or query parameters) are ignored in favor of database-backed identity attributes.

---

## Authorization Sequence & Policy Enforcement

When a protected endpoint is invoked, the request travels through layered FastAPI dependencies that authenticate identity, verify account vitality, and evaluate permission bitmasks:

```mermaid
sequenceDiagram
    autonumber
    actor Client as University Staff / Student
    participant Router as API Router (/api/v1/tickets)
    participant AuthDep as Auth Dependency (_resolve_authenticated_user)
    participant Guard as RBAC Guard (has_role)
    participant PermCore as Core Permissions Module
    participant Database as PostgreSQL (users)

    Client->>Router: GET /api/v1/tickets/all (Bearer JWT)
    Router->>AuthDep: Extract Bearer token & resolve identity
    AuthDep->>Database: Query active User by primary key (id)
    alt User not found or is_active is False
        AuthDep-->>Client: Raise HTTPException(403, USER_INACTIVE)
    else Active User found
        Database-->>AuthDep: Authoritative User entity (role="student")
        AuthDep-->>Guard: Yield validated User instance
        Guard->>PermCore: Query ROLE_PERMISSIONS for user.role
        PermCore-->>Guard: Granted bitmask (Permission.NONE)
        Guard->>Guard: Evaluate (granted & required == required) AND (role in allowed_roles)
        alt Insufficient permissions or role mismatch
            Guard-->>Client: Raise HTTPException(403, INSUFFICIENT_PERMISSIONS)
        else Role and permissions verified
            Guard-->>Router: Inject authorized User into route handler
            Router->>Database: Execute authorized business query
            Database-->>Router: Dataset
            Router-->>Client: HTTP 200 OK (JSON payload)
        end
    end
```

---

## Layered Web Server Implementation

### Core Layer: Explicit Bitmask Permissions

Located in `backend/app/core/permissions.py`, institutional permissions are represented as integer flags wrapped inside an immutable `MappingProxyType`:

```python
from collections.abc import Mapping
from enum import IntFlag
from types import MappingProxyType


class Permission(IntFlag):
    NONE = 0
    READ_ALL_TICKETS = 1


ROLE_PERMISSIONS: Mapping[str, Permission] = MappingProxyType(
    {
        "student": Permission.NONE,
        "secretary": Permission.READ_ALL_TICKETS,
        "admin": Permission.READ_ALL_TICKETS,
    }
)

ALL_PERMISSIONS = Permission.READ_ALL_TICKETS
```

### Controller Layer: Dynamic Authorization Guards

Authorization dependencies in `backend/app/api/dependencies.py` enforce compile-time policy checking and runtime privilege verification:

```python
def has_role(
    allowed_roles: Sequence[str], *, permissions: Permission = Permission.NONE
) -> Callable[[User], User]:
    """Require an explicit role and all requested permission bits.

    Role changes take effect immediately: authorization uses the database user,
    never the potentially stale role claim from the signed access token.
    """
    if isinstance(allowed_roles, str):
        raise ValueError("Pass a sequence of role names, not a single string")
    roles = frozenset(allowed_roles)
    if not roles or not roles.issubset(ROLE_PERMISSIONS):
        raise ValueError("At least one known role is required")
    if int(permissions) < 0 or int(permissions) & ~int(ALL_PERMISSIONS):
        raise ValueError("Unknown permission bits are not allowed")

    def authorize(
        current_user: User = Depends(_resolve_authenticated_user),
    ) -> User:
        granted = ROLE_PERMISSIONS.get(current_user.role, Permission.NONE)
        if (
            not current_user.is_active
            or current_user.role not in roles
            or granted & permissions != permissions
        ):
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail={
                    "code": "INSUFFICIENT_PERMISSIONS",
                    "message": "Your account is not authorized to access this resource.",
                },
            )
        return current_user

    return authorize
```

### Storage Layer: Identity & Role Model

The `User` model (`backend/app/models/user.py`) acts as the single source of truth for authorization attributes:

```python
class User(Base):
    __tablename__ = "users"

    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True, nullable=False)
    role: Mapped[str] = mapped_column(String(50), default="student", nullable=False)
    is_active: Mapped[bool] = mapped_column(Boolean, default=True, nullable=False)
```

---

## Permission Matrix & Status Code Specifications

### Institutional Role Capability Matrix

| Role | Description | Granted Permissions | Accessible Resource Scopes |
|---|---|---|---|
| `student` | Undergraduate or graduate learner | `Permission.NONE` | Own profile, enrolled courses, personal assignments, own tickets |
| `secretary` | Academic department administrative staff | `READ_ALL_TICKETS` | Staff ticket queue, triage dashboard, student query resolution |
| `admin` | University systems administrator | `READ_ALL_TICKETS` | Global management, audit traces, system parameters |

### Authorization Error Response Schema

| HTTP Code | Error Code | Trigger Condition | Response Format |
|---|---|---|---|
| `401` | `INVALID_CREDENTIALS` | Bearer token missing, unparseable, or expired | `{"detail": {"code": "INVALID_CREDENTIALS", ...}}` |
| `403` | `USER_INACTIVE` | Account deactivated by administrative action | `{"detail": {"code": "USER_INACTIVE", ...}}` |
| `403` | `INSUFFICIENT_PERMISSIONS` | Role mismatch or missing required permission flag | `{"detail": {"code": "INSUFFICIENT_PERMISSIONS", ...}}` |
| `422` | `UNPROCESSABLE_ENTITY` | Query parameter pagination bounds out of contract | Standard FastAPI Pydantic schema validation error |

---

## Adversarial Resilience & Edge Cases

* **Role Spoofing via Query Strings:** Appending `?role=admin` to HTTP requests does not alter the dependency chain. Only the authenticated database entity dictates permissions.
* **Token Tampering:** Modifying the `role` attribute inside a JWT causes HMAC signature failure (`HTTP 401 Unauthorized`).
* **Instant Privilege Revocation:** When an administrator demotes an account from `secretary` to `student`, subsequent requests fail immediately with `HTTP 403`, even if the active JWT was signed minutes prior.
* **Case Sensitivity:** Role strings are strictly case-sensitive. Strings such as `"Secretary"` or `"ADMIN"` fail startup validation.

---

## Automated Testing Runbook & Coverage Standards

The RBAC subsystem is validated through an extensive adversarial test suite in `backend/tests/test_rbac.py`:

```bash
# Execute RBAC adversarial test suite
docker compose exec backend python -m pytest tests/test_rbac.py -v

# Run coverage audit for RBAC dependencies and permissions
docker compose exec backend python -m pytest tests/test_rbac.py --cov=app.core.permissions --cov=app.api.dependencies --cov-report=term-missing

# Verify code formatting and linting
docker compose exec backend ruff check app/core/permissions.py app/api/dependencies.py
```

### Key Adversarial Test Scenarios

1. `test_staff_queue_role_matrix`: Validates that `secretary` and `admin` receive HTTP 200, while `student` and unregistered roles receive HTTP 403.
2. `test_inactive_users_cannot_access_queue`: Ensures suspended staff accounts are rejected with `USER_INACTIVE`.
3. `test_student_cannot_elevate_role_through_claim_or_query`: Verifies resistance against parameter tampering.
4. `test_role_revocation_takes_effect_before_token_expiry`: Proves that database state takes precedence over token claims.

---

## Cross-References & Related Documentation

* [[Auth and Institutional SSO|Auth-and-Institutional-SSO]] — Identity verification and Google OAuth integration.
* [[Secretarial Helpdesk and Ticketing|Secretarial-Helpdesk-and-Ticketing]] — Staff queue endpoints guarded by RBAC.
* [[Overview of CampusUNSA Architecture|Overview-of-CampusUNSA-Architecture]] — Web server anatomy and request life cycle.
* [[Backend Tests Guide|Backend-Tests-Guide]] — Testing runbooks and CI pipeline rules.
