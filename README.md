# Rust Auth Server

A lightweight authentication platform that enables administrators to authenticate via third-party SSO, manage API keys, and issue JWTs for external applications. The server establishes **trust between your platform and client applications**, allowing applications to securely authenticate their own users without delegating user management.

> **This project is not a full Identity Provider (IdP).** It authenticates applications—not end users.

## Features

- Third-party SSO for administrators (Google, GitHub, etc.)
- API key generation and management
- JWT issuance
- Multi-application (tenant) support *(planned)*
- API key rotation and revocation *(planned)*
- Audit logging *(planned)*
- REST API
- Built with Rust

## Why?

Most authentication services are designed to authenticate **users**.

This project authenticates **applications**.

Instead of storing user accounts, passwords, or identity information, the server acts as a trusted authority that allows registered applications to obtain signed JWTs after authenticating themselves with an API key.

This makes it reusable across multiple personal projects without having to implement JWT signing and key management repeatedly.

## Architecture

```text
                 Administrator
                      │
          Login with Google/GitHub
                      │
                      ▼
              Rust Auth Server
      ┌──────────────────────────────┐
      │ ✓ Authenticate Admin         │
      │ ✓ Generate API Keys          │
      │ ✓ Issue JWTs                 │
      └──────────────────────────────┘
                      │
                  API Key
                      │
                      ▼
             Client Application
                      │
        Authenticates its own users
                      │
                      ▼
              Requests Signed JWT
                      │
                      ▼
               Uses JWT internally
```

## Authentication Flow

### 1. Administrator Authentication

```text
Admin
   │
   ▼
Login with Google/GitHub
   │
   ▼
Rust Auth Server
   │
   ▼
Admin Dashboard
```

### 2. API Key Generation

```text
Admin
   │
Generate API Key
   │
   ▼
Rust Auth Server
   │
   ▼
Secure API Key
```

### 3. Client Authentication

```text
Client Server
      │
API Key
      │
      ▼
Rust Auth Server
      │
Validate API Key
      │
      ▼
Issue JWT
```

### 4. User Authentication

```text
User
   │
Login to Client Application
   │
   ▼
Client Server
   │
Verify credentials
   │
   ▼
Uses JWT
```

The Rust Auth Server never sees the user's credentials. It only trusts the application making the request.

## What This Is

- Administrator authentication
- Application authentication
- API key management
- JWT signing
- Trust establishment between applications
- Authentication infrastructure

## What This Is Not

- User registration
- Password management
- User database
- Social login for end users
- OAuth Identity Provider
- OpenID Connect Provider
- Single Sign-On for client applications

## Example Use Case

```text
Portfolio ─┐
Inventory ─┤
Forum ─────┤
Chat ──────┤──► Rust Auth Server
Game ──────┘
```

## Tech Stack

- Rust
- Axum (planned)
- SQLx
- PostgreSQL
- JWT
- OAuth 2.0 (Admin SSO)

## Roadmap

- [ ] Google SSO
- [ ] GitHub SSO
- [ ] API Key generation
- [ ] API Key revocation
- [ ] API Key rotation
- [ ] JWT issuance
- [ ] JWT verification endpoint
- [ ] JWKS endpoint
- [ ] Audit logs
- [ ] Multi-tenant support
- [ ] Role-based access control
- [ ] Refresh tokens
- [ ] Docker support
- [ ] OpenAPI / Swagger documentation

## Project Status

🚧 Work in Progress

Built as both a learning project and a reusable authentication platform for future applications.
