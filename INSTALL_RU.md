# Установка и обновление

## Установка approved release

1. Откройте [GitHub Release v1.1.0](https://github.com/metanikajkj-netizen/Moi-Smeny/releases/tag/v1.1.0).
2. Скачайте `ShiftPay-1.1.0.apk` и `SHA256SUMS`.
3. Проверьте checksum:

   ```bash
   sha256sum -c SHA256SUMS
   ```

4. Проверьте package `com.shiftpay.app`, versionName `1.1.0`, versionCode `73` и signer SHA256 `ff9c2db234892c093c6a821a47512687ad7f77b271a82a66a555c2ffbc23edcc`.
5. При необходимости разрешите установку из выбранного источника в Android.
6. Установите APK через системный установщик; не удаляйте приложение автоматически.
7. До обновления экспортируйте и проверьте резервную копию внутри приложения.
8. После обновления проверьте запуск, записи, суммы, Journal, Payments, backup export и restart persistence.

## Изменения 1.1.0

Обновлены заголовки пяти вкладок. Убраны повторяющиеся подписи. Сохранено исправление ввода суммы расходов.

## Важное ограничение

Debug APK и production-signed APK могут иметь разные сертификаты. Android не примет production APK как обычное обновление поверх debug installation при несовпадении подписи. Для миграции используйте проверенный backup и отдельную clean-install/restore rehearsal.

## Обновления

Ручная проверка запускается из Settings → «О приложении». При включённых уведомлениях приложение периодически проверяет только GitHub release metadata по HTTPS примерно раз в шесть часов при наличии сети. Оно не загружает и не устанавливает APK в фоне. Перед установкой пользователь запускает ручной flow, а приложение проверяет package, versionName/versionCode, размер, SHA256 и certificate continuity.

## Не делать

- не устанавливать APK с неподтверждённым hash/signature;
- не использовать `adb uninstall`, `pm clear` или reset production data;
- не считать prompt установщика доказательством physical acceptance;
- не передавать в GitHub ledger, backup или персональные данные.
