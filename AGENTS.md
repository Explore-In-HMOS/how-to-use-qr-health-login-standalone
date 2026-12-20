# How To Use QR Health Login Standalone

HarmonyOS smart watch codelab that signs in to Huawei Health Kit without a backend: the watch requests an OAuth 2.0 device code from Huawei Account, draws the verification URL as a QR code, the user scans it with a phone and approves, and the watch polls the token endpoint until it gets an access token. It then reads step data (the sum of `com.huawei.continuous.steps.delta` over the last 5 days) from the Health Kit REST API, renews the access token with the stored refresh token, and signs out by revoking Health Kit consent. A short activity log of each step is shown on screen. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page, MVVM (view model with an `onChange` callback) |
| SDK | Target HarmonyOS 6.1.1(24), compatible 6.1.0(23) (`build-profile.json5`) |
| Kits | Network Kit (`http`), Scan Kit (`generateBarcode`, `scanCore`), Image Kit, ArkData (`preferences`), ArkTS (`util`), Ability Kit |
| Permissions | `ohos.permission.INTERNET` |
| Remote services | Huawei OAuth (`OAUTH_BASE`), Health Kit data (`HEALTH_BASE`), Health Kit consents (`CONSENT_BASE`), set as `buildProfileFields` in `entry/build-profile.json5` |
| Third-party packages | None |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Single screen: loading, QR, expired QR, success, signed in with steps, error; buttons for steps, token refresh, sign out |
| `entry/src/main/ets/viewmodel/DeviceLoginViewModel.ets` | State machine (`LoginUiState`), polling, token lifecycle, generation counter that drops stale async results |
| `entry/src/main/ets/service/HuaweiAuthApi.ets` | `/oauth2/v3/device/code` and `/oauth2/v3/token` (device code and refresh grants), form-encoded POSTs, poll result classification |
| `entry/src/main/ets/service/HealthApi.ets` | `sampleSet:polymerize` for steps, `DELETE /healthkit/v2/consents/<clientId>` for sign-out |
| `entry/src/main/ets/service/PreferencesTokenStore.ets` | Persists access token, refresh token and expiry in the `qr_health_tokens` preferences store |
| `entry/src/main/ets/service/DeviceAuthService.ets`, `HealthService.ets`, `TokenStore.ets` | Interfaces the view model depends on |
| `entry/src/main/ets/common/config/HuaweiConfig.ets` | `CLIENT_ID`, `CLIENT_SECRET`, `SCOPE`, `LANG`, base URLs from `BuildProfile` |
| `entry/src/main/ets/common/utils/QrCodeFactory.ets` | 280 x 280 QR `PixelMap` via Scan Kit |
| `entry/src/main/ets/common/utils/ActivityLog.ets` | Last 8 timestamped log lines (`watch`, `phone`, `huawei`) |
| `entry/src/main/ets/model/` | `AuthModels`, `HealthModels` (`TokenExpiredError`), `LoginUiState` |
| `entry/build-profile.json5` | `HEALTH_BASE`, `CONSENT_BASE`, `OAUTH_BASE` for default and release |

## Before it runs

- Fill `CLIENT_ID` and `CLIENT_SECRET` in `common/config/HuaweiConfig.ets` (placeholders `<ENTER CLIENT_ID>`, `<ENTER CLIENT SECRET>`). Never commit real values.
- `SCOPE` must contain `openid`; every Health Kit scope listed must be approved for the app in the Huawei Developer console. The current list asks for far more than steps (heart rate, sleep, stress, reproductive, `activityrecord.write` ...); trim it to what you use.
- Check `HEALTH_BASE` in `entry/build-profile.json5` against your account's data region.
- The watch needs internet access; the user needs a phone with a Huawei ID to scan and approve.

## How the sign-in works

- Polling uses the server `interval`; `slow_down` adds 2 s (max 15 s), network errors back off, 5 unknown replies fail the flow. Error `1101` with sub-error `20412` means "QR scanned, consent open".
- `scan_expire_in` marks the QR stale (`QR_STALE`, Refresh button); `expire_in` ends the session.
- `generation` is bumped on every restart and dispose; every await checks it, so keep that pattern in new async code.
- Polling pauses in `onPageHide` and resumes in `onPageShow`.
- A 401 or `"NSP_STATUS":6` from Health Kit raises `TokenExpiredError`; the view model refreshes once and retries.
- `CLIENT_SECRET` ships inside the app; for a public app move token exchange to a backend.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later (API 23/24 SDK).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or real client credentials.
- Do not log tokens; `HuaweiAuthApi.postForm` masks bodies that contain `access_token`.
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
