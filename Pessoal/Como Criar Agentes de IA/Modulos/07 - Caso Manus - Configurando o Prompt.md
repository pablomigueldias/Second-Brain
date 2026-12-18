---
tema: "Configurando o prompt no Manus"
curso: "Como Criar Agentes de IA"
fonte: "gravacao"
origem: "LinkedIn Learning — instrutor Ricardo Vargas"
data: 2026-06-17
tags: [estudo, ia, agentes-de-ia, manus, prompt, caso-pratico]
---

# Caso Manus — Configurando o Prompt

> Em uma frase: você vai ver como escrever um bom prompt para o agente, definindo papel, tarefa, regras e formato de entrega.

## 👋 Vamos começar

Um agente é tão bom quanto a instrução que recebe. Por isso, esta aula apresenta o **prompt** que ativa o Manus.

> [!definicao] Prompt
> A instrução que você dá ao agente/IA.

Ao ler, preste atenção na *estrutura* do prompt, e não só no conteúdo: ela é um modelo que você pode reaproveitar.

## 🧩 A estrutura em uma olhada

Um bom prompt de agente combina cinco elementos, cada um com uma função própria:

| Elemento | O que faz | No caso Manus |
|---|---|---|
| **Papel** | Dá contexto e tom de especialista | Líder sênior em engajamento de stakeholders e comunicação |
| **Tarefa** | Diz o que deve ser criado | Plano de engajamento e plano de comunicação do projeto |
| **Regra de clarificação** | Evita que o agente "chute" suposições | Até 6 perguntas curtas de múltipla escolha |
| **Dados** | Fornece os detalhes do projeto | Parque eólico (da aula anterior) |
| **Formato de saída** | Especifica os entregáveis | Itens de cada plano, de forma prática |

```mermaid
flowchart LR
    A["Papel"] --> B["Tarefa"]
    B --> C["Regra de clarificação"]
    C --> D["Dados"]
    D --> E["Formato de saída"]
    E --> F["Anexar e executar"]
```

## 🛠️ Anatomia do prompt (passo a passo)

### 1. Defina o papel (persona)

O papel diz ao agente *quem ele é* naquela conversa. Serve para dar contexto e tom de especialista às respostas.

> [!definicao] Persona
> O papel que você atribui à IA ("você é um especialista em…").

> [!exemplo] O papel no caso Manus
> "Você é um líder sênior em engajamento de stakeholders e comunicação para grandes projetos de energia renovável."

### 2. Defina a tarefa

Com o papel estabelecido, a tarefa diz *o que* o agente deve produzir. Aqui são duas entregas:

- criar o **plano de engajamento** do projeto;
- criar o **plano de comunicação** do projeto.

### 3. Crie uma regra de clarificação

Essa regra diz ao agente o que fazer quando faltar informação. Ela evita que ele "chute" suposições.

> [!definicao] Prompt de clarificação
> Pedir que a IA faça perguntas antes de agir.

> [!exemplo] A regra no caso Manus
> "Se faltar informação crítica, faça até **6 perguntas curtas de múltipla escolha** antes de prosseguir; senão, siga direto."

A regra cobre os dois cenários possíveis:

```mermaid
flowchart LR
    A["Agente lê o prompt"] --> B{"Falta informação crítica?"}
    B -->|"Sim"| C["Faz até 6 perguntas curtas de múltipla escolha"]
    B -->|"Não"| D["Segue direto"]
    C --> D
```

### 4. Forneça os dados do projeto

Os dados são a matéria-prima do trabalho do agente. Neste caso, são os detalhes do parque eólico, vistos na aula anterior.

### 5. Especifique os entregáveis e o formato

Este passo define *como* o resultado deve ser entregue, listando o que cada plano precisa conter:

| Entregável | O que deve conter |
|---|---|
| **Plano de engajamento** | 6 itens (mapa, registro, riscos…) |
| **Plano de comunicação** | Segmentação, arquitetura de mensagens, matriz, plano de crise |

A orientação geral é manter tudo **prático**.

### 6. Anexe e mande executar

O último passo entrega o prompt ao agente e inicia o trabalho. Como o texto é grande, ao ser colado ele entra como um **arquivo de texto**. Depois, basta pedir:

```text
execute as instruções do documento em anexo
```

> [!tip] 💡 Guarde isto
> Um bom prompt de agente tem **papel + tarefa + regras + dados + formato de saída**.
> A regra das "até 6 perguntas" é um truque poderoso para o agente esclarecer dúvidas em vez de inventar.

---

## 🧠 Por que isso importa pra você

Essa estrutura de prompt serve para **qualquer** agente, não só o Manus. Quando você define papel, regras e formato, a qualidade do resultado dispara.

## 📌 Resumo pra fixar

- Estrutura: **papel → tarefa → regra de clarificação → dados → formato**.
- "Faça até N perguntas se faltar algo" = freio contra suposições erradas.
- Texto longo entra como arquivo anexo; peça para executar as instruções.

## 🗝️ Palavras novas (do jeito simples)

| Termo | O que significa |
|---|---|
| [[Prompt]] | A instrução que você dá ao agente/IA. |
| [[Persona (prompt)]] | O papel que você atribui à IA ("você é um especialista em…"). |
| [[Prompt de clarificação]] | Pedir que a IA faça perguntas antes de agir. |

## ✅ Teste-se (pra enraizar)

Tente responder antes de abrir cada caixa.

> [!question]- 1. Quais os 5 elementos de um bom prompt de agente?
> Papel, tarefa, regra de clarificação, dados e formato de saída.

> [!question]- 2. Para que serve a regra das "até 6 perguntas"?
> Para o agente esclarecer dúvidas em vez de assumir suposições erradas.

> [!question]- 3. Por que definir uma persona?
> Dá contexto e tom de especialista, melhorando a qualidade da resposta.

## 🔗 Para continuar

- [[06 - Caso Manus - Visão Geral]]
- [[08 - Caso Manus - Iniciando o Agente]]
- [[_Índice Como Criar Agentes de IA]]
