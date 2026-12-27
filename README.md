# Keystone

Keystone is an offline field-work app built with [Venule](https://github.com/samar-58/venule).

It keeps projects and tasks on the phone, with reminders, photos, files, spreadsheet export, dark mode, and English and Arabic translations.

## Requirements

- Venule 0.0.4 or newer
- Blood 0.0.23 or newer
- iOS 17.4 or newer, or Android 9 or newer

## Run

From this repository, use the Venule CLI to check, test, or build the app.

```sh
npx venule check
npx venule test
npx venule build
```

The app source is in `src/`, translations are in `assets/languages/`, and the app manifest is `venule.toml`.

## Status

This is a reference application for Venule. The app ID and store configuration are placeholders. Real-device testing, Arabic review, and store signing still need to be completed before a production release.
