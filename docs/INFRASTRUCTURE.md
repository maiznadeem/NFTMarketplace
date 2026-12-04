# Infrastructure, deploy and operations

The live setup as of **2026-11-22**, checked against the Firebase and Google Cloud project. It contains no secret values.

## Overview

NFTMarketplace is an Android app (React Native / Expo) distributed as signed APKs on [GitHub Releases](https://github.com/maiznadeem/NFTMarketplace/releases). Its only backend is **Firebase**. There's no server, web hosting, cloud function or custom domain.

```
Android app (com.himaiz.nftmarketplace)
  ├─ App Check token ── firebaseappcheck.googleapis.com ← Play Integrity (on device)
  └─ realtime reads ─── nft-marketplace-d54bc-default-rtdb.firebaseio.com  (App Check ENFORCED, rules: read NFTData only)
```

## Hosting: Firebase project and services

| Item | Value |
|---|---|
| Firebase / Google Cloud project | `nft-marketplace-d54bc` (display name "NFTMarketplace", project number `235187590207`) |
| Billing plan | **Spark (free)**, with no billing account linked. The project must stay on the free tier. |
| Ownership | One owner account (IAM `roles/owner`). No other human members. |
| Registered apps | Android only: `com.himaiz.nftmarketplace`, app ID `1:235187590207:android:9868847070ef85f419d48a`, with release SHA-1 and SHA-256 registered. No Web or iOS apps. |
| **Realtime Database** | Default instance `https://nft-marketplace-d54bc-default-rtdb.firebaseio.com` (us-central1). Holds `NFTData`: 7 items, about 123 KB. Artwork is embedded as WebP `data:` URIs at display size (about 1080 px wide, quality 74). Bid avatars are keys (`person02`…) that the app resolves to images bundled in the APK. Built from [`data/nfts.json`](../data/nfts.json) and [`data/images/`](../data/images) by [`scripts/seed-database.mjs`](../scripts/seed-database.mjs). The app keeps a disk cache (RTDB persistence) and only goes online once App Check has a token. |
| **App Check** | Play Integrity provider, enforced on the Realtime Database (see [Bot protection](#bot-protection-app-check)). |
| Firebase Hosting | **Disabled.** The default site `nft-marketplace-d54bc.web.app` / `.firebaseapp.com` has a `SITE_DISABLE` release (2026-11-21) and returns 404. Nothing is deployed and no domain is attached. The old image versions were deleted on 2026-12-05. Retention cutoffs: the site keeps at most **3 versions** (`maxVersions`) and the live channel keeps **3 releases** (`retainedReleaseCount`). |
| Cloud Storage | **None.** Both legacy `appspot.com` buckets were deleted (Storage needs Blaze). The Storage APIs are still enabled but unused. |
| Firestore, Cloud Functions, Auth, FCM | Not used. The Firestore and Cloud Functions APIs aren't enabled. |
| Custom domains | None. There's no `himaiz.com` (or other) hostname for this project. `himaiz` appears only in the Android package name. |

## CI

**None.** The repo has no `.github/workflows`, so pushes and PRs start no checks. Verification is local before every release:
- `npx expo-doctor`
- the release build (`npm run build:android`)
- `apksigner verify --print-certs` (signer must be the release certificate)
- `aapt2 dump badging` (package and version)
- an emulator run

## CD

Nothing deploys automatically. Each part is deployed by hand:

| Part | How it's deployed |
|---|---|
| **Android app** | `npm run version:*` → `npm run build:android` (local Gradle build, signed by `plugins/withReleaseSigning.js`) → `git tag vX.Y.Z` → `gh release create` with the APK and `.sha256`. Users sideload the update; there's no store auto-update. |
| **Database rules** | Source of truth: [`database.rules.json`](../database.rules.json), referenced by [`firebase.json`](../firebase.json). Deploy with `firebase deploy --only database --project nft-marketplace-d54bc` from an owner account, or paste into Console → Realtime Database → Rules. The live rules matched the file on 2026-11-22. |
| **Database data** | `node scripts/seed-database.mjs --dry-run` builds and sizes the payload; `--write` replaces `NFTData` using the current gcloud login (an owner; owner OAuth bypasses rules and App Check). The source of truth is `data/nfts.json` plus `data/images/`. |
| **Indexes** | None. The rules have no `.indexOn`, and the app reads the whole `NFTData` node. |
| **Functions / Hosting** | None deployed. Hosting is disabled. |
| **App Check, API keys** | Console or REST, by hand (see below). |

## Rollback

| Part | How to roll back |
|---|---|
| **App** | Android won't install a lower `versionCode` over a newer one. To roll back, revert the change, bump the **patch** version, rebuild and release. Users must install that APK. Builds older than v2.1.0 can't read data (they have no App Check). |
| **Database rules** | `git revert` the rules change and redeploy. Console → Rules also keeps a history with one-click rollback. |
| **App Check enforcement** | Emergency switch: Console → App Check → APIs → Realtime Database → **Unenforce**, or set the database service's `enforcementMode` to `UNENFORCED` via the App Check REST API. It takes effect within minutes and makes the data publicly readable again. Re-enforce afterwards. |
| **API key restrictions** | Google Cloud Console → APIs & Services → Credentials → edit the key. Restrictions apply within minutes. |
| **Data** | Spark has no automated RTDB backups. Restore by re-running `node scripts/seed-database.mjs --write` from the commit you want, or import a JSON export (Console → Realtime Database → ⋮ → Export/Import). |
| **Hosting** | Nothing to roll back; the site is disabled. |

## Cloudflare

**Not behind Cloudflare, by design.** The app talks only to Google endpoints (`*.firebaseio.com`, `*.googleapis.com`, and Play Integrity through Google Play services). None of these can be proxied through Cloudflare, and there's no custom hostname to proxy. The backend is protected by App Check, database rules and API key restrictions instead.

## Secrets and keys

Names and locations only; never commit values.

| Name | What it is | Where it lives |
|---|---|---|
| Release keystore `nftmarketplace-release.jks` (alias `nftmarketplace`) | Signs every APK. Updates only install if signed with the same key. | Maintainer's machine (`%USERPROFILE%\.keystores\`) and an offline backup copy. Never in the repo (`*.jks` is gitignored). |
| `nftmarketplace-keystore-password` | Store and key password for the keystore. | The maintainer's local DPAPI secret store, plus a password manager. `scripts/build-android.ps1` reads it into process env only. |
| Gradle properties `NFT_STORE_FILE`, `NFT_STORE_PASSWORD`, `NFT_KEY_ALIAS`, `NFT_KEY_PASSWORD` | Passed to Gradle as `ORG_GRADLE_PROJECT_*` env vars at build time. | Set by the build script for one run; never written to disk. |
| `EXPO_PUBLIC_APPCHECK_DEBUG_TOKEN` | App Check debug token, for emulator/dev builds only. | Set only for a local test build. The token is registered in Console → App Check and deleted afterwards. Release builds refuse it. |
| `google-services.json` | Firebase Android config, including the **Android API key**. | Committed. The key isn't a secret by itself; it's restricted (below). |
| GitHub Actions secrets | None (there's no CI). | n/a |

**API key restrictions** (Google Cloud → Credentials):
- **Android key (auto created by Firebase)**, the key the app uses:
  - Android restriction: package `com.himaiz.nftmarketplace` with SHA-1 `3F:57:AF:B7:2F:0E:56:2C:CE:DB:F6:25:4D:FA:F7:EA:BB:82:77:D6`.
  - API restriction: Firebase Realtime Database, Firebase Installations, Firebase Management and Firebase App Check APIs only.
- There's no Browser key: the unused one Firebase recreated was deleted on 2026-12-05. If Firebase recreates it again (for example when enabling a Firebase API), delete it too; the app only uses the Android key.

## Bot protection (App Check)

- **Provider:** Play Integrity, configured for apps distributed outside Google Play:
  - "Play recognized" is **not** required (`allowUnrecognizedVersion: true`), since sideloaded APKs can't be.
  - Licensing is **not** required.
  - Device integrity minimum: **`MEETS_DEVICE_INTEGRITY`**.
  - Token TTL: 1 hour.
- **Enforcement:** **ENFORCED** on the Realtime Database. Requests without a valid App Check token get `401 Missing appcheck token`; this was checked on 2026-11-22.
- **Debug tokens:** none registered (checked 2026-11-22). Register one only for a test, and delete it afterwards.
- **Effect:**
  - Only this app, signed with the release key and running on a genuine Android device, can read data.
  - Rooted devices, custom ROMs and emulators see "Couldn't load NFTs on this device."
  - The Play Integrity API has a default quota of 10,000 requests per day.

## Data: security rules

[`database.rules.json`](../database.rules.json), live and identical to the file:
- `.read` and `.write` are `false` at the root, so everything is denied by default.
- `NFTData` has `.read: true`. Together with App Check enforcement, that means readable only by the attested app.
- No path is writable by clients. Data changes are made by an owner with admin (OAuth) access, which bypasses rules and App Check.

## Retention and cleanup

Audited 2026-12-05. Nothing in this project grows without a limit:
- **Realtime Database:** a single fixed `NFTData` node. Clients can't write, and nothing logs to it. Spark has no backups to retain; `data/` in the repo is the source of truth.
- **On-device cache:** RTDB persistence uses the SDK default cache cap of 10 MB.
- **Hosting:** disabled. It keeps at most 3 versions and 3 live-channel releases.
- **Cloud Storage:** no buckets.
- **GitHub:** no workflows, artifacts, caches, packages, webhooks or secrets. Releases are kept by hand: keep the latest 3. A release is only added when a version ships.
- **App Check debug tokens:** none are kept. Each is registered for one test and deleted straight after.

## Findings

- ~~Browser API key recreated~~ **Resolved 2026-12-05:** deleted (the app only uses the Android key).
- ~~No data export in the repo~~ **Resolved in v2.2.0:** `data/nfts.json`, `data/images/` and `scripts/seed-database.mjs` rebuild `NFTData`.
- **Unused APIs enabled:** Firebase Hosting and the Cloud Storage APIs are enabled with nothing deployed. That's harmless, but they could be disabled.
