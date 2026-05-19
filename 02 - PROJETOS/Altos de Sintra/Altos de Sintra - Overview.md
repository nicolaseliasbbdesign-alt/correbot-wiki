---
tags: [projeto/sintra, overview, desenvolvimento]
criado: 2026-05-19
atualizado: 2026-05-19
projeto: sintra
---

# CorreBot Altos de Sintra — Overview

> Segundo projeto CorreBot. Em desenvolvimento — RAG v1. Baseado na arquitetura do [[Bianco - Overview|Bianco]].

## Dados do Projeto

| Campo | Valor |
|-------|-------|
| **Cliente** | Baldissera Empreendimentos |
| **Empreendimento** | Altos de Sintra |
| **Cidade do lote** | São José dos Ausentes/RS |
| **Persona do agente** | Nicolas |
| **Corretor** | Elias |
| **Status** | Em desenvolvimento |
| **RAG atual** | v1 (`rag_altos_de_sintra_v1.xlsx`) |
| **Prompt atual** | `prompt_nicolas_v2.txt` (adaptado do Bianco) |

## Diferenças em Relação ao Bianco

| Aspecto | Bianco | Altos de Sintra |
|---------|--------|-----------------|
| **Cidade** | Orleans/SC | São José dos Ausentes/RS |
| **Estado** | SC | RS |
| **Persona** | Diogo | Nicolas |
| **Corretor** | Miguel | Elias |
| **Entrada** | A definir | 10% |
| **Financiamento** | A definir | Até 100x direto com a Baldissera |
| **Áudio (ElevenLabs)** | Sim | Não — apenas texto |
| **Google Calendar** | Integrado | Não integrado — Nicolas coleta e notifica Elias |
| **Concorrente direto** | — | Altos de Encosta (loteamento vizinho) |

## Diferenciais da Cidade

São José dos Ausentes/RS é conhecida como **a cidade mais alta do Rio Grande do Sul**. Esse é um diferencial de posicionamento do empreendimento.

## Fluxo de Agendamento

Sem Google Calendar integrado. O processo é:
1. Nicolas (agente) coleta a preferência de data/horário do lead
2. Nicolas notifica Elias (corretor) manualmente
3. Elias confirma e entra em contato com o lead

## Concorrente Direto

**Altos de Encosta** — loteamento vizinho de outra construtora. O agente deve estar preparado para comparativos e perguntas do tipo "qual a diferença para o Altos de Encosta?".

## Status Atual

- RAG v1 em desenvolvimento
- Sem bugs críticos identificados (projeto em fase inicial)
- Arquitetura base espelhada no Bianco

## Links Relacionados

- [[CONTEXTO DA EMPRESA]]
- [[Baldissera Empreendimentos]]
- [[Bianco - Overview]]
- [[Prompting - Guias e padroes]]
- [[SOP - Atualizar RAG]]
