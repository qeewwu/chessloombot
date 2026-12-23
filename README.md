# Chess for Telegram

Нативные шахматы для Telegram macOS с локальными и онлайн-партиями через @chessloombot.

## Установка

1. Скачайте [chessloombot.zip](https://github.com/qeewwu/chessloombot/releases/download/v1.0.0/chessloombot.zip) и распакуйте архив.
2. Откройте Telegram для macOS версии 13.5.0 или новее с поддержкой Loom Developer (сборка с официального сайта Telegram).
3. Перейдите в Settings → Developer → Loom Developer.
4. Нажмите Open Folder и выберите распакованную папку `chessloombot`, в которой находится `plugin.json`.
5. Нажмите Run, подтвердите установку и разрешите вызовы @chessloombot для онлайн-игры.

## Игра с другом

Один игрок открывает «Онлайн с соперником» → «Пригласить друга» и отправляет код. Второй вводит код в разделе «Онлайн» и нажимает «Войти». Сервер работает в Telegram Serverless.

Пакет распространяется как проект Loom Developer. Для установки через обычный каталог нужна подпись Telegram.

## Проверка архива / Package verification

**English.** Browse the [exact client files](chessloombot/) included in the ZIP and review [permissions](chessloombot/plugin.json). The archive contains Loom source, PNG images and JSON files. Telegram displays the requested permissions during installation. Online play requires access to @chessloombot. The plugin does not request access to messages or contacts. This is an unsigned developer package. Its checksum confirms the published bytes; it does not certify security. The client source is public; server code is outside this package.

**Русский.** В папке [chessloombot](chessloombot/) опубликованы все файлы из ZIP, включая [манифест разрешений](chessloombot/plugin.json). В архиве находятся исходники Loom, изображения PNG и JSON. Telegram показывает запрашиваемые разрешения перед запуском. Для онлайн-игры нужен доступ к @chessloombot. Доступ к переписке и контактам не запрашивается. Пакет не подписан Telegram. Контрольная сумма позволяет проверить его соответствие опубликованной версии, но сама по себе не подтверждает безопасность. Серверный код находится вне клиентского пакета.

**SHA-256 (macOS Terminal):**

```sh
shasum -a 256 ~/Downloads/chessloombot.zip
```

Expected / Ожидаемый результат:

```text
a9b8e81b269ed80cd515825b14686b1825476b7abcc39c176417b90ee050e9a4
```

- [SHA256SUMS](SHA256SUMS)
- [Telegram Loom runtime isolation](https://github.com/TelegramMessenger/telegram-macos/blob/master/docs/loom/plugins/isolation.md)
- [Telegram plugin permissions](https://github.com/TelegramMessenger/telegram-macos/blob/master/docs/loom/plugins/permissions.md)
