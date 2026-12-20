# Release notes

## Planned 1.0.0

- package: `com.shiftpay.app`;
- versionCode: greater than 29;
- distribution: GitHub Releases;
- source: private application repository;
- public artifact: signed APK only.

## Release requirements

Каждый релиз должен включать signed APK и `shiftpay-release.json` с numeric versionCode, versionName, package, APK asset name, SHA256, size и release notes. Перед публикацией владелец проверяет certificate continuity, clean install/update, backup/reset/restore/rollback, 16 KB runtime, Room instrumentation и dependency security gates.

Нет OTA updater, background polling, telemetry, ads или Internet functionality кроме ручной проверки и загрузки approved GitHub Release.
