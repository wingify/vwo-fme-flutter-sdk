# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.65.0] - 2026-12-22

### Added

- Panic mode support

## [1.61.0] - 2026-12-07

### Fixed

- App-version segmentation on iOS now uses the host app version.

### Changed

- Updated the iOS native dependency to `1.71.1` for Swift Package Manager and CocoaPods (`VWO-FME` for `vwo_fme_flutter_sdk`, `Wingify-FME` for `wingify_fme_flutter_sdk`).

## [1.60.0] - 2026-10-29

### Added

- The SDK now sends sampled internal usage and debug events to VWO servers to reduce unnecessary network traffic.
- Added `cachedDecisionExpiryTime` init option so cached `getFlag` decisions expire after the configured interval (milliseconds; `0` = never expire).
- Added `shouldTriggerIntegrationCallbackAlways` init option to fire the integration callback on every evaluation, including cached decisions.
- Added `bucketingSeed` on user context for custom bucketing (same seed yields a consistent decision across users/evaluations).
- Added `ipAddress` on user context for gateway user-details (sent when a gateway is configured; iOS native support).
- Added `postSegmentationVariables` on user context for keys from `customVariables` applied as post-segmentation attributes.

```dart
final options = VWOInitOptions(
  sdkKey: SDK_KEY,
  accountId: ACCOUNT_ID,
  cachedDecisionExpiryTime: 60000,
  shouldTriggerIntegrationCallbackAlways: true,
);

final userContext = VWOUserContext(
  id: 'user_123',
  customVariables: {'plan': 'premium', 'country': 'US'},
  postSegmentationVariables: ['plan', 'country'],
  bucketingSeed: 'stable-seed-123',
  ipAddress: '1.2.3.4',
);
```

### Fixed

- Integration callback is now invoked on every API evaluation call on iOS, including when a variation or decision is served from local storage.
- Restored logger `prefix` support on Android. The `logger.prefix` init option is now applied to log messages.
- Updated ProGuard rules for hybrid (Flutter) SDK builds on Android.

### Improved

- Optimized event batching so `batchMinSize` and `batchUploadTimeInterval` are applied reliably during SDK initialization, including in multi-instance setups.
- Improved SDK stability on iOS so that low device storage no longer causes the app to crash on startup. The SDK now continues to work safely in such cases.

### Changed

- Updated gateway user details request context handling to include `ipAddress` only when gateway configuration is present in init options.

## [1.56.0] - 2026-10-21

### Added

- Added Swift Package Manager (SPM) support for iOS alongside CocoaPods for both `vwo_fme_flutter_sdk` and `wingify_fme_flutter_sdk`.

## [1.55.0] - 2026-06-30

### Added

- Added user tracking support: sends a `vwo_feTrackUsage` event when user tracking is enabled for the account and no variation-shown impression was dispatched for the evaluation.

## [1.50.0] - 2026-06-01

This release introduces Wingify as the primary SDK branding and package namespace, while keeping existing VWO integrations fully supported.

Both pub packages ship the **same library source** at the same version — pick one; do not add both:

| Package | Public API |
| --- | --- |
| `wingify_fme_flutter_sdk` | `Wingify`, `WingifyInitOptions`, `WingifyUserContext` (recommended for new apps) |
| `vwo_fme_flutter_sdk` | `VWO`, `VWOInitOptions`, `VWOUserContext` (legacy, deprecated) |

For a full migration guide, see [MIGRATE.md](https://github.com/wingify/vwo-fme-flutter-sdk/blob/master/MIGRATE.md).

### Added

- **Wingify public API** — use `Wingify`, `WingifyInitOptions`, and `WingifyUserContext` from the `wingify_fme_flutter_sdk` package as the recommended entry point for new integrations.
- **Wingify pub package** — `wingify_fme_flutter_sdk` publishes the same Dart API as the legacy VWO package.

  ```dart
  // Wingify (recommended)
  import 'package:wingify_fme_flutter_sdk/wingify_fme_flutter_sdk.dart';

  final options = WingifyInitOptions(
    sdkKey: SDK_KEY,
    accountId: ACCOUNT_ID,
  );

  final wingifyClient = await Wingify.init(options);

  final context = WingifyUserContext(id: "user-123");
  final flag = await wingifyClient?.getFlag(
    featureKey: "feature-key",
    context: context,
  );
  ```

### Changed

- The SDK implementation now routes through the Wingify native APIs when initialized via `Wingify`.
- Log messages and documentation have been updated to reflect Wingify branding.
- When initialized through `Wingify`, settings and events use Wingify hosts (`edge.wingify.net`, `collect.wingify.net`).
- Aligned the Flutter SDK version with the native SDKs (1.50.0) and upgraded the underlying native dependencies (Android `com.wingify.sdk:wingify-fme-android-sdk:1.50.0`, iOS `Wingify-FME 1.50.0`).
- No breaking changes for existing integrations — server event names, payload keys, and runtime behavior remain compatible with the VWO platform.

### Deprecated

The following VWO types in `vwo_fme_flutter_sdk` are deprecated but continue to work without modification:

| Deprecated (still supported) | Use instead |
| --- | --- |
| `VWO` | `Wingify` |
| `VWOInitOptions` | `WingifyInitOptions` |
| `VWOUserContext` | `WingifyUserContext` |
| `VWOInitOptions.vwo_meta` | `WingifyInitOptions.platformMeta` |
| Package `vwo_fme_flutter_sdk` | Package `wingify_fme_flutter_sdk` |

Existing code does not need to change immediately. We recommend adopting the Wingify API for new projects and migrating when convenient:

```dart
// Still supported — no action required today
import 'package:vwo_fme_flutter_sdk/vwo.dart';
import 'package:vwo_fme_flutter_sdk/vwo/models/vwo_init_options.dart';
import 'package:vwo_fme_flutter_sdk/vwo/models/vwo_user_context.dart';

final options = VWOInitOptions(
  sdkKey: SDK_KEY,
  accountId: ACCOUNT_ID,
);

final vwoClient = await VWO.init(options);

final context = VWOUserContext(id: "user-123");
await vwoClient?.getFlag(featureKey: "feature-key", context: context);
```

**Migration tip:** Replace `VWO` → `Wingify`, `VWOInitOptions` → `WingifyInitOptions`, `VWOUserContext` → `WingifyUserContext`, update imports to `package:wingify_fme_flutter_sdk/wingify_fme_flutter_sdk.dart`, and rename `vwo_meta` → `platformMeta` if used. Method signatures and SDK behavior are unchanged.

## [1.9.0] - 2026-04-28

### Added

- Multi-instance / multi-account for different credentials within a single application
- When invalid credentials entered, do not retry API calls
- Support to use Device ID if `context.id` is not available
- Support to set user Aliasing
- Introduced holdout group support for feature flags and events, including holdout settings in the configuration, SDK-side holdout evaluation, and exclusion of users in holdout groups from feature rollouts and experiments.

## [1.8.2] - 2025-12-19

### Fixed

- Fixed a bug validating settings when json type variable contains array of objects
- Fixed issue where `getVariable()` and `getVariables()` returned fallback/empty values when fetching user data from storage for rollout rule.

## [1.8.1] - 2025-10-01

### Fixed

- Bugfix for user count not increasing on dashboard

## [1.8.0] - 2025-09-03

### Changed

- Updated SDK's usage data upload logic to aggregate in single account

## [1.7.2] - 2025-08-22

### Changed

- Resolved an issue where the iOS SDK was incorrectly identifying the device type for iPhones.

## [1.7.1] - 2025-08-22

### Added

- Added unit tests for enhanced SDK stability.

## [1.7.0] - 2025-08-14

### Added

- Added support for sending a one-time SDK initialization event to VWO server as part of health-check milestones.

## [1.6.4] - 2025-07-25

### Added

- Send the SDK name and version in the events and batching call to VWO as query parameters.

## [1.6.3] - 2025-07-24

### Added

- Send the SDK name and version in the settings call to VWO as query parameters.

## [1.6.0] - 2025-05-09

### Added

- Added the ability to collect usage data to help guide future enhancements and debugging.

### Changed

- Improved the README for better clarity.
- Code refactored for syntax consistency with other SDKs.

## [1.5.0] - 2025-03-18

### Added

- Added support to use DACDN as a substitute for the Gateway Service.

## [1.4.0] - 2025-03-12

### Added

- Support for storing impression events while the device is offline, ensuring no data loss. These events are batched and seamlessly synchronized with VWO servers once the device reconnects to the internet.
- Online event batching allows synchronization of impression events while the device is online. This feature can be configured by setting either the minimum batch size or the batch upload time interval during SDK initialization.
- Support for sending multiple attributes at once.
- Support to use external logger provided in dart code
- Support for configuring SDK when linking with VWO Mobile Insights SDK. This can be configured by setting session data received via callback from Mobile Insights SDK

## [1.1.0] - 2024-12-23

### Changed

- First release of VWO Feature Management and Experimentation capabilities.
