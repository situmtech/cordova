### Fixed
- Fixed `pod install` failing on iOS projects that use CocoaPods. SitumSDK 3.42.4 is the last version available through CocoaPods, so these projects stay on it. To get newer SitumSDK versions, migrate to Swift Package Manager (SPM): use Cordova iOS 8 or newer, or the Capacitor SPM iOS template.

### Known issues
- The following versions do not work with CocoaPods. Use SPM or update to this version:
  - 3.18.10 (SitumSDK 3.43.0)
  - 3.18.11 (SitumSDK 3.43.0)
  - 3.18.12 (SitumSDK 3.44.0)
