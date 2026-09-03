# Windows XP and Build

**FlexiSoftRuntime** intentionally keeps a legacy-compatible Win32 Release configuration.

## Current Release target

The public Release build uses:

```text
Platform:       Win32 / x86
Toolset:        v141_xp
Runtime:        /MT
Subsystem:      Windows 5.01
```

This configuration was selected to keep the application usable on older industrial PCs while still building with a modern Visual Studio installation that has the XP toolset installed.

## Verified systems

The current `v1.0-beta1` release package was smoke-tested on:

- Windows XP SP3
- Windows 11

FlexiSoftMdReader included in the package was also tested on both systems.

## Static runtime

The Release configuration uses:

```text
/MT
```

This avoids requiring a separately installed matching Visual C++ runtime DLL set for the normal release executable.

## Visual Studio warning

Modern Visual Studio versions can emit a warning that Windows XP targeting is deprecated.

That warning does not by itself mean that the build failed.

The important checks are:

- correct `v141_xp` toolset,
- Win32/x86 target,
- subsystem `5.01`,
- compatible imported system DLL/API set.

## Build helper behavior

The repository includes:

```text
build_tools\post_build_runtime.bat
```

It is convenience-only.

A missing post-build helper must not make an otherwise successful compiler/linker build fail.

Likewise, optional sibling tools such as FlexiSoftMdReader or local maintainer staging helpers are not required for a clean source build to succeed.

## Source build

Open:

```text
FlexiSoftRuntime.sln
```

and build:

```text
Release | Win32
```

The XP-compatible Visual Studio toolset must already be installed on the development machine.

## Debug

Debug configuration is maintained separately and is not the public release artifact.

Public compatibility claims refer to the tested Release build.
