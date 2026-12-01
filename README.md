# Joudaki Releases

Public release repository for the Joudaki Auto Parts Android application.

- Repository purpose: distribute signed Android APK releases and publish version metadata.
- Website: https://jdki.ir
- Telegram bot integration: read `latest.json` to discover the current release metadata.
- Application source code remains in the separate private repository.

## Release policy

1. Upload each signed APK as an asset attached to a GitHub Release (do not commit APK binaries to Git history).
2. Use version tags such as `v1.0.0`, `v1.1.0`, and so on.
3. After verifying the release asset, update `latest.json` with the public download URL, version, and release notes URL.
4. The website and Telegram bot should read the raw `latest.json` file rather than hard-code version-specific links.

## Security

Never upload keystores (`.jks`), signing passwords, API tokens, Supabase service-role keys, `.env` files, or private application source code here.

## Current status

The repository is initialized. The first APK release is pending upload and public-link verification.