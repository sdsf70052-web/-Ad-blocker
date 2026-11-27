# Ad Filter for AyuGram · AyuGram 广告过滤

A deterministic ad filter plugin for [AyuGram](https://github.com/AyuGram/AyuGram4A) (exteraGram-based Telegram client with plugin support).

No scoring, no heuristics, no machine learning — a message is blocked **only** for a reason you can point at: it hit one of *your* rules, a blacklisted domain, a blocked sender, or it is an official sponsored post. Every verdict is logged in the plugin settings, so you can always see *why* a message disappeared — or why it didn't.

为 AyuGram（exteraGram 系、带插件系统的 Telegram 客户端）设计的确定性广告过滤插件。没有评分、没有启发式猜测：一条消息被拦，只会是因为命中了**你自己写的**规则、域名黑名单、屏蔽发送者，或者它是官方赞助帖。每条判定都记在插件设置里，随时能查为什么拦、为什么放行。

## Features · 功能

- **Five-layer deterministic verdict** — sponsored → blocked sender → whitelist exemption → domain blacklist → hard rules (regex).
- **Wide match scope** — rules match against body + caption + poll + hidden text-link URLs + button text/URLs + link-preview title/description/URL + document file names. Ads that hide keywords in buttons still get caught.
- **Drop on arrival** — blocked messages are removed as they load/arrive, not just hidden; open chats are purged live when rules change.
- **Dialog-list fallback** — when a dialog's latest message is filtered, the chat-list preview falls back to that dialog's previous clean message (real text + real date), learned automatically and persisted.
- **Quick-add from the selection toolbar** — long-press a message, select the ad's signature text, tap **“Add as rule”** in the floating selection toolbar (the Copy / Quote / Translate row). The selection becomes a rule in your own list format (`|keyword`), whitespace-tolerant and regex-escaped.
- **Nothing is deleted** — the database and the server are never touched. Disable the plugin (or remove the rule that hit) and re-enter a chat: everything comes back.
- **Built-in diagnostics** — hook status, trigger counts and a per-message verdict log live in the settings page.
- **Bilingual UI** — 简体中文 / English, follows the client language, switchable in settings.

## Requirements · 环境要求

- AyuGram / exteraGram with the plugin engine enabled (developed and tested on exteraGram **13.1.1**, Python SDK 1.4.6.4).

## Installation · 安装

1. In the client, open **Settings → exteraGram Settings → Plugins** (插件).
2. Tap the **“i”** icon (top right) and enable **Unknown sources** (未知来源), confirm.
3. Send `ayu_adfilter.plugin` to **Saved Messages** (or any chat), tap the file and install it.
4. Enable the plugin. Open its settings and add your rules.

## Usage · 用法

### Rules （硬规则）

One text field, two layouts — both are the same format the client's built-in filter uses:

- **One line, `|` separated** (recommended): `keyword1|keyword2|@someuser|黎明黑盒`
- **One rule per line**.

Each entry is a regular expression; plain keywords work as-is. Whitelist entries exempt a sender/dialog from the domain and rule layers. Blocked senders accept numeric IDs, `@usernames` or name fragments (forwards count by their origin).

### Quick-add （选区填入）

Select text inside any message → the floating toolbar gains an **“Add as rule”** entry → the selected text is appended to your rule list as `|keyword`. Pick short, distinctive fragments (a brand name, a slogan, a domain) — long selections make brittle rules.

### Settings （设置项）

| Setting | Default | Meaning |
|---|---|---|
| Enable filter | on | Master switch |
| Drop on arrival （暴力模式） | on | Remove blocked messages on load/arrival; off = hide at render time only |
| Block sponsored | on | Block official sponsored posts |
| Filter private chats | off | Private chats are exempt by default |
| Dialog-list fallback | on | Fall back to the last clean message in the chat list |
| Interface language | follow client | 简体中文 / English / follow client |

## How it works · 原理（简）

The plugin hooks the client's own message pipeline (adapter view types, message load/arrival notifications, resume, dialog-cell binding and the text-selection helper) and evaluates each message with the five-layer verdict above. The newest blocked message of a loaded page is deliberately spared so the client's read marker can advance past dropped ads (otherwise folder unread badges would stick); it is purged immediately after landing. Full technical notes are in the header comment of `ayu_adfilter.plugin`.

## Privacy · 隐私

Everything runs locally inside the client. No network access, no analytics, no data leaves your device.

## Contributing · 参与

- **Translations**: all UI strings live in the `_STRINGS` table at the top of `ayu_adfilter.plugin`. Adding a language = adding one dict with the same keys.
- Issues and PRs are welcome. Please include the hook status + verdict log from the settings page when reporting a missed ad.

## License · 许可证

[MIT](LICENSE) © 2026 金坷垃 (sdsf70052-web) & Muse
