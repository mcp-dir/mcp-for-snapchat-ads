# MCP for Snapchat ads (Snapchat Marketing API)

### Your Snapchat ad accounts inside Claude, ChatGPT and AI agents, with preview and confirm on every change

> ⚠️ Independent connector by MCP.AI, not affiliated with, sponsored or endorsed by Snap Inc. Snapchat is a trademark of Snap Inc., named only to identify the ad platform.

Manage your own Snapchat ad accounts from Claude, ChatGPT, Cursor or your own agent through Snap's official Marketing API, signing in with Snapchat (no password on mcp.ai). Your agent reads campaigns, ad squads and ads (with review status and rejection reasons), reports impressions, swipes, spend, video views, CPM and cost per swipe for any period, pauses or turns things on and changes budgets. Every change shows a preview and runs only after you confirm. One sign-in covers every ad account in your organization. Hosted: one URL, nothing to install.

- 📊 **Reports**: impressions, swipes, spend, video views and screen time, with CPM, cost per swipe and swipe rate, by account, campaign, ad squad or ad, for any period
- 🧭 **Account structure**: campaigns, ad squads and ads with budget, bid, schedule, targeting and status
- 🔎 **Reviews**: which ads are pending, approved or rejected, and why
- ⏯️ **Pause/activate**: campaigns, ad squads or ads, with preview and confirm
- 💰 **Budgets**: campaigns or ad squads, in the account currency, with current vs new before you confirm
- 🏢 **Many ad accounts**: one Snapchat sign-in covers every account in your organization (agencies)
- 🌐 **Mirrored REST API** for your backend, on top of MCP

[Versão em português](README.pt.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `MCP for Snapchat ads` and **URL** `https://api.mcp.ai/p_snapchat_ads`.

### Cursor

[➕ Install MCP for Snapchat ads in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=snapchat_ads&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9zbmFwY2hhdF9hZHMifQ==)

### VS Code (Copilot Chat)

[➕ Install MCP for Snapchat ads in VS Code](vscode:mcp/install?name=snapchat_ads&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_snapchat_ads%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_snapchat_ads
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
How much did I spend on Snapchat in the last 7 days, by campaign, with swipes and cost per swipe?
Which Snapchat ads were rejected and why?
Pause the Snapchat ad squad with the highest CPM this week
```

---

## 8 tools available

| Tool | Description |
|---|---|
| `snapchat_ads_list_accounts` | List the Snapchat ad accounts connected to this MCP: id, name, currency, time zone and organization. |
| `snapchat_ads_get_account` | Details of a connected Snapchat ad account: name, status, currency, time zone, billing type, spend cap (in the account currency) and advertiser. |
| `snapchat_ads_list_campaigns` | List campaigns of the ad account: id, name, status, objective, start/end time, daily budget and lifetime spend cap (already in the account currency). |
| `snapchat_ads_list_ad_squads` | List ad squads (Snapchat's ad sets) of the ad account or of one campaign: id, name, campaign, status, daily or lifetime budget and bid (in the account currency), optimization goal, schedule, placement and targeting. |
| `snapchat_ads_list_ads` | List ads of the ad account, of a campaign or of an ad squad: id, name, ad squad, type, status, review status and rejection reasons. |
| `snapchat_ads_get_report` | Performance report for the ad account by account, campaign, ad squad or ad: impressions, swipes, spend, video views and screen time by default, plus eCPM, cost per swipe and swipe rate (money already in the account cu… |
| `snapchat_ads_update_status` | Turn campaigns, ad squads or ads ON (ACTIVE, starts spending) or OFF (PAUSED). |
| `snapchat_ads_update_budget` | Change the budget of campaigns (daily budget, or lifetime spend cap when that is all the campaign has) or ad squads (daily or lifetime, whichever the ad squad already uses), in the ad account currency. |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Billed per connected account. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is this a Snap product?**
No. It's an independent MCP.AI connector that uses Snap's official Marketing API, with Snapchat's own sign-in. Snapchat is a trademark of Snap Inc., named only to identify the platform, with no affiliation, sponsorship or endorsement.

**Does it create campaigns or ads?**
No. It reads campaigns, ad squads, ads and reports, pauses or turns them on and changes budgets. Creating campaigns, ads and creatives stays in Snapchat Ads Manager.

**How much does it cost?**
Free for 10 calls or 24 hours. Then US$5.90 per connected ad account per month (R$ 29,90 in Brazil). Your ad spend is still billed by Snap.

**Can the AI change my budget on its own?**
No. Before pausing, turning on or changing a budget, the agent shows what will change (old and new amount) and only applies it with your confirmation.

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.


---

## Support

- 📧 [snapchat_ads@mcp.ai](mailto:snapchat_ads@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mcp-for-snapchat-ads/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_snapchat_ads` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
