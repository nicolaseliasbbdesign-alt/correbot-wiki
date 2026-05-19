---
tags: [projeto/bianco, aprendizado, producao]
criado: 2026-05-19
atualizado: 2026-05-19
projeto: bianco
---

# Bianco — Aprendizados Acumulados

> Aprendizados técnicos e de vendas consolidados após ~36 versões de RAG e ~9 versões de prompt.

## Técnicos — Infraestrutura

### Mensagens Duplicadas (Debounce)
**Problema:** Execuções paralelas no N8N geravam respostas duplicadas quando o lead enviava duas mensagens em sequência rápida.
**Solução:** Debounce de 30 segundos via Redis. O fluxo aguarda 30s antes de processar; se uma segunda mensagem chegar no intervalo, reinicia o contador.
**Impacto:** Eliminação total de duplicatas em produção.

### Eco de Quoted Messages
**Problema:** Quando o lead citava uma mensagem anterior (recurso do WhatsApp), o conteúdo citado entrava no contexto do Claude, causando respostas que repetiam a mensagem anterior.
**Solução:** Filtro no nó "Dados" do N8N — remove o campo `contextInfo.quotedMessage` antes de passar para o agente.
**Impacto:** Fim do comportamento de eco.

### Controle de Mídias Enviadas
**Problema:** Agente enviava a mesma foto, vídeo ou áudio múltiplas vezes ao longo da conversa.
**Solução:** Campo `midias_enviadas` na tabela `dados_cliente_bianco` no Supabase. Cada mídia tem um identificador; o agente consulta antes de enviar.
**Regra:** Agente nunca envia a mesma mídia duas vezes para o mesmo lead.

---

## Técnicos — Prompting e Modelo

### Personagem Profundo > Lista de Proibições
**Aprendizado:** Claude responde muito melhor a uma identidade forte e coerente do que a uma lista de regras do tipo "não faça X".
**Prática:** O prompt define quem é o Diogo (consultor imobiliário, comunicativo, focado em ajudar), como ele pensa, como ele fala. Regras absolutas ficam no final, em número mínimo.

### Temperatura 0.4 é o Padrão
Para agentes de vendas: criatividade suficiente para não soar robótico, mas consistência para não inventar informações. Valores acima de 0.6 causam alucinações de dados do empreendimento.

### Variáveis N8N: System vs User
- **System Message:** variáveis N8N (`{{ $json.nome_lead }}`, `{{ $json.status_lead }}`, dados do Supabase)
- **User Message:** apenas a mensagem do cliente — nada mais
- Nunca misturar contexto dinâmico com a mensagem do usuário

### Regras de Formato (Áudio vs Texto)
A hierarquia deve ser explícita no prompt:
1. Se o lead mandou áudio → responder com áudio (usar tool AUDIO)
2. Se o lead mandou texto → responder com texto
3. Exceção: apresentação de proposta → sempre texto (mais fácil de releer)

---

## Vendas — Comportamento do Agente

### Proposta em Etapas
**Errado:** "O lote custa R$120.000, com 20% de entrada (R$24.000) em até 12x e saldo em 60x de R$1.600."
**Certo:**
1. Apresentar o valor total do lote
2. Fazer uma pausa (esperar reação)
3. Apresentar a entrada e as formas de pagamento
4. Apresentar o valor da parcela
5. Informar os requisitos (documentação, análise)

**Por quê:** Evita choque de múltiplos números ao mesmo tempo. Cada etapa tem chance de gerar engajamento.

### Objeções mais Comuns
Ver tabela completa em [[Objecoes frequentes dos leads]].

**Resumo:**
- IPCA / parcela não fixa → lote valoriza acima do IPCA; pode quitar antecipado
- Nunca foi a Orleans → aciona fotos + argumento sobre a cidade
- Precisa falar com família → sugere trazer família na visita
- Ano de eleição → imóvel protege patrimônio; SC independe de eleição
- Nome sujo → explora familiar de 1º grau com nome limpo
- Renda abaixo de R$5.000 → soma de renda do casal

---

## Links Relacionados

- [[Bianco - Overview]]
- [[Historico de mudancas]]
- [[Objecoes frequentes dos leads]]
- [[Bugs e solucoes]]
- [[Prompting - Guias e padroes]]
