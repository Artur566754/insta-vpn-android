# VPN-Insta для Android

Официальное Android-приложение сервиса **VPN-Insta**: подключение к VPN в одно касание, продление подписки прямо в приложении, автоматические обновления.

- Сайт и скачивание: **https://app.instagram-buy.ru/android**
- Бот и поддержка: **https://t.me/vpn2_Insta_bot**
- Пакет: `ru.instagrambuy.vpn` · Android 8.0+ (API 26)

## Почему APK, а не Google Play / RuStore
VPN-приложения регулярно удаляют из магазинов, а нам важно, чтобы клиенты могли поставить приложение в любой момент. Поэтому приложение распространяется как подписанный APK. Это обычный способ для VPN-клиентов (например, v2rayNG, NekoBox). Чтобы вы могли убедиться, что файл настоящий и не подменён, ниже — контрольные суммы и отпечаток ключа подписи.

## Как проверить, что APK настоящий

### 1. Контрольная сумма SHA-256
Скачайте нужный APK и файл `SHA256SUMS` со страницы релиза, затем:

```bash
sha256sum -c SHA256SUMS --ignore-missing      # Linux / macOS (shasum -a 256 -c …)
# Windows PowerShell:
Get-FileHash .\app-universal-release.apk -Algorithm SHA256
```

SHA-256 файлов v1.1.8:

| Файл | Для чего | SHA-256 |
|---|---|---|
| `app-arm64-v8a-release.apk` | большинство современных телефонов | `f54e6d1c1aea95d0da52c692be5ef2c69b1a0d02513990c3bcde80d24c462db6` |
| `app-armeabi-v7a-release.apk` | старые 32-битные телефоны | `e2bfd5f0e8967df98b59fa924eec683131aff72bc6a8c847016afeaeea7e7e2b` |
| `app-x86_64-release.apk` | эмуляторы, Chromebook | `7a479307f192b7c5b8f96a5777f6080eb95644e4213f25fa56a559443839d5d6` |
| `app-x86-release.apk` | эмуляторы | `7d4f8a37bbb37be7a7b3485d8a5f2a3c41ce2f6d6f1f58a44f4a32895a3aa882` |
| `app-universal-release.apk` | подходит всем (больше по размеру) | `10e5280f0d92b9c65404d177760f3ea8a6f82e5a0de921120d936fd95c23b365` |

Те же файлы лежат на нашем сайте — суммы должны совпадать.

### 2. Подпись приложения
Все APK подписаны одним ключом. SHA-256 отпечаток сертификата подписи:

```
EF:31:2C:00:D4:6B:DF:8E:60:12:FB:30:FB:83:34:9E:F5:C9:1B:A2:0F:D0:2C:BE:1C:69:AF:37:E0:71:BF:11
ef312c00d46bdf8e6012fb30fb83349ef5c91ba20fd02cbe1c69af37e071bf11
```

Проверка (нужен `apksigner` из Android SDK build-tools):

```bash
apksigner verify --print-certs app-universal-release.apk
# Signer #1 certificate SHA-256 digest: ef312c00d46bdf8e6012fb30fb83349ef5c91ba20fd02cbe1c69af37e071bf11
```

Если отпечаток другой — не устанавливайте файл. Обновления поверх установленного приложения Android принимает только с тем же ключом подписи.

## Какие разрешения запрашивает приложение

| Разрешение | Зачем |
|---|---|
| `INTERNET`, `ACCESS_NETWORK_STATE` | соединение с VPN-сервером и API, проверка наличия сети |
| `BIND_VPN_SERVICE` (системный диалог VPN) | создание VPN-туннеля; Android спрашивает ваше согласие при первом подключении |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE` | чтобы VPN работал в фоне с постоянным уведомлением |
| `POST_NOTIFICATIONS` | уведомление о статусе подключения |
| `REQUEST_INSTALL_PACKAGES` | установка обновления приложения по кнопке «Обновить» (файл проверяется по SHA-256) |

Приложение **не** запрашивает доступ к контактам, SMS, микрофону, камере, геолокации, файлам и списку установленных приложений. Резервное копирование Android отключено (`allowBackup=false`).

## Что нового
См. [Releases](../../releases).

## Поддержка
Telegram-бот: https://t.me/vpn2_Insta_bot
