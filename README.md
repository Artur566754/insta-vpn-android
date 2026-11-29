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

SHA-256 файлов v1.1.5:

| Файл | Для чего | SHA-256 |
|---|---|---|
| `app-arm64-v8a-release.apk` | большинство современных телефонов | `6a142961a72f9e6523533cedf1523e0c2e3df90584b7b0035dcd7cab659fc9a0` |
| `app-armeabi-v7a-release.apk` | старые 32-битные телефоны | `4300f74654a3332601493a2f56a83b1fd9df6f36fcc0e383c940c32497e9fb3e` |
| `app-x86_64-release.apk` | эмуляторы, Chromebook | `fb2a1386bedc2656a78d7a225de525e1c3333fdc4ecf983b8a16e0cc3e3e21c4` |
| `app-x86-release.apk` | эмуляторы | `2746c69fcca77e1af742596f093ade990e18083571981664c3b800e89419116f` |
| `app-universal-release.apk` | подходит всем (больше по размеру) | `ed8f993f85b737ae4079c9487e4a2dc29b6e6ae2a39afbfd79ed0d7bf9702639` |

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
