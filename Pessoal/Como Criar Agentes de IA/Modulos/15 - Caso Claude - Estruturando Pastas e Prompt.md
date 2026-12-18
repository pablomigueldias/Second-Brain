---
tema: "Estruturando as pastas e o prompt do Claude Cowork"
curso: "Como Criar Agentes de IA"
fonte: "gravacao"
origem: "LinkedIn Learning — instrutor Ricardo Vargas"
data: 2026-06-17
tags: [estudo, ia, agentes-de-ia, claude, prompt, caso-pratico]
---

# Caso Claude — Estruturando as Pastas e o Prompt

> Em uma frase: você vai preparar o Claude Cowork para organizar o caos — com um prompt que pede análise antes da ação.

## 👋 O ponto de partida

Este caso mostra como usar o **[[Claude Cowork]]**, o modo do Claude para trabalhar sobre seus arquivos e pastas, para resolver a bagunça do Phoenix.

O segredo está num **prompt bem pensado**: primeiro analisar e confirmar, só depois agir.

## 🧭 A ideia central: analisar antes de agir

O prompt é dividido em fases, e cada fase prepara a seguinte. Assim, o agente só mexe nos arquivos depois de entender a pasta e receber a sua aprovação.

```mermaid
flowchart LR
    A["Analise"] --> B["Me pergunte"]
    B --> C["Mostre os achados"]
    C --> D["Espere eu confirmar"]
    D --> E["Então execute"]
```

> [!definicao] Guardrails
> São as proteções que mantêm você no controle de uma ação arriscada. O padrão acima é o uso prático dos **guardrails**: aqui, a ação arriscada é mexer em 100+ arquivos.

## 🛠️ Construindo o prompt, passo a passo

### 1. Contextualize

O contexto conta ao agente quem você é e qual é a situação. Ele ocupa os dois primeiros parágrafos do prompt, que resumem a história.

> [!exemplo] A história do caso
> Um gerente recém-designado herdou informação caótica de muita gente.

### 2. Peça um diagnóstico primeiro

O diagnóstico é um retrato da pasta, feito antes de qualquer mudança.

> [!exemplo] Instrução no prompt
> "Examine a pasta e me mostre um resumo (total de arquivos, intervalo de datas, tipos de conteúdo)."

### 3. Peça que o agente faça perguntas antes de analisar

As perguntas servem para alinhar a expectativa entre você e o agente. São três:

- O que você espera descobrir?
- Algum arquivo deve ser priorizado?
- Qual o formato mais útil da análise final?

### 4. Defina regras de escopo

As regras de escopo dizem por onde começar e quanto mostrar, para que a primeira análise seja limitada.

| Regra | O que pedir |
|---|---|
| Quando se aplica | Se houver mais de 20 arquivos (e há) |
| Por onde começar | Pelos **10 mais recentes** |
| O que mostrar | Os **3 a 5 principais padrões** encontrados (problemas, conflitos) |
| Como ilustrar | 2–3 exemplos de cada padrão |

> [!exemplo] Instrução no prompt
> "Se houver mais de 20 arquivos (e há), comece pelos **10 mais recentes**. Mostre os **3 a 5 principais padrões** que encontrar (problemas, conflitos) com 2–3 exemplos de cada."

### 5. Crie um checkpoint humano

Com os primeiros achados em mãos, é hora de decidir se o agente pode seguir.

> [!definicao] Checkpoint humano
> Ponto onde o agente para e espera sua aprovação. Ver [[Checkpoint humano]].

> [!exemplo] Instrução no prompt
> "**Depois que eu confirmar** que você está no caminho certo, faça o restante."

O resultado é que você aprova antes da ação em massa.

### 6. Defina o resultado

O resultado descreve como a pasta deve ficar no final. Aqui, o pedido é organizá-la criando duas subpastas:

| Subpasta | O que guarda |
|---|---|
| **"versão oficial"** | O que vale |
| **"delete"** | O que descartar |

### 7. Aponte a pasta de trabalho e autorize o acesso

Com o prompt pronto, falta dar ao agente o lugar e a permissão para trabalhar.

> [!definicao] Permissão de acesso
> Autorização para o agente ler/alterar suas pastas. Ver [[Permissão de acesso]].

No Cowork:

1. Abra a aba "Co-work".
2. Cole o prompt.
3. Escolha a pasta (Project Phoenix).
4. **Autorize** o Claude a acessá-la ("sempre permitir").

## 🧠 Por que isso importa para você

> [!atenção] Ação destrutiva pede aprovação
> Quando a ação é destrutiva (organizar/apagar arquivos), o prompt precisa de **checkpoints de aprovação**.

Esse desenho de prompt vale para qualquer tarefa em que o erro custa caro.

## 📌 Resumo para fixar

- **Prompt em fases:** contexto → diagnóstico → perguntas → regras de escopo → checkpoint humano → resultado (pastas "oficial" e "delete").
- **Acesso:** aponte a pasta e autorize o acesso do agente.

## 🗝️ Palavras novas (do jeito simples)

| Termo | O que significa |
|---|---|
| **[[Claude Cowork]]** | Modo do Claude para trabalhar sobre seus arquivos/pastas. |
| **[[Checkpoint humano]]** | Ponto onde o agente para e espera sua aprovação. |
| **[[Permissão de acesso]]** | Autorização para o agente ler/alterar suas pastas. |

## ✅ Teste-se (para enraizar)

1. **P:** Por que pedir diagnóstico e perguntas antes da ação?
   **R:** Para confirmar a direção e manter controle antes de mexer em 100+ arquivos.
2. **P:** Quais as duas subpastas de saída?
   **R:** "Versão oficial" e "delete".
3. **P:** O que é o checkpoint humano no prompt?
   **R:** A instrução de só executar a ação em massa depois da sua confirmação.

## 🔗 Para continuar

- [[14 - Caso Claude - Dados Caóticos]]
- [[16 - Caso Claude - Fonte Única de Verdade]]
- [[_Índice Como Criar Agentes de IA]]
