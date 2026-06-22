# Aurex Downloads

This repository is the public download and release distribution home for Aurex.

It is intentionally kept separate from the main development repository so public releases can stay clean, lightweight, and safe to link directly from the Aurex website.

## What You Can Download

- Android APK releases
- Windows installer releases
- Release notes and version history

## Latest Release

Use the GitHub Releases page for the latest stable builds:

- [View Aurex Releases](https://github.com/SkyBotsDeveloper/Aurex-Downloads/releases)
- [Download Android APK v1.1.0](https://github.com/SkyBotsDeveloper/Aurex-Downloads/releases/download/v1.1.0/Aurex-Android-v1.1.0.apk)
- [Download Windows ZIP v1.1.0](https://github.com/SkyBotsDeveloper/Aurex-Downloads/releases/download/v1.1.0/Aurex-Windows-v1.1.0.zip)

## Release Notes

### v1.1.0

- Improves playback stability, pause/resume reliability, and queue handling.
- Adds smart search queues with integrated Aurex online fallback search and playback.
- Adds native smart audio cache controls with cleanup, hot retention, and Settings UI.
- Adds autoplay with local personalization and improved YouTube-like similarity filtering.
- Cleans up lyrics availability behavior and polishes the Android liquid glass shell.

### v1.0.3

- Recovers expired or broken native auth sessions instead of showing Profile/Room auth error screens.
- Clears invalid local auth state so users can sign in again cleanly on Android and Windows.
- Keeps Profile and Rooms on the normal sign-in flow when a session needs refresh.

### v1.0.2

- Fixes Android and Windows builds so Rooms and Profile stay configured without needing separate native Supabase build defines.
- Includes the latest web playback, loading-state, history, UI, and fallback music reliability updates.
- Keeps release downloads versioned separately for Android and Windows.

## Release Asset Naming

Aurex release assets follow stable versioned names:

- `Aurex-Android-vX.Y.Z.apk`
- `Aurex-Windows-vX.Y.Z.zip`

## Versioning Policy

Aurex uses semantic versioning for public distributions:

- `v1.0.0` for the first public stable release
- `v1.0.1` for fixes and maintenance updates
- `v1.0.2` for native distribution fixes and reliability updates
- `v1.0.3` for native auth recovery fixes
- `v1.1.0` for new features that remain backward compatible

## Repository Scope

This repository is for public downloads only.

It does not contain:

- private source code
- environment files
- secrets or credentials
- internal build tooling from the main application repository

## Branding

Public branding assets used for release presentation are stored in [`branding/`](./branding).
