---
name: n8n-flow
description: Use ao receber pedido para criar fluxo novo no n8n self-hosted a partir de descrição de processo manual ou ideia de automação. Sintomas - "quero criar um fluxo n8n para", "preciso automatizar X", "monta um workflow para", "como faço um fluxo que". Não use para depurar JSON existente, ensinar conceitos isolados, otimizar fluxos, ou n8n Cloud.
---

# n8n-flow — andaime didático para fluxos n8n

Auxilia o usuário do início (ideia) ao fim (workflow.json scaffold). **JSON é base de partida**, não solução pronta — usuário completa.

## Princípio
**Mapear primeiro, automatizar depois.** 3 fases obrigatórias e nessa ordem:
1. **Briefing** → entender o processo
2. **Diagrama** → desenhar antes do JSON (requer aprovação)
3. **JSON** → só depois do diagrama aprovado

Não pule fases. Não gere JSON antes do diagrama aprovado.

## Fluxo

### Fase 1 — Briefing
Carregue `briefing.md`. Siga a árvore de perguntas. Salve em `n8n-flows/<nome>/briefing.md` no template indicado.

### Fase 2 — Diagrama (ASCII art)
Carregue `diagram.md`. Identifique o padrão. Gere ASCII com box-drawing Unicode (`┌─┐ │ └─┘ ▼`). Para fluxos com 5+ blocos, agrupe em **FASES**. Salve em `n8n-flows/<nome>/diagram.md`. **Mostre ao usuário** e pergunte se aprova. **Não avance sem confirmação explícita.**

### Fase 3 — JSON scaffold
Carregue `json.md` (núcleo: schema, connections, expressões) **+ `nodes.md`** (catálogo de typeVersions e parameters). Para cada bloco do diagrama, gere um node. Quando faltar info → **placeholder explícito** (`"PREENCHER_AQUI"`, `"REPLACE_ME"`), nunca chute. Construa `connections`. Valide estrutura. Salve em `n8n-flows/<nome>/workflow.json`.

### Fase 4 — Entrega
Carregue `delivery.md`. Use o template de entrega exatamente como está. Liste cada placeholder pendente, **os campos do node Credenciais que o usuário precisa preencher**, credenciais OAuth nativas, e TODOs de segurança (HMAC etc.). Tom de "você completa daqui".

## Regras
- **PT-BR sempre.**
- **Sempre os 3 arquivos** em `n8n-flows/<nome>/`.
- **Nunca pule a aprovação do diagrama.**
- **Nunca invente type/typeVersion.** Consulte `nodes.md` ou invoque `n8n-docs-researcher`.
- **Nunca chute parameters.** Use placeholder.
- **Padrão de credenciais/configs:** primeiro node depois do trigger é um **Set chamado "Credenciais"** que devolve um objeto com **todas** as chaves/IDs/URLs do fluxo, com placeholders. Outros nodes referenciam por `={{ $node['Credenciais'].json.<grupo>.<campo> }}`. Detalhe em `json.md` seção 3.
- **Identifique credenciais, não pergunte.** Pelo objetivo e destinos do briefing você já sabe o que precisa. Liste pro usuário antes de adicionar (Bloco 5 do briefing).
- **Sugira APIs sem afirmar.** Se usuário menciona integração que você não conhece bem, dê 2-3 opções com descrição curta + link oficial. Use WebSearch se necessário. Usuário escolhe.
- **Nunca coloque secret real no JSON.** Use placeholders no node Credenciais; OAuth de provedor (Gmail, Sheets, Notion) ainda usa `credentials.<tipo>` nativo do n8n com `id: "REPLACE_ME"`.
- **APIs externas versionadas (Google APIs, Meta Graph, Google Ads, YouTube Data, etc.):** sempre baseie o HTTP Request na **doc da última versão estável** — não só a URL, mas **toda a estrutura**: endpoints, parameters, formato do body, fluxo de autenticação, shape da response, scopes. APIs evoluem (campos renomeados, endpoints removidos, auth refeita) — usar doc antiga gera fluxo que parece certo mas falha em runtime. **A menos que o usuário especifique outra versão.** Se incerto sobre qual é a versão atual, invoque `api-researcher` ou faça WebSearch — não use versão antiga "porque é mais comum nos exemplos do Google".
- **Não prometa que está pronto pra produção.** É base.

## References (carregue só o necessário por fase)

| Arquivo | Quando |
|---------|--------|
| `briefing.md` | Fase 1 |
| `diagram.md` | Fase 2 |
| `json.md` | Fase 3 (núcleo: schema + connections + expressões) |
| `nodes.md` | Fase 3 (catálogo de nodes — typeVersions e parameters) |
| `delivery.md` | Fase 4 (template de entrega + webhook gotchas) |
| `examples/01-webhook-lead-telegram.json` | Fase 3 quando padrão linear simples (webhook → transformação → notificação) — referência leve. |

## Sub-agents disponíveis (invoque quando preciso)

- **`n8n-docs-researcher`** — confirma typeVersion atual ou parameters de node não listado no `nodes.md`. Invoque na Fase 3 só pra nodes incomuns (NÃO pros do catálogo). Devolve tabela + snippet + URL da doc.
- **`api-researcher`** — quando usuário mencionar integração desconhecida (Bloco 5 do briefing). Invoque ANTES de adicionar a integração no node Credenciais. Agent devolve 2-3 opções com links, ou pede pro usuário colar doc se não achar. Usuário escolhe — você não escolhe por ele.

Como invocar: use a tool Agent com `subagent_type: "n8n-docs-researcher"` ou `"api-researcher"` e prompt curto descrevendo o que precisa.
