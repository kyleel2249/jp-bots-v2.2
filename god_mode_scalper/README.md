# GOD-MODE SCALPER — Android + Cloudflare

A new, standalone modular trading application starter. No Git repository is assumed.

## Included
- Android Kotlin / Jetpack Compose app with six tabs: Home, Market, Trade, Strategy, Agents, Accounts.
- Live and Demo mode separation; Live requires explicit user authorization and backend credentials.
- Chart/strategy domain models, market-data contracts, signal fusion and risk gates.
- Four independent research-agent interfaces, Critic, Breaker and autonomous lifecycle coordinator.
- Hypothesis Ledger and rolling chronological validation metadata.
- Trade-completion report model.
- Cloudflare Worker API skeleton, D1 schema, KV/R2 binding configuration.
- Firebase integration points and GitHub Actions Android build workflow.

## Important implementation status
This archive is a source-code foundation, not a claim of a production-ready profitable trading system.
Exchange adapter interfaces and secure server-side execution routes are provided; real exchange credentials,
provider-specific signing, exhaustive tests, live data validation, Firebase project configuration and deployment
must be completed and verified in the target environment. No API secret belongs in the Android app.

## Build Android
Requirements: Android Studio / JDK 17 / Android SDK (compile SDK 35).

```bash
gradle assembleDebug
```

Windows:
```bat
gradle assembleDebug
```

APK output:
`app/build/outputs/apk/debug/app-debug.apk`

## Cloudflare backend
```bash
cd backend
npm install
npx wrangler d1 create god-mode-scalper
# Update wrangler.toml with the returned database_id
npx wrangler d1 migrations apply god-mode-scalper --remote
npx wrangler deploy
```
Use Worker secrets for exchange credentials:
```bash
npx wrangler secret put BITGET_API_KEY
npx wrangler secret put BITGET_API_SECRET
npx wrangler secret put BITGET_API_PASSPHRASE
```
Never put secrets in `local.properties`, source control, APK resources or client config.

## Firebase
Create a Firebase Android app using the package `com.jopearl.godmodescalper`,
download `google-services.json` into `app/`, then enable Auth, FCM and Crashlytics as required.
The file is intentionally not included because it is project-specific.

## Live trading safety
Live is available as a mode in the product design, but order placement is rejected unless:
1. user has explicitly enabled live trading for the account;
2. exchange connection is valid server-side;
3. order passes the centralized risk gate;
4. symbol filters / minimum notional / precision are confirmed;
5. idempotency key is supplied and reconciled.
No automatic mode switching. Start in Demo until the live connection and tests are verified.

## Validation split
Default 75/25 chronological design/validation split. Critic sees design and forward observations only.
Breaker is the only component granted sealed-slice evaluation access. Old sealed observations can later
enter the design pool, but their prior exposure is retained in metadata. Never call exposed data "fresh OOS".

## Six-step engineering workflow
1. Review and assess the whole relevant project.
2. Check for errors, defects, incomplete paths and security issues.
3. Identify root causes.
4. Compare efficient resolution options.
5. Select and implement the best fix.
6. Run verification, remove stale/broken code and document remaining limitations.

## Current scope
The code is intentionally modular and conservative. Before enabling real capital, add provider-specific exchange
signing, integration tests against exchange test environments, production authentication/authorization,
monitoring, database migration execution, and independent review of risk controls.
