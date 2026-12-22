# Установка и ручное обновление

## Установка

1. Откройте approved GitHub Release.
2. Скачайте APK и `SHA256SUMS`.
3. Проверьте checksum:

   ```bash
   sha256sum -c SHA256SUMS
   ```

4. Проверьте package `com.shiftpay.app`, versionCode/versionName и certificate fingerprint в release notes.
5. При первом ручном APK install Android может открыть системное разрешение «Установка неизвестных приложений» для выбранного browser/file manager. Разрешайте его только для доверенного источника, затем вернитесь к system installer.
6. Установите APK через Android system installer и подтвердите установку явно.

## Обновление из приложения

Текущий публичный release: [Мои смены 1.0.10](https://github.com/metanikajkj-netizen/Moi-Smeny/releases/tag/v1.0.10).

В разделе «Настройки → О приложении» нажмите «Проверить обновление». Приложение выполняет один публичный HTTPS-запрос к GitHub Releases. Если релиз отсутствует, отображается «Опубликованных обновлений пока нет».

**Переход с версии 1.0.0:** OTA-проверка 1.0.0 имеет известный redirect defect для корректного GitHub host `release-assets.githubusercontent.com`. Установите v1.0.1 вручную из [GitHub Release](https://github.com/metanikajkj-netizen/Moi-Smeny/releases/tag/v1.0.1), после чего OTA-проверки работают с исправленным allowlist. Не удаляйте текущую установку без fresh backup и isolated restore rehearsal.

При наличии более нового release приложение показывает versionName, versionCode, release notes и размер. После загрузки проверяются:

- package name;
- versionCode/versionName;
- размер файла;
- SHA256 из versioned release manifest;
- certificate continuity с установленным приложением.

Перед открытием system installer создаётся свежая проверенная локальная резервная копия. Установка требует подтверждения Android и не выполняется silently.

## Безопасная миграция

Debug и production APK могут иметь разные подписи. Android не примет APK с другим certificate как обычное обновление поверх текущей установки. Не удаляйте приложение автоматически. Сначала экспортируйте и проверьте backup, выполните isolated restore rehearsal и получите owner approval.

## Публикационный manifest

Каждый release должен содержать `shiftpay-release.json`:

```json
{
  "versionCode": 43,
  "versionName": "1.0.10",
  "package": "com.shiftpay.app",
  "apkAsset": "ShiftPay-1.0.10.apk",
  "sha256": "<64 lowercase hex characters>",
  "size": 12345678,
  "releaseNotes": "..."
}
```

Приложение принимает только versionCode выше установленного, игнорирует draft/prerelease и отклоняет malformed manifest, downgrade, неправильный package, неподтверждённый URL или signer.

Фоновый polling, telemetry, ads, accounts и передача ledger/backup не используются.
