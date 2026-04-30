# Catálogo de nodes — typeVersions e parameters

> Carregue na **Fase 3**, junto com `json.md`. typeVersions são as confirmadas em n8n self-hosted recente (2024+), extraídas de templates reais. **Não invente type/typeVersion.** Se um node não está aqui, invoque o sub-agent `n8n-docs-researcher`.

## Triggers

**Webhook** — `n8n-nodes-base.webhook` v2
```json
{ "httpMethod": "POST", "path": "<slug>", "responseMode": "onReceived", "options": {} }
```
`responseMode`: `onReceived` (200 rápido), `lastNode` (responde com output do último), `responseNode` (com node Respond to Webhook).

**Schedule** — `n8n-nodes-base.scheduleTrigger` v1.2
```json
{ "rule": { "interval": [{ "field": "cronExpression", "expression": "0 8 * * *" }] } }
```
Outras `field`: `seconds`, `minutes`, `hours`, `days`. Cron mapping: "todo dia 8h" → `0 8 * * *`, "a cada 15 min" → `*/15 * * * *`, "dias úteis 9h" → `0 9 * * 1-5`.

**Manual** — `n8n-nodes-base.manualTrigger` v1, parameters: `{}`.

**Form Trigger** — `n8n-nodes-base.formTrigger` v2
```json
{
  "path": "<slug>",
  "formTitle": "Título do formulário",
  "formDescription": "O que o usuário vai preencher",
  "formFields": { "values": [
    { "fieldLabel": "Email", "fieldType": "email", "requiredField": true },
    { "fieldLabel": "Tópico", "requiredField": true },
    { "fieldLabel": "Quantidade", "fieldType": "dropdown", "fieldOptions": { "values": [
      { "option": "1" }, { "option": "2" }, { "option": "3" }
    ]}, "requiredField": true }
  ]},
  "responseMode": "onReceived",
  "options": {}
}
```
Tipos de `fieldType`: `text` (default), `email`, `number`, `textarea`, `dropdown`, `date`. `responseMode` igual ao Webhook (`onReceived` / `lastNode` / `responseNode`). Útil quando usuário quer "formulário público" sem precisar criar UI.

## Transformação

**Set (Edit Fields)** — `n8n-nodes-base.set` v3.4
```json
{
  "assignments": { "assignments": [
    { "id": "<uuid>", "name": "campo", "value": "={{ $json.x }}", "type": "string" }
  ]},
  "options": {}
}
```
Tipos: `string`, `number`, `boolean`, `array`, `object`. Para `object`, usar `"value": "={ \"k\": \"v\" }"`.

**IF** — `n8n-nodes-base.if` v2.2
```json
{
  "conditions": {
    "options": { "caseSensitive": true, "typeValidation": "strict" },
    "conditions": [{
      "leftValue": "={{ $json.valor }}",
      "rightValue": 100,
      "operator": { "type": "number", "operation": "gt" }
    }],
    "combinator": "and"
  }
}
```
Operadores: `equals`, `notEquals`, `gt`, `gte`, `lt`, `lte`, `contains`, `startsWith`, `endsWith`, `isEmpty`, `isNotEmpty`.

**Switch** — `n8n-nodes-base.switch` v3.2 (modo `rules`).

**Code** — `n8n-nodes-base.code` v2 (use só quando node nativo não basta).

**Merge** — `n8n-nodes-base.merge` v3.1.

**Aggregate** — `n8n-nodes-base.aggregate` v1
```json
{ "fieldsToAggregate": { "fieldToAggregate": [{ "fieldToAggregate": "campo" }] }, "options": {} }
```

**Split In Batches** — `n8n-nodes-base.splitInBatches` v3
```json
{ "batchSize": 10, "options": {} }
```

**Split Out** — `n8n-nodes-base.splitOut` v1
```json
{ "fieldToSplitOut": "items", "options": {} }
```
Quebra um array em items individuais.

**Wait** — `n8n-nodes-base.wait` v1.1.

## I/O

**HTTP Request** — `n8n-nodes-base.httpRequest` v4.2
```json
{
  "method": "GET",
  "url": "https://api.exemplo.com/endpoint",
  "sendQuery": true,
  "queryParameters": { "parameters": [{ "name": "id", "value": "={{ $json.id }}" }] },
  "options": {}
}
```
POST com JSON: troca `sendQuery` por `sendBody: true`, `contentType: "json"`, `specifyBody: "json"`, `jsonBody: "=<JSON com expressões>"`.
Auth: `authentication: "genericCredentialType"`, `genericAuthType: "httpHeaderAuth"` (ou `httpBasicAuth`).
Retry/error: `options.retry.enabled: true, maxTries: 3, waitBetweenTries: 2000`. `options.continueOnFail: true` pra error branch.

**Respond to Webhook** — `n8n-nodes-base.respondToWebhook` v1.1.

**Read/Write File** — `n8n-nodes-base.readWriteFile` v1
```json
{ "operation": "write", "fileName": "={{ $node['Credenciais'].json.Output.dir }}/arquivo.txt", "options": {} }
```
Operações: `write`, `read`. Útil pra salvar áudio/imagem retornado de API.

**Edit Image** — `n8n-nodes-base.editImage` v1
```json
{
  "operation": "resize",
  "width": "={{ $json.size.width > 1200 ? 1200 : $json.size.width }}",
  "height": "={{ $json.size.height > 630 ? 630 : $json.size.height }}",
  "resizeOption": "onlyIfLarger",
  "options": { "format": "webp" }
}
```
Operações: `information` (lê dimensões/formato — saída em `$json.size.width/height/format`), `resize`, `crop`, `rotate`, `composite`, `text` (sobrepor texto). `resizeOption`: `onlyIfLarger`, `onlyIfSmaller`, `ignoreAspectRatio`, `maximumArea`, `minimumArea`. Padrão recorrente: `HTTP Request (baixa imagem) → Edit Image (information) → Edit Image (resize) → upload`.

**Execute Command** — `n8n-nodes-base.executeCommand` v1
```json
{ "command": "ffmpeg -i input.mp4 ..." }
```
**Aviso:** roda comando shell no servidor. Use só se usuário controla o n8n. Risco de segurança.

**Sticky Note** — `n8n-nodes-base.stickyNote` v1 (não entra em connections, só documenta).

## Integrações comuns

**Telegram** — `n8n-nodes-base.telegram` v1.2
```json
{ "operation": "sendMessage", "chatId": "={{ $node['Credenciais'].json.Telegram.chatId }}", "text": "={{ $json.x }}", "additionalFields": {} }
```
Credentials: `telegramApi` (token via Credentials nativos do n8n).

**Gmail** — `n8n-nodes-base.gmail` v2.1
```json
{ "operation": "send", "to": "={{ $json.email }}", "subject": "...", "message": "...", "options": {} }
```
Credentials: `gmailOAuth2`.

**Google Sheets** — `n8n-nodes-base.googleSheets` v4.6
```json
{
  "operation": "append",
  "documentId": { "__rl": true, "value": "={{ $node['Credenciais'].json.Sheets.documentId }}", "mode": "id" },
  "sheetName": { "__rl": true, "value": "Sheet1", "mode": "name" },
  "columns": { "mappingMode": "autoMapInputData", "value": {} },
  "options": {}
}
```
Credentials: `googleSheetsOAuth2Api`.

**Google Drive** — `n8n-nodes-base.googleDrive` v3
```json
{
  "name": "=arquivo.mp4",
  "driveId": { "__rl": true, "value": "My Drive", "mode": "list" },
  "folderId": { "__rl": true, "value": "={{ $node['Credenciais'].json.Drive.folderId }}", "mode": "id" },
  "options": {}
}
```
Outras `operation`: `download`, `share`, `createFolder`. Credentials: `googleDriveOAuth2Api`.

**Notion** — `n8n-nodes-base.notion` v2
```json
{
  "resource": "databasePage",
  "operation": "create",
  "databaseId": { "__rl": true, "value": "={{ $node['Credenciais'].json.Notion.databaseId }}", "mode": "id" },
  "propertiesUi": {
    "propertyValues": [
      { "key": "PREENCHER_NOME_DA_PROP|email", "emailValue": "={{ $json.email }}" },
      { "key": "PREENCHER_NOME_DA_PROP|rich_text", "textContent": "={{ $json.x }}" },
      { "key": "PREENCHER_NOME_DA_PROP|number", "numberValue": "={{ $json.valor }}" },
      { "key": "PREENCHER_NOME_DA_PROP|date", "date": "={{ $now.toISO() }}" },
      { "key": "PREENCHER_NOME_DA_PROP|select", "selectValue": "={{ $json.status }}" }
    ]
  }
}
```
Credentials: `notionApi`. **Atenção:** `key` segue formato `<NomeExatoDaProp>|<tipo>` — case-sensitive. Tipos: `email`, `rich_text`, `number`, `date`, `select`, `multi_select`, `checkbox`, `url`, `phone_number`.

**WordPress** — `n8n-nodes-base.wordpress` v1
```json
{
  "title": "={{ $json.titulo }}",
  "additionalFields": {
    "content": "={{ $json.conteudoHtml }}",
    "status": "draft",
    "categories": [],
    "tags": []
  }
}
```
`status`: `draft`, `publish`, `pending`, `private`. Credentials: `wordpressApi` (URL do site + usuário + application password). Útil pra publicar artigos gerados por AI.

**Postgres** — `n8n-nodes-base.postgres` v2.5.

## AI / LangChain

> **Atenção crítica:** AI Agent, Chain LLM, Output Parser e Chat Models se conectam por **portas especiais** (`ai_languageModel`, `ai_outputParser`, `ai_tool`), **NÃO** por `main`. Ver seção "Sub-nodes (conexões especiais)" no fim deste arquivo.

**AI Agent** — `@n8n/n8n-nodes-langchain.agent` v1.9
```json
{
  "promptType": "define",
  "text": "=Sua instrução aqui usando {{ $json.algo }}",
  "options": {}
}
```
Precisa de:
- 1 Chat Model conectado por `ai_languageModel` (obrigatório)
- 0+ Output Parsers por `ai_outputParser` (opcional)
- 0+ Tools por `ai_tool` (opcional, ferramentas que o agente pode chamar)

**Chain LLM** — `@n8n/n8n-nodes-langchain.chainLlm` v1.6
```json
{
  "promptType": "define",
  "text": "=Prompt aqui",
  "hasOutputParser": true,
  "messages": { "messageValues": [{ "message": "={{ $json.contexto }}", "type": "system" }] }
}
```
Mais simples que AI Agent — sem tools, só prompt + parser opcional. Use quando usuário só quer "manda esse texto pro GPT e me devolve estruturado".

**Chat Model OpenAI** — `@n8n/n8n-nodes-langchain.lmChatOpenAi` v1.2
```json
{
  "model": { "__rl": true, "value": "gpt-4o-mini", "mode": "list" },
  "options": {}
}
```
Credentials: `openAiApi`. Sub-node: conecta a Agent/Chain por `ai_languageModel`.

**Output Parser Structured** — `@n8n/n8n-nodes-langchain.outputParserStructured` v1.2
```json
{
  "jsonSchemaExample": "{\n  \"titulo\": \"exemplo\",\n  \"tags\": [\"a\", \"b\"]\n}"
}
```
Define o schema esperado via exemplo JSON. Sub-node: conecta a Agent/Chain por `ai_outputParser`.

**Output Parser Auto-fixing** — `@n8n/n8n-nodes-langchain.outputParserAutofixing` v1
```json
{ "options": {} }
```
Wrapper que corrige saídas mal-formatadas. Recebe um Structured Parser por `ai_outputParser` e expõe pro Agent/Chain por `ai_outputParser`. Padrão: `Structured → Autofixing → Agent`.

**Tool Wikipedia** — `@n8n/n8n-nodes-langchain.toolWikipedia` v1
```json
{}
```
Sub-node: conecta a Agent por `ai_tool`. Sem parameters — agente decide quando consultar Wikipedia. Outras tools comuns do mesmo formato: `toolCalculator`, `toolSerpApi` (busca Google), `toolWolframAlpha`, `toolHttpRequest` (chama qualquer API HTTP como tool customizada), `toolWorkflow` (chama outro workflow do n8n), `toolCode`, `toolVectorStoreQa` (RAG). Para parameters/typeVersion específicos de cada uma, invoque `n8n-docs-researcher`.

**OpenAI (geral — image, audio, transcribe)** — `@n8n/n8n-nodes-langchain.openAi` v1.8
```json
{
  "resource": "image",
  "operation": "generate",
  "modelId": { "__rl": true, "value": "dall-e-3", "mode": "list" },
  "prompt": "={{ $json.prompt }}",
  "options": {}
}
```
Outras `resource`: `text` (chat), `audio` (TTS / STT), `image` (DALL-E). Credentials: `openAiApi`.

## Sub-nodes (conexões especiais não-`main`)

Sub-nodes do AI/LangChain ligam-se por portas com nomes próprios em `connections`. Exemplo:

```json
"OpenAI Chat Model": {
  "ai_languageModel": [[
    { "node": "DefinePadraoTitulos", "type": "ai_languageModel", "index": 0 }
  ]]
}
```

| Tipo de conexão | Quem conecta | Em quem | Quando |
|-----------------|--------------|---------|--------|
| `ai_languageModel` | Chat Model (`lmChatOpenAi`, etc.) | Agent / Chain LLM / OutputParserAutofixing | Sempre que tem AI Agent ou Chain. |
| `ai_outputParser` | OutputParser (Structured ou Autofixing) | Agent / Chain LLM | Quando quer saída estruturada. |
| `ai_tool` | Tool node (HTTP Request as Tool, Code as Tool, etc.) | Agent | Quando agente precisa chamar funções externas. |

**Padrão recorrente "agent com saída estruturada":**
```
[Structured Parser] --ai_outputParser--> [Autofixing Parser] --ai_outputParser--> [Agent / Chain]
[Chat Model OpenAI] --ai_languageModel--> [Agent / Chain]
[Trigger] --main--> [Agent / Chain] --main--> [próximo node]
```

**Padrão "agent com tool externa":**
```json
"Wikipedia": {
  "ai_tool": [[
    { "node": "AI Agent", "type": "ai_tool", "index": 0 }
  ]]
}
```
No canvas: tool fica abaixo do Agent (mesmo y dos outros sub-nodes). Pode ter múltiplas tools no mesmo Agent — cada uma adiciona um item no array de `ai_tool`.

**Posição no canvas:** sub-nodes ficam **abaixo** do agent/chain (ex: y=240 quando o agent está em y=0). Isso ajuda visualmente — fluxo principal horizontal, sub-nodes verticais.

**Onde fica a saída do Agent / Chain LLM:** o output estruturado vem em `$json.output` (não `$json` raiz). Pra acessar campos do schema definido no Output Parser:
```
{{ $json.output.titulos }}
{{ $json.output.titulos[0] }}
```
Se o usuário usa Split Out depois pra dividir um array do schema, o `fieldToSplitOut` é `output.<nome_campo>` (ex: `output.titulos`).

## Quando o node certo não está aqui

Invoque o sub-agent `n8n-docs-researcher` com pergunta específica (ex: "qual a typeVersion atual e parameters do node `n8n-nodes-base.crypto`?"). Não invente.

Se o usuário usa node de pacote community (não-base, não-langchain), peça pra ele rodar um workflow simples com aquele node, exportar e colar o JSON em `n8n-flows/<nome>/reference-nodes/<nome>.json`. Use como base.
