---
name: mcp-for-snapchat-ads
description: Manage the user's own Snapchat ad accounts (Snapchat Marketing API v1): performance reports for any period (snapchat_ads_get_report), accounts/campaigns/ad squads/ads (snapchat_ads_list_*, snapchat_ads_get_account), pause/activate (snapchat_ads_update_status) and budgets (snapchat_ads_update_budget). Writes need the user's explicit confirmation: show the preview (old vs new) and apply only after they agree. Amounts are in the account currency. Remote server at https://api.mcp.ai/p_snapchat_ads.
---

# MCP for Snapchat ads — REST API skill

Você tem acesso à **MCP for Snapchat ads** REST API na MCP.AI.

> Gerencie as suas contas de anúncio da Snapchat pelo Claude, ChatGPT, Cursor ou pelo seu agente pela Marketing API oficial da Snap, entrando com o login da própria Snapchat (sem senha na mcp.ai). O agente lê campanhas, ad squads e anúncios (com revisão e motivo de recusa), traz impressões, swipes, gasto, visualizações de vídeo, CPM e custo por swipe de qualquer período, pausa ou ativa e muda orçamento. Toda mudança mostra uma prévia e só roda depois da sua confirmação. Um login libera todas as contas de anúncio da sua organização. Hospedado: uma URL, nada para instalar.

## Base URL

```
https://api.mcp.ai/api/snapchat_ads
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/snapchat_ads/get/account \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/snapchat_ads/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (8)

#### `snapchat_ads_get_account`

Dados da conta: status, moeda, fuso, tipo de cobrança e teto de gasto. _(POST /api/snapchat_ads/get/account)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Which connected Snapchat ad account (id or name) when there is more than one. See snapchat_ads_list_accounts. |

#### `snapchat_ads_get_report`

Relatório por conta, campanha, ad squad ou anúncio: impressões, swipes, gasto, visualizações de vídeo, CPM e custo por swipe, por período. _(POST /api/snapchat_ads/get/report)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `level` | string | Não | account, campaign (default), ad_squad or ad. (account, campaign, ad_squad, ad) |
| `start_date` | string | Não | YYYY-MM-DD. Default: 7 days ago. |
| `end_date` | string | Não | YYYY-MM-DD, inclusive. Default: yesterday. |
| `by_day` | boolean | Não |  |
| `fields` | string[] | Não | Override metrics, e.g. ["impressions","swipes","spend","uniques","conversion_purchases","total_installs"]. |
| `swipe_up_attribution_window` | string | Não |  (1_DAY, 7_DAY, 28_DAY) |
| `view_attribution_window` | string | Não |  (none, 1_HOUR, 3_HOUR, 6_HOUR, 1_DAY, 7_DAY) |
| `campaign_ids` | string[] | Não | Only these campaigns (for level ad_squad, the campaigns to read). |
| `ad_squad_ids` | string[] | Não |  |
| `ad_ids` | string[] | Não |  |
| `account` | string | Não | Which connected Snapchat ad account (id or name) when there is more than one. See snapchat_ads_list_accounts. |

#### `snapchat_ads_list_accounts`

Contas de anúncio da Snapchat conectadas (id, nome, moeda, fuso). _(POST /api/snapchat_ads/list/accounts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Which connected Snapchat ad account (id or name) when there is more than one. See snapchat_ads_list_accounts. |

#### `snapchat_ads_list_ad_squads`

Ad squads (conjuntos de anúncios) com orçamento, lance, meta de otimização e segmentação. _(POST /api/snapchat_ads/list/ad/squads)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `campaign_id` | string | Não | Only ad squads of this campaign. |
| `page_size` | integer | Não | Items per page, 50 to 1000 (default 100). |
| `page_token` | string | Não | next_page_token from the previous call. |
| `account` | string | Não | Which connected Snapchat ad account (id or name) when there is more than one. See snapchat_ads_list_accounts. |
| `campaign_ids` | string[] | Não | Bulk mode: multiple values for campaign_id |

#### `snapchat_ads_list_ads`

Anúncios com status, revisão e motivo de recusa. _(POST /api/snapchat_ads/list/ads)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `campaign_id` | string | Não |  |
| `ad_squad_id` | string | Não | Only ads of this ad squad (wins over campaign_id). |
| `page_size` | integer | Não | Items per page, 50 to 1000 (default 100). |
| `page_token` | string | Não | next_page_token from the previous call. |
| `account` | string | Não | Which connected Snapchat ad account (id or name) when there is more than one. See snapchat_ads_list_accounts. |
| `campaign_ids` | string[] | Não | Bulk mode: multiple values for campaign_id |
| `ad_squad_ids` | string[] | Não | Bulk mode: multiple values for ad_squad_id |

#### `snapchat_ads_list_campaigns`

Campanhas com objetivo, status, período, orçamento diário e teto de gasto. _(POST /api/snapchat_ads/list/campaigns)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `page_size` | integer | Não | Items per page, 50 to 1000 (default 100). |
| `page_token` | string | Não | next_page_token from the previous call. |
| `account` | string | Não | Which connected Snapchat ad account (id or name) when there is more than one. See snapchat_ads_list_accounts. |

#### `snapchat_ads_update_budget`

Muda o orçamento de campanhas ou ad squads, mostrando o valor antigo e o novo e esperando a sua confirmação. _(POST /api/snapchat_ads/update/budget)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `level` | string | Sim |  (campaign, ad_squad) |
| `items` | object[] | Sim |  |
| `account` | string | Não | Which connected Snapchat ad account (id or name) when there is more than one. See snapchat_ads_list_accounts. |

#### `snapchat_ads_update_status`

Ativa ou pausa campanhas, ad squads ou anúncios, depois que você confirma. _(POST /api/snapchat_ads/update/status)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `level` | string | Sim |  (campaign, ad_squad, ad) |
| `ids` | string[] | Sim |  |
| `status` | string | Sim | ACTIVE = turn on (spends budget); PAUSED = pause. (ACTIVE, PAUSED) |
| `account` | string | Não | Which connected Snapchat ad account (id or name) when there is more than one. See snapchat_ads_list_accounts. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_snapchat_ads` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
