# Telegram+ by Shuh Lab

Telegram+ helps teams handle customer conversations in Telegram Business and, for professional accounts with Meta messaging access, Instagram Direct. A verified owner can set instructions, attach reference documents and hand a conversation to a person.

**Public website:** https://telegram-plus.m2g.pro/  
**English website:** https://telegram-plus.m2g.pro/en/  
**Start free (production bot):** https://telegram-plus.m2g.pro/go/start  
**Owner dashboard:** https://telegram-plus.m2g.pro/go/owner

## Free personal trial — 25 November 2026

Telegram+ now allows **free self-service personal use** through the production bot [@M2G_AIManager_bot](https://telegram-plus.m2g.pro/go/start). New verified Telegram users may accept the Terms and separate data-processing consent without requesting a manual pilot invitation.

- **Trial allowance:** 20 internal AI units valid for up to **90 days**, subject to actual usage; up to **100 replies total**, at most **20 per day**. Short requests generally consume less than long documents. Trial access may also be limited by overall daily capacity.
- **No subscription or automatic charge.** Paid top-ups and public paid checkout remain disabled. New companies cannot enable autonomous Telegram Business customer-chat access without a separate reviewed connection.
- **Release videos with narration and captions:** [Русский (RU)](https://m2g.pro/pilots/release-videos/telegramplus-90day-free-start-ru.mp4) · [English (EN)](https://m2g.pro/pilots/release-videos/telegramplus-90day-free-start-en.mp4) · [Español (ES)](https://m2g.pro/pilots/release-videos/telegramplus-90day-free-start-es.mp4). Video files are release previews, **not** evidence of a YouTube upload.
- **Full release record:** [CHANGELOG.md](CHANGELOG.md). Product website [RU](https://telegram-plus.m2g.pro/) · [EN](https://telegram-plus.m2g.pro/en/).

## Instagram Direct in Telegram

Open `/direct` in [@M2G_AIManager_bot](https://t.me/M2G_AIManager_bot?start=instagram_direct) to connect a professional Instagram account with Meta messaging access. Choose Observe, Drafts or Auto-replies. Each account has its own instructions and reference files. Upload a text-based PDF, DOCX, XLSX, CSV, TXT or JSON file (up to 7 MB), or attach a copy from your active Telegram+ project.

[Open Direct conversations in Telegram](https://t.me/M2G_AIManager_bot?start=instagram_inbox) to see incoming and outgoing messages. Use **Load recent conversations** in the account settings to include recent Instagram history. Loading history never triggers automatic replies. Each entry identifies the Instagram account and customer. Incoming messages, drafts, automated replies and manual replies are labelled separately. **Reply in Direct** sends from that Instagram account to that customer within the reply window and pauses automatic replies in that conversation.

**По-русски.** Откройте `/direct`, выберите профессиональный аккаунт с разрешением Meta на сообщения и задайте его инструкции и файлы. В разделе **Переписки → Direct** видно, кто написал, на какой аккаунт и куда уйдёт ручной ответ.

## Capabilities

- **No response scripting:** describe the assistant's role, tone, rules, exceptions, and handoffs in ordinary language.
- **Project knowledge:** PDF, DOCX, XLSX, CSV, TXT, and JSON; private projects also support folder/ZIP batch uploads.
- **Telegram Business scope:** the verified owner selects permitted conversations and exclusions, tests replies, and explicitly enables automated responses.
- **Human handoff:** when staff must decide, the request can be handed over with context.
- **Conditional Google integrations:** Google Sheets can read current catalog data, and Google Calendar can check time intervals after separate authorization. **Google OAuth is not yet enabled for the public pilot.** Availability, prices, or bookings are not guaranteed without checking the actual source.
- **Billing model:** intended pay-per-use, without mandatory subscription. Commercial availability is limited to the stated pilot status.

## Website source

The [`public-site/`](https://github.com/ShuhLab/Telegram-Plus/tree/main/public-site) directory is a snapshot of publicly served storefront files, including the Russian and English HTML pages, CSS, JavaScript, `robots.txt`, `sitemap.xml`, and an [analytics privacy disclosure](https://telegram-plus.m2g.pro/privacy/analytics/).

This is **not the executable backend**. Server-side application code, private connections, payment systems, tokens, customer messages, and deployment credentials are deliberately absent. The published HTML uses server URL rewrites and shared `/store/assets/` paths, so local hosting may require path adjustments.

### Analytics and international discovery

- Dedicated **Google Analytics 4** stream: `G-LRFH7DRXW2`.
- Dedicated **Yandex Metrica** counter: `114510196`.
- These third-party scripts load **only after visitor consent**, without Yandex session replay (Webvisor). A separate first-party server counter aggregates views and selected conversion links without tracking cookies.
- Visitors can decline or withdraw consent; [analytics disclosure](https://telegram-plus.m2g.pro/privacy/analytics/) explains how.
- Canonical public URLs are the `.m2g.pro` subdomain. The site currently has **two fully localized pages (Russian and English)**, with reciprocal `hreflang` and English `x-default`. Other-language copies must be translated before their URLs are submitted for indexing.
- Sitemap: https://telegram-plus.m2g.pro/sitemap.xml. Changed URLs are submitted to IndexNow participants. IndexNow **does not notify Google**.

## Feedback and testing

[Report a bug or suggest an improvement](https://github.com/ShuhLab/Telegram-Plus/issues/new). Use test data only and do not publish real customer conversations, private documents, payment information or credentials.

**Тестировщикам:** можно задать правило обычным сообщением: «Мы открываемся в 10:00; вопросы о скидках передавай менеджеру». Проверьте ответы на тестовом чате и передайте замечания через Issues.

**Public legal documents:** [Terms](https://m2g.pro/telegram-plus/terms) · [Privacy](https://m2g.pro/telegram-plus/privacy) · [Analytics disclosure](https://telegram-plus.m2g.pro/privacy/analytics/) · [Feedback](https://m2g.pro/telegram-plus/feedback)
