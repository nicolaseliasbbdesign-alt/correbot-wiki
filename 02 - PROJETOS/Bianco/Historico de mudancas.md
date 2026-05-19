---
tags: [projeto/bianco, changelog, historico]
criado: 2026-05-19
atualizado: 2026-05-19
projeto: bianco
---

# Bianco — Histórico de Mudanças

> Changelog completo das versões de RAG e prompts do projeto Bianco.
> Período: 26 Abril – 05 Maio 2026.

## RAG — Histórico de Versões

### v1–v10 — Estruturação Inicial
- Estrutura base do arquivo RAG criada
- Informações primárias dos lotes (metragem, valores, localização)
- Condições de pagamento iniciais
- Infraestrutura do empreendimento (ruas, energia, água)
- Informações sobre Orleans/SC (cidade, acesso, distâncias)

### v11–v20 — Construtora e Empreendimento
- Dados da Construtora Cavaler adicionados (CNPJ, histórico, sede)
- Gabarito dos lotes (metragem mínima, máxima, padrão)
- Pontos de referência na cidade de Orleans
- Informações sobre documentação e escritura
- Detalhes sobre o processo de compra

### v21–v36 — Objeções e Perguntas Frequentes
- Respostas para objeções de IPCA / parcela não fixa
- Informações sobre escolas em Orleans
- Supermercados, comércio e serviços na cidade
- Variações de perguntas sobre o mesmo tópico (reformulações)
- Comparativos com outros loteamentos
- Perguntas sobre infraestrutura (asfalto, esgoto, poste)
- Dados sobre valorização histórica de imóveis em SC

---

## Prompts — Histórico de Versões

### v1–v4 — Regras e Proibições
- Estrutura inicial baseada em lista de regras
- Prompt orientado ao "não fazer" (lista de proibições)
- Tentativa de controlar cada comportamento explicitamente
- **Problema identificado:** Claude ignorava regras longas; respostas engessadas

### v5–v9 — Personagem e Naturalidade
- Migração para estrutura de personagem (Diogo, consultor imobiliário)
- Redução drástica de regras — apenas absolutos no final
- Inclusão de ferramenta de áudio (ElevenLabs)
- Lógica de envio de mídias com controle de repetição
- Proposta em etapas: valor total → pausa → entrada → parcela → requisitos
- Debounce de 30s via Redis para evitar respostas duplicadas
- Filtro de `contextInfo.quotedMessage` para evitar eco de mensagens citadas
- Temperatura fixada em 0.4

---

## Bugs Críticos Resolvidos

| Bug | Versão Corrigida | Solução |
|-----|-----------------|---------|
| Mensagens duplicadas | Prompt v6 | Debounce Redis 30s |
| Eco de quoted messages | Prompt v7 | Filtro no nó Dados |
| Mídias enviadas repetidamente | RAG v28 | Campo `midias_enviadas` no Supabase |

Ver detalhes em [[Bugs e solucoes]].

## Links Relacionados

- [[Bianco - Overview]]
- [[Aprendizados Bianco]]
- [[Prompting - Guias e padroes]]
- [[SOP - Atualizar RAG]]
