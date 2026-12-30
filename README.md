# My Data Vault
**Premium Multi-Device Personal Data Archive & Automatic Backup Ecosystem**

Read-only, local-first, end-to-end encrypted personal data archive across **Android Phones** and **Windows Desktops/Laptops**.

## Project Modules
- `:shared` — Kotlin Multiplatform core (domain models, AES-256-GCM + Argon2id crypto, SHA-256 deduplication, Ktor API/WebSocket client, WhatsApp/Telegram/Meta export parsers, `.mdv`/JSON/CSV/HTML exporter, Obsidian Vault Material 3 theme & all 18 screens).
- `:androidApp` — Jetpack Compose Android app with `VaultNotificationListenerService`, Room + SQLCipher AES-256 local DB, Android Keystore, BiometricPrompt, WorkManager background backup, authentic hardware model detection, and per-app discovery.
- `:desktopApp` — Compose Multiplatform Windows Desktop app with Windows DPAPI credential storage, encrypted local SQLite cache, live WebSocket updates, `Ctrl+K` global search, and native `.msi`/`.exe` installer packaging.
- `:server` — Ktor REST + WebSocket Sync Server with PostgreSQL 16, Argon2id auth, rotating refresh tokens, explicit consent pairing, instant device revocation, and Docker Compose `$0` self-hosting.

## Quick Commands
- **Start Sync Server (Docker):** `docker compose up -d --build`
- **Run Windows App directly:** `./gradlew :desktopApp:run`
- **Build Windows `.msi` Installer:** `./gradlew :desktopApp:packageMsi`
- **Build Android Debug APK:** `./gradlew :androidApp:assembleDebug`
- **Build Android Signed Release APK:** `./gradlew :androidApp:assembleRelease`
- **Run All Tests:** `./gradlew :shared:desktopTest :server:test`

See `docs/BENGALI_INSTALLATION_GUIDE.md` for the complete 17-step beginner-friendly setup guide in Bengali, and `docs/TECHNICAL_ARCHITECTURE.md` for full engineering specs.
