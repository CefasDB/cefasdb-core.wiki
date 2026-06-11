# Concepts: Authentication And Authorization

Cefas DB can run open in a trusted development environment or validate bearer tokens against an identity provider. Production deployments should enable token validation and configure per-operation authorization scopes.

## Identity provider configuration

The server exposes flags for identity configuration:

- JWKS URL.
- Expected issuer.
- Expected audience.
- Allowed clock skew.

When JWKS configuration is empty, the server can run in open development mode. When configured, requests must carry a bearer token that validates against the issuer and audience.

## Scope model

Scopes are operation and resource oriented. A caller can be allowed to read one table, write another, manage plugins, or perform admin operations depending on token claims.

Examples of scope shapes:

```text
cefas:item:read:<table>
cefas:item:write:<table>
cefas:table:admin:<table>
cefas:cluster:admin
```

The exact scope checks live in `internal/auth` and API handlers.

## CLI authentication

The CLI can receive a token directly, from a token file, from environment, or from a profile config.

Common flags:

```sh
cefas --token "$TOKEN" ...
cefas --token-file ./token.txt ...
cefas --profile prod ...
```

## Transport security

For local examples, `--insecure` means plaintext gRPC. Production deployments should use TLS, configure a CA bundle where needed, and restrict network access to the gRPC and HTTP listeners.

## Operational posture

Do not expose an open Cefas DB server to untrusted networks. Token validation and TLS should be part of the deployment baseline, not a later hardening pass.
