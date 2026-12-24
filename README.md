# TradPlus HyBid Adapter Swift Package

Swift Package Manager support for the TradPlus HyBid adapter (15.21.0).

## Installation

```text
https://github.com/tradplus/TradPlusAdSDK-SPM-HyBid.git
```

```swift
.package(url: "https://github.com/tradplus/TradPlusAdSDK-SPM-HyBid.git", .upToNextMinor(from: "15.21.0"))
```

Third-party dependency: HyBid SDK `3.10.0` via vervegroup/hybid-ios-spm-sdk. Verve and HyBid are the same platform.

## Notes

- In Xcode, select **Up to Next Minor Version** starting at `15.21.0` for this adapter and the main SDK.
- **Required:** add `$(inherited) -ObjC` to the app target's `Other Linker Flags` for both Debug and Release configurations.
- Adapter classes are discovered by name at runtime. Without `-ObjC`, the app may build successfully while adapter classes are omitted from the executable.
