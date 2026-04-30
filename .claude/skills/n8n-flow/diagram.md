# Diagrama — padrões ASCII art

> Fase 2 da skill. Identifique o padrão, gere ASCII com box-drawing Unicode, mostre ao usuário, espere aprovação.

## Como escolher o padrão

Pergunta-chave: "Quantos caminhos os dados podem tomar?"

| Resposta | Padrão |
|----------|--------|
| 1 caminho linear | **Linear** |
| Filtro/desvio binário | **Linear com IF** |
| 1 fonte → vários destinos paralelos | **Fan-out** |
| Várias fontes → 1 destino | **Aggregator (Merge)** |
| 3+ caminhos por chave | **Switch** |
| Lista item-a-item | **Iteração (Split In Batches)** |
| + tratamento de erro | **+ Error branch** |

Combine livremente.

---

## Padrões

### Linear
```
                    ┌──────────────────┐
                    │     TRIGGER      │
                    └────────┬─────────┘
                             ▼
                    ┌──────────────────┐
                    │   TRANSFORMA     │
                    └────────┬─────────┘
                             ▼
                    ┌──────────────────┐
                    │     DESTINO      │
                    └──────────────────┘
```

### Linear com IF
```
                    ┌──────────────────┐
                    │     TRIGGER      │
                    └────────┬─────────┘
                             ▼
                    ┌──────────────────┐
                    │   IF — condição  │
                    └────┬─────────┬───┘
                       true     false
                         ▼         ▼
                ┌──────────┐   ┌──────────┐
                │ CAMINHO A│   │ CAMINHO B│
                └──────────┘   └──────────┘
```
**JSON:** IF tem `main[0]` (true) e `main[1]` (false).

### Fan-out
```
                    ┌──────────────────┐
                    │     PROCESSA     │
                    └────────┬─────────┘
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
         ┌─────────┐    ┌─────────┐    ┌─────────┐
         │DESTINO 1│    │DESTINO 2│    │DESTINO 3│
         └─────────┘    └─────────┘    └─────────┘
```
**JSON:** array interno de `connections.<src>.main[0]` com múltiplos objetos.

### Aggregator (Merge)
```
         ┌──────────┐                ┌──────────┐
         │ ORIGEM A │                │ ORIGEM B │
         └─────┬────┘                └─────┬────┘
               └──────────────┬────────────┘
                              ▼
                    ┌──────────────────┐
                    │      MERGE       │
                    └────────┬─────────┘
                             ▼
                    ┌──────────────────┐
                    │     DESTINO      │
                    └──────────────────┘
```
**JSON:** cada origem aponta pro Merge com `index` distinto (0, 1, 2...).

### Switch
```
                    ┌──────────────────┐
                    │  SWITCH (chave)  │
                    └──┬─────┬─────┬───┘
                       A     B    fallback
                       ▼     ▼     ▼
                   ┌─────┐ ┌─────┐ ┌─────────┐
                   │  A  │ │  B  │ │ DEFAULT │
                   └─────┘ └─────┘ └─────────┘
```

### Iteração (Split In Batches)
```
              ┌─────────────────────────┐
              │   SPLIT IN BATCHES      │◄────┐
              └────┬───────────────┬────┘     │
                  done            each       loop
                   ▼               ▼          │
            ┌──────────┐     ┌──────────┐    │
            │ FINALIZA │     │ PROCESSA │────┘
            └──────────┘     │  ITEM    │
                             └──────────┘
```
2 saídas: `main[0]` (done, fires uma vez) e `main[1]` (each, loop).

### Error branch
```
                  ┌──────────────────────┐
                  │    HTTP REQUEST      │
                  │ continueOnFail: true │
                  └──────────┬───────────┘
                             ▼
                    ┌──────────────────┐
                    │  IF $json.error  │
                    └────┬─────────┬───┘
                       false     true
                         ▼         ▼
                ┌──────────┐   ┌──────────┐
                │ CONTINUA │   │ NOTIFICA │
                └──────────┘   └──────────┘
```

---

## Convenções

- **Box drawing Unicode**: `┌─┐ │ └─┘ ├ ┤ ┬ ┴ ┼ ▼ ◄`. Não usar ASCII puro `+ - |`.
- **Box width**: 18-30 chars. Não precisa ser pixel-perfeito.
- **Nomes em PT-BR**, curtos, descritivos.
- **Detalhe dentro do box**: cron, URL, parameter chave (1-3 linhas extras).
- **Fluxo grande (5+ blocos)**: agrupar em **FASES** com header `┌── FASE N ──┐ ... └────┘`.

## Template de saída — `n8n-flows/<nome>/diagram.md`

````markdown
# Diagrama — <nome>

> Gerado pela skill n8n-flow em <data>

## Visão geral
<1 frase>

## Fluxograma

```
════════════════════════════════════════════════════════════════════════════════
 WORKFLOW n8n — <NOME EM CAIXA ALTA>
 Arquitetura — <N> Fases
════════════════════════════════════════════════════════════════════════════════

<ASCII art aqui, agrupado em fases se médio/grande>

════════════════════════════════════════════════════════════════════════════════
 LEGENDA: ▼ fluxo  │ conexão  ◄─ referência lateral
════════════════════════════════════════════════════════════════════════════════
```

## Legenda dos blocos
| Bloco | Node n8n |
|-------|----------|

## Padrão usado
<linear | IF | fan-out | aggregator | switch | iteração | error branch>
````

**Mostre o ASCII ao usuário** e pergunte: "Esse desenho representa o que você quer?". Não avance sem confirmação explícita.
