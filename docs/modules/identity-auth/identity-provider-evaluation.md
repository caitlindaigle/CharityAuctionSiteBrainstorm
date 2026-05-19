# Identity Provider Evaluation

# Goal

- I need an Identity-as-a-Service IDaaS provider for my application.

## Requirements

### 1. Core Authentication & Session Management

1. Universal Login (Hosted UI): Offload all authentication UI to a provider-hosted domain to handle User Provisioning (registration), Authentication (login), and Credential Self-Service (password resets/changes) without local UI development.
2. OIDC/OAuth 2.0 Compliance: Implementation of the Authorization Code Flow with PKCE for secure, standardized browser-based authentication.
3. Stateless Session Management: Utilization of JWTs (JSON Web Tokens) for session verification, supporting standard Session Persistence, idle timeouts, and Global Sign-out (SLO).
4. Administrative User Lifecycle Management: Centralized administrative console for manual Account Suspension/Deactivation, reactivation, and profile audits.

### 2. Authorization Framework (RBAC)

5. Application-Level RBAC: A global (non-tenant-specific) permission model where roles are defined across the entire application instance.
6. Functional Grouping: Ability to define roles based on system access (e.g., General User, Subsystem A Admin, Super Admin).
7. Principal-to-Role Assignment: Support for Direct Assignment of users to one or more roles by an administrator.
8. Custom Claims Injection: Authorization logic must support injecting roles and Functional Permissions (e.g., access:subsystem_a) into the ID/Access Tokens to enable immediate client-side and server-side enforcement.

### 3. Strategic & Financial Constraints

9. MAU-Based Pricing (TCO): Strong preference for a Generous Free Tier (target: 7,500–10,000+ Monthly Active Users) to sustain an entirely free end-user application.
10. Low-Code Integration (DX): Priority on SDKs that simplify the OIDC Redirect Flow and provide middleware for Go, Python, or JavaScript to minimize "time-to-market."

### 4. Secondary Features (Nice-to-Haves)

1. Federated Identity: Native support for Google Social Login as an upstream Identity Provider (IdP).
2. Tenant-Wide Audit Logging: System-level Event Logging to track successful logins, failed attempts, and administrative role changes.
3. Hosted UI Branding: Support for basic White-labeling (logo placement and primary color matching) on the hosted universal login page.
4. Progressive MFA: Architectural support for Multi-Factor Authentication (TOTP/WebAuthn) as an optional future security hardening.

### 5. Excluded Scope

1. Enterprise Federation: No requirement for SAML 2.0, LDAP, or Active Directory integration.
2. Identity Brokering: No requirement for protocol translation or legacy system bridging.
3. B2B Multi-Tenancy: No requirement for isolated organization/tenant containers or "Bring Your Own IdP" features.

## Application Information

- Expected monthly active users: Tens to Hundreds to Thousands. Tens of Thousands is unlikely.
- Expected number of roles/groups/permission sets: 5-10 (not many)
- Expected number of users per role/group: 1-10 (admin groups), remaining (general users)
- RBAC rules: simple

# Potential Providers

1. Clerk
2. SuperTokens
3. Supabase Auth
4. Zitadel
5. NextAuth.js (Next.js)
6. Sanctum / Jetstream (Laravel)
7. Devise (Ruby on Rails)
8. django-allauth (Python Django)
9. Gin / Echo (Golang)
10. AWS Cognito
11. Kinde
12. Logto
13. Descope
14. Stytch
15. FusionAuth
16. Auth0
17. ??? (Others)

# Evaluation Matrix

## Comparison of Providers


| Provider            | IDaaS  | Universal | OIDC    | SSM    | Admin  | RBAC    | Groups | Direct Assignment | Custom Claims Injection | Pricing | Integration Difficulty | Federation | Audit Logging | Branding | MFA    |
|---------------------|--------|-----------|---------|--------|--------|---------|--------|-------------------|-------------------------|---------|------------------------|------------|---------------|----------|--------|
| Clerk               | 🟢 Yes | 🟢 Yes    | 🟡 Part | 🟢 Yes | 🟢 Yes | 🟢 Yes  | 🟢 Yes | 🟢 Yes            | 🟢 Yes                  | 🟢 10k  | 🟢 Low                 | 🟢 Google  | 🟢 Yes        | 🟢 Yes   | 🟢 Yes |
| SuperTokens         | 🟢 Yes | 🟢 Yes    | 🟢 Yes  | 🟢 Yes | 🟢 Yes | 🟢 Yes  | 🟢 Yes | 🟢 Yes            | 🟢 Yes                  | 🟡 5k   | 🟡 Mod                 | 🟢 Yes     | 🟢 Yes        | 🟢 Yes   | 🟢 Yes |
| Supabase Auth       | 🟢 Yes | 🟢 Yes    | 🟢 Yes  | 🟢 Yes | 🟢 Yes | 🟢 Yes  | 🟢 Yes | 🟢 Yes            | 🟢 Yes (SQL)            | 🟢 50k  | 🟢 Low                 | 🟢 Yes     | 🟢 Yes        | 🟢 Yes   | 🟢 Yes |
| Zitadel             | 🟢 Yes | 🟢 Yes    | 🟢 Yes  | 🟢 Yes | 🟢 Yes | 🟢 Yes  | 🟢 Yes | 🟢 Yes            | 🟢 Yes                  | 🔴 100  | 🟡 Mod                 | 🟢 Yes     | 🟢 Yes        | 🟢 Yes   | 🟢 Yes |
| NextAuth.js         | 🔴 No  | 🔴 No     | 🟢 Yes  | 🟢 Yes | 🔴 No  | 🟢 Yes  | 🟢 Yes | 🔴 No             | 🟢 Yes                  | 🟢 Free | 🟡 Mod                 | 🟢 Yes     | 🔴 No         | ⚪ N/A    | 🟢 Yes |
| Sanctum / Jetstream | 🔴 No  | 🔴 No     | 🔴 No   | 🟢 Yes | 🔴 No  | 🟢 Yes  | 🟢 Yes | 🔴 No             | 🟢 Yes                  | 🟢 Free | 🟡 Mod                 | 🟢 Yes     | 🔴 No         | ⚪ N/A    | 🟢 Yes |
| Devise              | 🔴 No  | 🔴 No     | 🔴 No   | 🟢 Yes | 🔴 No  | 🟢 Yes  | 🟢 Yes | 🔴 No             | 🟢 Yes                  | 🟢 Free | 🟡 Mod                 | 🟢 Yes     | 🔴 No         | ⚪ N/A    | 🟢 Yes |
| django-allauth      | 🔴 No  | 🔴 No     | 🟢 Yes  | 🟢 Yes | 🔴 No  | 🟢 Yes  | 🟢 Yes | 🔴 No             | 🟢 Yes                  | 🟢 Free | 🟡 Mod                 | 🟢 Yes     | 🔴 No         | ⚪ N/A    | 🟢 Yes |
| Gin / Echo          | 🔴 No  | 🔴 No     | 🔴 No   | 🔴 No  | 🔴 No  | 🔴 No   | 🔴 No  | 🔴 No             | 🔴 No                   | 🟢 Free | 🔴 High                | 🔴 No      | 🔴 No         | ⚪ N/A    | 🔴 No  |
| AWS Cognito         | 🟢 Yes | 🟢 Yes    | 🟢 Yes  | 🟢 Yes | 🟢 Yes | 🟢 Yes  | 🟢 Yes | 🟢 Yes            | 🟢 Yes                  | 🟢 10k  | 🟡 Mod                 | 🟢 Yes     | 🟢 Yes        | 🟡 Yes   | 🟢 Yes |
| Kinde               | 🟢 Yes | 🟢 Yes    | 🟢 Yes  | 🟢 Yes | 🟢 Yes | 🟢 Yes  | 🟢 Yes | 🟢 Yes            | 🟢 Yes                  | 🟢 10k  | 🟢 Low                 | 🟢 Google  | 🟢 Yes        | 🟢 Yes   | 🟢 Yes |
| Logto               | 🟢 Yes | 🟢 Yes    | 🟢 Yes  | 🟢 Yes | 🟢 Yes | 🟡 Paid | 🟢 Yes | 🟢 Yes            | 🟢 Yes                  | 🟡 Paid | 🟢 Low                 | 🟢 Yes     | 🟢 Yes        | 🟢 Yes   | 🟢 Yes |
| Descope             | 🟢 Yes | 🟢 Yes    | 🟢 Yes  | 🟢 Yes | 🟢 Yes | 🟢 Yes  | 🟢 Yes | 🟢 Yes            | 🟢 Yes                  | 🟢 7.5k | 🟢 Low                 | 🟢 Yes     | 🟢 Yes        | 🟢 Yes   | 🟢 Yes |
| Stytch              | 🟢 Yes | 🟢 Yes    | 🟢 Yes  | 🟢 Yes | 🟢 Yes | 🟢 Yes  | 🟢 Yes | 🟢 Yes            | 🟢 Yes                  | 🟢 10k  | 🟢 Low                 | 🟢 Yes     | 🟢 Yes        | 🟡 Yes   | 🟢 Yes |
| FusionAuth          | 🟢 Yes | 🟢 Yes    | 🟢 Yes  | 🟢 Yes | 🟢 Yes | 🟢 Yes  | 🟢 Yes | 🟢 Yes            | 🟢 Yes (Lamb)           | 🟡 SH   | 🟡 Mod                 | 🟢 Yes     | 🟢 Yes        | 🟢 Yes   | 🟢 Yes |
| Auth0               | 🟢 Yes | 🟢 Yes    | 🟢 Yes  | 🟢 Yes | 🟢 Yes | 🟢 Yes  | 🟢 Yes | 🟢 Yes            | 🟢 Yes (Act)            | 🟢 7.5k | 🟢 Low                 | 🟢 Yes     | 🟢 Yes        | 🟢 Yes   | 🟢 Yes |

## Comparison Details

### 1. Clerk

- **Core Auth**: Excellent Universal Login components. Partial OIDC compliance (proprietary SDKs often preferred over raw OIDC).
- **RBAC**: Robust built-in RBAC with roles and permissions; supports custom claims injection.
- **Strategic/Financial**: 10,000 free MAU. Pricing scales by $25/mo Pro plan + usage. High DX.
- **Secondary**: Native Google login, audit logs (Pro), branding, and MFA (including passkeys) supported.
- **Verdict**: Best for rapid frontend development if strict OIDC isn't a blocker.

### 2. SuperTokens

- **Core Auth**: Hosted and self-hosted UI options. Full OIDC provider support.
- **RBAC**: Flexible RBAC via SDK; roles/permissions stored in their DB and injectable into JWTs.
- **Strategic/Financial**: 5,000 free MAU. Open-source first. Moderate integration complexity due to "recipe" architecture.
- **Secondary**: Social login, audit logs, and branding available. Strong MFA support.
- **Verdict**: Good for teams wanting architectural control and open-source foundation.

### 3. Supabase Auth

- **Core Auth**: Basic Universal Login. Full OIDC/OAuth 2.0 support.
- **RBAC**: Handled via Postgres RLS or Custom Claims (using SQL functions/hooks). Very flexible but manual.
- **Strategic/Financial**: 50,000 free MAU (industry-leading). Low integration difficulty if using Supabase stack.
- **Secondary**: Google/Social federation, audit logs in Postgres, branding, and MFA.
- **Verdict**: Unbeatable for cost-efficiency at scale, especially if already using Postgres.

### 4. Zitadel

- **Core Auth**: High-quality Universal Login. API-first and OIDC-native.
- **RBAC**: Strong multi-tenancy focus with "Projects" and "Roles". Custom claims via "Actions" (JavaScript).
- **Strategic/Financial**: 100 Daily Active Users (DAU) free on cloud. Moderate DX (documentation is dense).
- **Secondary**: Federation, audit logging, branding, and MFA included.
- **Verdict**: Excellent for B2B/Multi-tenant apps; free tier is restrictive for high-volume B2C.

### 5. NextAuth.js (Auth.js)

- **Core Auth**: No Universal Login (local UI only). OIDC compliant client.
- **RBAC**: Must be manually implemented in database adapters.
- **Strategic/Financial**: Free (Open Source). Requires hosting your own DB and auth logic. Moderate DX.
- **Secondary**: Social login is its strength. No built-in admin console or audit logs.
- **Verdict**: Not an IDaaS. High maintenance for user lifecycle management.

### 6. Sanctum / Jetstream (Laravel)

- **Core Auth**: No Universal Login. Session/Token based auth for Laravel.
- **RBAC**: Integrated with Laravel Gates/Policies.
- **Strategic/Financial**: Free. Limited to PHP/Laravel ecosystem.
- **Secondary**: Socialite for federation. No hosted branding or IDaaS audit logs.
- **Verdict**: Only for pure Laravel projects; fails IDaaS requirement.

### 7. Devise (Ruby on Rails)

- **Core Auth**: No Universal Login. Server-side session management.
- **RBAC**: Requires extra gems (CanCanCan, Pundit).
- **Strategic/Financial**: Free. High maintenance for modern SPA integration.
- **Secondary**: Omniauth for federation. No native IDaaS features.
- **Verdict**: Legacy choice for Rails; not suitable for modern cross-platform IDaaS needs.

### 8. django-allauth (Python Django)

- **Core Auth**: No Universal Login. Django-centric UI.
- **RBAC**: Uses Django Groups/Permissions.
- **Strategic/Financial**: Free. Requires self-hosting and Django ecosystem.
- **Secondary**: Excellent social login support.
- **Verdict**: Not an IDaaS; UI/UX customization is high-effort for SPAs.

### 9. Gin / Echo (Golang)

- **Core Auth**: None. Must build everything from scratch.
- **RBAC**: Must implement manually.
- **Strategic/Financial**: High development cost/TCO.
- **Secondary**: Manual implementation required for all features.
- **Verdict**: Fails almost all requirements except performance.

### 10. AWS Cognito

- **Core Auth**: Dated Universal Login (Hosted UI). Full OIDC compliance.
- **RBAC**: Groups-based RBAC; custom claims via Lambda Triggers.
- **Strategic/Financial**: 10,000 free MAU. Difficult DX and poor documentation.
- **Secondary**: Federation, basic audit logs (CloudWatch), branding (limited), and MFA.
- **Verdict**: Powerful and cheap at scale, but high "frustration cost" during setup.

### 11. Kinde

- **Core Auth**: Polished Universal Login. Full OIDC compliance.
- **RBAC**: Excellent native RBAC with "Permissions" and "Roles" injectable into tokens.
- **Strategic/Financial**: 10,500 free MAU. Very high DX and low-code integration.
- **Secondary**: Google login, audit logs, branding, and MFA included.
- **Verdict**: Top-tier candidate for SaaS-like applications needing strong RBAC and high free MAU.

### 12. Logto

- **Core Auth**: Modern Universal Login. OIDC compliant.
- **RBAC**: Native RBAC but recently moved to a **paid add-on ($32/mo)**.
- **Strategic/Financial**: 50,000 MAU free tier, but fails "Free RBAC" requirement.
- **Secondary**: Federation, audit logs, branding, and MFA.
- **Verdict**: Great UI, but cost of RBAC makes it less attractive for zero-budget projects.

### 13. Descope

- **Core Auth**: Visual Flow-based auth. Universal Login via "Flows". OIDC compliant.
- **RBAC**: Robust RBAC and custom claims supported via workflow logic.
- **Strategic/Financial**: 7,500 free MAU. High DX for complex flows.
- **Secondary**: Social login, audit logs, branding, and MFA (passkeys focus).
- **Verdict**: Excellent for "Passwordless-first" or complex auth journey requirements.

### 14. Stytch

- **Core Auth**: API and SDK-based. Supports Universal Login (via SDK components).
- **RBAC**: RBAC included in free tier; custom claims via session management.
- **Strategic/Financial**: 10,000 free MAU. Modern API design.
- **Secondary**: Social login, audit logs, branding (paid on some tiers), and MFA.
- **Verdict**: Strong contender with modern DX, though branding costs can be a factor.

### 15. FusionAuth

- **Core Auth**: Customizable Universal Login. Full OIDC/SAML support.
- **RBAC**: Deep RBAC with "Lambdas" for custom claim injection.
- **Strategic/Financial**: Free for Self-Hosting (unlimited users). Cloud version is paid (no free tier).
- **Secondary**: Federation, audit logging, branding (via FreeMarker), and MFA.
- **Verdict**: Best for self-hosters; expensive for managed cloud.

### 16. Auth0 (Okta)

- **Core Auth**: Industry standard Universal Login. Full OIDC compliance.
- **RBAC**: Native RBAC; custom claims via "Actions" (Node.js).
- **Strategic/Financial**: 25,000 free MAU (as of Feb 2026). High DX but extremely expensive at scale.
- **Secondary**: Best-in-class federation, audit logs, branding, and MFA.
- **Verdict**: Safe bet for enterprise features; high risk of "pricing shock" post-growth.
