---
tags: [projeto/bianco, overview, producao]
criado: 2026-05-19
atualizado: 2026-05-19
projeto: bianco
---

# CorreBot Bianco — Overview

> Agente de IA para o Loteamento Bianco (Orleans/SC). Em produção ativa desde Abril 2026.

## Dados do Projeto

| Campo | Valor |
|-------|-------|
| **Cliente** | Construtora Cavaler |
| **Contato** | Jean de Cesaro Cavaler |
| **Sede do cliente** | Criciúma/SC |
| **Empreendimento** | Loteamento Bianco |
| **Cidade do lote** | Orleans/SC |
| **Persona do agente** | Diogo |
| **Corretor** | Miguel |
| **Status** | Produção ativa |
| **RAG atual** | v36 (`rag_bianco_v36_atualizado.xlsx`) |
| **Prompt atual** | v2 (`prompt_nicolas_v2.txt`) |

## Arquitetura do Fluxo

```
Webhook EVO → Dados → Buscar Cliente (Supabase) → Agente RAG → Supervisor (Claude) → Resposta
                                                                        ↓
                                                 Sub-fluxo áudio (ElevenLabs) ou texto direto
```

### Tools do Supervisor (Claude)

| Tool | Função |
|------|--------|
| `Calculator` | Cálculos de parcela, entrada, saldo |
| `Agendamento` | Integração Google Calendar — marca visitas |
| `VIDEO` | Envia vídeo do empreendimento |
| `foto CENTRO` | Envia foto do centro de Orleans |
| `foto MAPA` | Envia foto do mapa/localização |
| `AUDIO` | Gera e envia áudio via ElevenLabs |
| `thinking` | Raciocínio interno antes de responder |

### Banco de Dados (Supabase)

| Tabela | Conteúdo |
|--------|----------|
| `dados_cliente_bianco` | Perfil do lead (nome, telefone, renda, status, mídias enviadas) |
| `chats_bianco` | Histórico de conversa (session_id = numero-v2, janela de 20 msgs) |

**Campos especiais:**
- `status_lead` — ciclo de vida do lead (ver abaixo)
- `midias_enviadas` — controle de quais mídias já foram enviadas (evita repetição)

## Ciclo de Vida do Lead

| Status | Significado |
|--------|-------------|
| `novo` | Acabou de entrar |
| `em_atendimento` | Conversa ativa |
| `aguardando_retorno` | Lead pediu para falar depois |
| `agendamento_pendente` | Nicolas coletou preferência, aguardando Miguel confirmar |
| `visita_confirmada` | Visita agendada |
| `convertido` | Vendido |
| `sem_interesse` | Não quer mais |
| `desqualificado` | Fora do perfil |

## Configurações do Modelo

- **Modelo:** Claude (Anthropic)
- **Temperatura:** 0.4
- **Memória:** PostgreSQL, janela de 20 mensagens, `session_id = numero-v2`
- **Debounce:** 30 segundos via Redis (evita execuções paralelas)

## Histórico de Desenvolvimento

- **Período:** 26 Abril – 05 Maio 2026
- **Versões RAG:** ~36 versões
- **Versões de prompt:** ~9 versões

Ver changelog completo em [[Historico de mudancas]].

## Aprendizados Principais

Ver [[Aprendizados Bianco]] para lista completa.

## Links Relacionados

- [[CONTEXTO DA EMPRESA]]
- [[Construtora Cavaler]]
- [[Historico de mudancas]]
- [[Aprendizados Bianco]]
- [[Arquitetura N8N - Fluxo Bianco]]
- [[Prompting - Guias e padroes]]
- [[Objecoes frequentes dos leads]]
