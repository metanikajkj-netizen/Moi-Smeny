# Мои смены 1.1.2

## Изменения

- Добавлен необязательный Telegram-вход для cloud backup после отдельного согласия.
- Добавлены облачная история версий, ручное восстановление и отдельное opt-in автоматическое сохранение.
- Вход не переносит записи автоматически; восстановление запускается пользователем отдельно.
- Пустая локальная база не отправляется поверх существующей удалённой истории; сначала нужно выбрать и восстановить копию.
- Исправлена обработка сжатых ответов Telegram provider и разделены ошибки отказа во входе и временной ошибки сервиса. Технический ответ провайдера не показывается пользователю.
- Локальный учёт работает без входа; существующие смены и выплаты не передаются в GitHub.

## Проверки

- Android host suite: 78/78 PASS.
- Lint: PASS.
- Android instrumentation: компиляция PASS; выполнение instrumentation автоматически не заявляется.
- Backend suite: 17/17 PASS.
- Isolated backend smoke на production Python 3.10: gzip/plain JWKS, отказ invalid_grant, безопасная ошибка malformed gzip, session/list/logout/revocation — PASS.
- Владелец сообщил об успешной ручной проверке на телефоне после исправления входа. Это owner-reported acceptance, не automated instrumentation.

## Артефакт

- package: `com.shiftpay.app`
- versionName: `1.1.2`
- versionCode: `75`
- APK: `ShiftPay-1.1.2.apk`
- size: `8554022` bytes
- SHA256: `297d4948cc9c37d331d2d822838e9ed911199d77224c4e1f91f01806abb3a9c8`
- production signer SHA256: `ff9c2db234892c093c6a821a47512687ad7f77b271a82a66a555c2ffbc23edcc`
