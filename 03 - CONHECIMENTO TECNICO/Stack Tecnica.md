---
tags: [tecnico, stack, ferramentas]
criado: 2026-05-19
atualizado: 2026-05-19
projeto: geral
---

# Stack Técnica

> Todas as ferramentas usadas nos projetos CorreBot e suas funções.

## Ferramentas por Camada

### Orquestração
| Ferramenta | Função | Observações |
|-----------|--------|-------------|
| **N8N** | Orquestra todos os fluxos | Self-hosted; cada projeto tem seu próprio fluxo |

### IA / LLM
| Ferramenta | Função | Observações |
|-----------|--------|-------------|
| **Claude (Anthropic)** | LLM principal dos agentes | Temperatura 0.4 para agentes de vendas |
| **Whisper (OpenAI)** | Transcrição de áudios | Converte áudios do WhatsApp para texto antes do Claude |

### Banco de Dados
| Ferramenta | Função | Observações |
|-----------|--------|-------------|
| **Supabase** | Banco principal (PostgreSQL) | Memória dos leads, perfis, histórico de chat |
| **Redis** | Cache / debounce | TTL de 30s para evitar execuções paralelas |

### WhatsApp
| Ferramenta | Função | Observações |
|-----------|--------|-------------|
| **Evolution API** | Gateway WhatsApp | Webhook de entrada + envio de mensagens/mídias |

### Voz
| Ferramenta | Função | Observações |
|-----------|--------|-------------|
| **ElevenLabs** | Síntese de voz | Gera áudios no formato WhatsApp (.mp3); apenas no Bianco |

### Agendamento
| Ferramenta | Função | Observações |
|-----------|--------|-------------|
| **Google Calendar** | Agendamento de visitas | Integrado via N8N tool; apenas no Bianco |

### Base de Conhecimento
| Ferramenta | Função | Observações |
|-----------|--------|-------------|
| **RAG via .xlsx** | Conhecimento do empreendimento | Arquivo Excel com perguntas e respostas do produto |

## Fluxo de Dados Resumido

```
WhatsApp → Evolution API → N8N → [Redis Debounce] → Claude (Agente RAG + Supervisor)
                                                              ↓
                                                        Supabase (ler/escrever lead)
                                                              ↓
                                           [ElevenLabs se áudio] → Evolution API → WhatsApp
```

## Limitações Conhecidas

- RAG via .xlsx não tem busca semântica — depende de variações de perguntas no arquivo
- ElevenLabs tem latência (~2-4s) — não ideal para mensagens muito curtas
- Redis auto-hospedado requer atenção à disponibilidade

## Links Relacionados

- [[Arquitetura N8N - Fluxo Bianco]]
- [[CONTEXTO DA EMPRESA]]
- [[Prompting - Guias e padroes]]
