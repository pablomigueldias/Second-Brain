---
tema: "Compreendendo os diferentes tipos de agentes de IA"
curso: "Como Criar Agentes de IA"
fonte: "gravacao"
origem: "LinkedIn Learning — instrutor Ricardo Vargas"
data: 2026-06-17
tags: [estudo, ia, agentes-de-ia, conceitos]
---

# Os Tipos de Agentes de IA

> Em uma frase: você vai conhecer os 5 tipos de agentes, do mais simples (reage) ao mais avançado (gerencia o projeto sozinho).

## 👋 Vamos começar

Nem todo agente é igual. Pense numa escada: cada degrau adiciona uma capacidade nova sobre o anterior, da reação imediata até a autonomia total. Vamos subir essa escada juntos.

```mermaid
flowchart LR
    A["1. Reativo<br/>reage"] --> B["2. Deliberativo<br/>planeja"]
    B --> C["3. Aprendizado<br/>melhora"]
    C --> D["4. Colaborativo<br/>coordena"]
    D --> E["5. Autônomo<br/>gerencia sozinho"]
```

---

## 📖 Entendendo passo a passo

### 1. Agentes Reativos: vivem no presente

> [!definicao] Agente Reativo
> Agente que responde a estímulos imediatos, **sem memória** do passado. Serve para dar resposta em tempo real.

É o primeiro degrau da escada: o agente percebe o que está acontecendo agora e reage, sem consultar o que houve antes.

> [!exemplo] A analogia do instrutor: o semáforo
> Um **semáforo** muda com o tráfego de agora, não com o de ontem.

Em projetos, agentes reativos:

- notificam na hora que uma tarefa é bloqueada;
- suspendem atividades ao ar livre se detectam mau tempo.

> [!atenção] Guarde isto: força e limite
> **Força:** simplicidade e resposta em tempo real.
> **Limite:** não aprendem nem planejam.

### 2. Agentes Deliberativos: os estrategistas

> [!definicao] Agente Deliberativo
> Agente que introduz **previsão e planejamento**. Serve para avaliar alternativas e montar planos antes de agir.

Aqui aparece a capacidade que faltava ao reativo. O agente deliberativo usa informação armazenada e algoritmos para **simular cenários** e, a partir deles, montar planos.

> [!exemplo] Projeto com risco de atraso
> Se o projeto corre risco de atrasar, o agente simula alternativas e recomenda a melhor, como realocar recurso ou ajustar marcos.

```mermaid
flowchart LR
    A["Risco de atraso"] --> B["Simula alternativas"]
    B --> C["Recomenda a melhor"]
    C --> D["Realocar recurso"]
    C --> E["Ajustar marcos"]
```

> 💡 **Guarde isto:** eles não só reagem, **pensam à frente**.

### 3. Agentes de Aprendizado: ficam mais espertos

> [!definicao] Agente de Aprendizado
> Agente que usa **machine learning** para analisar dados, achar padrões e **aprender com feedback**. Serve para melhorar os resultados ao longo do tempo.

O ganho deste degrau é a evolução: quanto mais dados e feedback o agente recebe, mais preciso ele fica.

> [!exemplo] Gargalo recorrente
> O agente reconhece um gargalo que se repete e sugere como evitá-lo no futuro.

> 💡 **Guarde isto:** com o tempo, evoluem de ferramenta para **colaborador**.

### 4. Agentes Colaborativos: o sistema nervoso da equipe

> [!definicao] Agente Colaborativo
> Agente com foco em **comunicação e coordenação**. Serve para manter a equipe alinhada.

Na prática, agentes colaborativos:

- distribuem tarefas pela disponibilidade da equipe;
- dão atualizações em tempo real;
- reduzem reuniões de checagem.

Com isso, liberam as pessoas para o trabalho estratégico e criativo.

### 5. Agentes Autônomos: o futuro

> [!definicao] Agente Autônomo
> Agente que opera **em todas as fases** do projeto, do início ao fim, com mínima intervenção humana. Serve para conduzir o projeto inteiro.

No topo da escada, o agente:

- cria o plano;
- aloca recursos;
- se ajusta a imprevistos;
- gerencia **vários projetos em escala**.

> 💡 **Guarde isto:** liberam o gerente para focar em estratégia, criatividade e liderança.

---

## 🧠 Por que isso importa pra você

Saber o tipo de agente te ajuda a escolher a ferramenta certa para cada problema.

| Problema | O que ele pede |
|---|---|
| Um alerta simples | Não precisa de um agente autônomo |
| Reorganizar um projeto inteiro | Algo bem mais avançado |

## 📌 Resumo pra fixar

| Tipo | O que faz |
|---|---|
| **Reativo** | Reage agora, sem memória |
| **Deliberativo** | Planeja e simula cenários |
| **Aprendizado** | Melhora com dados e feedback |
| **Colaborativo** | Coordena pessoas e comunicação |
| **Autônomo** | Gerencia o projeto inteiro sozinho |

## 🗝️ Palavras novas (do jeito simples)

- **[[Agente Reativo]]**: age por regra, no presente, sem memória.
- **[[Agente Deliberativo]]**: planeja e simula antes de agir.
- **[[Agente de Aprendizado]]**: melhora com o tempo via machine learning.
- **[[Agente Autônomo]]**: opera o projeto fim a fim com mínima supervisão.

## ✅ Teste-se (pra enraizar)

1. **P:** Qual a analogia do agente reativo?
   **R:** Um semáforo: reage ao agora, sem memória.
2. **P:** O que diferencia o deliberativo do reativo?
   **R:** O deliberativo planeja e simula cenários; o reativo só reage.
3. **P:** Como um agente de aprendizado melhora?
   **R:** Analisando dados e aprendendo com feedback ao longo do tempo.
4. **P:** O que caracteriza o agente autônomo?
   **R:** Opera em todas as fases do projeto, com mínima intervenção, em escala.

## 🔗 Para continuar

- [[03 - IA Generativa vs IA Agêntica]]
- [[05 - Quando e Onde Implantar os Agentes]]
- [[_Índice Como Criar Agentes de IA]]
