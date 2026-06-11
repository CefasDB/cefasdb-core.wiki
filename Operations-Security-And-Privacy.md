# Operations: Security And Privacy

Security in Cefas DB has three layers: transport, identity, and operation authorization. Privacy-sensitive audience workflows add a fourth layer: avoid exporting raw member identity when aggregate answers are enough.

## Transport

Use TLS for production gRPC. Plaintext `--insecure` is for local development and trusted test networks only.

## Identity

Configure JWKS, issuer, and audience so requests must present a valid bearer token. Keep clock skew small and monitor auth failures after identity-provider changes.

## Authorization

Use scoped tokens. Separate table read, table write, table admin, plugin, backup, and cluster operations. Do not give broad admin tokens to application services.

## Audience privacy guarantees

The audience workflow is designed around server-side selection and aggregate reporting:

- There is no general `list-audience-members` reporting surface.
- Approximate reach uses HyperLogLog.
- Dedup and frequency cap return boolean verdicts, not stored keys or counters.
- Aggregation supports `--min-group-size` to avoid small cohort disclosure.
- Plugin index state stays server-side.

## Threat model

Cefas DB reduces accidental raw identity export from audience workflows. It does not provide formal differential privacy, does not eliminate all timing side channels, and cannot prevent linkage attacks against external datasets. Treat privacy floors as a minimum operational control, not a mathematical guarantee.

## Practical checklist

- Enable TLS.
- Enable bearer-token validation.
- Use least-privilege scopes.
- Keep admin operations off public networks.
- Set `--min-group-size` for audience reporting.
- Avoid building raw export commands for cohorts.
- Audit logs around backup, restore, and admin actions.
