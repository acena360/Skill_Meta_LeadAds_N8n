# Troubleshooting

Erros validados durante a implementação dessa integração, com causa raiz e solução.

---

## `(#200) Permissions error` ao listar `leadgen_forms`

**Sintoma:** Ao executar `{PAGE_ID}/leadgen_forms` no Graph Explorer (ou via N8n), retorna:

```json
{
  "error": {
    "message": "(#200) Permissions error",
    "type": "OAuthException",
    "code": 200
  }
}
```

**Causa:** O token foi gerado sem a permissão **`pages_manage_ads`**. As outras permissões (`pages_read_engagement`, `pages_manage_metadata`) sozinhas não são suficientes quando a página está em um Business Manager.

**Solução:** Refazer o Passo A da [Parte 2](02-gerar-page-access-token.md) garantindo que **todas as 7 permissões** estejam marcadas, incluindo `pages_manage_ads`. Em seguida, refaça B → C → D.

---

## `(#190) Invalid OAuth access token`

**Sintoma:** Qualquer chamada ao Graph retorna `(#190)`.

**Causas possíveis:**

1. **Token expirado** — você está usando um User Token (curto ou de longa duração) em vez do Page Access Token. O Page Access Token gerado a partir do User Token de longa duração **não expira**, mas qualquer outro tipo expira.
2. **Token corrompido** ao copiar/colar (faltou um caractere, ou pegou espaços).
3. **A relação admin entre usuário e página foi removida** depois do token ter sido gerado.

**Solução:**

- Confirme no [Debug Tool](https://developers.facebook.com/tools/debug/accesstoken/) o tipo, validade e permissões do token.
- Se o tipo for `User`, refaça o Passo C da Parte 2 (executar `{PAGE_ID}?fields=access_token,name` com o User Token de longa duração no campo "Token de acesso").
- Se for `Page` mas com data de expiração, o passo B foi pulado — refaça B antes de C.

---

## `subscribed_apps` retornando `(#200)` (PUSH/OAuth2)

**Sintoma:** Se você tentar usar o node `Facebook Lead Ads Trigger` do N8n (OAuth2, PUSH via webhook), a chamada `POST /{PAGE_ID}/subscribed_apps?subscribed_fields=leadgen` retorna `(#200)`.

**Causa:** Páginas vinculadas a um **Business Manager** frequentemente bloqueiam a inscrição de apps externos em `subscribed_apps`, mesmo com `business_management` e `pages_manage_metadata`.

**Solução:** **Não tente fazer PUSH/OAuth2.** Esta Skill usa o caminho **PULL** justamente por esse motivo. Volte para a [Parte 4](04-importar-workflow.md) e importe o workflow `Meta_LeadAds_N8n.workflow.json`, que faz polling via `httpQueryAuth` sem precisar de inscrição.

---

## `data: []` em toda execução, mesmo com leads na página

**Sintoma:** `Buscar Leads do Form` sempre retorna `{ "data": [] }`.

**Causas possíveis:**

1. **Não há leads recentes** — o filtro `time_created > lastRunTime` exclui leads antigos. Na primeira execução o fallback é 24h.
2. **O `FORM_ID` está errado** — confira em `{PAGE_ID}/leadgen_forms?fields=id,name,status` no Graph Explorer.
3. **O Page Access Token é de outra página** — confirme `name` no Passo C da Parte 2.

**Solução:**

- Crie um lead de teste em https://developers.facebook.com/tools/lead-ads-testing (selecione página e formulário, preencha e envie).
- Execute o workflow manualmente — o lead deve aparecer em segundos.
- Apague o lead de teste em seguida para não poluir o destino futuro.

---

## "Could not get parameter 'access_token'" no node HTTP Request

**Sintoma:** Erro do N8n dizendo que o parâmetro `access_token` não pôde ser obtido.

**Causa:** A credencial Query Auth não está corretamente vinculada ao node `Buscar Leads do Form`.

**Solução:**

- Abra o node `Buscar Leads do Form`.
- Confirme **Authentication** = `Generic Credential Type`.
- Confirme **Generic Auth Type** = `Query Auth`.
- No dropdown **Credential**, selecione a credencial criada na [Parte 3](03-credencial-n8n.md).
- Salve o workflow.

---

## `lastRunTime` zerado após reimportar workflow

**Sintoma:** Após reimportar o JSON do workflow, a primeira execução baixa leads das últimas 24h novamente, em vez de continuar de onde parou.

**Causa:** `$workflow.staticData` é armazenado por instância do workflow no N8n. Reimportar cria uma nova instância com staticData zerado.

**Solução:**

- Isso é esperado e geralmente não é problema (deduplicação no destino downstream resolve qualquer duplicata).
- Se for crítico evitar reprocessamento, faça uma execução manual logo após o import para popular `lastRunTime` antes de ativar o Schedule.

---

## Schedule Trigger não dispara após ativar

**Sintoma:** Toggle ativado, mas o workflow não roda automaticamente a cada minuto.

**Causas possíveis:**

1. **N8n self-hosted parado / sem CRON** — confirme que o processo do N8n está rodando.
2. **Workflow com erro de validação** — algum node está vermelho. Abra e corrija.
3. **`Save Manual Executions` interferindo** — improvável, mas vale resalvar o workflow após ativar.

**Solução:**

- Acesse a aba **Executions** do workflow — se nada aparece após 2-3 minutos com Active = ON, o problema é no N8n (não no fluxo).
- Restart do serviço N8n costuma resolver problemas de scheduler travado.
