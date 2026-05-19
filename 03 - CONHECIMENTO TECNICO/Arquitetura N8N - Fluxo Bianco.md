---
tags: [tecnico, n8n, arquitetura, bianco]
criado: 2026-05-19
atualizado: 2026-05-19
projeto: bianco
---

# Arquitetura N8N — Fluxo Bianco

> Documentação técnica do fluxo N8N do projeto Bianco. Serve como referência para novos projetos.

## Diagrama do Fluxo Principal

```
Webhook EVO
    ↓
Nó: Dados
    ↓ (filtros: remove quoted messages, normaliza telefone)
Buscar Cliente (Supabase)
    ↓ (SELECT * FROM dados_cliente_bianco WHERE telefone = ?)
Redis Debounce (30s)
    ↓ (aguarda 30s; se nova msg chegar, reinicia contador)
Agente RAG (Claude)
    ↓ (busca no .xlsx via ferramenta)
Supervisor Claude
    ↓
[Decision: áudio ou texto?]
    ↓                    ↓
Sub-fluxo Áudio     Resposta Texto
(ElevenLabs)        (direto EVO)
    ↓
Resposta Áudio (EVO)
```

## Nós Detalhados

### 1. Webhook EVO
- Recebe mensagens do WhatsApp via Evolution API
- Payload contém: número, mensagem, tipo (texto/áudio/imagem), contextInfo

### 2. Nó: Dados
**Função:** Pré-processamento antes de qualquer lógica.

Operações realizadas:
- Remove `contextInfo.quotedMessage` (evita eco de mensagens citadas)
- Normaliza formato do número de telefone
- Identifica tipo de mensagem (texto, áudio, imagem)
- Para áudios: transcreve via Whisper antes de passar ao agente

### 3. Buscar Cliente (Supabase)
```sql
SELECT * FROM dados_cliente_bianco
WHERE telefone = '{{ numero_normalizado }}'
LIMIT 1
```

Se lead não existe: cria registro com `status_lead = 'novo'`.

Campos recuperados:
- `nome`, `status_lead`, `midias_enviadas`, `renda`, `interesse`

### 4. Redis Debounce
- Chave: `debounce:{{ numero }}`
- TTL: 30 segundos
- Se chave existir: atualiza TTL (reinicia contador)
- Se chave não existir: cria e aguarda expiração para processar

### 5. Agente RAG (Claude)
- Recebe: mensagem do lead + contexto do Supabase
- Ferramenta: busca em `rag_bianco_v36_atualizado.xlsx`
- Retorna: resposta base (pode ser refinada pelo Supervisor)

### 6. Supervisor (Claude)
- Recebe resposta do Agente RAG
- Tem acesso a todas as tools (Calculator, Agendamento, Mídias, AUDIO, thinking)
- Decide se a resposta está completa ou precisa de ferramenta adicional
- Controla o tom, a etapa da conversa e o próximo passo

**Tools disponíveis:**

| Tool | Trigger | O que faz |
|------|---------|-----------|
| `Calculator` | Cálculos de valor | Retorna parcelas, entrada, saldo |
| `Agendamento` | Visita confirmada | Cria evento no Google Calendar |
| `VIDEO` | Primeira apresentação | Envia link do vídeo do empreendimento |
| `foto CENTRO` | Lead diz que não conhece Orleans | Envia foto do centro da cidade |
| `foto MAPA` | Lead pergunta localização | Envia mapa do empreendimento |
| `AUDIO` | Lead mandou áudio / momento emocional | Gera áudio via ElevenLabs |
| `thinking` | Situações complexas | Raciocínio interno antes de responder |

### 7. Sub-fluxo Áudio (ElevenLabs)
- Ativado quando Supervisor usa tool `AUDIO`
- Texto → ElevenLabs API → arquivo .mp3
- Envia áudio via Evolution API (WhatsApp)

## Banco de Dados (Supabase)

### Tabela: `dados_cliente_bianco`

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `id` | uuid | PK |
| `telefone` | text | Número normalizado (chave de negócio) |
| `nome` | text | Nome do lead |
| `status_lead` | text | Ciclo de vida (ver [[Bianco - Overview]]) |
| `midias_enviadas` | jsonb | `{"video": true, "foto_centro": false, ...}` |
| `renda` | text | Faixa de renda declarada |
| `interesse` | text | Tipo de lote, metragem preferida |
| `criado_em` | timestamp | Primeiro contato |
| `atualizado_em` | timestamp | Última mensagem |

### Tabela: `chats_bianco`

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `id` | uuid | PK |
| `session_id` | text | `numero-v2` (ex: `5548999887766-v2`) |
| `role` | text | `user` ou `assistant` |
| `content` | text | Conteúdo da mensagem |
| `criado_em` | timestamp | Timestamp da mensagem |

**Janela de memória:** 20 mensagens mais recentes (filtradas por `session_id` + ORDER BY `criado_em` DESC LIMIT 20).

## Pontos de Atenção

> [!warning] Execuções Paralelas
> Sem o debounce Redis, duas mensagens enviadas em sequência rápida disparam dois fluxos simultâneos. O resultado são duas respostas diferentes para a mesma conversa. O debounce de 30s resolve isso.

> [!warning] Quoted Messages
> O WhatsApp inclui a mensagem citada no payload. Sem o filtro no nó Dados, o Claude vê o conteúdo da mensagem citada e pode repetir ou confundir com nova informação.

## Links Relacionados

- [[Bianco - Overview]]
- [[Stack Tecnica]]
- [[Prompting - Guias e padroes]]
- [[Bugs e solucoes]]
