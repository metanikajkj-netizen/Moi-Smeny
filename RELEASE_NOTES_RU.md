# Release notes — «Мои смены» 1.0.0

- package: `com.shiftpay.app`;
- versionCode: `33`;
- distribution: GitHub Releases;
- source: private application repository;
- artifact: production-signed APK;
- certificate SHA256: `ff9c2db234892c093c6a821a47512687ad7f77b271a82a66a555c2ffbc23edcc`;
- APK SHA256 and size are supplied in `shiftpay-release.json` and `SHA256SUMS`.

## Scope

«Мои смены» работает офлайн для локального учёта смен, заработка, выплат, журнала, календаря, статистики и локальных напоминаний. Ручная проверка GitHub обновлений выполняется только по действию пользователя; фонового polling, telemetry, ads и cloud sync нет.

## Transparency

Перед публикацией этого первого release не были выполнены Android runtime installation, isolated restore rehearsal и actual OTA download/install E2E. Room instrumentation, 16 KB runtime и dependency security assessment остаются открытыми owner gates. Этот release не объявляется GOLD/STABLE или fully runtime-tested.

## Release manifest

`shiftpay-release.json` содержит numeric versionCode/versionName, package, APK asset, SHA256, size и release notes. Приложение принимает только более новый versionCode и проверяет package, version, SHA256 и signing certificate continuity.

## Hotfix 1.0.1

Version `1.0.1`, versionCode `34`, исправляет GitHub OTA redirect allowlist: GitHub release downloads переходят с `github.com` на `release-assets.githubusercontent.com`. В версии 1.0.0 этот корректный host отклонялся. Переход с 1.0.0 требует ручной установки v1.0.1 с fresh backup и без удаления текущего приложения.

Android runtime installation, isolated restore rehearsal and actual OTA download/install E2E remain unverified. Этот release не объявляется GOLD/STABLE или fully runtime-tested.
