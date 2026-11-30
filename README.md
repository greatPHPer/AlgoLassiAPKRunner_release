# AlgoLassi APK Runner — Releases

**Official AlgoLassi product page:** https://algolassi.online/products/apk-runner/

This repository is the public distribution home for AlgoLassi APK Runner. The product page reads the GitHub Releases API and automatically displays release notes, assets, file sizes and per-asset download counts.

## Published downloads

- **Windows + WSL2 advanced-host preview:** [v0.1.0-preview.1](https://github.com/greatPHPer/AlgoLassiAPKRunner_release/releases/tag/v0.1.0-preview.1). This includes a Linux x64 Avalonia control panel and WSL2 helper scripts. It requires an already provisioned Windows 11 + WSL2 + WSLg + Ubuntu + LXC + Android environment; it is not a one-click installer.
- **Native Linux:** in development on [the native Waydroid backend PR](https://github.com/greatPHPer/AlgoLassiAPKRunner/pull/3). No native Linux release is published yet. The planned first test target is x86-64 Ubuntu with a Wayland session and an existing initialized Waydroid installation.

Android system/vendor images, custom kernels and modules are deliberately not included in these packages. Do not assume this project is a VM or a hardened security sandbox.

## Build workflows

### Existing WSL2 preview

Use **Actions → Build and publish APK Runner WSL2 preview**. It checks out the selected source ref, runs .NET/Python/shell validation, publishes the Linux x64 desktop assembly, packages the Windows launcher and WSL2 helpers, calculates SHA-256, and creates a pre-release only after manual confirmation.

### Native Linux preview (not yet published)

The separate **Actions → Build native Linux APK Runner preview** workflow packages a native Linux x64 desktop app and Waydroid helper scripts. It defaults to artifact-only validation. Do not check the publish-release option until the native workflow passes and the package has been tested on a separate native Linux machine.

The development source repository is private, so this cross-repository workflow needs an access token:

1. Create a GitHub fine-grained personal access token limited to **only** `greatPHPer/AlgoLassiAPKRunner`.
2. Grant **Contents: Read-only** permission. Do not grant write or administration permissions.
3. In this release repository, open **Settings → Secrets and variables → Actions → New repository secret**.
4. Name the secret `SOURCE_REPO_TOKEN` and paste the token value. Never put the token in workflow files, issues, or chat.
5. Open [Build native Linux APK Runner preview](https://github.com/greatPHPer/AlgoLassiAPKRunner_release/actions/workflows/build-native-linux-preview.yml), choose `feature/native-linux-waydroid-backend`, leave the publish option unchecked for the first run, and start the workflow.

If you do not want to configure a token, keep the source repository private and do not run this cross-repository workflow. Repository visibility is not changed by this process.

## Native Linux compatibility status

The native Linux implementation is experimental and integrates with an existing Waydroid installation rather than provisioning a new Android image. The intended initial target is x86-64 Linux on Wayland. A real native Linux machine validation is still required for:

- Container and Waydroid session start/stop.
- Multi-window persistence after restarting the session.
- APK installation, app launching, keyboard/mouse input and window lifecycle.
- Data retention across stop/restart and reboot.
- A separate clean Ubuntu host. Other distributions and compositors remain unverified.

See [native backend development notes](https://github.com/greatPHPer/AlgoLassiAPKRunner/blob/feature/native-linux-waydroid-backend/docs/development/native-linux-waydroid-backend.md).

## Release policy

1. Publish only after the corresponding source revision and release checks have been validated.
2. Document the target OS, architecture, prerequisites, installation steps and limitations for every asset.
3. Publish SHA-256 checksums and source/build provenance.
4. Verify third-party component provenance and redistribution permissions before bundling them.
5. Never include Android user data, secrets, machine-specific configuration or private image files.
6. Label experimental builds as **Preview** and do not describe them as generally portable.

## Project links

- [Development source repository](https://github.com/greatPHPer/AlgoLassiAPKRunner)
- [Current WSL2 development branch](https://github.com/greatPHPer/AlgoLassiAPKRunner/tree/feature/ubuntu-apk-picker-ui)
- [Native Linux Waydroid backend PR](https://github.com/greatPHPer/AlgoLassiAPKRunner/pull/3)
- [GitHub Releases](https://github.com/greatPHPer/AlgoLassiAPKRunner_release/releases)
- [AlgoLassi product page](https://algolassi.online/products/apk-runner/)

## Reporting problems

Include the release tag, OS/distribution and version, CPU architecture, Wayland compositor or WSL version, and relevant redacted logs. Do not attach credentials, tokens, Android user-data directories, private configuration or Android image files.