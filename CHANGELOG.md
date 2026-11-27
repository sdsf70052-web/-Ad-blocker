# Changelog

## 1.5.0 — 2026-11-27
- Bilingual UI (简体中文 / English): follows the client's language, switchable in settings. All strings live in one `_STRINGS` table — adding a language is a translation-only change.
- Open-source release (MIT).

## 1.4.2 — 2026-11-27
- Quick-add from the selection toolbar now appends in the user's own rule format (`|keyword`), fixing cases where a newline separator was lost and the new keyword got glued onto the previous rule.

## 1.4.1 — 2026-11-27
- Re-entry fixes: forced purges on load / arrival / resume so a spared newest blocked message cannot survive leaving and re-entering a chat; rows already marked with the hide view type still get their purge scheduled.

## 1.4.0 — 2026-11-27
- "Add as rule" moved to where it belongs: the floating text-selection toolbar (Copy / Quote / Translate row). The message-menu + dialog flow was removed.

## 1.3.0 — 2026-11-27
- First quick-add attempt via the message context menu (superseded by 1.4.0).

## 1.2.x — 2026-11-27
- Dialog-list fallback: a dialog whose latest message is filtered shows its previous clean message (learned snapshots, persisted); placeholder only when no clean message was ever seen.
- Fixed an endless loading spinner when a whole loaded page was blocked, folder unread badges stuck on dropped ads (spare-the-newest on load), and reduced list-scroll overhead.

## 1.1.x — 2026-11-27
- Deterministic verdicts only (the 1.0 scoring engine was removed): sponsored → blocked sender → whitelist → domain blacklist → hard rules.
- Hook registration reworked for the current exteraGram SDK (class proxies): `hook_all_methods` first, per-signature `get_method` second.
- Per-hook live status, trigger counts and per-message verdict log in settings.

## 1.0.0 — 2026-11-27
- Initial release with a multi-signal scoring engine (removed in 1.1.0).
