# Imposed Racing — Android builds

This is the **public build-artifact repository** for Imposed Racing. The game source remains in the private repository [imposed-racing-game](https://github.com/imposedentertainment-art/imposed-racing-game).

The build runs on GitHub-hosted runners. Private source is downloaded temporarily for the build and is not committed, uploaded, or published by this workflow.

## One-time build access setup

1. Create a GitHub fine-grained personal access token.
2. Set **Resource owner** to `imposedentertainment-art`.
3. Under **Repository access**, select **Only select repositories** and choose `imposed-racing-game`.
4. Grant **Contents: Read-only**. No write permissions are needed.
5. In this repository, open **Settings → Secrets and variables → Actions → New repository secret**.
6. Name the secret exactly `RACING_SOURCE_TOKEN` and paste the token value. Do not post the token in an issue, commit, or chat.

This token is dedicated to Racing. Do not reuse the Imposed Entertainment or Imposed Store source tokens.

## Build

Open **Actions → Build Imposed Racing Android → Run workflow**. Leave the source ref as `main`, or enter a branch, tag, or commit from the private game repository.

The workflow:
- checks private-repository access before downloading source;
- imports and validates the Godot project;
- runs a headless startup smoke test;
- exports a signed Android **debug APK**;
- creates a SHA-256 checksum for the APK;
- uploads the APK, checksum, and (on failure) build diagnostics as workflow artifacts.

Download `imposed-racing-v1-debug-apk` from the successful workflow run's **Artifacts** section. Verify the checksum in a compatible shell with:

```sh
sha256sum -c ImposedRacing-debug.apk.sha256
```

## Important

The debug APK is for testing. It is signed with a temporary Android debug key, not a permanent Imposed Entertainment release key. A future production release must use a protected, persistent signing key and a separate release workflow. Never commit signing keys or passwords to this repository.
