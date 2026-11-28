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

SHA-256 файлов v1.1.0:

| Файл | Для чего | SHA-256 |
|---|---|---|
| `app-arm64-v8a-release.apk` | большинство современных телефонов | `1ca59476869d3212b8428f69847dc7b3b470b4e47a1c9a31f305de596cb916b5` |
| `app-armeabi-v7a-release.apk` | старые 32-битные телефоны | `22842a590db124587522913d2d6891303d5811973e5d7e97b69b799d7462a717` |
| `app-x86_64-release.apk` | эмуляторы, Chromebook | `12ba9de0e63893d5697114076497d3cbefc9e68e56aad7718b94d3ea4629f007` |
| `app-x86-release.apk` | эмуляторы | `5c02c0b811105ada8b1b919875e0a8a3ade21eb045d53686862a384518480762` |
| `app-universal-release.apk` | подходит всем (больше по размеру) | `17bede6a0968145862c53c15cde06e602b042c23c73c226ea73809cfacaf7759` |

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
