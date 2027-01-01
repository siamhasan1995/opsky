# Build and publish the macOS Intel release

This repository includes `.github/workflows/release-macos-intel.yml`.
It builds **only the macOS Intel x86_64** edition and uploads the DMG, ZIP,
and SHA-256 checksum file to GitHub Releases. The app's configured minimum
macOS version is 13.0, so Ventura 13.7.1 is within the declared OS range.

## Publish a release

1. Push this updated project to your GitHub repository, including the workflow.
2. Make sure the version in `package.json` matches the release tag. For example,
   version `0.9.22` must use tag `v0.9.22`.
3. Create and push the tag:

   ```bash
   git tag v0.9.22
   git push origin v0.9.22
   ```

4. Open the repository's **Actions** tab and watch **Build and release macOS
   Intel (Hackintosh)**. It uses GitHub's `macos-15-intel` hosted runner, not
   your Hackintosh, so no local Xcode or build tools are needed.
5. When the workflow succeeds, open **Releases**. Download:
   - `Opensky-0.9.22-mac-x64.dmg` (installer)
   - `Opensky-0.9.22-mac-x64.zip` (archive)
   - `SHA256SUMS` (integrity checks)

You can also run the workflow manually from **Actions → Build and release
macOS Intel (Hackintosh) → Run workflow**, entering an existing tag such as
`v0.9.22`.

## Compatibility notes

- The workflow verifies it is running on an Intel `x86_64` macOS runner and
  produces Intel binaries. It does not produce Apple Silicon ARM64 downloads.
- The package configuration sets `minimumSystemVersion` to `13.0` (Ventura).
- This is an Intel macOS build, not a guarantee that every AMD Ryzen Hackintosh
  setup is compatible. macOS kernel extensions, SMBIOS, GPU, Wi-Fi, and other
  hardware support remain dependent on the user's OpenCore configuration.
- The workflow does not sign or notarize the app. Gatekeeper may show a warning;
  only bypass it if you trust the source and have verified the release checksum.
- GitHub-hosted macOS Intel runner availability is time-limited by GitHub. The
  current `macos-15-intel` label is scheduled to remain available through
  August 2027; update the runner label if GitHub changes its support.
