# Parte 2 — Gerar o Page Access Token (nunca expira)

Objetivo: obter um **Page Access Token** que pode ser usado indefinidamente pela credencial do N8n. Esse token é diferente do User Token (que expira em horas/meses) e do User Token de longa duração (que expira em ~60 dias). O **Page Access Token de uma página**, quando gerado a partir de um User Token de longa duração, **nunca expira** enquanto a relação admin entre o usuário e a página existir.

---

## Visão geral

```
A. Gerar User Token curto (no Graph Explorer com 7 permissões)
B. Estender para User Token de longa duração (no Depurador de Token)
C. Obter o Page Access Token (executando {PAGE_ID}?fields=access_token)
D. Validar com {PAGE_ID}/leadgen_forms?fields=id,name,status
```

---

## Passo A — Gerar User Token curto

1. Abra https://developers.facebook.com/tools/explorer/
2. No topo direito, em **Aplicativo Meta**, selecione o app que você criou na Parte 1.
3. Em **Usuário ou Token de Página**, escolha **Token de usuário** (User Token).
4. Clique em **Adicionar uma permissão** e marque **TODAS** as 7 permissões abaixo:
   - `leads_retrieval`
   - `pages_show_list`
   - `pages_read_engagement`
   - `pages_manage_metadata`
   - `pages_manage_ads`
   - `ads_management`
   - `business_management`
5. Clique em **Gerar token de acesso**.
6. No popup do Facebook:
   - Marque **Acesso atual e futuro** se aparecer.
   - Selecione **apenas a página alvo** (não todas).
   - Confirme.
7. De volta ao Explorer, copie o token gerado (começa com `EAA...`).

> Se o popup não mostrar sua página, volte à Parte 1 e confirme que sua conta administra a página.

---

## Passo B — Estender para User Token de longa duração

1. Abra https://developers.facebook.com/tools/debug/accesstoken/
2. Cole o token do Passo A no campo **Token de acesso**.
3. Clique em **Depurar**.
4. Confirme que a seção **Permissões** mostra todas as 7 permissões da lista.
5. Role até o fim da página e clique em **Estender Token de Acesso**.
6. Será exibido um novo token longo. A mensagem deve dizer algo como:
   > "Esse token nunca expirará desde que o usuário associado mantenha a sessão ativa..."
7. Copie esse novo token (também `EAA...`, mas diferente do anterior).

---

## Passo C — Obter o Page Access Token a partir do User Token de longa duração

1. Volte ao Explorer: https://developers.facebook.com/tools/explorer/
2. No campo **Token de acesso** (topo direito), **substitua** o conteúdo pelo token longo do Passo B.
3. No campo de URL (logo abaixo do método HTTP), digite:
   ```
   {PAGE_ID}?fields=access_token,name
   ```
   Substitua `{PAGE_ID}` pelo ID numérico da sua página. Você pode descobrir o ID em:
   - `/me/accounts` (executando no Explorer com o User Token) — retorna a lista de páginas com seus IDs
   - Ou em **Facebook Page → Sobre → ID da página**
4. Clique em **Enviar**.
5. A resposta JSON terá um campo `access_token` — esse é o **Page Access Token permanente**.
6. Copie esse token. Anote junto com `PAGE_ID` e o `name` para conferência.

> O token de página é diferente do User Token. Confira que ele não é o mesmo string do Passo B.

---

## Passo D — Validar o Page Access Token

Ainda no Explorer:

1. **Substitua** o token no campo "Token de acesso" pelo Page Access Token do Passo C.
2. Execute:
   ```
   {PAGE_ID}/leadgen_forms?fields=id,name,status
   ```
3. Você deve receber uma resposta JSON com a lista de formulários da página:
   ```json
   {
     "data": [
       { "id": "...", "name": "Formulário X", "status": "ACTIVE" },
       ...
     ]
   }
   ```
4. **Anote o `id` de cada formulário** que você quer integrar — esses são os `FORM_ID` que vão na URL do node `Buscar Leads do Form` do workflow.

### Se der erro `(#200) Permissions error`

Falta a permissão `pages_manage_ads` no token. Refaça o Passo A garantindo que essa permissão esteja marcada antes de gerar o User Token.

### Se der erro de "Invalid OAuth access token"

O token foi colado errado, está vencido, ou você está usando o User Token em vez do Page Access Token. Refaça o Passo C.

---

## Pronto para a Parte 3

Você deve ter agora:

- [ ] **Page Access Token** copiado e validado
- [ ] **PAGE_ID** anotado
- [ ] **FORM_ID** de cada formulário que será integrado, anotado

Próximo passo: [03-credencial-n8n.md](03-credencial-n8n.md).
