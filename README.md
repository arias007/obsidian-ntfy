# Ntfy Notifications

<!-- hire-line -->
> **Need this adapted, extended, or built from scratch?** I wrote this plugin — [custom work available](https://github.com/arias007/arias007#hire-me). Working proof first, payment after.

![Ntfy 演示 · 待办 / 通知 / 聊天 / 群组](assets/ntfy-demo.gif)

轻量级 Obsidian 通知枢纽 —— 把待办、提醒、聊天、群组收成一条主动推送通道，打通 ntfy、Telegram、飞书、企业微信、Discord、Slack、Matrix、QQ Bot 与邮件。完全开源，永久免费。

Lightweight Obsidian notification hub — todos, reminders, chat and groups in one proactive channel across ntfy, Telegram, Feishu, WeCom, Discord, Slack, Matrix, QQ Bot and email. Open source, free forever.

宣传片 · Promo — [中文版](assets/ntfy-promo-cn.mp4) · [English](assets/ntfy-promo-en.mp4)

This is a lightweight Obsidian plugin for ntfy notifications and optional AI webhooks.

Why ntfy: Obsidian mobile plugins cannot directly create Android system notifications. This plugin sends reminders to an ntfy topic, and the Android ntfy app shows the notification in the system notification shade.

## 2.0.1

### 修复
- **状态栏数字和面板对不上**：面板「待处理」是 16，底部状态栏却写 `notify 7/22`。
  原因是同一个「待处理」被算了两遍 —— 面板走过滤 `#someday` 的列表，扫描结束时状态栏却直接拿全量提醒，
  两处都写同一个计数对象，谁后跑谁赢。现在抽出 `notificationTasksFromReminders()` 当唯一口径，
  面板徽章、状态栏、扫描回写全部走它，数字不会再跳，也不会再把「以后再说」的过期项算成红黄。
- 状态栏 `过期/今天/未来` 三项同理对齐（旧口径把 6 条 `#someday` 过期项当红黄）。

## 2.0.0

### 修复
- **可以改到过去了**：原先日期选择器设了 `min=今天`，且遇到过去时间会自动改成「现在+30 分钟」。现在两个限制都去掉，补记历史、纠正录错的日期都能用。
- **改起始/截止不再有时不生效**，三处原因一起修：
  - 写回后没有让扫描缓存失效（2 秒快照），紧接着重绘读到旧数据 → 现在写回即 `bumpVaultScanRevision()`
  - 面板上点「起始」时，如果这一行还没有 🛫，会退回改 📅（等于改错）→ 现在**追加**该标记，原有标记一字不动
  - 改完只刷新缓存不重绘 → 现在会 `render()` 当前页
- **面板点日期改成弹层编辑**：胶囊不再被替换成原生 `<input>`（它自带一个「⌄」按钮且有约 26px 固有宽度，一编辑就把这一行撑变形），胶囊本身永远保持原样。
- **弹层里的起始/截止切换是「转换」**：把旧标记整个换成新的；而面板上分别点两个胶囊是「各自独立改」。

## 1.9.2

- **修复**：面板里点日期的编辑框外观与旁边的胶囊统一 —— 同样的 22px 高度、999px 圆角、以及按状态来的红/琥珀/绿底色配白字，不再是一个突兀的白底大框。

## 1.9.1

- **修复**：面板里点日期进入编辑态时，输入框继承了截止时间的白字样式，在白色背景上变成「空白框」（只剩系统日历图标）。编辑态现已强制深色字。

## 1.9.0

- **🛫 起始时间与 📅 截止时间平行统计**：待办同时携带两端日期，不再只挑一个。
- **排序基准可切换**：默认按起始（🛫）排序，可切按截止（📅）；缺少一端时用另一端参与排序，不会漏项。
- **语义配色**：截止时间文字统一白色，底色按 过期 / 临近 / 未来 区分；起始时间常绿。
- **阅读视图直接改时间**：只把 🛫/📅 图标做成可点按钮，日期文字保持纯文本（留给 virtual-linker 等插件）；点击弹出选择框，可在「起始 / 截止」之间转换。按源码行号定位，同一天多条待办也不会改错。
- **someday 标签**：待办行新增月亮按钮，一键加/删 `#someday`；打了标记的待办从「待处理」列表移除（不影响整库待办分组）。
- **按标签选择通知渠道**：设置里每行写 `标签=渠道[,渠道]`，命中多个标签时取并集，未命中走默认渠道（保持原行为）。

## 1.5.0

- 待办管理器首屏优先显示缓存，完整扫描在后台执行；状态栏和工具栏入口直接打开“待处理”。
- 待办、消息、队列和插件通知采用可取消的分批渲染，重复打开和切换模块不再重复阻塞刷新。
- 修复旧批处理句柄在面板关闭或重绘时的清理问题，提升长列表和消息页面稳定性。

## 1.4.10

- 普通待办、父待办和子待办的完成标记统一支持小时和分钟；旧的仅日期标记会在下一次写回时自动补齐。
- 设置新增“完成时写入小时和分钟”，默认开启，也可关闭为仅写入日期。

## 1.4.9

- 待办管理面板优先显示缓存，后台扫描不阻塞打开；待办与提醒扫描采用有限并发读取，降低大库首屏等待。
- 日期/时间候选使用稳定内部 token 并按界面语言显示，兼容旧的多语言配置。
- 完成时间写入与取消操作幂等化，避免重复完成时间和异步竞态残留。

## 1.4.8

- Completing a parent todo now reliably completes every nested descendant even when the checkbox update also adds a completion timestamp.
- The hierarchy invariant is repaired from the modified file only, preserving fast startup without any full-vault snapshot warmup.

## 1.4.7

- Any non-empty unfinished todo, including a single-character todo, immediately offers date choices; choosing a date continues into time choices.
- Empty and completed todo lines remain quiet, and Enter on the first suggestion still creates the next todo line.

## 1.4.6

- Selecting a date for a non-empty todo immediately reopens the time choices instead of requiring an extra keystroke.
- Completing a parent todo cascades completion and completion timestamps to its nested child tasks while leaving siblings unchanged.

## 1.4.5

- Status colours now apply to the date/time control border only: expired is red, today is yellow, and future is green; the field interior remains neutral.

## 1.4.4

- Increased the date/time control contrast, including its border, separators, editable fields, and calendar indicator, while preserving native picker behavior.
- Aligned todo checkboxes with the first text line despite Obsidian's higher-specificity checkbox margin rule.

## 1.4.0

- Added an Obsidian ribbon/command entry that opens the ntfy task manager directly on `整库待办`.
- Ordinary todo lines no longer trigger a reminder popup, so the first Enter creates a normal new line without spawning a second todo suggestion.
- Coalesced message refreshes, reduced message fingerprint work, and render only the newest message window first; older history remains available with `加载更早消息`.
- Deferred the first vault scan, provider polling, and attachment cleanup until Obsidian has painted its initial workspace.

## 1.4.2

- ntfy conversation titles and subtitles now show only `ntfy`; topics are never used as conversation labels.
- Todo time chips match the adjacent bell action height, and date editing opens a visible Obsidian panel reliably.
- Date/time choices start at today, with past due values clamped to a selectable time from today onward.

## 1.4.1

- Opening a conversation now renders immediately; read-state persistence runs in the background to reduce message-page delay.
- The first todo suggestion is an icon-only line-break action that preserves the current task marker and restores the next-line todo box.
- The todo manager shows an explicit loading state and reuses its in-memory task cache, avoiding a transient empty list on first open.
- Startup scanning and manager refresh work is deferred or reused to reduce Obsidian launch overhead.

## Requirements

1. Install the Android app `ntfy`.
2. Subscribe to the same topic that you configure in this plugin.
3. Enable Android notifications for the ntfy app.

Use a long random topic if you use the public server `https://ntfy.sh`, for example `obsidian-notify-9c4f0b2d7a1e4b90`.

## Multilingual Interface

The plugin includes an interface language selector in settings. It can follow Obsidian/system language or be set manually.

Current built-in language targets:

- English
- 简体中文
- 日本語
- 한국어
- Español
- Français
- Deutsch
- Русский
- Português
- العربية
- Türkçe
- Italiano

The original Chinese/English UI remains the complete baseline. Other languages cover common settings, manager labels, command names, status labels, and notices first; any missing string falls back to English instead of showing a broken label.

## Fast Manager Tabs

- The four manager tabs keep their rendered content and scroll position in memory.
- Switching tabs shows cached content immediately, then refreshes that tab in the background.
- Unchanged background results do not rebuild the visible list.

## Unified Message Center

The manager's message tab uses a contact-and-conversation layout for configured ntfy, Feishu, and other receive-capable channels.

- Incoming and outgoing messages share a persistent conversation history with unread counts, pinning, mute controls, clear conversation, delete message, delivery status, retry, and file attachment actions.
- The inbox only lists enabled, configured, and currently usable channels; disabled, unconfigured, failed, and offline connections stay out of the friend list.
- Received ntfy and Feishu files are downloaded and verified in the background, then opened from their local Vault path instead of a browser URL. Users choose the managed inbox folder, whether cleanup runs, its interval and retention time, and the permanent Save to Vault folder.
- ntfy binary uploads and Feishu App file messages can send Vault files directly. Webhook-only channels remain text/URL-only so the UI never reports a local file as uploaded when the provider cannot accept it.
- Each conversation keeps its message area scrollable while the text/file composer remains docked at the bottom for friend-style messaging.

## Supported Reminder Syntax

The plugin scans unchecked tasks and standalone reminder lines in Markdown files.

```md
- [ ] Call patient family ⏰ 2026-06-21 18:30
- [ ] Submit form 🔔 2026-06-22 09:00
- [ ] Review note @remind(2026-06-23 21:15)
- [ ] Review chart #remind 2026/06/23 21:15
notify:: 2026-06-24 08:30 Take medicine
ntfy:: 2026.06.24 08:30 Take medicine
提醒:: 2026-06-24 08:30 查房前准备
```

It also understands Obsidian Tasks plugin Emoji Format on open task lines. It uses this priority:

1. `⏳ scheduled`
2. `📅 due`
3. `🛫 start`

```md
- [ ] Tasks scheduled example ⏳ 2026-06-24
- [ ] Tasks due example 📅 2026-06-24
- [ ] Tasks start example 🛫 2026-06-24
- [ ] Tasks metadata is cleaned from notification text 🔁 every week ⏳ 2026-06-24 📅 2026-06-25 ➕ 2026-06-20
```

Dates without time use the default time from plugin settings. The default is `08:00`.

```md
- [ ] Weekly review ⏰ 2026-06-28
```

## Internal Notification Manager

The status bar item shows `ntfy: queue/cache`. Click it, or run:

```text
Ntfy Notifications: Open ntfy notification manager
Ntfy Notifications: Schedule delayed notification
```

The manager opens inside Obsidian. It does not jump to the ntfy web page.

The manager opens as an Obsidian main editor tab, similar to a normal plugin work view, not as a floating web page or sidebar. Three icon tabs stay visible:

- `待处理`: timed tasks scanned from notes and Tasks. It shows all timed items by due time, whether they are pending, queued, delivered, or notification-off. Each item has notification on/off controls.
- `已完成`: completed vault tasks, grouped by timed and untimed items.
- `整库待办`: read-only vault task summary: open tasks with time, open tasks without time, completed tasks with time, and completed tasks without time.

The `设定通知` section is collapsed by default and is only for creating a manual queued notification. It uses numeric `days / hours / minutes / seconds` inputs for both delay and repeat interval.

The status bar shows `ntfy local/total`, where `local` is the number of scheduled queue items not yet handed off to ntfy, and `total` is the full managed notification count.

Time badges in the manager are editable. Click a pending or queued reminder time to change it; note-backed reminders update the source line, cancel the old ntfy schedule when supported, and submit the replacement schedule immediately.

In the editor, type `ntfy `, `提醒 `, `notify `, `remind `, or `⏲ ` to open minute-level reminder suggestions such as `30m`, `1h`, today 09:00, and tomorrow 09:00.

New dated tasks are added by the automatic scanner. Tasks inside the configured ntfy scheduling window, default `3` days, are handed off to ntfy immediately as scheduled messages. Manual and API reminders also attempt this handoff as soon as they are created or edited. Tasks with an explicit hour/minute are scheduled for that time. Date-only tasks, daily-note tasks without a time, and overdue unsent tasks are scheduled for the daily batch at `08:00` by default. Stable delivery records prevent the same reminder from being submitted repeatedly.

Repeating notifications are handled by Ntfy Notifications' local queue. ntfy scheduled delivery is one-shot; after a repeating item is sent successfully, the plugin calculates and queues the next due time.

Auto scan is enabled by default. While Obsidian is running, the plugin scans notes on the configured interval, keeps future reminders in the editable local queue, and hands queue items to ntfy only when they are close to due time. In daily-note folders such as `日记`, tasks without an explicit time use the date in the daily note filename plus the default time.

The manager can refresh scheduled messages already handed off to ntfy and can cancel those scheduled ntfy messages when the server supports the ntfy delete API. Scheduled messages are published with a stable `X-Message-ID` so they can be matched later. Turning off a reminder with the bell button or editing the same task line cancels the old scheduled ntfy message before the new state is saved.

ntfy remains responsible for delivery while Obsidian is closed. When Obsidian is open, the plugin also keeps a local due-time timer and shows the same reminder through Obsidian's Notice UI once, with persisted local-delivery state to avoid duplicate popups.

Obsidian/plugin notices are captured by wrapping Obsidian's `Notice` API after this plugin loads. This covers most later notices, but a plugin that cached its own `Notice` reference before Ntfy Notifications loaded may not be captured.

## Delayed Notifications

ntfy supports scheduled delivery. Ntfy Notifications can send delayed messages using ntfy's scheduled delivery headers.

Standalone delayed reminder lines:

```md
ntfy-in:: 00:30:00 Check again
notify-in:: 30m Check again
remind-in:: 2h Call back
提醒后:: 30分钟 查房前准备
稍后提醒:: 30秒 Quick check
```

Inline task delay:

```md
- [ ] Check lab result ⏲ 00:30:00
- [ ] Call back after:30m
- [ ] Quick check 后:30秒
```

Delay formats:

```text
HH:MM:SS
MM:SS
30s / 30秒
30m / 30分钟
2h / 2小时
1d / 1天
```

There is also a command:

```text
Ntfy Notifications: Schedule delayed notification
```

This command opens the internal Obsidian notification manager.

## Queue And ntfy Scheduled Delivery Limits

Official ntfy scheduled delivery supports `X-Delay`, `Delay`, `X-At`, `At`, `X-In`, and `In`.

According to the official ntfy publish docs:

- Minimum scheduled delay: `10 seconds`.
- Default maximum scheduled delay: `3 days`.
- Self-hosted servers can change the maximum with `message-delay-limit`.

Ntfy Notifications uses two windows:

- `Maximum future days`: how far ahead the plugin may hand off messages to ntfy. Keep this at `3` for public `ntfy.sh`.
- `Local queue lookahead days`: how far ahead the plugin keeps future reminders that are outside ntfy's scheduling window in Obsidian's editable local queue.

For long-term reminders, keep them in the local queue and let later scans hand them off when they enter the ntfy scheduled-delivery window.

## Install Manually

1. Copy this folder to:

```text
<your vault>/.obsidian/plugins/android-ntfy-notifier
```

2. In Obsidian: Settings -> Community plugins -> reload/enable `Ntfy Notifications`.
3. Open plugin settings and set:
   - ntfy server, usually `https://ntfy.sh`
   - topic, a long random private topic
   - auto scan, enabled by default
   - scan interval
   - maximum future days, usually `3` for public `ntfy.sh`
   - local queue lookahead days
4. Run command `Ntfy Notifications: Send test notification`.

## Development

The plugin ships as readable JavaScript. Run the complete build and source checks with:

```bash
npm install
npm run build
npm run check
npm test
```

## AI Webhook

The AI webhook is optional and disabled by default. When configured, the plugin sends a JSON event for each reminder:

```json
{
  "source": "obsidian-ntfy",
  "type": "reminder",
  "scheduledWithNtfy": true,
  "reminder": {
    "text": "Review chart",
    "due": "2026-06-23T13:15:00.000Z",
    "dueLocal": "2026-06-23 21:15",
    "file": "Tasks.md",
    "line": 12
  }
}
```

Set `AI webhook token` if the receiving service expects a Bearer token.

## Compatibility and Stability

- Keeps the plugin id `android-ntfy-notifier` for existing installs.
- Supports `YYYY-MM-DD`, `YYYY/MM/DD`, `YYYY.MM.DD`, and Chinese date separators.
- Supports Tasks plugin Emoji Format dates on open task lines.
- Daily-note tasks without explicit time use the daily note date and the default `08:00` time.
- Supports delayed notifications such as `ntfy-in:: 00:30:00 message`.
- Status bar item opens the internal Obsidian notification manager.
- Opens the manager as an Obsidian main editor tab with three persistent icon tabs.
- Supports editable local queue items with days/hours/minutes/seconds inputs in the manager.
- Shows explicit day/hour/minute/second labels next to duration inputs.
- Auto scan is enabled by default.
- Date-only and overdue unsent tasks are grouped into the daily batch time, default `08:00`, then handed off to ntfy when inside the scheduling window.
- Sent scheduled ntfy messages can be refreshed and cancelled from the manager when the ntfy server supports scheduled message listing and delete.
- Turning off a reminder or editing the same task line cancels the previous scheduled ntfy message when possible.
- Settings include the same two built-in support QR codes used by the mobile PDF exporter plugin.
- Supports local repeating notifications.
- Uses clear manager states: pending, queued, plugin notices, and delivered.
- Keeps future reminders in a local queue before handing them off to ntfy.
- Prevents overlapping scans on mobile.
- Skips unreadable files instead of failing the whole scan.
- Bounds the sent/scheduled cache to avoid unbounded mobile data growth.
- Falls back to `fetch` if Obsidian's `requestUrl` is unavailable.

## Important Limitations

- A pure Obsidian plugin cannot directly post Android local notifications.
- Scheduled notifications are delegated to ntfy using the `At` header when local queue items are inside the configured handoff window. The public `ntfy.sh` service defaults to a 3-day maximum scheduled delay, so the plugin defaults to scheduling only the next 3 days.
- Obsidian must run periodically for local long-term and repeating queue items to be handed off to ntfy.
- Items already handed off to ntfy are outside the local editable queue in this version.
- Captured Obsidian/plugin notices depend on plugins using Obsidian's current `Notice` API after Ntfy Notifications has loaded.
- ntfy scheduled delivery currently requires at least 10 seconds of delay. Shorter delays are raised to 10 seconds before publishing.
- Data sent to ntfy or AI webhooks may pass through the configured server. Use a private topic, token, or self-hosted server for sensitive content.

## Notification Hub And Social Connections

Version `1.0.0` keeps the existing ntfy reminder queue, delayed delivery, repeating reminders, scheduled-message cancellation, review flow, inbox, deduplication, and quiet queue. Every built-in provider can have multiple named accounts with independent credentials, send/receive state, configuration, cursors, and a per-account test action.

Channel status now separates required-field completion, credential verification, runtime receive connection, and proactive-send readiness. It records redacted failures plus the latest inbound/outbound activity, refreshes the account summary as soon as edited values are saved, and suppresses repeated identical connection errors. Realtime connections and low-frequency polling stay active while Obsidian remains runnable in the background by default; mobile operating systems can still suspend or stop Obsidian, and returning to the foreground reconnects immediately.

Replies from the inbox use the destination carried by the received message, so a receive-only account can answer its original conversation without duplicating that conversation ID in proactive-send settings. An open manager view also refreshes its inbox count and message list as messages arrive.

Feishu inbox replies use the official reply endpoint for the original message and require a real returned message ID before reporting success. This keeps replies attached to the source message and prevents malformed or incomplete API responses from being treated as successful delivery. When no proactive destination is configured, normal tests, reminders, and API notifications send a new message to the latest received conversation; explicit inbox replies still use reply semantics. If neither target exists, the plugin reports the missing destination instead of claiming that a message was sent.

The hub uses one **default channel**. Cancip, other Obsidian plugins, and external agents only use the default route unless they explicitly pass channel IDs or request a broadcast. Enabling several connections therefore does not unexpectedly send every message to every service.

Telegram, Feishu, WeCom, Discord, Slack, Matrix, QQ Bot, and Email accounts can reuse the destination from their latest real inbound conversation when their credentials are complete but no static proactive target is configured. Channel status marks this route explicitly. Broadcasts report `partial` with `ok: false` if any selected channel fails, while preserving each per-channel result so callers never mistake partial delivery for full success.

Built-in send channels are:

- ntfy
- Telegram Bot
- Feishu/Lark app or bot webhook
- WeCom app or group bot webhook
- Discord bot or webhook
- Slack bot or webhook
- Matrix Client-Server API
- QQ official Bot API
- Email through a user-provided HTTP gateway
- Generic Webhook for Codex, Claude Code, custom agents, and automation

The plugin does not load OpenClaw, a QQ-to-HTTP bridge, personal WeChat, desktop daemons, or provider-specific npm packages. QQ uses the official Bot access-token API, message API, and Gateway directly. Old official QQ Bot settings saved by `0.6.2` are restored automatically; retired OpenClaw and personal-WeChat settings remain preserved but inactive.

Email is an optional HTTP contract rather than an embedded mail service. It only works when the user already has a compatible HTTPS mail gateway. No mail package or background process is installed by this plugin.

### Receiving Messages

The plugin exposes one normalized inbound message format through `plugin.api.receive(input)`. It stores a bounded inbox, checks the contact/group allowlist and attachment size, deduplicates messages, records redacted connection logs, emits an incoming event, and exposes registered-handler APIs. Model selection, session creation, and reply policy belong to the consuming plugin rather than Ntfy Notifications.

Each account reports its real receive mode:

- `poll`: every configured ntfy, Telegram, and Matrix account is polled independently while Obsidian is running; background polling can be disabled.
- `socket`: Feishu/Lark app persistent connection, Discord Bot Gateway, Slack Socket Mode, and QQ official Bot Gateway connect directly while Obsidian is running; background sockets can be disabled.
- `relay`: Feishu/Lark webhook mode, WeCom, Email, generic Webhook, Discord webhook mode, and Slack webhook mode poll a user-configured HTTPS callback relay.
- `disabled` or `unconfigured`: the plugin does not claim that receiving is active.

Obsidian mobile cannot expose a reliable public callback server. Callback-based providers therefore use this small HTTPS relay contract:

```http
GET <receiveUrl>?channelId=<channel-id>&cursor=<cursor>&limit=50
Authorization: Bearer <receiveToken>
Accept: application/json
```

The relay returns either a message array or:

```json
{
  "messages": [
    {
      "id": "provider-message-id",
      "sender": "sender-id",
      "text": "message",
      "conversationId": "conversation-id",
      "receivedAt": "2026-08-02T00:00:00.000Z",
      "attachments": [],
      "metadata": {}
    }
  ],
  "nextCursor": "next-cursor"
}
```

Public relay URLs must use HTTPS and configure a receive token; plain HTTP without a token is accepted only for `localhost`, `127.0.0.1`, or `::1`. The relay is responsible for validating provider signatures and decrypting provider callbacks before returning normalized messages. Provider metadata may include `channelId`, `threadTs`, `qqTargetType`, `qqTarget`, `feishuReceiveIdType`, `feishuReceiveId`, `wecomTargetType`, `wecomTarget`, or `emailReplyTo` so replies return to the original conversation.

Telegram polling requires the bot not to be owned by another `getUpdates` consumer and not to have an active webhook. Feishu/Lark app receive uses the official persistent connection and requires `im.message.receive_v1`, persistent-connection delivery, granted permissions, and a published app version. Discord Bot receive requires the application's Gateway and Message Content intent permissions. Slack receive requires Socket Mode, an `xapp-` app token, a bot token, and the relevant Events API subscriptions. QQ receive uses the intents allowed for that official Bot account; the default covers direct messages, group/C2C messages, and public guild mentions. QQ error `100016` is returned by the official token endpoint when the AppID and current ClientSecret do not match; regenerate the AppSecret and copy both values from the same bot application.

Polling cursors are persisted per account and the plugin ignores its own `obntfy-*` ntfy messages. Inbox deletion and delivery deduplication are intentionally separate. Removing an item from the visible inbox does not allow a provider retry with the same channel/message ID to run again. Incoming messages start consumer work in the background, so a long Cancip or model task does not block later receive cycles. One malformed or oversized attachment is rejected without stopping the rest of the provider batch. Realtime sockets remain active while Obsidian is runnable unless background receiving is disabled; mobile operating systems can still suspend the app, and the sockets reconnect with bounded backoff after Obsidian resumes.

Cancip can register its own handler without Ntfy Notifications importing Cancip:

```js
const hub = app.plugins.plugins["android-ntfy-notifier"]?.api;
const unregister = hub?.registerIncomingHandler("cancip", async (message, context) => {
  // Cancip decides whether to create a session, select a model, or reply.
  return { accepted: true };
});
```

If Cancip loads before Ntfy Notifications, it can listen for the workspace event `notification-hub:ready` and register when the API becomes available. Every accepted message also emits `notification-hub:incoming` for lightweight observers; the configured incoming consumer remains the authoritative model/session handler.

The public API keeps the original flat methods and adds stable namespaces: `conversations`, `messages`, `channels`, `notifications`, `reminders`, `events`, and `manager`. Other plugins can use either `app.plugins.plugins["android-ntfy-notifier"].api` or `app.plugins.getPlugin?.("android-ntfy-notifier")?.getApi?.()`. Public results are defensive copies, and public Channel descriptors omit credential-bearing configuration. The TypeScript contract is documented in [`api.d.ts`](api.d.ts).

Chat history import accepts an array, one group-chat object, or `{ conversations: [...] }`. A Channel is optional: common fields such as `chatName`/`groupName`, `members`/`participants`, `author`/`sender`, `content`/`text`, and `time`/`timestamp` are normalized automatically. Top-level group information is applied to every message. Imports merge by source, conversation, message ID, and direction and never overwrite an existing message. Use `dryRun` to validate first. Messages without an ID receive a deterministic content-derived ID so repeated imports remain idempotent.

```js
const hub = app.plugins.getPlugin?.("android-ntfy-notifier")?.getApi?.();

const importRequest = {
  source: "cancip",
  mode: "merge",
  chatName: "Project group",
  members: ["Alice", "Bob", "Murat"],
  messages: [
    {
      id: "session-message-1",
      author: "Alice",
      content: "Imported group message",
      time: "2026-08-08T01:02:03.000Z"
    }
  ]
};

const preview = await hub.conversations.import({ ...importRequest, dryRun: true });

if (preview.rejected === 0) {
  await hub.conversations.import(importRequest);
}
```

The import result reports `inserted`, `duplicates`, `conflicts`, `rejected`, `errors`, and affected conversation keys. The manager's Messages sidebar also has an import button for a JSON file or pasted JSON. Imported history remains visible without a provider; when its optional provider Channel is active, the same conversation can continue sending through it.

Subscribe without using Obsidian's global workspace event bus when direct plugin integration is preferred:

```js
const stop = hub.events.on("messages-imported", (result) => {
  console.log(result.inserted);
});

// Call stop() when the consumer plugin unloads.
```

External desktop agents can use the local `obsidian://notification-hub` URI templates shown by **Copy setup** in the settings. The URI supports `send`, `schedule`, `simulate`, `test`, `receive`, `reply`, and `reminder`; it is protected by a local token and a small request rate limit. Large chat imports intentionally stay on the in-process plugin API or the manager's local JSON importer instead of being placed in a URI. The in-plugin API does not need that token.

### Delivery Controls

Future notifications for providers without a remote scheduling API are retained in the bounded local outbound queue and delivered when due. Overlapping queue entries for the same notification are merged, cancelling one Channel leaves the other destinations intact, and a partial queued broadcast retains only the channels that did not confirm delivery.

Provider-backed sends require their normal receipt before success is reported: ntfy returns an ID; Telegram returns `message_id`; Feishu/Lark returns `data.message_id`; WeCom app returns `msgid`; Discord bot returns an ID; Slack bot returns `ts`; Matrix returns `event_id`; and QQ Bot returns a message ID. Generic webhooks, provider webhook modes, and Email gateways use successful HTTP completion because they do not share one portable receipt schema.

The settings show every active account as its own collapsible configuration block. **Available channels** stays collapsed by default and contains a real add flow for provider, stable account ID, and display name. The same provider can be added repeatedly, for example `feishu:work`, `feishu:personal`, `email:work`, and `email:personal`. In **In use**, enable/disable, make default, remove, and test are compact icon actions beside the account name. Removing an account keeps its credentials for later reuse. Each test icon sends through that exact account; `simulate()` remains available for a no-network, redacted request preview.

Email deliberately uses an HTTP gateway rather than embedding SMTP. This keeps the plugin small and compatible with Obsidian mobile; the gateway can be a provider API or a user's own relay.
