# Transformers Character Forge Downloads

This repository hosts public downloads for Transformers Character Forge.

The main source repository may be private. This public repository exists so users and the Windows auto-updater can download release builds without needing source access.

## Windows

Use the newest release titled `Windows v...`.

Most users should download:

```text
Transformers-Character-Forge-Setup-x.x.x.exe
```

Optional portable build:

```text
Transformers-Character-Forge-Portable-x.x.x.exe
```

Do not download these manually:

```text
latest.yml
*.blockmap
```

Those files are used by the automatic Windows updater.

## Android

Use releases titled `Android v...`.

Download the APK:

```text
Transformers-Character-Forge-Android-x.x.x.apk
```

Android releases are marked separately from Windows releases so the Windows updater continues to see the newest Windows build as the latest stable release.

## Release Naming

- `Windows v1.0.9` style releases are for Windows installers and portable builds.
- `Android v1.0.6` style releases are for APK files.
- Windows releases use normal `v1.0.9` tags because the desktop updater expects that release stream.
- Android releases use `android-v1.0.6` tags and are kept separate from the Windows update stream.
