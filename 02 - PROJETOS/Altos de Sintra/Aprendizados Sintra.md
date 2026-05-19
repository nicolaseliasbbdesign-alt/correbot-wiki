---
tags: [projeto/sintra, aprendizado, desenvolvimento]
criado: 2026-05-19
atualizado: 2026-05-19
projeto: sintra
---

# Altos de Sintra — Aprendizados

> Aprendizados iniciais do projeto. Em construção — projeto está no início do desenvolvimento.

## Herdados do Bianco

Os seguintes aprendizados do [[Aprendizados Bianco|Bianco]] foram aplicados desde o início:

- **Personagem profundo** em vez de lista de proibições no prompt
- **Temperatura 0.4** como padrão
- **Sem mídias repetidas** — controle via Supabase desde a v1 do RAG
- **Variáveis N8N** apenas no System Message, mensagem do cliente apenas no User Message
- **Debounce Redis 30s** configurado desde o início (evitar o erro do Bianco)
- **Filtro de quoted messages** configurado no nó Dados

## Especificidades do Sintra

- Sem ferramenta de áudio — agente responde apenas em texto
- Agendamento manual (Nicolas coleta, Elias confirma)
- Concorrente Altos de Encosta deve estar mapeado no RAG desde cedo
- Diferencial "cidade mais alta do RS" deve ser explorado nas respostas

## A Preencher

- [ ] Primeiras objeções específicas identificadas em produção
- [ ] Perguntas mais frequentes dos leads de Sintra
- [ ] Bugs encontrados após go-live

## Links Relacionados

- [[Altos de Sintra - Overview]]
- [[Aprendizados Bianco]]
- [[Objecoes frequentes dos leads]]
- [[SOP - Atualizar RAG]]
