---
tema: "Iniciando o agente do Manus"
curso: "Como Criar Agentes de IA"
fonte: "gravacao"
origem: "LinkedIn Learning — instrutor Ricardo Vargas"
data: 2026-06-17
tags: [estudo, ia, agentes-de-ia, manus, caso-pratico]
---

# Caso Manus — Iniciando o Agente

> Em uma frase: você vai ver o agente em ação — ele entende o pedido, faz perguntas e começa a trabalhar sozinho.

## 👋 Vamos começar

Iniciar o agente é o momento em que a instrução escrita vira trabalho de verdade. É aqui que a parte divertida começa: você dá a instrução e **vê o agente trabalhar**.

Acompanhe o ciclo com atenção, porque ele se repete em quase todo agente autônomo.

## 🔄 O ciclo do agente autônomo

O ciclo é a sequência de etapas que o agente percorre entre receber o pedido e entregar o resultado. Conhecê-lo serve para você saber, a cada momento, o que o agente está fazendo.

> [!definicao] Ciclo do agente autônomo
> O padrão de um agente autônomo é **entender → clarificar → planejar etapas → executar → entregar**.

```mermaid
flowchart LR
    A["Entender"] --> B["Clarificar (perguntar)"]
    B --> C["Planejar etapas"]
    C --> D["Executar"]
    D --> E["Entregar"]
```

> [!atenção] Guarde isto
> As respostas que você dá às perguntas moldam diretamente o resultado.

## 🛠️ O que acontece, passo a passo

No caso Manus, o ciclo aparece em quatro momentos, do primeiro contato com o documento até a produção dos artefatos.

### 1. O agente "pensa"

Primeiro, o Manus tenta entender o documento recebido. Em seguida, inicializa o ambiente em que vai trabalhar.

> [!definicao] Computador do Manus
> O **"computador do Manus"** é um ambiente próprio onde o agente executa as tarefas.

### 2. Ele faz as 6 perguntas

Antes de produzir qualquer coisa, o agente esclarece o que falta saber. São 6 perguntas, exatamente como o prompt mandou.

> [!exemplo] As perguntas do Manus
> - Qual é a posição da comunidade local?
> - Qual é o histórico do desenvolvedor?
> - Há grupos ambientais organizados?
> - Como é a cobertura de mídia?
> - Quem lidera a comunicação?
> - Há restrições de orçamento?

O instrutor responde cada uma delas, em formato de múltipla escolha.

### 3. Ele monta um plano de execução

Com as respostas em mãos, o agente organiza o trabalho em etapas, de 1 a 5. A ordem do plano é esta:

1. redigir o plano de engajamento (seção A);
2. redigir o plano de comunicação (seção B);
3. consolidar e entregar.

### 4. Você acompanha em tempo real

Enquanto o plano é executado, dá para abrir o "computador do Manus" e ver o agente trabalhando: ele analisa, usa IA generativa e produz os **artefatos**, isto é, as entregas pedidas (6 + 6).

---

## 🧠 Por que isso importa para você

Ver o ciclo acontecer tira o medo da "caixa-preta", porque o agente é transparente sobre o que está fazendo.

Também reforça a lição do prompt: as perguntas que ele faz vêm das regras que você escreveu.

## 📌 Resumo para fixar

- **Ciclo do agente:** entender → perguntar → planejar → executar → entregar.
- **Ambiente:** o Manus roda num ambiente próprio (o "computador do Manus"), visível em tempo real.
- **Seu papel:** suas respostas às perguntas direcionam os artefatos finais.

## 🗝️ Palavras novas (do jeito simples)

| Termo | O que significa |
|---|---|
| [[Computador do Manus]] | Ambiente de execução onde o agente roda as tarefas. |
| [[Ciclo do agente autônomo]] | Entender, clarificar, planejar, executar, entregar. |

## ✅ Teste-se (para enraizar)

1. **P:** Quais as 5 etapas do ciclo de um agente autônomo?
   **R:** Entender, clarificar (perguntar), planejar, executar e entregar.

2. **P:** Por que o Manus fez exatamente 6 perguntas?
   **R:** Porque o prompt definiu essa regra de clarificação.

3. **P:** O que é o "computador do Manus"?
   **R:** O ambiente próprio onde o agente executa as tarefas, visível em tempo real.

## 🔗 Para continuar

- [[07 - Caso Manus - Configurando o Prompt]]
- [[09 - Caso Manus - Avaliando os Resultados]]
- [[_Índice Como Criar Agentes de IA]]
