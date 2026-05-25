# Parte 5 — Validar a execução

Objetivo: confirmar que o workflow funciona ponta a ponta antes de ativá-lo. Execute manualmente, inspecione os dados em cada node, e só depois publique (toggle Active).

---

## 5.1 — Execução manual

1. Com o workflow aberto no editor do N8n, clique no botão **Execute Workflow** (canto inferior, ou no node `Schedule Trigger`).
2. O N8n vai disparar a execução começando pelo Schedule Trigger e seguindo a cadeia até o último node.

> Em execução manual, o Schedule Trigger se comporta como "rodar agora" (não espera o intervalo de 1 minuto).

---

## 5.2 — Inspecionar o que aconteceu em cada node

Clique em cada node no editor e abra a aba **Output Data** (ou **Output** no painel direito que aparece após execução).

### `Buscar Leads do Form`

Você deve ver no JSON de saída algo como:

```json
{
  "data": [
    {
      "id": "...",
      "created_time": "2026-05-25T12:34:56+0000",
      "ad_id": "...",
      "ad_name": "...",
      "campaign_id": "...",
      "campaign_name": "...",
      "form_id": "...",
      "field_data": [
        { "name": "email", "values": ["pessoa@exemplo.com"] },
        { "name": "full_name", "values": ["Nome Completo"] },
        ...
      ],
      "is_organic": false,
      "platform": "fb"
    }
  ]
}
```

- **`data: []` (array vazio):** é OK. Significa que não há leads novos desde a última execução (ou na janela de fallback de 24h se for a primeira). Para testar, crie um lead fictício pela **Lead Ads Testing Tool** da Meta — instruções em 5.4 abaixo.
- **Erro 400 / 401 / `(#190) Invalid OAuth access token`:** o token está errado ou expirou. Volte para a [Parte 2](02-gerar-page-access-token.md) Passo C.
- **Erro `(#200) Permissions error`:** falta a permissão `pages_manage_ads`. Refaça a Parte 2 com a permissão marcada no Passo A.
- **Erro 403:** o `FORM_ID` não pertence à página deste token. Confira o `FORM_ID` na resposta do Passo D da Parte 2.

### `Split Leads`

Cada item do array `data` vira um item independente. Se `Buscar Leads do Form` retornou 3 leads, esse node produz 3 items.

Se o array vinha vazio, o `Split Leads` produz 0 items e os próximos nodes não rodam — isso é esperado.

### `Transformar Dados do Lead`

Para cada item, esse node produz:

```json
{
  "payload": [{
    "leadgenId": "...",
    "formId": "...",
    "dateCreated": "2026-05-25T12:34:56+0000",
    "adId": "...",
    "data": {
      "email": ["pessoa@exemplo.com"],
      "full_name": ["Nome Completo"],
      "phone_number": ["+5511999999999"]
    },
    "isOrganic": false,
    "adName": "...",
    "adsetId": "...",
    "campaignId": "...",
    "campaignName": "...",
    "customDisclaimerResponses": {},
    "homeListing": {},
    "partnerName": "",
    "platform": "fb",
    "retailerItemId": "",
    "vehicle": {}
  }]
}
```

> Esse é o **formato canônico** que esta Skill produz. Qualquer consumidor downstream (CRM, planilha, etc.) que você plugar depois vai receber esse shape.

### `Atualizar LastRunTime`

Esse node não muda os dados do item — ele apenas persiste em `$workflow.staticData.global.lastRunTime` o `created_time` mais recente que passou pela transformação. Você pode verificar abrindo o ícone de "Workflow settings" → "Static data" (ou inspecionar via execução subsequente: a query do `Buscar Leads do Form` agora filtra `time_created > lastRunTime`).

---

## 5.3 — Critérios de sucesso

✅ Execução não levantou erros vermelhos em nenhum node.
✅ Se há leads no formulário: `Transformar Dados do Lead` produziu o array `[{leadgenId, formId, data: {...}, ...}]` com os campos preenchidos.
✅ Se não há leads: `Buscar Leads do Form` retornou `data: []` sem erros (criar lead de teste se quiser comprovar fluxo completo — ver 5.4).

---

## 5.4 — (Opcional) Criar lead de teste

Para validar o fluxo completo sem esperar leads reais:

1. Abra https://developers.facebook.com/tools/lead-ads-testing
2. Selecione a **página** e o **formulário** alvo.
3. Clique em **Preview form**, preencha os campos, submeta.
4. **Importante:** depois do submit, na mesma tela, clique em **Delete lead** quando terminar o teste, para não poluir o CRM/destino futuro.
5. Execute o workflow manualmente novamente no N8n — o lead de teste deve aparecer.

---

## 5.5 — Ativar o workflow

Após validar, ative o toggle **Active** no canto superior direito do editor.

A partir daí o Schedule Trigger rodará a cada 1 minuto, buscando apenas leads `created_time > lastRunTime` (deduplicação automática).

---

## Próximo passo

- Se for integrar **múltiplos formulários**, volte para [04-importar-workflow.md](04-importar-workflow.md) seção "Múltiplos formulários" e duplique o workflow.
- Se algo deu errado, veja [07-troubleshooting.md](07-troubleshooting.md).
- Esta Skill termina aqui. Os dados estão prontos para serem consumidos por nodes downstream que você adicionar conforme a necessidade.
