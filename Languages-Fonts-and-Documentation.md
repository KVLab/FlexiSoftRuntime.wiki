# Languages, Fonts and Documentation

**FlexiSoftRuntime** supports localized UI text and localized local documentation.

The current package includes:

- English (`en`)
- Czech (`cz`)
- Ukrainian (`uk`)
- French (`fr`)
- German (`de`)

## Translation file

Translations are stored in:

```text
conf\languages.json
```

Each language can define:

- display name,
- font face,
- optional font file,
- translated UI strings.

English is the base fallback.

If a translation key is missing in the active language, FlexiSoftRuntime falls back to English.

## Fonts

A language can request:

```json
"font_face": "Tahoma",
"font_file": "fonts/NotoSans-Regular.ttf"
```

If the configured font file cannot be loaded, FlexiSoftRuntime falls back to a usable font.

This is particularly useful on older Windows installations where full Unicode font coverage cannot be assumed.

The release package includes Noto Sans under the SIL Open Font License 1.1.

## Localized documentation

The release package contains localized README and MANUAL files under:

```text
docs/
```

Naming convention:

```text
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
```

When documentation is opened, FlexiSoftRuntime first looks for the active-language file and then falls back to the base English file.

## FlexiSoftMdReader

Preferred Markdown viewer:

```text
FlexiSoftMdReader.exe
```

FlexiSoftRuntime passes the selected documentation file and the effective UI font to the Reader.

If the Reader is unavailable:

1. Notepad is tried,
2. then Windows `ShellExecute` / file association is used.

## Relative images

Documentation images are stored below:

```text
docs\assets\
```

Relative image paths are resolved from the Markdown document location by FlexiSoftMdReader.

## Runtime language state

The last selected language is stored in:

```text
conf\runtime_state.json
```

Selecting a language from the UI does not overwrite the default language stored in `conf\config.json`.
