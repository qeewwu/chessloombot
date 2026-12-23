# ♟ Chess for Telegram

English | [Русский](README_ru.md)

A native chess plugin for Telegram on macOS, built with Loom. Play locally on one Mac or challenge a friend online through Telegram Serverless.

[**Download v1.0.0**](https://github.com/qeewwu/chessloombot/releases/download/v1.0.0/chessloombot.zip) · [Telegram bot](https://t.me/chessloombot) · [Releases](https://github.com/qeewwu/chessloombot/releases)

## Features

- Local two-player games and online matchmaking with invitation codes.
- Legal move validation, castling, en passant, promotion and chess clocks.
- Five time controls, move history, Elo ratings and a leaderboard.
- FEN and PGN export, public Chess.com profiles.
- English and Russian interfaces with light and dark themes.

## Installation

**Requirements** — Telegram for macOS 13.5.0 or later with Loom Developer support. The plugin is currently distributed as a developer project.

1. Download `chessloombot.zip` from the [latest release](https://github.com/qeewwu/chessloombot/releases/latest), or send `/start` to [@chessloombot](https://t.me/chessloombot).
2. Extract the archive.
3. In Telegram, open **Settings → Developer → Loom Developer**.
4. Click **Open Folder** and select the extracted `chessloombot` folder containing `plugin.json`.
5. Click **Run**, review the requested permissions and confirm installation.
6. Allow calls to `@chessloombot` if you want to play online.

## Play with a friend

Both players need the plugin installed. Open **Play online**, create an invitation and share the displayed code with your friend. Your friend enters the code in the online menu and clicks **Join**.

## Security and verification

The [client source](chessloombot/) contains the exact files distributed in the ZIP: Loom documents, PNG images and JSON files. Review the [plugin manifest](chessloombot/plugin.json) to see all requested permissions.

- Telegram displays the permission review during installation and enforces plugin capabilities in the Loom runtime.
- The plugin does not request access to messages, chat history or contacts. Online play uses the configured bot endpoint.
- This is an unsigned developer package. It has not been independently audited. Installation through Telegram's official plugin catalog requires a publisher signature.
- The server-side implementation is outside the downloadable client package.

To verify that the downloaded archive matches the published release, run the following command in macOS Terminal.

```sh
shasum -a 256 ~/Downloads/chessloombot.zip
```

Compare the result with [SHA256SUMS](SHA256SUMS). The expected SHA-256 for v1.0.0 is:

```text
a9b8e81b269ed80cd515825b14686b1825476b7abcc39c176417b90ee050e9a4
```

A matching checksum verifies file integrity. It cannot certify that software is safe.

## References

- [Loom plugin permissions](https://github.com/TelegramMessenger/telegram-macos/blob/master/docs/loom/plugins/permissions.md)
- [Loom compiler and runtime isolation](https://github.com/TelegramMessenger/telegram-macos/blob/master/docs/loom/plugins/isolation.md)
- [Telegram Serverless](https://core.telegram.org/bots/serverless/)
