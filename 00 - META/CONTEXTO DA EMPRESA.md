---
tags: [meta, empresa, contexto]
criado: 2026-05-19
atualizado: 2026-05-19
projeto: geral
---

# Contexto da Empresa

> Esta é a nota mais importante da vault. Serve como ponto de partida para qualquer contexto passado à IA ou a novos membros da equipe.

## O Produto

**Nome:** CorreBot
**O que faz:** Plataforma completa de IA para o mercado imobiliário. Agentes de IA que atuam como SDR via WhatsApp — qualificam leads, respondem dúvidas sobre empreendimentos e agendam visitas com corretores, 24h por dia, sem intervenção humana.

**Resultado entregue ao cliente:**
- Atendimento instantâneo 24/7 no WhatsApp
- Qualificação automática de leads (perfil, interesse, capacidade financeira)
- Agendamento de visitas integrado com Google Calendar
- Memória de conversa (o agente lembra do histórico do lead)
- Envio de mídias contextuais (fotos, áudios, vídeos) no momento certo

## Modelo de Negócio

| Frente | Descrição |
|--------|-----------|
| **Agência** | Implementa CorreBot para clientes (construtoras, loteadoras). Entrega customizada por empreendimento. |
| **SaaS próprio** | CorreBot como produto replicável — mesma arquitetura, múltiplos clientes. |

## Equipe

- **Nicolas** — fundador, responsável por produto, prompts e desenvolvimento
- **Diogo** — sócio, envolvido na operação e vendas

## Stack Tecnológica

| Ferramenta | Função |
|-----------|--------|
| **N8N** | Orquestração dos fluxos (webhook → agente → resposta) |
| **Claude / Anthropic** | LLM principal dos agentes de IA |
| **Supabase** | Banco de dados (PostgreSQL) — memória e perfil dos leads |
| **Evolution API** | Gateway WhatsApp (envio e recebimento de mensagens) |
| **ElevenLabs** | Síntese de voz — geração de áudios contextuais |
| **Google Calendar** | Agendamento de visitas |
| **RAG via .xlsx** | Base de conhecimento de cada empreendimento |

Ver detalhes em [[Stack Tecnica]].

## Projetos Ativos

### [[Bianco - Overview|CorreBot Bianco]]
- **Cliente:** Construtora Cavaler
- **Empreendimento:** Loteamento Bianco — Orleans/SC
- **Status:** Produção ativa
- **Persona:** Diogo | **Corretor:** Miguel

### [[Altos de Sintra - Overview|CorreBot Altos de Sintra]]
- **Cliente:** Baldissera Empreendimentos
- **Empreendimento:** Altos de Sintra — São José dos Ausentes/RS
- **Status:** Em desenvolvimento (RAG v1)
- **Persona:** Nicolas | **Corretor:** Elias

## Padrões Estabelecidos

- **Temperatura do modelo:** 0.4 (padrão para agentes de vendas)
- **Janela de memória:** 20 mensagens (PostgreSQL, session_id = numero-v2)
- **Debounce:** 30s via Redis (evita respostas paralelas)
- **Persona profunda + poucas regras absolutas** — funciona melhor que listas de proibições

Ver diretrizes completas em [[Prompting - Guias e padroes]].

## Aprendizados Chave

- Agente não deve mandar mídias repetidas — controle via campo `midias_enviadas` no Supabase
- Proposta deve ser apresentada em etapas: valor total → pausa → condições → requisitos
- Claude funciona melhor com personagem profundo do que com lista de proibições
- Objeções mais comuns: IPCA, não conhece a cidade, precisa falar com família, ano de eleição

Ver detalhes em [[Objecoes frequentes dos leads]] e [[Aprendizados Bianco]].
