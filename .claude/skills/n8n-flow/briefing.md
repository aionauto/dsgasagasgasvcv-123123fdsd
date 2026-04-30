# Briefing — perguntas adaptativas

> Fase 1 da skill. Perguntas em ordem, uma por mensagem. Pule blocos que não se aplicam.

## Princípios
- Uma pergunta por mensagem.
- Múltipla escolha quando possível.
- Pare quando tiver o suficiente. Não force perguntas inúteis.
- Confirme suposições explicitamente.
- Não ensine conceitos durante o briefing — registra e segue.

---

## Bloco 0 — Identificação

1. **Nome do fluxo** — slug em kebab-case (ex: `lead-qualifica-crm`).
2. **Objetivo em 1-2 frases** — "O que esse fluxo precisa fazer?"

A partir da resposta, **identifique o trigger**:

| Pista | Trigger |
|-------|---------|
| "quando alguém X", "ao receber" | webhook |
| "todo dia X", "a cada N min" | schedule |
| "quando chegar e-mail/mensagem" | trigger de integração |
| "quando eu rodar", "manual" | manual |
| Não consegue inferir | pergunte multiple choice (a/b/c/d) |

Confirme: "Beleza, **<tipo>**. Vamos detalhar."

Se o usuário descreveu **macroetapas** ("primeiro X, depois Y, depois Z"), peça pra ele listar como fases numeradas e faça o briefing **por fase**, não pro fluxo todo de uma vez.

---

## Bloco 1 — Detalhes do trigger

### Webhook
- Quem chama? (formulário, sistema externo, app)
- Método? (default POST)
- Formato? (default JSON)
- Campos obrigatórios na payload?
- Modo de resposta? (200 OK rápido / dados processados / customizado)

### Schedule
- Frequência (linguagem natural ok: "todo dia 8h", "a cada 15 min")
- Restrição de dias? (úteis / específicos)

### Trigger de integração
- Qual integração?
- Que evento?
- Algum filtro? (remetente, palavra-chave)

### Manual
- Pra teste ou pra rodar de tempos em tempos manualmente?
- Já tem os dados ou puxa de algum lugar?

---

## Bloco 2 — Processamento

Em mensagens separadas:

1. "Que transformações os dados precisam sofrer?" (extrair, formatar, calcular, juntar, validar)
2. "Algum cenário em que o fluxo deve PULAR ou PARAR?" → indica IF/Switch
3. "Precisa chamar API externa?" (separado do destino) → liste cada chamada
4. "Precisa iterar sobre lista?" → indica Split In Batches

---

## Bloco 3 — Destino

1. "Onde os dados vão parar?" (banco / planilha / e-mail / Telegram / API / responder webhook / combinação)
2. Pra cada destino: "Que campos exatamente, em que formato?"

---

## Bloco 4 — Erro

"Se algo falhar, o que deve acontecer?" (parar / notificar / retry / fallback)

---

## Bloco 5 — Credenciais (você identifica, não pergunta)

**Não pergunte ao usuário** "quais credenciais você tem". A esta altura, você já sabe quais o fluxo precisa pelos destinos/integrações que apareceram nos Blocos 2-3.

**Identifique e liste pra ele**, agrupadas por integração, no formato que vai virar o node Credenciais:

```
Pelo que você descreveu, o fluxo vai precisar destas credenciais:

- Telegram: chatId, token (bot do BotFather)
- Google Sheets: documentId (do URL da planilha)
- OpenAI: apiKey, model

Mais 1 credencial OAuth a configurar no próprio n8n:
- Google Sheets OAuth (em Workflows > Credentials)

Pode prosseguir?
```

**Quando usuário mencionar integração que você NÃO conhece bem** (ex: "envio por WhatsApp", "API do MeuFinanceiro", "Pix via Banco X"):

- **Não afirme** uma única opção.
- **Invoque o sub-agent `api-researcher`** — ele pesquisa e retorna 2-3 APIs HTTP consumíveis via n8n.
- Sugira apenas serviços com **endpoint HTTP/REST público** (consumíveis via HTTP Request node ou integration node nativo). Se a única forma é CLI/lib local, avise que não é viável direto em n8n e sugira camada intermediária (Cloud Function expondo HTTP) ou troca de abordagem.
- Exemplo:
  > "Pra WhatsApp tem 3 APIs HTTP comuns — escolhe um:
  > - [Evolution API](https://doc.evolution-api.com/) — REST de instância self-hosted
  > - [WhatsApp Business Cloud API](https://developers.facebook.com/docs/whatsapp/cloud-api) — oficial Meta, exige aprovação
  > - [Twilio WhatsApp](https://www.twilio.com/docs/whatsapp) — gateway pago, simples"
- Usuário escolhe; aí você adiciona no node Credenciais.

**Princípio:** você é consultivo nas decisões técnicas. Usuário é dono da escolha.

---

## Bloco 6 — Padrões dinâmicos (loop / branches / callback)

A esta altura, identifique pelo briefing se o fluxo precisa de algum desses padrões. **Não pergunte volume** — pergunte estrutura:

| Padrão | Quando aplicar | Sinais nas respostas anteriores |
|--------|----------------|--------------------------------|
| **Loop (Split In Batches)** | Processar lista item-a-item | "pra cada", "vou ter vários", "lista de X" |
| **IF / Switch** | Caminhos condicionais | "se for Y, faz X; se for Z, faz W" |
| **Callback / Wait + Poll** | Esperar resposta de API que demora | "API que renderiza vídeo", "job assíncrono", "polling de status" |
| **Retry com fallback** | API instável, tem alternativa | "se falhar, manda por outro caminho" |

**Confirme com usuário** antes de seguir:

```
Pelo que descreveu, vou montar com:
- [loop nos itens da lista X]
- [IF que separa A de B]
- [callback aguardando job da API Z terminar]

Faz sentido? Falta algum padrão?
```

Se identificar **fluxo grande com múltiplas fases** (5+ blocos macro), considere agrupar em FASES no diagrama (ver `diagram.md`).

---

## Template de saída — `n8n-flows/<nome>/briefing.md`

```markdown
# Briefing — <nome do fluxo>

> Gerado pela skill n8n-flow em <data>

## Objetivo
<1-2 frases>

## Trigger
- **Tipo:** <webhook | schedule | manual | integração-X>
- **Detalhes:** <campos relevantes>

## Inputs
| Campo | Tipo | Origem | Obrigatório |
|-------|------|--------|-------------|

## Processamento
1. <ação>
2. ...

## Destino
| Onde | Campos | Formato |
|------|--------|---------|

## Tratamento de erro
<estratégia>

## Credenciais
- <tipo> — <pra que serve>

## Variáveis de ambiente
- `NOME_VAR` — <descrição>

## Volume estimado
<execuções/dia>
```
