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
