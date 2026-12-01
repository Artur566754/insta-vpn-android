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

SHA-256 файлов v1.1.6:

| Файл | Для чего | SHA-256 |
|---|---|---|
| `app-arm64-v8a-release.apk` | большинство современных телефонов | `3db292447ef3e9ac7d24265872ce5e0d682b4f34427b9b666f0bd3e135cd3339` |
| `app-armeabi-v7a-release.apk` | старые 32-битные телефоны | `77813628b3652e30b1d568ef9983e5c9f8db25c366acfac3834c184419a27128` |
| `app-x86_64-release.apk` | эмуляторы, Chromebook | `c086b01a52c8dc865079eac25fc374506566c56c2ff4b5030972f624603a249a` |
| `app-x86-release.apk` | эмуляторы | `f65534876207d9078d56cf076b235fe097b58544170973f790a7b5d7ed4b9f22` |
| `app-universal-release.apk` | подходит всем (больше по размеру) | `4584f63132c063a75926ce5322ee2fa7c8196fc65d457485d2455fd6ef004b01` |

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
