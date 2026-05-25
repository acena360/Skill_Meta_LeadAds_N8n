# Parte 3 — Criar a credencial no N8n

Objetivo: criar uma credencial do tipo **Query Auth** que injete automaticamente o Page Access Token como query param `access_token` em toda chamada HTTP feita ao Graph da Meta.

Esse é o padrão validado. Não use OAuth2, não use Header Auth, não mude o nome do query param.

---

## Passos

1. Abra a UI do N8n.
2. Menu lateral → **Credentials** → **Add Credential**.
3. No campo de busca, digite **Query Auth** (ou **Query Authentication**).
4. Selecione o tipo de credencial **Query Auth** e clique em **Continue**.
5. Preencha exatamente:

| Campo | Valor |
|---|---|
| **Credential Name** (topo) | `Meta Leads - PageAccessToken` *(sugerido — pode trocar; usado só como label)* |
| **Name** (do query param) | `access_token` **← obrigatório, exatamente assim, minúsculo, com underline** |
| **Value** (do query param) | O **Page Access Token** que você obteve no Passo C da Parte 2 |

6. Clique em **Save**.

---

## Como o N8n usa essa credencial

Quando o node `Buscar Leads do Form` (HTTP Request) é configurado com:

- **Authentication:** `Generic Credential Type`
- **Generic Auth Type:** `Query Auth`
- **Credential:** `Meta Leads - PageAccessToken`

…o N8n adiciona automaticamente `?access_token={SEU_TOKEN}` em toda chamada `GET https://graph.facebook.com/...`, sem você precisar colocar isso na URL.

> **Vantagem:** se o token expirar (não deveria, mas se expirar) ou se você quiser trocar, basta editar a credencial. O workflow não precisa mudar.

---

## ⚠️ Erros comuns nesta etapa

- **Trocar `access_token` por outro nome** (`token`, `accessToken`, `apiKey`): o Graph não reconhece e responde com `(#190) Invalid OAuth access token`.
- **Colar o User Token em vez do Page Access Token:** funciona até o User Token expirar (~60 dias). Use o Page Access Token (Passo C da Parte 2).
- **Usar Header Auth com `Authorization: Bearer {token}`:** funciona na maioria das APIs REST, mas **não é o padrão validado aqui**. Mantenha Query Auth.

---

## Pronto para a Parte 4

Você deve ter agora:

- [ ] Credencial **Query Auth** criada no N8n, com `name=access_token` e o Page Access Token como `value`.

Próximo passo: [04-importar-workflow.md](04-importar-workflow.md).
