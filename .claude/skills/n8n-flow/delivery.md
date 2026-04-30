# Entrega (Fase 4) + Webhook gotchas

> Carregue na **Fase 4** quando for finalizar e entregar pro usuário. Inclui template de mensagem de entrega + gotchas críticos de webhook.

## Webhook gotchas

### Payload sob `$json.body`
Quando o trigger é Webhook, os dados chegam **sob `$json.body`** (não `$json` direto). Ex: `{{ $json.body.email }}`. Lembrar disso ao gerar Set/IF que consomem do webhook.

### Validação de assinatura (Stripe / GitHub / Mercado Pago / etc.)

Provedores sérios **assinam o webhook** com HMAC. Sem validar, qualquer um que descobrir a URL forja payload. **n8n não tem node nativo de validação por provider.**

**O que fazer:**

1. **Sinalize como TODO de segurança** na entrega.
2. **Adicione um node Code** logo após o Webhook como esqueleto:

```json
{
  "id": "<uuid>",
  "name": "Valida HMAC",
  "type": "n8n-nodes-base.code",
  "typeVersion": 2,
  "position": [220, 0],
  "parameters": {
    "language": "javaScript",
    "jsCode": "// PREENCHER_AQUI: implementar validação HMAC do <provider>\n// Ex Stripe: const sig = $input.first().json.headers['stripe-signature'];\n//             const secret = $node['Credenciais'].json.Stripe.webhookSecret;\n//             const timestamp = sig.split(',')[0].split('=')[1];\n//             const hash = sig.split(',')[1].split('=')[1];\n//             const payload = timestamp + '.' + JSON.stringify($input.first().json.body);\n//             const expected = require('crypto').createHmac('sha256', secret).update(payload).digest('hex');\n//             if (hash !== expected) throw new Error('Assinatura inválida');\nreturn $input.all();"
  }
}
```

3. **Adicione a credencial de webhook secret** no node Credenciais (ex: `Stripe.webhookSecret = "PREENCHER_AQUI"`).
4. **Listar como TODO** no template de entrega (próxima seção).

Não tente gerar o JS de validação completo — fica como exercício deliberado pro usuário (ele revisa segurança).

## Template de entrega — Fase 4

Use exatamente este formato. Substitua `<...>` pelos valores reais do fluxo gerado.

```
Base do fluxo "<nome>" pronta.

Arquivos gerados (ponto de partida — você completa daqui):
- n8n-flows/<nome>/briefing.md
- n8n-flows/<nome>/diagram.md
- n8n-flows/<nome>/workflow.json

Placeholders no JSON que você precisa completar:
- [ ] <node>.<campo>: <descrição>
...

Node "Credenciais" — preencha com seus valores reais:
- Credenciais.<grupo>.<campo>: <descrição do que é>
...

Credenciais OAuth nativas a configurar no n8n (Workflows > Credentials):
- <tipo>: <pra que serve>
...

TODOs de segurança (se aplicar):
- [ ] Validação HMAC do <provider> não implementada — node "Valida HMAC" tem esqueleto, você precisa completar o JS antes de produção.

Env vars (só se algum campo escapar do node Credenciais — incomum):
- <NOME>: <pra que serve>

Próximos passos:
1. Importe workflow.json no n8n
2. Configure credenciais OAuth e preencha o node Credenciais
3. Substitua os placeholders no JSON
4. Teste em modo manual (Execute Workflow)
5. Quando estiver rodando, ative

É BASE. Não saiu pronto pra produção de propósito — é pra você pensar em cada parte.

Quer revisar algo ou começar outro fluxo?
```

## Regras de preenchimento do template

- **Liste todos os placeholders reais** que ficaram no JSON (campos com `PREENCHER_AQUI`, `<DESCRIÇÃO>`, `REPLACE_ME`). Se não tem nenhum, escreva "_nenhum — todos os parâmetros foram preenchidos com base no que você descreveu_".
- **Credenciais OAuth nativas:** liste apenas tipos que aparecem no JSON (`telegramApi`, `gmailOAuth2`, `googleSheetsOAuth2Api`, `googleDriveOAuth2Api`, `notionApi`, `openAiApi`, etc.). Não invente.
- **Node Credenciais:** liste cada `<grupo>.<campo>` que adicionou (ex: `Telegram.chatId`, `OpenAI.apiKey`).
- **Env vars:** se você usou `$env.X` em algum lugar, liste. Se não, escreva "_nenhuma_".
- **Tom:** mantenha "você completa daqui", nunca "está pronto" ou "funcional".
