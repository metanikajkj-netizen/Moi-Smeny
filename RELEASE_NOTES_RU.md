# Мои смены 1.0.17

## Исправления

- Исправлен компактный выбор категорий в диалоге «Новый шаблон»: все категории отображаются вертикально на всю ширину, с одинаковыми touch targets и явным выбранным состоянием.
- В «Итоги» → «Период: Диапазон» добавлен календарный выбор начала и конца периода в одном Date Range Picker.
- Применение диапазона выполняется атомарно только после выбора полной корректной пары дат; «Отмена» сохраняет ранее применённый период и totals.
- Сохранены существующие категории, расчёты, данные, OTA-механизм и signer continuity.

## Артефакт

- package: `com.shiftpay.app`
- versionName: `1.0.17`
- versionCode: `50`
- APK: `ShiftPay-1.0.17.apk`
- SHA256: `5653e585de3f2711ffe510f569559d32ea1e70029ac591ea5a1317361be5acd7`
- production signer SHA256: `ff9c2db234892c093c6a821a47512687ad7f77b271a82a66a555c2ffbc23edcc`

Owner physical acceptance: **7/7 PASS**. Host tests 64/64, lint, instrumentation compilation and signed build PASS. Независимое instrumentation execution отдельно не заявляется.
