# Parte 4 — Importar o workflow no N8n

Objetivo: ter um workflow ativo no N8n que, a cada 1 minuto, busca leads do formulário configurado, transforma os dados e mantém o controle de deduplicação.

---

## Opção A — Import do template (recomendado)

O template do workflow está em [../assets/Meta_LeadAds_N8n.workflow.json](../assets/Meta_LeadAds_N8n.workflow.json).

### Passos

1. Na UI do N8n → **Workflows** → botão **Add Workflow** (canto superior direito) → menu **⋮** → **Import from File**.
2. Selecione o arquivo `Meta_LeadAds_N8n.workflow.json`.
3. Após o import, o workflow abrirá no editor com 5 nodes:

   ```
   Schedule Trigger
     → Buscar Leads do Form
     → Split Leads
     → Transformar Dados do Lead
     → Atualizar LastRunTime
   ```

4. Clique no node **Buscar Leads do Form**:
   - **URL:** troque `{FORM_ID}` pelo ID real do formulário (anotado no Passo D da Parte 2).
     - Antes: `https://graph.facebook.com/v25.0/{FORM_ID}/leads`
     - Depois: `https://graph.facebook.com/v25.0/123456789012345/leads`
   - **Credential to connect with:** selecione a credencial que você criou na Parte 3 (ex.: `Meta Leads - PageAccessToken`).
   - Clique em **Save**.
5. Salve o workflow (botão **Save** no topo) com um nome descritivo, ex.: `Meta Lead Ads → N8n ({NomeDoFormulario})`.

### Renomear se quiser

O nome padrão do workflow no template é `Meta Lead Ads → N8n (PULL)`. Se você for ter mais de um (um por formulário), renomeie incluindo o nome do formulário para facilitar identificação.

---

## Opção B — Montar manualmente

Use se o import falhar ou se você quiser entender cada node em detalhe. Instruções em [06-criar-workflow-manual.md](06-criar-workflow-manual.md).

---

## Múltiplos formulários

Se você precisa integrar mais de um formulário da mesma página:

1. Na lista de workflows do N8n, clique no menu **⋮** do workflow atual → **Duplicate**.
2. Abra o duplicado e renomeie (ex.: `Meta Lead Ads → N8n (Formulario-X)`).
3. No node **Buscar Leads do Form**, troque o `FORM_ID` da URL pelo ID do novo formulário.
4. **Atenção:** o `$workflow.staticData.global.lastRunTime` é por workflow. Cada duplicata começa com 24h de fallback na primeira execução. Isso é intencional.
5. A credencial pode ser compartilhada entre todos os workflows da mesma página — o Page Access Token tem acesso a todos os formulários dela.
6. Salve.

---

## Antes de ativar (publicar)

**Não ative o toggle do workflow ainda.** Primeiro execute manualmente para confirmar que está tudo certo — instruções na [Parte 5: validar execução](05-validar-execucao.md).

---

## Pronto para a Parte 5

Você deve ter agora:

- [ ] Workflow importado (ou montado manualmente) no N8n
- [ ] `FORM_ID` substituído na URL do node `Buscar Leads do Form`
- [ ] Credencial Query Auth vinculada ao node
- [ ] Workflow salvo (mas ainda inativo)

Próximo passo: [05-validar-execucao.md](05-validar-execucao.md).
