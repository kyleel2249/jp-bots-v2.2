# GOD-MODE SCALPER

The complete standalone Android + Cloudflare source project is included in `god-mode-scalper-source.tar.xz`.

## Extract
```bash
tar -xJf god-mode-scalper-source.tar.xz
```

The archive expands to `god_mode_scalper/` and includes the Android application source, Cloudflare Worker backend, D1 migrations, tests, documentation and CI workflow.

## Important status
This is an expanded source foundation, not a production-ready trading service. Exchange-specific live order signing/reconciliation, Firebase project configuration, deployment credentials, Android SDK build verification and end-to-end exchange tests remain environment-dependent. Live order routing is fail-closed until those integrations and risk controls are verified. Never put exchange secrets in the APK or source control.

## Engineering workflow
Review the whole project; identify defects and root causes; compare fixes; implement the safest effective option; run verification; remove stale code and document remaining limitations.
