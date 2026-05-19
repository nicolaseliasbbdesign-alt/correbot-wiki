---
tags: [sop, rag, processo]
criado: 2026-05-19
atualizado: 2026-05-19
projeto: geral
---

# SOP — Atualizar RAG

> Processo padrão para atualizar o arquivo RAG de qualquer projeto CorreBot.
> Versão: 1.0 | Responsável: Nicolas

## Quando Executar

- Lead fez uma pergunta que o agente não soube responder
- Agente deu resposta incorreta sobre o empreendimento
- Houve mudança de preço, condições ou infraestrutura
- Bug detectado em produção relacionado a informação errada

## Pré-requisitos

- Acesso ao arquivo RAG atual (`.xlsx`) do projeto
- Acesso ao N8N do projeto
- Permissão para editar o arquivo e fazer upload

---

## Passo a Passo

### 1. Identificar a Informação Nova
Registrar o que motivou a atualização:
- Qual pergunta o lead fez?
- Qual erro o agente cometeu?
- Qual informação mudou?

### 2. Abrir o Arquivo RAG Atual
Abrir o arquivo `.xlsx` correspondente ao projeto:
- **Bianco:** `rag_bianco_v36_atualizado.xlsx`
- **Sintra:** `rag_altos_de_sintra_v1.xlsx`

A aba principal tem duas colunas:
| Pergunta | Resposta |
|----------|----------|

### 3. Verificar se a Entrada Já Existe
Usar `Ctrl+F` para buscar por palavra-chave relacionada.

- **Existe** → atualizar a resposta na linha existente
- **Não existe** → adicionar nova linha no final da planilha

> [!tip] Adicionar Variações
> Adicione múltiplas variações da mesma pergunta. Ex: "Tem escola em Orleans?", "Existe colégio perto?", "Onde ficam as escolas?". Cada variação é uma linha separada com a mesma resposta.

### 4. Salvar com Versão Incrementada
Salvar o arquivo com a versão +1:
```
rag_bianco_v36_atualizado.xlsx → rag_bianco_v37.xlsx
```

Nomear com prefixo do projeto + versão sequencial.

### 5. Fazer Upload no N8N
1. Abrir o fluxo N8N do projeto
2. Localizar o nó "Agente RAG"
3. Substituir o arquivo na configuração do nó
4. Salvar e ativar o fluxo

### 6. Testar
Enviar uma mensagem de teste via WhatsApp com a pergunta que motivou a atualização.

- **Resposta correta:** atualização bem-sucedida
- **Resposta incorreta:** revisar o arquivo e tentar novamente

### 7. Registrar no Histórico
Abrir a nota de histórico do projeto e registrar a mudança:
- **Bianco:** [[Historico de mudancas]]
- **Sintra:** criar nota equivalente

---

## Checklist de Validação

- [ ] Entrada adicionada ou atualizada no .xlsx
- [ ] Arquivo salvo com versão incrementada
- [ ] Upload feito no nó RAG do N8N
- [ ] Fluxo salvo e ativo
- [ ] Teste de pergunta realizado com sucesso
- [ ] Histórico de mudanças atualizado

---

## Links Relacionados

- [[Bianco - Overview]]
- [[Altos de Sintra - Overview]]
- [[Historico de mudancas]]
- [[_TEMPLATE - SOP]]
