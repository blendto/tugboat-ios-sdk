# Tugboat for iOS (Swift Package Manager)

Session capture for UIKit and SwiftUI apps, iOS 15 or later. This repository is a
read-only mirror of the iOS SDK in
[blendto/tugboat-mobile-sdk](https://github.com/blendto/tugboat-mobile-sdk), published
for Swift Package Manager. Open issues and pull requests there.

## Install

In Xcode: **File > Add Package Dependencies**, enter
`https://github.com/blendto/tugboat-ios-sdk`, and add the `Tugboat` library to your app
target. In a `Package.swift`:

```swift
.package(url: "https://github.com/blendto/tugboat-ios-sdk", from: "0.1.4"),
// in your target's dependencies:
.product(name: "Tugboat", package: "tugboat-ios-sdk"),
```

Usage, configuration and privacy: see the
[SDK README](https://github.com/blendto/tugboat-mobile-sdk/blob/main/platforms/apple/Sources/Tugboat/README.md).
Changes: [CHANGELOG.md](CHANGELOG.md).

CocoaPods trunk is read-only from December 2, 2026: `Tugboat` 0.1.3 is the last pod.
New versions ship here only.

License: AGPL-3.0-only ([LICENSE](LICENSE)).
