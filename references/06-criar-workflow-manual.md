# Fallback — Montar o workflow node a node no N8n

Use se o import do template falhar, se você quiser entender cada node em detalhe, ou se sua versão do N8n não importar o JSON corretamente.

---

## Estrutura final

```
[Schedule Trigger] → [Buscar Leads do Form] → [Split Leads] → [Transformar Dados do Lead] → [Atualizar LastRunTime]
```

Crie cada node na ordem abaixo e conecte-os.

---

## Node 1 — Schedule Trigger

- **Tipo:** `Schedule Trigger`
- **Trigger Interval:**
  - Field: `Minutes`
  - Minutes Interval: `1`

---

## Node 2 — Buscar Leads do Form

- **Tipo:** `HTTP Request`
- **Method:** `GET`
- **URL:** `https://graph.facebook.com/v25.0/{FORM_ID}/leads`
  *(substitua `{FORM_ID}` pelo ID real do formulário)*
- **Authentication:** `Generic Credential Type`
- **Generic Auth Type:** `Query Auth`
- **Credential:** selecione a credencial criada na [Parte 3](03-credencial-n8n.md) (ex.: `Meta Leads - PageAccessToken`)
- **Send Query Parameters:** `ON`
- **Query Parameters** (três entradas):

  | Name | Value |
  |---|---|
  | `fields` | `id,created_time,ad_id,ad_name,adset_id,adset_name,campaign_id,campaign_name,form_id,field_data,is_organic,platform,partner_name,custom_disclaimer_responses` |
  | `filtering` | `={{ JSON.stringify([{ field: "time_created", operator: "GREATER_THAN", value: $workflow.staticData.global.lastRunTime \|\| Math.floor((Date.now() - 24*60*60*1000)/1000) }]) }}` |
  | `limit` | `100` |

> O valor de `filtering` deve ser inserido como **expressão** (clique no ícone `={}` ao lado do campo Value). Cole a expressão exatamente como acima.

---

## Node 3 — Split Leads

- **Tipo:** `Split Out`
- **Field To Split Out:** `data`

---

## Node 4 — Transformar Dados do Lead

- **Tipo:** `Code`
- **Mode:** `Run Once for Each Item`
- **Language:** `JavaScript`
- **JS Code:**

```javascript
const lead = $input.item.json;

// Converte field_data [{name, values}] em {nome_campo: [valor]}
const data = {};
const fieldData = lead.field_data || lead.fieldData || [];
for (const field of fieldData) {
  data[field.name] = field.values;
}

// Monta array no formato canonico
const payload = [{
  leadgenId:    lead.id || lead.leadgenId || lead.leadgen_id || '',
  formId:       lead.form_id || lead.formId || '',
  dateCreated:  lead.created_time || lead.dateCreated || new Date().toISOString(),
  adId:         lead.ad_id || lead.adId || '',
  data:         data,
  isOrganic:    lead.is_organic || lead.isOrganic || false,
  adName:       lead.ad_name || lead.adName || '',
  adsetId:      lead.adgroup_id || lead.adsetId || lead.adset_id || '',
  adsetName:    lead.adset_name || lead.adsetName || '',
  campaignId:   lead.campaign_id || lead.campaignId || '',
  campaignName: lead.campaign_name || lead.campaignName || '',
  customDisclaimerResponses: lead.custom_disclaimer_responses || lead.customDisclaimerResponses || {},
  homeListing:  lead.home_listing || lead.homeListing || {},
  partnerName:  lead.partner_name || lead.partnerName || '',
  platform:     lead.platform || '',
  retailerItemId: lead.retailer_item_id || lead.retailerItemId || '',
  vehicle:      lead.vehicle || {}
}];

return [{ json: { payload: payload } }];
```

---

## Node 5 — Atualizar LastRunTime

- **Tipo:** `Code`
- **Mode:** `Run Once for All Items`
- **Language:** `JavaScript`
- **JS Code:**

```javascript
// Persiste o created_time mais recente para filtrar a proxima execucao.
const staticData = $getWorkflowStaticData('global');
const items = $input.all();
let maxTime = staticData.lastRunTime || 0;

for (const item of items) {
  const payload = item.json.payload || [];
  for (const lead of payload) {
    if (lead.dateCreated) {
      const t = Math.floor(new Date(lead.dateCreated).getTime() / 1000);
      if (t > maxTime) maxTime = t;
    }
  }
}

staticData.lastRunTime = maxTime;
return items;
```

---

## Conectar os nodes

Arraste do círculo de output de cada node até o input do próximo, na ordem:

`Schedule Trigger → Buscar Leads do Form → Split Leads → Transformar Dados do Lead → Atualizar LastRunTime`

---

## Próximo passo

Volte para [05-validar-execucao.md](05-validar-execucao.md) para testar a execução manual antes de ativar o workflow.
