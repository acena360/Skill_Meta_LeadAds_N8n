# Skill: Skill_Meta_LeadAds_N8n

Skill do Claude Code que conduz um usuário, passo a passo, na implementação de uma integração entre **campanhas Meta Lead Ads (Facebook/Instagram)** e um **fluxo no N8n**, usando o padrão validado **PULL via httpQueryAuth** (Page Access Token nunca-expira).

A Skill é genérica e não contém nenhum ID, conta, URL ou token real — funciona para qualquer página do Facebook e qualquer instância N8n.

---

## O que a Skill faz

Quando ativada, o Claude conduz o usuário pelas seguintes fases:

1. **Coleta pré-requisitos** (app Meta, instância N8n, página alvo, formulários).
2. **Configura o app Meta** com produto API de Marketing e as 7 permissões necessárias.
3. **Gera um Page Access Token** que nunca expira (via Graph Explorer, passos A→B→C→D).
4. **Cria a credencial Query Auth** no N8n (`name=access_token`, `value=token`).
5. **Importa o workflow** template (ou monta manualmente como fallback).
6. **Valida a execução** ponta a ponta.

A integração entrega os dados de cada lead no formato canônico, prontos para serem consumidos por nodes downstream que o usuário plugar depois (CRM, WhatsApp via Z-API, planilha, etc.).

---

## Instalação manual

A Skill é instalada copiando esta pasta inteira para o diretório `skills/` do Claude Code:

### macOS / Linux

```bash
cp -R Skill_Meta_LeadAds_N8n ~/.claude/skills/
```

### Windows (PowerShell)

```powershell
Copy-Item -Recurse Skill_Meta_LeadAds_N8n $env:USERPROFILE\.claude\skills\
```

Após copiar, abra (ou reinicie) o Claude Code. A Skill aparecerá na lista de skills disponíveis (você pode confirmar digitando `/help`).

---

## Como ativar a Skill no Claude Code

Não é uma slash command — é uma **skill model-invoked**. O Claude a ativa automaticamente quando você descreve a intenção. Exemplos de frases que disparam:

- "Quero integrar Meta Lead Ads no meu N8n"
- "Como puxar leads do Facebook Ads para o N8n?"
- "Preciso configurar Graph API leadgen_forms"
- "Facebook Lead Ads sem OAuth"
- "Configurar app Meta para N8n"

---

## Estrutura

```
Skill_Meta_LeadAds_N8n/
├── SKILL.md                                  # Roteiro principal (frontmatter + fases)
├── README.md                                 # Este arquivo
├── references/
│   ├── 01-criar-app-meta.md                  # Parte 1: app + produto + permissões
│   ├── 02-gerar-page-access-token.md         # Parte 2: passos A→B→C→D Graph Explorer
│   ├── 03-credencial-n8n.md                  # Parte 3: Query Auth, access_token
│   ├── 04-importar-workflow.md               # Parte 4: import do template
│   ├── 05-validar-execucao.md                # Parte 5: execução manual + critérios
│   ├── 06-criar-workflow-manual.md           # Fallback: montar node-a-node
│   └── 07-troubleshooting.md                 # Erros validados + soluções
└── assets/
    └── Meta_LeadAds_N8n.workflow.json        # Template do workflow N8n
```

---

## Escopo

Esta Skill cobre **somente** a parte **Meta → N8n**. O workflow termina dentro do N8n, no node `Transformar Dados do Lead`, com os dados prontos no formato canônico:

```json
[{
  "leadgenId": "...",
  "formId": "...",
  "dateCreated": "...",
  "data": { "email": ["..."], "full_name": ["..."], ... },
  "campaignId": "...", "adsetId": "...", "adName": "...", ...
}]
```

Extensões para CRM, WhatsApp (Z-API), planilhas e similares ficam de fora — o usuário pluga downstream conforme a necessidade.

---

## Por que PULL e não PUSH/OAuth2?

O caminho OAuth2 + `Facebook Lead Ads Trigger` (PUSH via webhook) frequentemente falha quando a página do Facebook está vinculada a um Business Manager — `POST /{PAGE_ID}/subscribed_apps?subscribed_fields=leadgen` retorna `(#200)` mesmo com as permissões corretas.

O caminho **PULL** com Page Access Token + `httpQueryAuth`:

- Não depende de inscrição da página no app.
- Funciona com páginas em Business Manager.
- Usa um token que **nunca expira** (não precisa renovar).
- É o padrão validado em produção (referência: padrão Bork).

Detalhes em [references/07-troubleshooting.md](references/07-troubleshooting.md).

---

## Licença

Uso livre.
