# «Мои смены»

Офлайн-приложение для учёта рабочих смен, заработка и выплат.

## Возможности

- локальный журнал смен и выплат;
- расчёты в целых копейках;
- текущие и исторические записи;
- календарь и статистика;
- локальные шаблоны и настройки ставок;
- локальные напоминания Android;
- ручной экспорт и импорт резервной копии через системный Android file picker;
- ручная проверка обновлений в GitHub Releases из раздела «Настройки → О приложении».

Приложение не требует аккаунта, не содержит рекламы и telemetry. Обновления не проверяются в фоне: HTTPS-запрос запускается только пользователем. Данные смен, выплаты и резервные копии не отправляются в GitHub.

## Установка

Последний release: [Мои смены 1.0.1](https://github.com/metanikajkj-netizen/Moi-Smeny/releases/latest).

Скачайте APK из approved GitHub Release, проверьте `SHA256SUMS`, затем установите APK через Android system installer. Перед обновлением создайте и проверьте резервную копию в приложении.

Для обновления с 1.0.0 требуется **ручная установка v1.0.1**: OTA-проверка в версии 1.0.0 может отклонять корректный GitHub redirect на `release-assets.githubusercontent.com`. После ручного обновления последующие проверки используют исправленный redirect allowlist.

Инструкция: [INSTALL_RU.md](INSTALL_RU.md).

## Privacy

Политика конфиденциальности: [privacy-policy/index.html](privacy-policy/index.html). Перед публичным использованием владелец должен заполнить контактные placeholders и опубликовать утверждённую политику по HTTPS.

## Статус repository

Публикация этого repository не означает готовность конкретного APK к production. Каждый Release должен пройти signing, SHA256, package/version, certificate continuity, clean-install/update и owner acceptance checks. Не публикуйте debug APK как production release.
