---
name: Skill_Meta_LeadAds_N8n
description: Use esta skill quando o usuário quiser integrar campanhas Meta Lead Ads (Facebook/Instagram Lead Ads) com N8n usando o padrão PULL validado — Graph API + httpQueryAuth com Page Access Token nunca-expira. Acione em pedidos como "integrar meta lead ads no n8n", "puxar leads do facebook ads para o n8n", "graph api leadgen_forms", "facebook lead ads sem oauth", "configurar app meta para n8n", "leads do instagram ads no n8n".
version: 1.0.0
---

# Meta Lead Ads → N8n (PULL via httpQueryAuth)

Skill que conduz o usuário, passo a passo, na implementação de uma integração que captura leads de formulários de campanhas Meta Lead Ads (Facebook/Instagram) e os entrega em um fluxo N8n.

A abordagem é **PULL** (polling periódico via Graph API), usando uma credencial `httpQueryAuth` com `access_token` como query param e um **Page Access Token que nunca expira**. Esse padrão evita os bloqueios comuns do caminho OAuth2/PUSH (`subscribed_apps` retornando `(#200)` quando a página está vinculada ao Business Manager).

---

## Quando esta Skill se aplica

- Usuário quer captar leads de campanhas Lead Ads em um N8n self-hosted ou n8n.cloud.
- Não há necessidade de OAuth2 — preferimos um token de longa duração configurado uma vez.
- A página do Facebook pode estar vinculada a um Business Manager (caso em que o PUSH/OAuth2 normalmente falha).
- O destino downstream (CRM, WhatsApp, planilha, etc.) ficará para depois — esta Skill termina **dentro do N8n**, deixando os dados prontos no node `Transformar Dados do Lead`.

---

## Fluxo de execução

Siga estas fases na ordem. Em cada fase, **leia o arquivo de referência indicado antes de orientar o usuário** — eles contêm o passo a passo detalhado.

### Fase 0 — Coletar pré-requisitos

Use `AskUserQuestion` para confirmar:

1. **Usuário já tem app na Meta para fins de API de Marketing?** (Sim / Não — se Não, conduzir criação)
2. **Usuário já tem instância N8n acessível?** (URL própria / n8n.cloud / não tem ainda)
3. **Qual a página do Facebook que receberá os leads?** (peça o nome — o `PAGE_ID` numérico será obtido durante a Fase 2)
4. **Quantos formulários ativos serão integrados nesta primeira passada?** (1 / múltiplos — afeta se duplicaremos workflow no fim)

Não prossiga até ter respostas claras. Se o usuário disser "não sei", oriente a descobrir via Facebook Business Suite ou Meta Ads Manager.

### Fase 1 — Configurar app Meta

Leia [references/01-criar-app-meta.md](references/01-criar-app-meta.md) e conduza o usuário a:

- Criar (ou identificar) um app na Meta for Developers do tipo "Empresa".
- Adicionar o produto **API de Marketing**.
- Anotar o **App ID** e o **App Name** — serão usados na próxima fase.

### Fase 2 — Gerar Page Access Token (nunca expira)

Leia [references/02-gerar-page-access-token.md](references/02-gerar-page-access-token.md) e conduza o usuário pelos passos **A → B → C → D** no Graph API Explorer.

**Crítico:** antes de prosseguir, valide o token executando no Graph Explorer:

```
{PAGE_ID}/leadgen_forms?fields=id,name,status
```

Se retornar a lista de formulários da página, o token está OK. Se retornar erro `(#200)`, falta a permissão `pages_manage_ads` — refazer Passo A com a permissão marcada.

Anote junto com o usuário:
- `PAGE_ID`
- `PAGE_ACCESS_TOKEN`
- `FORM_ID` de cada formulário que será integrado

### Fase 3 — Criar credencial no N8n

Leia [references/03-credencial-n8n.md](references/03-credencial-n8n.md) e conduza:

- Tipo: **Query Auth** (`httpQueryAuth`)
- **Name (do query param):** `access_token` ← **obrigatório, não trocar**
- **Value:** o Page Access Token da Fase 2

Esse é exatamente o padrão validado — qualquer variação (tipo OAuth2, Header Auth, name diferente) **vai falhar**.

### Fase 4 — Subir o workflow no N8n

Ofereça duas opções via `AskUserQuestion`:

- **Opção A (recomendada): importar o template** — leia [references/04-importar-workflow.md](references/04-importar-workflow.md). O arquivo do template é [assets/Meta_LeadAds_N8n.workflow.json](assets/Meta_LeadAds_N8n.workflow.json). Após o import, o usuário troca `{FORM_ID}` na URL do node `Buscar Leads do Form` pelo FORM_ID real e vincula a credencial criada na Fase 3.

- **Opção B (fallback): montar node a node** — leia [references/06-criar-workflow-manual.md](references/06-criar-workflow-manual.md). Use só se o import falhar ou o usuário quiser entender o workflow em profundidade.

### Fase 5 — Validar a execução

Leia [references/05-validar-execucao.md](references/05-validar-execucao.md) e conduza o teste manual no editor do N8n. Critérios de sucesso:

1. `Buscar Leads do Form` responde 200 com `data: [...]` (pode ser array vazio se não houver leads recentes).
2. Se houver leads, `Split Leads` produz um item por lead.
3. `Transformar Dados do Lead` produz `[{leadgenId, formId, dateCreated, data: {campo: [valor], ...}, ...}]`.
4. `Atualizar LastRunTime` grava `$workflow.staticData.global.lastRunTime`.

Se o formulário não tiver leads, oriente o usuário a criar um lead de teste pela **Lead Ads Testing Tool** da Meta:
```
https://developers.facebook.com/tools/lead-ads-testing
```

Ative o toggle do workflow para publicá-lo (Schedule Trigger passa a rodar a cada 1 minuto).

### Fase 6 — Múltiplos formulários (opcional)

Se o usuário marcou "múltiplos" na Fase 0, oriente a duplicar o workflow para cada FORM_ID adicional (instruções em [references/04-importar-workflow.md](references/04-importar-workflow.md)).

---

## Troubleshooting

Se algo der errado em qualquer fase, consulte [references/07-troubleshooting.md](references/07-troubleshooting.md) — ele cobre os erros validados:

- Erro `(#200)` ao listar `leadgen_forms`
- Token expirado (e por que o token de página NÃO expira)
- `subscribed_apps` retornando `(#200)` (motivo pelo qual usamos PULL, não PUSH)
- `data: []` em toda execução

---

## Próximos passos (fora do escopo desta Skill)

Esta Skill termina dentro do N8n. O usuário fica com os dados de cada lead prontos no node `Transformar Dados do Lead`, no formato:

```json
[{
  "leadgenId": "...",
  "formId": "...",
  "dateCreated": "...",
  "adId": "...",
  "data": { "email": ["..."], "full_name": ["..."], ... },
  "campaignId": "...", "adsetId": "...", "adName": "...", ...
}]
```

A partir daí, o usuário pode adicionar nodes downstream conforme a necessidade — alguns exemplos comuns (cada um exigiria sua própria Skill):

- **WhatsApp via Z-API ou API oficial** — disparar mensagem ao novo lead.
- **CRM próprio via webhook** — POST para uma rota `/webhooks/incoming`.
- **Google Sheets / Airtable** — registrar leads em planilha.
- **Notion / Slack** — notificar equipe comercial.

**Não implemente essas extensões nesta Skill** — apenas mencione como direções possíveis se o usuário perguntar.

---

## Princípios desta Skill

- **Não invente IDs, URLs ou tokens.** Sempre peça ao usuário ou use placeholders `{PAGE_ID}`, `{FORM_ID}`, `{PAGE_ACCESS_TOKEN}`.
- **Não pule a Fase 2** (validação do token via Graph Explorer). Sem isso, o workflow no N8n falha de formas confusas.
- **Não sugira OAuth2** mesmo que o usuário pergunte. A abordagem PULL com Page Access Token foi escolhida deliberadamente porque OAuth2/`facebookLeadAdsTrigger` PUSH falha com páginas em Business Manager.
- **Use `AskUserQuestion`** para confirmar pré-requisitos antes de cada fase — não suponha.
