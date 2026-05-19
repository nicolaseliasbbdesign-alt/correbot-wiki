---
tags: [tecnico, prompting, claude, padroes]
criado: 2026-05-19
atualizado: 2026-05-19
projeto: geral
---

# Prompting — Guias e Padrões

> Diretrizes consolidadas para construção de prompts de agentes de vendas com Claude. Baseado em ~9 versões de iteração no projeto [[Bianco - Overview|Bianco]].

## Princípio Central

> Claude responde melhor a **personagem profundo + poucas regras absolutas no final** do que a listas de proibições.

## Estrutura do Prompt de Sistema

### 1. Identidade (Quem é o agente)
Defina quem é o personagem com profundidade:
- Nome, cargo, empresa
- Personalidade e estilo de comunicação
- O que ele valoriza, como ele pensa
- O que ele NÃO é (sem ser uma lista de regras)

**Exemplo:**
> "Você é Diogo, consultor imobiliário da Construtora Cavaler. Você é comunicativo, genuíno e tem paixão por ajudar famílias a conquistar seu espaço próprio. Você conhece Orleans como a palma da sua mão. Você nunca pressiona — você apresenta e deixa o cliente chegar à conclusão."

### 2. Contexto Dinâmico (Variáveis N8N)
Variáveis do N8N entram aqui, no System Message:
```
Nome do lead: {{ $json.nome_lead }}
Status atual: {{ $json.status_lead }}
Mídias já enviadas: {{ $json.midias_enviadas }}
Histórico recente: {{ $json.historico }}
```

**Regra crítica:** Variáveis N8N SOMENTE no System Message. Nunca no User Message.

### 3. Conhecimento (O que o agente sabe)
- Referência ao RAG (a ferramenta de busca de conhecimento)
- Dados do empreendimento mais usados (valor, condições, localização)
- O que fazer quando não sabe: "vou verificar isso com o Miguel"

### 4. Comportamento (Como agir)
- Como abordar leads novos vs leads que já conversaram
- Regras de formato: quando usar áudio, quando usar texto
- Como apresentar a proposta (em etapas — ver abaixo)
- Como lidar com silêncio do lead

### 5. Regras Absolutas (Final do prompt, mínimas)
Apenas o que é inegociável:
```
REGRAS ABSOLUTAS:
- Nunca invente valores ou condições que não estão no RAG
- Nunca envie a mesma mídia duas vezes (verificar midias_enviadas)
- Nunca finalize uma conversa sem oferecer próximo passo (visita, ligação, etc.)
```

---

## Anti-padrões (O que NÃO fazer)

### Anti-padrão 1: Lista de proibições como estrutura principal
```
❌ ERRADO:
"Não fale sobre concorrentes.
Não invente informações.
Não seja agressivo.
Não mande mais de 3 mensagens seguidas.
Não use emojis em excesso..."
```
Claude ignora listas longas. Use personagem + contexto.

### Anti-padrão 2: Misturar contexto com mensagem do usuário
```
❌ ERRADO no User Message:
"Lead: {{ $json.nome }} | Status: {{ $json.status }} | Mensagem: Olá!"
```
O User Message deve conter APENAS a mensagem do cliente.

### Anti-padrão 3: Regras conflitantes de formato
```
❌ ERRADO:
"Responda em texto. Mas se o lead mandar áudio, mande áudio.
Mas se for proposta, sempre texto. Mas se o lead pedir áudio, mande áudio..."
```
Use hierarquia clara: regra geral → exceções específicas.

---

## Proposta em Etapas

Nunca apresente todos os números de uma vez.

```
Etapa 1: "O valor total do lote é R$120.000."
           → [aguarda reação]

Etapa 2: "A entrada é de 20%, pode ser parcelada em até 12x."
           → [aguarda reação]

Etapa 3: "O saldo fica em 60 parcelas de R$1.600."
           → [aguarda reação]

Etapa 4: "Para dar entrada no processo, precisamos de RG, CPF e comprovante de renda."
```

---

## Configurações do Modelo

| Parâmetro | Valor | Motivo |
|-----------|-------|--------|
| **Temperatura** | 0.4 | Criatividade sem alucinação de dados |
| **Janela de memória** | 20 mensagens | Contexto suficiente sem custo excessivo |
| **session_id** | `numero-v2` | Formato: número do WhatsApp + sufixo versão |

---

## Referências de Projetos

- [[Bianco - Overview]] — implementação de referência
- [[Historico de mudancas]] — evolução dos prompts v1-v9

## Links Relacionados

- [[Arquitetura N8N - Fluxo Bianco]]
- [[Stack Tecnica]]
- [[Aprendizados Bianco]]
