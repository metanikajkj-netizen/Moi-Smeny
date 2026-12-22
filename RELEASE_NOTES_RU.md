# Release notes — «Мои смены» 1.0.7

## Все изменения после публичного 1.0.5

- Журнал: включительный произвольный диапазон дат, календарные/фактически рабочие дни, часы, километры и денежная разбивка.
- Локальные clipboard-отчёты расчёта заработка и сверки.
- Независимые контрольные точки сверки с историей, согласованным балансом и деталями периода после точки.
- Восстановлен прямой доступ с главного экрана «Получил зарплату» к форме выплаты.
- Standalone возмещаемые расходы сотрудника: категории, календарная дата, decimal RUB amount, комментарий, CRUD, backup и settlement integration.
- Standalone expenses увеличивают долг работодателя, но не создают смены, часы, километры или salary payments.
- Расходы доступны в Journal отдельно от смен, включая expense-only даты и несколько расходов на одной дате.
- Добавлен фильтр «Все записи» / «Смены» / «Расходы» с сохранением CURRENT/HISTORICAL/ALL и date-range semantics.
- Исправлена тема standalone expense dialog для light/dark/system режимов приложения.
- Все шесть категорий расходов видимы и доступны на компактных экранах.
- Reconciliation detail разделяет рабочие начисления и standalone expenses после точки и раскрывает индивидуальные date/category/amount/comment details.
- Сохранены payment history, FIFO/manual/advance allocation и OTA reliability improvements, включая GitHub Pages fallback и строгие package/version/SHA256/signer checks.

## Идентичность APK

- Package: `com.shiftpay.app`
- Version: `1.0.7`
- VersionCode: `40`
- Size: `8,272,709` bytes
- APK SHA256: `45e1bb390999748089f0923f98344b85b09c9f2e9e78c079efdb74f8b82a2484`
- Production signer SHA256: `ff9c2db234892c093c6a821a47512687ad7f77b271a82a66a555c2ffbc23edcc`

## Acceptance and limits

Owner explicitly confirmed physical acceptance: everything works, no complaints. Это owner-reported physical evidence, не независимое agent runtime evidence. Independent Android instrumentation/runtime remains **NOT RUN**.

Перед обновлением создайте и проверьте свежую резервную копию. APK опубликован без исходников, credentials, backup-файлов и owner data.
