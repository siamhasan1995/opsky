# Build Opensky for macOS Intel x64 (including AMD Hackintosh)

This distribution is intentionally limited to macOS x86_64. It is configured for macOS Ventura 13.0 and later, including Ventura 13.7.1. AMD Ryzen Hackintosh systems use the x86_64 macOS userspace and should use this Intel x64 build, not the Apple Silicon arm64 build.

## Target machine

- macOS Ventura 13.7.1 (minimum configured deployment target: 13.0)
- x86_64 (`uname -m` must print `x86_64`)
- 8 GB RAM: supported as a desktop-app target, but local model inference may be slow and memory constrained. Close other memory-heavy apps when using local AI.
- Xcode Command Line Tools, Git, CMake, Node.js 22.13 or newer, and npm

## Build on the Hackintosh

Run these commands in Terminal on the Hackintosh. The native speech and local-model servers must be compiled on macOS; a Windows or Linux build host cannot produce the required macOS binaries.

```bash
xcode-select --install
node --version
uname -m
sw_vers -productVersion
npm ci
npm run dist:mac-intel
```

The build creates a DMG and ZIP under `dist/`, named `Opensky-<version>-mac-x64.dmg` and `Opensky-<version>-mac-x64.zip`.

## First launch and permissions

1. Open the DMG and move Opensky to Applications.
2. Open System Settings → Privacy & Security.
3. Grant the permissions Opensky requests, especially Accessibility, Screen & System Audio Recording, and Microphone where those features are used.
4. If macOS blocks an unsigned local build, use the Privacy & Security approval flow for the app you built. Do not disable Gatekeeper globally.

## Hardware notes for Ryzen / 8 GB

- This is an x86_64 macOS build. It does not make AMD macOS kernel patches or unsupported Hackintosh hardware work; the underlying Ventura installation, graphics, audio, networking, and USB must already be stable.
- Local AI uses CPU fallback when a usable Metal GPU is unavailable. Ryzen CPU inference can be substantially slower than Apple Silicon.
- 8 GB RAM is tight for running a desktop agent, browser automation, speech recognition, and a local language model together. Prefer hosted/API models or a small quantized local model, and avoid loading large models.
- No compatibility claim can be made for every Ryzen generation or OpenCore/SMBIOS configuration. Validate the packaged app on the target Hackintosh.

## Release limitation

This repository archive does not contain prebuilt native server binaries or a signed/notarized release. Build on the target macOS x64 machine to create a usable local package. A public release still needs a macOS x64 CI runner and appropriate Apple signing/notarization credentials.
