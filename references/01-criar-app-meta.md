# Parte 1 — Configurar o App Meta

Objetivo: ter um app na Meta for Developers configurado com o produto **API de Marketing**, pronto para gerar um Page Access Token na Parte 2.

---

## 1.1 — Criar (ou reusar) o app

1. Acesse https://developers.facebook.com/apps/
2. Se já existir um app com produto **API de Marketing**, pule para a seção 1.2.
3. Caso contrário, clique em **Criar app**:
   - **Tipo de uso:** "Outro"
   - **Tipo do app:** "Empresa"
   - **Nome do app:** algo descritivo, ex.: `LeadAds-N8n-{NomeDaPagina}` (sem caracteres especiais)
   - **E-mail de contato:** seu e-mail
4. Após criar, anote o **App ID** mostrado no painel.

> O modo **Desenvolvimento** é suficiente para integrar leads da sua própria página. **Modo Produção** só é necessário se você for distribuir o app a terceiros.

---

## 1.2 — Adicionar produto "API de Marketing"

1. No painel do app → coluna esquerda → **Adicionar produto**.
2. Localize **API de Marketing** → clique em **Configurar**.
3. Após adicionado, o produto aparece na sidebar. Não é necessário configurar nada adicional aqui — a Parte 2 cuidará das permissões via Graph Explorer.

---

## 1.3 — Permissões que serão usadas na Parte 2

Você **não precisa solicitar revisão** dessas permissões para usá-las na **sua própria página** em modo Desenvolvimento. Apenas anote a lista — você marcará cada uma ao gerar o token.

| Permissão | Para que serve |
|---|---|
| `leads_retrieval` | Baixar as respostas dos formulários (campo `field_data`) |
| `pages_show_list` | Listar as páginas que o usuário administra |
| `pages_read_engagement` | Ler metadados dos formulários (nome, status, etc.) |
| `pages_manage_metadata` | Listar formulários da página (`/leadgen_forms`) |
| `pages_manage_ads` | Acessar `leadgen_forms` quando a página está vinculada a Business Manager |
| `ads_management` | Cruzar dados do lead com informações de anúncio/conjunto/campanha |
| `business_management` | Acesso de leitura ao Business Manager (caso a página esteja vinculada) |

> **Importante:** a permissão `pages_manage_ads` é frequentemente esquecida e sua ausência causa erro `(#200)` ao listar `leadgen_forms`. Garanta que ela esteja marcada na Parte 2.

---

## 1.4 — Confirme que sua página é administrada pela conta logada

Antes de avançar para a Parte 2:

1. Acesse https://www.facebook.com/pages/?category=your_pages
2. Confirme que a página alvo aparece nessa lista.
3. Se a página estiver em um **Business Manager**, certifique-se de que sua conta tem permissão de admin na página dentro do BM.

Sem essa relação admin → página, o Passo C da Parte 2 não vai conseguir obter o Page Access Token.

---

## Pronto para a Parte 2

Você deve ter agora:

- [ ] App Meta criado, com produto **API de Marketing** adicionado
- [ ] **App ID** anotado
- [ ] Sua conta tem acesso administrador à página alvo

Próximo passo: [02-gerar-page-access-token.md](02-gerar-page-access-token.md).
