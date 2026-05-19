---
tags: [aprendizado, bugs, tecnico, producao]
criado: 2026-05-19
atualizado: 2026-05-19
projeto: bianco
---

# Bugs e Soluções

> Registro de bugs encontrados em produção e as soluções aplicadas. Serve como referência para novos projetos.

## Bug 1 — Mensagens Duplicadas

| Campo | Detalhe |
|-------|---------|
| **Projeto** | Bianco |
| **Detectado em** | Abr/2026 |
| **Severidade** | Alta |
| **Status** | Resolvido |

### Descrição
Quando o lead enviava duas mensagens em sequência rápida (ex: "Oi" e logo depois "Tenho interesse no lote"), o N8N disparava dois fluxos em paralelo. Resultado: o agente enviava duas respostas diferentes, muitas vezes incoerentes entre si.

### Causa Raiz
Ausência de controle de concorrência no fluxo N8N. Cada mensagem recebida disparava o fluxo imediatamente.

### Solução
**Debounce Redis de 30 segundos:**
1. Ao receber uma mensagem, criar/atualizar chave Redis: `debounce:{{ numero }}` com TTL de 30s
2. Aguardar expiração do TTL antes de processar
3. Se nova mensagem chegar durante os 30s: atualizar o TTL (reiniciar o contador) e concatenar conteúdo
4. Após 30s sem novas mensagens: processar a mensagem (ou última versão concatenada)

**Resultado:** Zero duplicatas em produção após a correção.

---

## Bug 2 — Eco de Quoted Messages

| Campo | Detalhe |
|-------|---------|
| **Projeto** | Bianco |
| **Detectado em** | Abr/2026 |
| **Severidade** | Média |
| **Status** | Resolvido |

### Descrição
Quando o lead citava uma mensagem anterior no WhatsApp (funcionalidade de "responder mensagem"), o payload da Evolution API incluía o conteúdo da mensagem citada em `contextInfo.quotedMessage`. O Claude recebia esse conteúdo e às vezes o repetia ou se confundia com nova informação.

**Exemplo do problema:**
> Lead cita: "Os lotes têm 360m²?"
> Lead digita: "Sim, esse tamanho me interessa"
> Claude lê: conteúdo citado + nova mensagem → responde sobre 360m² mesmo que o lead tenha confirmado outra coisa

### Causa Raiz
O nó "Dados" do N8N passava o payload completo da EVO para o agente, incluindo `contextInfo.quotedMessage`.

### Solução
Filtro no nó "Dados": remover o campo `contextInfo.quotedMessage` do payload antes de passar qualquer dado para o agente.

```javascript
// No nó Dados do N8N (código JavaScript)
const payload = $json;
if (payload.data?.message?.contextInfo?.quotedMessage) {
  delete payload.data.message.contextInfo.quotedMessage;
}
return payload;
```

**Resultado:** Agente processa apenas a mensagem nova, sem ruído do conteúdo citado.

---

## Bug 3 — Mídias Enviadas Repetidamente

| Campo | Detalhe |
|-------|---------|
| **Projeto** | Bianco |
| **Detectado em** | Abr/2026 |
| **Severidade** | Média |
| **Status** | Resolvido |

### Descrição
O agente enviava a mesma foto, vídeo ou áudio múltiplas vezes ao longo da conversa, sempre que a situação parecia propícia. Ex: enviava a foto do centro de Orleans na primeira vez que o lead mencionava não conhecer a cidade, mas também enviava nas mensagens 10, 15, 20...

### Causa Raiz
O agente (Claude) não tinha memória de quais mídias já havia enviado além das últimas 20 mensagens da janela de contexto. Em conversas longas, "esquecia" que já havia enviado.

### Solução
Campo `midias_enviadas` do tipo `jsonb` na tabela `dados_cliente_bianco` no Supabase:

```json
{
  "video": false,
  "foto_centro": false,
  "foto_mapa": false,
  "audio_boas_vindas": false
}
```

**Fluxo:**
1. Ao iniciar o atendimento: carregar `midias_enviadas` do Supabase e incluir no System Message
2. Antes de usar uma tool de mídia: verificar se já foi enviada
3. Após enviar: atualizar o campo no Supabase (`UPDATE dados_cliente_bianco SET midias_enviadas = ?`)

**Prompt (trecho):** "Verifique o campo `midias_enviadas` antes de enviar qualquer mídia. Nunca envie a mesma mídia duas vezes."

**Resultado:** Zero repetições de mídia após a correção.

---

## Padrão de Registro

Ao encontrar um novo bug em produção, registrar aqui com:
1. Projeto e data
2. Severidade (Alta / Média / Baixa)
3. Descrição do comportamento observado
4. Causa raiz identificada
5. Solução implementada
6. Resultado após correção

## Links Relacionados

- [[Aprendizados Bianco]]
- [[Arquitetura N8N - Fluxo Bianco]]
- [[Bianco - Overview]]
- [[Historico de mudancas]]
