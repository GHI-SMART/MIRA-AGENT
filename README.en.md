<p align="center">
  <img src="assets/banner.gif" alt="Mira · GHI SMART" width="900">
</p>

<h1 align="center">Mira · AI Agent for Export Sales</h1>

<p align="center"><a href="README.md">简体中文</a> · <b>English</b></p>

<p align="center">
  Tell Mira what you sell. It finds overseas buyers, writes cold emails and follows up on replies.
</p>

<p align="center">
  <b>🎁 New accounts get 3,000 free credits. Download and try it free.</b>
</p>

<p align="center">
  <a href="https://ghimira.cn/products/mira.html#download"><b>Download</b></a> ·
  <a href="https://ghimira.cn">Website</a> ·
  <a href="docs/model-api.md">Bring your own model</a> ·
  <a href="docs/mcp.md">MCP</a> ·
  <a href="docs/faq.md">FAQ</a>
</p>

<p align="center">
  <img src="assets/chat.png" alt="Mira chat" width="860">
</p>

> The Mira app is currently in Simplified Chinese. The guides in `docs/` are in Chinese.

## Features

### 1. Work by chatting

No menus to learn. Say "I make LED strips and want buyers in Germany". Mira reads your materials, turns the request into a task card, and starts once you confirm. Finding buyers, looking up contacts, sending email and reading replies can all be done from the chat.

### 2. Finding buyers: a different method for each industry

Selling raw materials and selling finished machines means looking for very different buyers. Mira first works out what kind of product you sell, then decides who to look for:

| Your product | Who Mira looks for |
| --- | --- |
| **Raw materials** (aluminium foil, plastic pellets, fabric…) | Downstream factories that process the material. Competitors are never counted as buyers. |
| **Components** (motors, valves, cables…) | Manufacturers that build the component into their products, plus parts distributors and repair services |
| **Finished goods** (lighting, furniture, robots…) | Brands looking for OEM suppliers, importers, wholesalers, chains and online retailers. For equipment that needs after-sales service, distributors, integrators and rental companies come first. |

How it works:

1. **Reads your materials**: company profile, product library, and the application and customer-case pages in your PowerPoint decks and brochures.
2. **Sets the direction with you**: lists possible customer types. Types found in your materials are pre-selected; types Mira infers are left for you to pick.
3. **Checks each company's website**: searches company websites in the target countries, decides whether each one would really buy your product, and records the evidence (quotes from their site, their products, size, recent news).
4. **Scores and saves**: clear matches go into your customer pool, likely-but-unconfirmed ones are marked "to confirm", and the rest are dropped.

### 3. Contacts and email verification

For each company, Mira finds key contacts (purchasing, owners, sales heads), up to 30 verified contacts per company. If the standard search finds too few, tick "deep search" on the card for more. Addresses can be verified before sending to cut bounces and protect your mailbox.

### 4. Auto marketing: every email written for that company

Mira does not blast one template. Each email is written for the customer it goes to:

- **Uses the research from the buyer search**: what the company does, why it fits, quotes from its website, which of your products to recommend, and the angle to open with.
- **Uses your company and products**: your main products, strengths and specs, signed with your name.
- **Sends in the buyer's local time**: a German buyer gets your email during German office hours, not at midnight.
- **Follows up automatically**: sends follow-ups at the interval you set. If one person doesn't reply after two rounds, the next contact at that company gets the next round.
- **Skips the wrong addresses**: invalid, bounced, unsubscribed or already-replied addresses and finance/HR/system mailboxes are skipped. Two marketing tasks never mail the same address.

You can also use your own fixed template, or give Mira writing instructions to follow. Emails go out from your own mailbox, with your signature.

### 5. Reply alerts and drafted replies

When a buyer replies, Mira alerts you, on your phone even when your computer is off. It reads what they are asking and drafts a reply for you to approve.

### 6. Reads your files

Product catalogs, price lists, PowerPoint, Word and Excel customer lists. Drop them into the chat. Mira also understands product photos inside PowerPoint decks and matches them to products in your library.

### 7. Trade data reports

Enter a product to get a trade report for that category: market trends, top importing and exporting countries, major importers, sample customs records, and AI-written conclusions to help you choose which market to start with.

### 8. Mobile

The Android app syncs tasks, customers and replies. Check progress, get alerts and give voice commands with push-to-talk.

<p align="center">
  <img src="assets/task-card.png" alt="Task card" width="420">
  <img src="assets/customers.png" alt="Customer pool" width="420">
</p>

## Free credits and pricing

**New accounts get 3,000 free credits.** No top-up needed to try finding buyers, looking up contacts and sending cold emails. 1 credit = ¥0.01. You pay for what you use, and nothing is charged when nothing is found.

| Item | Credits |
| --- | --- |
| 1 qualified buyer found (search, website check, profile) | 20 per company |
| Contacts, standard | 50 per company (up to 30 people, charged only if found) |
| Contacts, deep search | 30 per person |
| Email verification | 2 per address |
| Chat and email writing (built-in models) | Model's list price per token |
| Chat with your own model API | Free |

Plans and team pricing: [ghimira.cn](https://ghimira.cn)

## Download

| Platform | Requirement | Download |
| --- | --- | --- |
| Windows | Windows 10 / 11 | [Mira-Setup.exe](https://ghimira.cn/download/Mira-Setup.exe) |
| macOS | Apple Silicon (M-series) | [Mira-mac.dmg](https://ghimira.cn/download/Mira-mac.dmg) |
| Android | Android 8.0+ | [Mira.apk](https://ghimira.cn/download/Mira.apk) |

## Bring your own model

Mira ships with a built-in model. You can also connect your own LLM API: DeepSeek, Qwen, Kimi, Zhipu GLM, Doubao, MiniMax, OpenAI, Claude, Gemini, or any OpenAI- or Anthropic-compatible endpoint. Chatting with your own model uses no credits.

Setup: [docs/model-api.md](docs/model-api.md)

## MCP

Mira supports the Model Context Protocol, over stdio (local command), Streamable HTTP or SSE. Connect your own tools and data sources. Importing customers from your own data source uses no credits.

Setup: [docs/mcp.md](docs/mcp.md)

## Feedback

- Bugs and feature requests: open an [Issue](../../issues)
- Partnerships and team plans: contact us at [ghimira.cn](https://ghimira.cn)

---

<p align="center">© GHI SMART · <a href="https://ghimira.cn">ghimira.cn</a></p>
