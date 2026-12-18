---
tema: "IA Generativa vs. IA Agêntica"
curso: "Como Criar Agentes de IA"
fonte: "gravacao"
origem: "LinkedIn Learning — instrutor Ricardo Vargas"
data: 2026-06-17
tags: [estudo, ia, agentes-de-ia, conceitos]
---

# IA Generativa vs. IA Agêntica

> Em uma frase: você vai entender a diferença mais importante do curso, entre uma IA que **cria** (a pedido) e uma IA que **age** (sozinha).

## 👋 Ponto de partida: dois personagens

Dominar IA na gestão de projetos começa por uma distinção: a diferença entre o **assistente criativo** e o **gerente autônomo**. Guarde esses dois personagens, porque eles acompanham o curso inteiro.

| Personagem | Tipo de IA | Imagem para lembrar | O que faz |
|---|---|---|---|
| Assistente criativo | IA Generativa | Copiloto criativo | Cria, a pedido |
| Gerente autônomo | IA Agêntica | Piloto automático | Age, sozinha |

---

## 📖 Entendendo passo a passo

### A IA Generativa: o copiloto criativo

A IA Generativa serve para **criar conteúdo** a partir do que você pede.

> [!definicao] IA Generativa
> Parceiro **reativo**: você dá um prompt específico e ela devolve um resultado bem definido.

É na criação de conteúdo que ela brilha.

> [!exemplo] O que pedir a ela em um projeto
> - Redigir o termo de abertura do projeto.
> - Resumir uma reunião longa.
> - Gerar uma primeira versão do registro de riscos.

Como ela só reage ao que recebe, o ritmo do trabalho depende de você.

> [!tip] 💡 Guarde isto
> A generativa **responde**. Ela exige você guiando cada passo: você é o **operador**.

### A IA Agêntica: o piloto automático

A IA Agêntica serve para **agir**: conduz fluxos complexos até atingir um objetivo.

> [!definicao] IA Agêntica
> IA **proativa**, feita para **ação** e fluxos complexos. Ela não só cria conteúdo: **executa uma série de tarefas** para atingir um objetivo de alto nível.

A divisão de trabalho muda. Você define a meta; ela planeja as etapas, toma decisões e conversa com outros sistemas.

```mermaid
flowchart LR
    A["Você define a meta"] --> B["Agente planeja as etapas"]
    B --> C["Toma decisões"]
    C --> D["Conversa com outros sistemas"]
    D --> E["Objetivo atingido"]
```

Com isso, muda também o seu papel.

> [!tip] 💡 Guarde isto
> A agêntica **age**. Ela transforma você de operador em **supervisor estratégico**, com bem menos intervenção direta.

### A diferença em cada fase do projeto

Colocar as duas lado a lado, fase por fase, mostra como a distinção aparece no dia a dia do projeto: uma cria, a outra executa.

| Fase | IA Generativa (cria) | IA Agêntica (executa) |
|------|----------------------|------------------------|
| **Planejamento** | Brainstorm de riscos, rascunho do escopo | Analisa os riscos, monta o cronograma e o plano de mitigação sozinha |
| **Execução** | Redige relatórios de status e comunicados | Funciona como "sistema nervoso central": monitora a linha de base, detecta estouros de orçamento em tempo real, dispara alertas |
| **Decisão** | Resume dados e propõe 3 opções (você decide) | Avalia as opções contra as restrições, simula resultados e **implementa** a melhor (dentro de limites pré-definidos) |

A última linha traz uma ressalva essencial: a agêntica implementa a melhor opção, mas *dentro de limites pré-definidos*. Esses limites têm nome.

> [!definicao] Guardrails
> Limites pré-definidos, estabelecidos por você, dentro dos quais a IA agêntica pode agir.

> [!atenção] Na prática
> A IA agêntica age sozinha, mas só dentro das fronteiras que você estabelece. Isso é o que torna a autonomia segura.

### O verdadeiro poder está na sinergia

A sinergia é o uso combinado das duas IAs, e serve para somar execução e criação. Não se trata de escolher uma OU outra.

Os sistemas mais avançados usam **agentes para orquestrar** o trabalho e, dentro disso, chamam **modelos generativos para criar** o conteúdo necessário. Um é o **executor**, o outro é o **comunicador**.

```mermaid
flowchart LR
    A["Meta"] --> B["Agente orquestra (executor)"]
    B -->|"chama"| C["Modelo generativo cria (comunicador)"]
    C -->|"devolve conteúdo"| B
    B --> D["Trabalho realizado"]
```

---

## 🧠 Por que isso importa para você

Saber **quando usar o copiloto e quando usar o piloto automático** é a chave de todo o resto do curso.

Cada um dos 3 projetos práticos que você vai construir é, no fundo, uma escolha consciente entre criar e executar.

## 📌 Resumo para fixar

| | IA Generativa | IA Agêntica |
|---|---|---|
| **Verbo** | Cria | Age |
| **Postura** | Reativa | Proativa |
| **Controle** | Você no comando | Autônoma dentro de limites |
| **Exemplo** | Redigir um relatório | Monitorar o projeto e disparar ações |

O poder real vem da **sinergia**: agentes orquestram, generativa redige.

## 🗝️ Palavras novas (do jeito simples)

| Termo | Significado |
|---|---|
| **[[IA Generativa]]** | IA que gera conteúdo a partir do seu pedido. |
| **[[IA Agêntica]]** | IA que executa tarefas de forma autônoma para uma meta. |
| **[[Guardrails]]** | Limites/regras pré-definidos dentro dos quais o agente pode agir. |
| **[[Orquestração de agentes]]** | Coordenar agentes e a ordem das tarefas. |

## ✅ Teste-se (para enraizar)

1. **P:** Qual é a diferença, em uma frase, entre generativa e agêntica?
   **R:** Generativa cria a seu pedido (reativa); agêntica age sozinha para uma meta (proativa).
2. **P:** O que são guardrails?
   **R:** Limites pré-definidos que mantêm a ação autônoma do agente segura.
3. **P:** Na tomada de decisão, o que cada uma faz?
   **R:** Generativa propõe opções (você decide); agêntica avalia, simula e implementa a melhor dentro dos limites.
4. **P:** Por que usar as duas juntas?
   **R:** O agente orquestra/executa e usa a generativa para criar o conteúdo: executor + comunicador.

## 🔗 Para continuar

- [[02 - Configurando o Ambiente]]
- [[04 - Os Tipos de Agentes de IA]]
- [[_Índice Como Criar Agentes de IA]]
