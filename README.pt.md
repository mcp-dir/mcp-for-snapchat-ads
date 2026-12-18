# MCP for Snapchat ads

### As suas contas de anúncio da Snapchat dentro do Claude, ChatGPT e agentes de IA, com prévia e confirmação em toda mudança

> ⚠️ Conector independente da MCP.AI, sem afiliação, patrocínio nem endosso da Snap Inc. Snapchat é marca da Snap Inc., citada só para identificar a plataforma de anúncios.

Gerencie as suas contas de anúncio da Snapchat pelo Claude, ChatGPT, Cursor ou pelo seu agente pela Marketing API oficial da Snap, entrando com o login da própria Snapchat (sem senha na mcp.ai). O agente lê campanhas, ad squads e anúncios (com revisão e motivo de recusa), traz impressões, swipes, gasto, visualizações de vídeo, CPM e custo por swipe de qualquer período, pausa ou ativa e muda orçamento. Toda mudança mostra uma prévia e só roda depois da sua confirmação. Um login libera todas as contas de anúncio da sua organização. Hospedado: uma URL, nada para instalar.

- 📊 **Relatórios**: impressões, swipes, gasto, visualizações de vídeo e tempo de tela, com CPM, custo por swipe e taxa de swipe, por conta, campanha, ad squad ou anúncio, em qualquer período
- 🧭 **Estrutura da conta**: campanhas, ad squads e anúncios com orçamento, lance, agenda, segmentação e status
- 🔎 **Revisão**: quais anúncios estão em análise, aprovados ou recusados, e por quê
- ⏯️ **Pausar/ativar**: campanhas, ad squads ou anúncios, com prévia e confirmação
- 💰 **Orçamento**: campanhas ou ad squads, na moeda da conta, com atual × novo antes de confirmar
- 🏢 **Várias contas**: um login da Snapchat libera todas as contas da sua organização (agências)
- 🌐 **API REST espelhada** para o seu backend, além do MCP

[English version](README.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `MCP for Snapchat ads` e **URL** `https://api.mcp.ai/p_snapchat_ads`.

### Cursor

[➕ Instalar MCP for Snapchat ads no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=snapchat_ads&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9zbmFwY2hhdF9hZHMifQ==)

### VS Code (Copilot Chat)

[➕ Instalar MCP for Snapchat ads no VS Code](vscode:mcp/install?name=snapchat_ads&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_snapchat_ads%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_snapchat_ads
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Quanto gastei na Snapchat nos últimos 7 dias, por campanha, com swipes e custo por swipe?
Quais anúncios da Snapchat foram recusados e por quê?
Pause o ad squad da Snapchat com o maior CPM desta semana
```

---

## 8 ferramentas disponíveis

| Tool | Descrição |
|---|---|
| `snapchat_ads_list_accounts` | List the Snapchat ad accounts connected to this MCP: id, name, currency, time zone and organization. |
| `snapchat_ads_get_account` | Details of a connected Snapchat ad account: name, status, currency, time zone, billing type, spend cap (in the account currency) and advertiser. |
| `snapchat_ads_list_campaigns` | List campaigns of the ad account: id, name, status, objective, start/end time, daily budget and lifetime spend cap (already in the account currency). |
| `snapchat_ads_list_ad_squads` | List ad squads (Snapchat's ad sets) of the ad account or of one campaign: id, name, campaign, status, daily or lifetime budget and bid (in the account currency), optimization goal, schedule, placement and targeting. |
| `snapchat_ads_list_ads` | List ads of the ad account, of a campaign or of an ad squad: id, name, ad squad, type, status, review status and rejection reasons. |
| `snapchat_ads_get_report` | Performance report for the ad account by account, campaign, ad squad or ad: impressions, swipes, spend, video views and screen time by default, plus eCPM, cost per swipe and swipe rate (money already in the account cu… |
| `snapchat_ads_update_status` | Turn campaigns, ad squads or ads ON (ACTIVE, starts spending) or OFF (PAUSED). |
| `snapchat_ads_update_budget` | Change the budget of campaigns (daily budget, or lifetime spend cap when that is all the campaign has) or ad squads (daily or lifetime, whichever the ad squad already uses), in the ad account currency. |

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Cobrança por conexão ativa. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Sub-processadores**: o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**É um produto da Snap?**
Não. É um conector independente da MCP.AI que usa a Marketing API oficial da Snap, com o login da própria Snapchat. Snapchat é marca da Snap Inc., citada só para identificar a plataforma, sem afiliação, patrocínio nem endosso.

**Cria campanhas ou anúncios?**
Não. Lê campanhas, ad squads, anúncios e relatórios, pausa ou ativa e muda orçamento. Criar campanha, anúncio e criativo continua no Ads Manager da Snapchat.

**Quanto custa?**
Grátis por 10 chamadas ou 24 horas. Depois, R$ 29,90 por conta de anúncio conectada por mês (US$ 5,90 fora do Brasil). O gasto com anúncios continua sendo cobrado pela Snap.

**A IA pode mexer no meu orçamento sozinha?**
Não. Antes de pausar, ativar ou mudar orçamento, o agente mostra o que vai mudar (valor antigo e novo) e só aplica com a sua confirmação.

**O servidor é open source?**
O servidor é proprietário (hospedado). Este repositório é o wrapper público com manifestos, docs e skills, tudo MIT.


---

## Suporte

- 📧 [snapchat_ads@mcp.ai](mailto:snapchat_ads@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mcp-for-snapchat-ads/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_snapchat_ads` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
