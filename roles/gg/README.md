# GitGuardian ggshield

Installs pinned GitGuardian `ggshield` into an isolated Python virtual
environment on the existing Jenkins Agent and exposes the wrapper as
`/usr/local/bin/horus-ggshield`.

The API token is never stored by this role. Jenkins must inject
`GITGUARDIAN_API_KEY` from
an approved Secret Text/Vault binding only for the scan process. The role does
not print or log the token.

GitGuardian SaaS remains the detection API and web interface. This role does
not pretend to deploy the licensed self-hosted GitGuardian platform. The
wrapper is intended for Jenkins jobs and controlled operator scans, for
example:

```bash
sudo -u <jenkins-agent-user> GITGUARDIAN_API_KEY=... \
  horus-ggshield secret scan repo /path/to/checked-out/repository
```

