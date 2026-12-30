# UIKit

**The screens of iOS apps on GalapagOS.**

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

**English** · [한국어](docs/locales/README_ko.md)

> UIKit is part of GalapagOS, an independent implementation. It is not affiliated with, endorsed
> by or sponsored by Apple Inc. See [Trademarks](#trademarks).

## What it is

UIKit is what an iOS app is made of: its start, its screens, its buttons and lists, and its touches and
gestures. With it an iOS app is to run as a window of the computer, without a picture of a phone around it.

[GalapagOS](https://github.com/OpenGalapagOS/GalapagOS) is where the parts are put together and the
version of each is pinned.

## Status

Nothing is written yet. It is written after the first macOS apps have windows, because it stands on the same drawing.

## What it holds

| Part | What it does |
|---|---|
| UIKit | views, view controllers, controls, text and touches |
| The start of an iOS app | from the first call of the app to its first screen, and its going to the background and back |
| Gestures | what a touch, or a mouse in its place, means |

## What it starts from

| Part | Source |
|---|---|
| All of it | written here, unless the review of [WinObjC](https://github.com/microsoft/WinObjC) (MIT) says otherwise. It is written in Objective-C as well, but stopped in 2022. Whether to start from it is not decided |

## Where it ends

- **It draws with CoreGraphics, CoreText and QuartzCore**, which are in AppKit's repository. It does not use AppKit.
- **Its window comes from the window server**, through the library in WindowServer's repository.
- **Running code for ARM on another processor** is not this repository's work.
- **The home screen** of iOS and iPadOS is in Desktop.

## Contributing

Work happens on the `develop` branch, and `main` gets it through a pull request. Open a pull request
against `develop`, with one logical change per commit and a test for every behaviour change.

## License

[Apache-2.0](LICENSE) for what is written here.

## Trademarks

Apple, iPadOS and macOS are trademarks of Apple Inc., registered in the U.S. and other countries. iOS is a trademark or registered
trademark of Cisco in the U.S. and other countries.
They are used here only to say what UIKit is compatible with.
