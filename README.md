# EVUUN

EVUUN is the layer where an AI agent's intent becomes a real-world transaction. When your agent says it's done, it's done: a named provider has confirmed, the price and terms are locked, and money moves only within what you approve.

Ask for a hotel stay, a table at a restaurant, a local experience, a guide for the day, a curated plan from an independent host, or a flight. EVUUN finds the options, shows you the evidence and the terms, and holds the one you choose. Where a place has no online booking, EVUUN contacts it for you and brings back a confirmed offer.

You review and approve on a hosted page you control. Afterwards, your agent can follow up on every arrangement: changes, cancellations, refunds and receipts all stay in one place.

Publisher: **Monolithos, LLC** · Support: **support@evuun.com**

Remote MCP: **https://evuun.com/mcp** · Transport: **Streamable HTTP**

[Documentation](https://evuun.com/docs/) · [Privacy](https://evuun.com/privacy/) · [Terms](https://evuun.com/terms/) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.evuun%2Fnetwork/versions/latest)

## Connect

Add `https://evuun.com/mcp` as a remote MCP server in your host. Complete the EVUUN OAuth authorization flow when prompted. Guest access covers supported pre-payment features; connect an EVUUN account to access its authorized arrangements. Guest access is not a promise of anonymous, credential-free API access.

Use the [host connection guide](docs/HOST_CONNECTIONS.md) for Manus, Perplexity Computer, Dify and other MCP hosts. This repository also includes a portable Agent Plugins configuration at its root (`plugin.json`, `mcp.json`). A host supporting that format can discover the connection configuration. Marketplace listing and host-specific acceptance are separate from having a valid package.

## Ask for a stay

> Find a hotel in Bangkok, Thailand, for two adults in one room, 10–12 January 2027. Guest nationality: Taiwan. Quote in USD, up to USD 200 total, with free cancellation if available. Show the actual room details and cancellation deadline. Wait for my selection before preparing a quote; do not pay.

Provide destination, dates, guests, guest nationality, currency and preferences. Missing conditions should be requested rather than guessed. Returned inventory, prices and cancellation deadlines determine what is actually available. Update example dates before use if they have passed.

Search and quote preparation do **not** mean the room is paid or confirmed. The traveler reviews the linked EVUUN page and continues to the hotel supplier's checkout. Preserve the distinction between a quote, payment, supplier confirmation and a refund status. Do not promise direct acceptance of agent-wallet or shared payment tokens.

## Ask for a table

> Find a table for four near Shibuya in Tokyo next Friday at 7 pm. Check allergies and cancellation terms with the restaurant and bring back the confirmed offer for my approval.

Use the connected server's `tools/list` to discover the tools and their current inputs. MCP discovery is public worldwide. Each request uses the provider availability and terms returned for that itinerary.

## Release status

- Official Registry identity: `com.evuun/network`, [latest published metadata](https://registry.modelcontextprotocol.io/v0.1/servers/com.evuun%2Fnetwork/versions/latest).
- Portable package: **0.6.3-rc.2**, checked against the official Agent Plugins manifest and MCP JSON schemas. This is a distribution candidate, not a claim that each marketplace or host has approved it.
- This repository contains public configuration, documentation and historical contracts. It contains no production backend, account data, reviewer credentials or payment authority.
- The earlier distribution is retained in [legacy/2026-10-19](legacy/2026-10-19/). It is historical material, not the current installation contract. Existing historical validation results are not reused as acceptance results for the current hotel workflow.

## 中文

EVUUN 是让 AI agent 的意图变成真实交易的那一层。agent 说办成了，就是真的办成了：有具名的供给方确认，价格和条款已经锁定，钱只在你同意的范围内动。

订酒店、订餐厅、在地体验、找一位向导、独立主理人的方案、机票，都可以交给它。EVUUN 找出选项，把证据和条款摆给你看，替你锁住你选的那一个。没有网上预订的地方，EVUUN 替你去联系，带回一个确认过的报价。

你在自己的托管页上核对、同意。之后改期、取消、退款、收据，agent 都能替你接着跟。

在支持远程 MCP 的应用中添加 `https://evuun.com/mcp`，按提示完成 EVUUN 授权。
