# Ferramentas

MCP for Snapchat ads expõe 8 ferramentas.

### 1. `snapchat_ads_list_accounts`
**Input**: `account` (opcional)

List the Snapchat ad accounts connected to this MCP: id, name, currency, time zone and organization.

### 2. `snapchat_ads_get_account`
**Input**: `account` (opcional)

Details of a connected Snapchat ad account: name, status, currency, time zone, billing type, spend cap (in the account currency) and advertiser.

### 3. `snapchat_ads_list_campaigns`
**Input**: `page_size` (opcional), `page_token` (opcional), `account` (opcional)

List campaigns of the ad account: id, name, status, objective, start/end time, daily budget and lifetime spend cap (already in the account currency).

### 4. `snapchat_ads_list_ad_squads`
**Input**: `campaign_id` (opcional), `page_size` (opcional), `page_token` (opcional), `account` (opcional), `campaign_ids` (opcional)

List ad squads (Snapchat's ad sets) of the ad account or of one campaign: id, name, campaign, status, daily or lifetime budget and bid (in the account currency), optimization goal, schedule, placement and targeting.

### 5. `snapchat_ads_list_ads`
**Input**: `campaign_id` (opcional), `ad_squad_id` (opcional), `page_size` (opcional), `page_token` (opcional), `account` (opcional), `campaign_ids` (opcional), `ad_squad_ids` (opcional)

List ads of the ad account, of a campaign or of an ad squad: id, name, ad squad, type, status, review status and rejection reasons.

### 6. `snapchat_ads_get_report`
**Input**: `level` (opcional), `start_date` (opcional), `end_date` (opcional), `by_day` (opcional), `fields` (opcional), `swipe_up_attribution_window` (opcional), `view_attribution_window` (opcional), `campaign_ids` (opcional), `ad_squad_ids` (opcional), `ad_ids` (opcional), `account` (opcional)

Performance report for the ad account by account, campaign, ad squad or ad: impressions, swipes, spend, video views and screen time by default, plus eCPM, cost per swipe and swipe rate (money already in the account cu…

### 7. `snapchat_ads_update_status`
**Input**: `level`, `ids`, `status`, `account` (opcional)

Turn campaigns, ad squads or ads ON (ACTIVE, starts spending) or OFF (PAUSED).

### 8. `snapchat_ads_update_budget`
**Input**: `level`, `items`, `account` (opcional)

Change the budget of campaigns (daily budget, or lifetime spend cap when that is all the campaign has) or ad squads (daily or lifetime, whichever the ad squad already uses), in the ad account currency.

## Prompts de exemplo

```
Quanto gastei na Snapchat nos últimos 7 dias, por campanha, com swipes e custo por swipe?
Quais anúncios da Snapchat foram recusados e por quê?
Pause o ad squad da Snapchat com o maior CPM desta semana
```
