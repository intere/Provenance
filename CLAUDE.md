# Provenance

## Project Overview
Multi-system emulator for iOS, tvOS, macOS, and watchOS. Emulates 30+ retro gaming consoles (NES, SNES, N64, GBA, PSP, Dreamcast, PS1, etc.) using pluggable emulator cores.

## Tech Stack
- **Language:** Swift + Objective-C (mixed codebase with C/C++ emulator cores)
- **Platform:** iOS 13+, tvOS 13+, macOS 10.15+, watchOS 6+
- **Build System:** Xcode workspace + XcodeGen (`project.yml`), Swift Package Manager
- **Dependency Manager:** CocoaPods (Gemfile/Podfile) + SPM
- **Build Automation:** Fastlane, Makefile
- **Key Dependencies:** Realm (database), RxSwift (reactive), CocoaLumberjack (logging), ZipArchive, SQLite.swift
- **Linting:** SwiftLint (`.swiftlint.yml`), SwiftFormat (`.swiftformat`)
- **Ruby Tooling:** Use RVM (not rbenv) for Ruby version management

## Project Structure
- `Provenance/` — Main iOS app
- `ProvenanceTV/` — tvOS app
- `Provenance Watch WatchKit App/` — watchOS app
- `Provenance Clip/` — App Clip
- `Provenance Tests/` — Unit tests
- `PVLibrary/` — Core library (ROM management, database, imports)
- `PVSupport/` — Support framework (controllers, logging, utilities)
- `PVUI/` — UI components
- `Cores/` — Emulator cores (30+ retro systems: FCEU, snes9x, Mednafen, mGBA, Mupen64Plus, PPSSPP, Dolphin, etc.)
- `TopShelf/` — tvOS Top Shelf extension
- `Spotlight/` — iOS Spotlight extension
- `Scripts/` — Build and utility scripts
- `fastlane/` — Build/deploy automation

## Development
- Open `Provenance.xcworkspace` (not `.xcodeproj`) since the project uses CocoaPods
- Run `bundle install && bundle exec pod install` to set up dependencies
- Linting: SwiftLint runs as a build phase; SwiftFormat config in `.swiftformat`

## Conventions
- Use gitmoji prefixes for commit messages (e.g. `✨ feat`, `🐛 fix`, `♻️ refactor`)
- SwiftFormat: 4-space indent, no indent for cases, trim whitespace, no space in ranges
- SwiftLint: 200 char line length, force_cast/force_try as warnings only
