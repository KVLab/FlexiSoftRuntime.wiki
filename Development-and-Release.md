# Development and Release

This page describes the public build/release principles of **FlexiSoftRuntime**.

It is primarily useful for maintainers and contributors.

## Repository

https://github.com/KVLab/FlexiSoftRuntime

Main solution:

```text
FlexiSoftRuntime.sln
```

## Version source

The semantic product version is defined in:

```text
src\about.h
```

The Git tag is derived from that version.

Example:

```text
about.h version: 1.0-beta1
Git tag:         v1.0-beta1
```

The tracked source file is not rewritten from the Git tag.

## Build and publication are separate

Normal Visual Studio build and release publication are intentionally separate concerns.

The repository contains a non-fatal post-build convenience helper:

```text
build_tools\post_build_runtime.bat
```

It may sync configuration, documentation, fonts, license, and an available FlexiSoftMdReader into the normal output.

Optional maintainer publication infrastructure lives outside the public source repository.

A clean clone must remain buildable even if that external infrastructure does not exist.

## Public Release build

Target:

```text
Release | Win32
v141_xp
/MT
Windows subsystem 5.01
```

## Release package requirements

The complete Runtime package must contain:

- `FlexiSoftRuntime.exe`
- `FlexiSoftMdReader.exe`
- root README
- MIT license
- `conf`
- `docs`
- `fonts`
- Noto Sans OFL license

It must not contain:

- generated `runtime_state.json`
- obsolete `version.json`
- compiler/linker build intermediates
- Visual Studio user files

## Release validation

Before publishing a release:

1. source tree clean;
2. `master` synchronized with `origin/master`;
3. Release|Win32 rebuild;
4. package and SHA-256 generated;
5. exact package smoke-tested on Windows 11;
6. exact binaries smoke-tested on Windows XP SP3;
7. annotated tag pushed;
8. GitHub Release created;
9. published assets and source archive audited.

## Beta releases

Versions such as:

```text
1.0-beta1
```

are published as GitHub **Pre-release** versions.

Stable releases can later be marked as normal/latest releases after their own validation.

## Documentation

User-facing configuration and integration details belong in:

```text
docs\README*.md
docs\MANUAL*.md
```

The GitHub Wiki is a concise public navigation/reference layer and should not replace the complete localized manuals.
