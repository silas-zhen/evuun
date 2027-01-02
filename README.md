# EVUUN

EVUUN is the layer where an AI agent’s intent becomes a verified real-world booking and where local creators publish bookable works directly from chat.

Find a hotel worldwide, a restaurant table, a local experience, a guide, a plan from an independent host, or a flight. For offline venues, EVUUN’s multilingual concierge follows up by phone, SMS or email. The merchant confirms the offer. Review the named provider, price and cancellation terms on your EVUUN page before paying. Eligible confirmed arrangements receive a Trip Pass.

Sign in to Curator Studio to draft an itinerary or experience, upload photos, preview the work and confirm publication. EVUUN strips location and camera metadata from uploaded photos. Direct partners can also offer the same price through an attributed partner link. The public MCP catalog covers 10 buyer tools and 10 creator tools. Your connection shows the tools your account and permissions allow. Compatible hosts can display the arrangement card and the creator work card.

Publisher: **Monolithos, LLC** · Support: **support@evuun.com**

Remote MCP: **https://evuun.com/mcp** · Transport: **Streamable HTTP**

[Documentation](https://evuun.com/docs/) · [Privacy](https://evuun.com/privacy/) · [Terms](https://evuun.com/terms/) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.evuun%2Fnetwork/versions/latest)

## Connect

[Open EVUUN in the GitHub MCP Registry](https://github.com/mcp/com.evuun/network) to install it in a supported client, including VS Code. [Browse the tool catalog](tool-catalog.json).

Add `https://evuun.com/mcp` in a remote MCP host (Streamable HTTP). Complete EVUUN OAuth. Guest access needs no personal EVUUN login. For creator tools, sign in and grant creator permissions. For supported hosts use OAuth discovery, DCR and PKCE S256. Payment approval takes place on the hosted page. [Host setup guide](docs/HOST_CONNECTIONS.md).

| Access / 权限 | Tools / 可见工具 |
| --- | --- |
| Buyer · 买家（10） | `evuun_find`, `evuun_open`, `evuun_book`, `evuun_list`, `evuun_watch`, `evuun_rebate`, `evuun_rebate_use`, `evuun_change`, `evuun_get_item_modifiers`, `evuun_reorder` |
| Creator permissions · 登录并授予主理人权限（另加 10） | `evuun_works_list`, `evuun_works_get`, `evuun_works_save_draft`, `evuun_works_media_prepare`, `evuun_works_attach_media`, `evuun_works_publish`, `evuun_works_unpublish`, `evuun_works_archive`, `evuun_works_delete_draft`, `evuun_works_ai_assist` |

MCP Apps: `ui://evuun/arrangement-v2.html` (buyer / 履约) and `ui://evuun/work-card-v1.html` (creator / 作品编辑).

## Try EVUUN

> Find 3 quiet boutique hotels near Shinmonzen in Kyoto for next Friday–Sunday under $450/night with free cancellation, then open the best room matrix.

> Book a table for 2 at a traditional kaiseki restaurant in Gion this Saturday at 19:00—no shellfish allergy—have EVUUN call the restaurant to confirm.

> Show me authentic tea ceremony or kimono experiences in Kyoto hosted by local specialists.

> Create a new EVUUN curator experience draft for my 3-hour Uji Tea Master Walk in Kyoto at ¥18,000 per person, prepare photo upload, and show me the interactive work card.

> List my published and draft works on EVUUN and check which ones are live across AI hosts.

## 中文

EVUUN 是让 AI agent 的意图变成真实交易的那一层。旅行者可以完成预订，主理人可以在对话里发布可预订的作品。

订全球酒店、餐厅、在地体验、向导、独立主理人的方案或机票。遇到不能网订的门店，EVUUN 用当地语言打电话、发短信或邮件核位，由商户确认。你在自己的 EVUUN 页面核对具名供给方、总价与取消条件，再决定是否付款。符合条件的订单会签发行程通行证。

登录主理人工作室，可以起草路线或体验、上传照片、预览后确认上架。EVUUN 清除照片中的位置与拍摄元数据；直签主理人也可通过带归因的链接提供同价预订。目录包含 10 个买家工具和 10 个主理人工具。具体可见范围取决于账号和授权。支持交互卡片的宿主可展示履约卡和作品编辑卡。

## Developer integration

For host attribution, pass your own `X-EVUUN-Dev-Key` from the host backend. Keep the key server-side. [Developer integration guide](docs/DEVELOPER_INTEGRATION.md).

## Release status

- Official Registry identity: `com.evuun/network`, [latest published metadata](https://registry.modelcontextprotocol.io/v0.1/servers/com.evuun%2Fnetwork/versions/latest).
- Portable plugin manifest: **0.6.3-rc.4**. Marketplace availability varies by host. The repository’s `server.json` records the Registry 0.5.0 release. Use the authorized `tools/list` response for current capabilities.
- This repository contains public configuration, documentation and historical contracts. It contains no production backend, account data, reviewer credentials or payment authority.
- The earlier distribution is retained in [legacy/2026-10-19](legacy/2026-10-19/). It is historical material, not the current installation contract. Existing historical validation results are not reused as acceptance results for current workflows.

## License and scope

The [MIT License](LICENSE) covers only the EVUUN public plugin materials listed below, including their configuration examples and documentation.

- Plugin and MCP configuration — `plugin.json`, `mcp.json`, `server.json`, `tool-catalog.json`, `docs/codex-mcp.toml.example`
- Integration guides and examples — `README.md`, `PUBLIC_AGENTS.md`, `llms.txt`, `docs/HOST_CONNECTIONS.md`, `docs/agent-guide.md`, `docs/DEVELOPER_INTEGRATION.md`

Monolithos, LLC reserves all rights in the EVUUN and Monolithos brands, trademarks, logos and icons, including `assets/icon.png`. The MIT License grants no trademark rights and does not imply endorsement.

Monolithos, LLC retains all rights in its hosted services, backend code, booking and payment systems, rebate logic, data and business processes. Service access remains subject to the applicable EVUUN terms and user authorization. The license does not extend to linked resources, third-party content or historical materials outside the list above. The full MIT permissions apply to the listed plugin materials.

### 中文说明

[MIT 许可证](LICENSE)仅适用于上方列出的 EVUUN 公开插件配置、示例和接入文档。Monolithos, LLC 保留 EVUUN 与 Monolithos 的品牌、商标、标志及图标权利，以及托管服务、后端代码、预订与支付系统、返利逻辑、数据和业务流程的权利。服务调用遵循适用的 EVUUN 条款及用户授权。外部链接指向的内容、第三方内容及清单之外的历史资料均不在本次授权范围内。
