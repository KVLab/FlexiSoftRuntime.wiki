# Getting Started

This page describes the normal release package and the minimum steps required to start **FlexiSoftRuntime**.

## Recommended package

For normal use, download the complete release ZIP from:

https://github.com/KVLab/FlexiSoftRuntime/releases

The complete package contains the executable, configuration, documentation, fonts, and FlexiSoftMdReader.

Typical layout:

```text
FlexiSoftRuntime.exe
FlexiSoftMdReader.exe
LICENSE
README.md

conf/
  config.json
  languages.json

docs/
  README.md
  README_cz.md
  README_uk.md
  README_fr.md
  README_de.md
  MANUAL.md
  MANUAL_cz.md
  MANUAL_uk.md
  MANUAL_fr.md
  MANUAL_de.md
  assets/

fonts/
  NotoSans-Regular.ttf
  LICENSE-NotoSans-OFL.txt
```

`conf/runtime_state.json` is generated at runtime and is intentionally not included in a clean release package.

The obsolete `version.json` file is not used. Product, version, description, and build metadata are embedded into `FlexiSoftRuntime.exe` from `src/about.h` at build time.

## First start

1. Extract the complete ZIP to a writable local directory.
2. Review `conf\config.json`.
3. Verify communication settings.
4. Start `FlexiSoftRuntime.exe`.
5. Check the tray icon.
6. Open **About** to verify the application version.
7. Open README or MANUAL from About to verify local documentation.

## Important files

| File | Purpose |
| --- | --- |
| `conf\config.json` | Communication, channels, commands, polling, messages and logging |
| `conf\languages.json` | UI translations, language names and optional font settings |
| `conf\runtime_state.json` | Runtime-generated user choices, currently mainly the last selected language |

Changing the language from the UI does not rewrite `conf\config.json`.

## Documentation opening order

FlexiSoftRuntime first tries:

```text
FlexiSoftMdReader.exe
```

If the Reader cannot be started, it falls back to:

1. Notepad
2. the Windows shell association for `.md`

## Platform

The public Release build is a 32-bit Win32 executable and uses the static Visual C++ runtime (`/MT`).

The current build has been smoke-tested on Windows XP SP3 and Windows 11.
