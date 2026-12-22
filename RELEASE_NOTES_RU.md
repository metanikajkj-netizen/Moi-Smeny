# Release notes — «Мои смены» 1.0.10

## Все изменения после публичного 1.0.7

- Сохранены расчёты заработка по диапазону дат, контрольные точки сверки и standalone возмещаемые расходы.
- Сохранены компактные Journal/Summary/Payments интерфейсы, фильтры, отчёты и payment/reconciliation controls.
- Финальная Home action layout refinement: равные кнопки «Смена» и «Расход» в первом ряду, full-width «Выплата» во втором ряду.
- Все три действия сохраняют существующие иконки, callbacks и прямое открытие форм.
- Удалено только Home-представление «Последняя смена» и связанный Home empty state; shift data и Journal records не изменялись.
- Settings, accounting, Room, BackupCodec, FIFO/manual/advance allocation и OTA не изменялись.

## Acceptance and limits

Owner explicitly confirmed physical acceptance of 1.0.10 and approved public publication. Это owner-reported physical evidence, не независимое agent runtime evidence. Independent Android instrumentation/runtime remains **NOT RUN**.

Перед обновлением создайте и проверьте свежую резервную копию. APK опубликован без исходников, credentials, backup-файлов и owner data.

## Идентичность APK

- Package: `com.shiftpay.app`
- Version: `1.0.10`
- VersionCode: `43`
- Size: `8,272,705` bytes
- APK SHA256: `a31954d4345d25b155dd84dfd2cd009e80cb56af98857913a201190007815b0b`
- Production signer SHA256: `ff9c2db234892c093c6a821a47512687ad7f77b271a82a66a555c2ffbc23edcc`
