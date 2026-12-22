# Release notes — «Мои смены» 1.0.5

## Функциональные изменения

- Журнал: включительный произвольный диапазон дат с календарными picker-ами, календарными/фактически рабочими днями, часами, километрами и денежной разбивкой.
- Локальный clipboard-отчёт расчёта заработка.
- Независимые контрольные точки сверки с историей, согласованным балансом, расчётом периода после точки и сравнением с полным историческим балансом.
- Явные русские actions «Редактировать» и «Удалить» для точек сверки через overflow menu; удаление требует подтверждения.
- Восстановлен прямой доступ с главного экрана «Получил зарплату» к форме создания выплаты.
- Сохранены создание/редактирование/удаление выплат, история распределений и canonical FIFO/manual/advance accounting.
- Сохранены OTA reliability improvements, включая GitHub Pages fallback и строгие проверки package/version/size/SHA256/signer.

## Идентичность APK

- Package: `com.shiftpay.app`
- Version: `1.0.5`
- VersionCode: `38`
- Size: `8,239,941` bytes
- APK SHA256: `fbba2688b86bd68e6cf16199a6057852ddbb250d22dc1d2a75f5974ceef5b93e`
- Production signer SHA256: `ff9c2db234892c093c6a821a47512687ad7f77b271a82a66a555c2ffbc23edcc`

## Acceptance and limits

Owner explicitly reported physical acceptance of 1.0.5: everything works correctly. This is owner-reported physical evidence, not relabeled as independent agent runtime evidence. Independent Android instrumentation/runtime remains **NOT RUN**.

Перед обновлением создайте и проверьте свежую резервную копию. APK опубликован без исходников, credentials, backup-файлов и owner data.
