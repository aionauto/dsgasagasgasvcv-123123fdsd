# JSON — núcleo do scaffold

> Fase 3 da skill. Gere o `workflow.json` como **scaffold** (ponto de partida, não solução). Quando faltar info, use placeholder explícito — não chute.

## Onde está o quê

| Arquivo | Conteúdo |
|---------|----------|
| **`json.md`** (este) | Schema raiz, objeto node, padrão Credenciais, connections, validação, expressões |
| **`nodes.md`** | Catálogo de typeVersions e parameters — carregue junto, na Fase 3 |
| **`delivery.md`** | Template de entrega da Fase 4 + webhook gotchas (HMAC etc.) |

## 1. Esqueleto raiz (mínimo)

```json
{
  "name": "<nome legível>",
  "nodes": [],
  "connections": {},
  "active": false,
  "settings": { "executionOrder": "v1" },
  "versionId": "<uuid v4>",
  "tags": []
}
```

- `active`: **sempre `false`**. Usuário ativa depois de testar.
- `settings.executionOrder`: `"v1"` é o default moderno.
- Não inclua `id`, `meta`, `pinData`, `staticData`.

## 2. Objeto `node`

```json
{
  "id": "<uuid v4>",
  "name": "<único e descritivo>",
  "type": "<n8n-nodes-base.X | @n8n/n8n-nodes-langchain.X>",
  "typeVersion": <número>,
  "position": [x, y],
  "parameters": { ... },
  "credentials": { ... }
}
```

- `name`: **único** no workflow, descritivo (ex: `Webhook Lead`, não `Webhook 1`). Vira chave em `connections`.
- `position`: passo de 220px em x para fluxo linear. Sub-nodes AI ficam em y maior (ex: y=240). Branches espalham em y.
- `credentials`: omita se o node não precisa.

## 3. Padrão de Credenciais — node "Credenciais" no início

**Todo fluxo gerado pela skill começa com um node Set chamado `Credenciais`** (logo após o trigger) que devolve um objeto agrupando todas as chaves, IDs, URLs e configs que o fluxo usa. Outros nodes referenciam por `$node['Credenciais'].json.<grupo>.<campo>`.

**Por que esse padrão (didático):**
- Usuário vê tudo o que precisa preencher num lugar só, no canvas.
- Sem mexer em `.env` do servidor (muito usuário tem n8n self-hosted com acesso limitado).
- Cada workflow é autossuficiente — exporta, importa em outro n8n, todas as credenciais são locais ao workflow.

**Estrutura do node Credenciais:**

```json
{
  "id": "<uuid>",
  "name": "Credenciais",
  "type": "n8n-nodes-base.set",
  "typeVersion": 3.4,
  "position": [220, 0],
  "parameters": {
    "assignments": {
      "assignments": [
        {
          "id": "<uuid>",
          "name": "Telegram",
          "value": "={ \"token\": \"PREENCHER_AQUI\", \"chatId\": \"PREENCHER_AQUI\" }",
          "type": "object"
        },
        {
          "id": "<uuid>",
          "name": "OpenAI",
          "value": "={ \"apiKey\": \"PREENCHER_AQUI\", \"model\": \"gpt-4o-mini\" }",
          "type": "object"
        }
      ]
    },
    "options": {}
  }
}
```

**Como referenciar nos outros nodes:**
```
"chatId": "={{ $node['Credenciais'].json.Telegram.chatId }}"
"text":   "={{ $json.mensagem }}"
"model":  "={{ $node['Credenciais'].json.OpenAI.model }}"
```

**Quando NÃO usar o node Credenciais (= ainda usa `credentials` nativo do n8n):**
- OAuth (Gmail, Google Sheets, Drive, Notion) — n8n criptografa via Credentials nativos. Use `"credentials": { "<tipo>": { "id": "REPLACE_ME", "name": "..." } }` no node.
- API key simples sem OAuth → pode ir no node Credenciais ou no `httpHeaderAuth` nativo. Pra estudo, prefira Credenciais; pra produção, nativo.

**Convenção de placeholders:**

| Tipo | Placeholder |
|------|-------------|
| Chave/ID/URL no node Credenciais | `"PREENCHER_AQUI"` |
| Credencial nativa do n8n (OAuth) | `"id": "REPLACE_ME", "name": "<descrição>"` |
| Lógica complexa (regra IF, prompt GPT) | exemplo simples + comentário inline |

Liste cada placeholder na entrega da Fase 4 (template em `delivery.md`).

## 4. `connections`

Chave = **nome do node de origem (string)**.

### Linear
```json
"Webhook Lead": {
  "main": [[ { "node": "Próximo", "type": "main", "index": 0 } ]]
}
```

### IF (2 saídas)
```json
"Verifica": {
  "main": [
    [ { "node": "Aprovado", "type": "main", "index": 0 } ],
    [ { "node": "Reprovado", "type": "main", "index": 0 } ]
  ]
}
```
`main[0]` = true, `main[1]` = false.

### Switch (N saídas)
Como IF, mas `main[0]` ... `main[N-1]`.

### Fan-out
```json
"Webhook": {
  "main": [[
    { "node": "Salva Banco", "type": "main", "index": 0 },
    { "node": "Notifica", "type": "main", "index": 0 }
  ]]
}
```

### Aggregator (Merge tem N entradas — `index` muda)
```json
"Origem A": { "main": [[ { "node": "Merge", "type": "main", "index": 0 } ]] },
"Origem B": { "main": [[ { "node": "Merge", "type": "main", "index": 1 } ]] }
```

### Conexões especiais AI (não-`main`)

Sub-nodes AI/LangChain (Chat Model, Output Parser) ligam por portas próprias:

```json
"OpenAI Chat Model": {
  "ai_languageModel": [[ { "node": "AI Agent", "type": "ai_languageModel", "index": 0 } ]]
}
```

Tipos: `ai_languageModel`, `ai_outputParser`, `ai_tool`. Detalhe completo em `nodes.md` seção "Sub-nodes".

## 5. Validação antes de salvar

- [ ] Todo node tem `id`, `name`, `type`, `typeVersion`, `position`, `parameters`.
- [ ] Toda chave em `connections` corresponde a um `name` em `nodes[]`.
- [ ] Todo `node: "X"` referenciado em `connections` existe em `nodes[]`.
- [ ] JSON parseável.
- [ ] Nenhum secret literal — usar `={{ $node['Credenciais'].json.X }}` ou `credentials` com `id: "REPLACE_ME"`.
- [ ] Nodes com sub-nodes AI (Agent, Chain) têm Chat Model conectado por `ai_languageModel`.

## 6. Expressões (essencial)

Qualquer string em `parameters` que comece com `=` é expression. Dentro de `{{ }}` é JavaScript.

| Variável | Uso |
|----------|-----|
| `$json` | Item atual: `{{ $json.email }}`, `{{ $json["campo com espaço"] }}` |
| `$node["Nome"]` | Output de outro node: `{{ $node["Webhook Lead"].json.email }}` |
| `$input.all()` | Array de items (modo "all") |
| `$node['Credenciais'].json.X` | Acesso ao node Credenciais (padrão da skill) |
| `$env.X` | Env var (use só se usuário explicitar — padrão é node Credenciais) |
| `$now`, `$today` | Luxon DateTime: `{{ $now.toISO() }}`, `{{ $now.toFormat("yyyy-MM-dd") }}` |
| `$workflow`, `$execution` | Metadata: `{{ $execution.id }}` |

Padrões úteis:
```
"={{ $json.email.toLowerCase().trim() }}"
"={{ $json.valor > 100 ? 'caro' : 'barato' }}"
"={{ $json.nome || 'Sem nome' }}"
"={{ $now.plus({ hours: 2 }).toISO() }}"
```

Erros comuns:
- ❌ `"{{ $json.x }}"` (falta `=`) → vira string literal
- ❌ `"= $json.x"` (falta `{{}}`) → erro
- ❌ `$node["webhook"]` quando o nome real é `Webhook Lead`
- ❌ `$json.array.0` → use `$json.array[0]`
