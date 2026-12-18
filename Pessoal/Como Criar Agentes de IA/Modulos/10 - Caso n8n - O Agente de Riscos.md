---
tema: "O caso do agente de fluxo de trabalho para análise de riscos (n8n)"
curso: "Como Criar Agentes de IA"
fonte: "gravacao"
origem: "LinkedIn Learning — instrutor Ricardo Vargas"
data: 2026-06-17
tags: [estudo, ia, agentes-de-ia, n8n, workflow, caso-pratico]
---

# Caso n8n — O Agente de Riscos (Visão Geral)

> Em uma frase: o segundo projeto — um **agente de fluxo de trabalho** que lê e-mails, avalia riscos sozinho e atualiza o registro de riscos.

## 👋 Ponto de partida: agentes de fluxo de trabalho

Este caso apresenta os agentes de fluxo de trabalho, usados para executar uma série de tarefas com o apoio da IA.

> [!definicao] Agente de fluxo de trabalho
> Um **agente de fluxo de trabalho** (*workflow agent*) é um fluxo automatizado que executa tarefas em sequência usando IA.
> Nota do termo: [[Agente de fluxo de trabalho]]

A plataforma do projeto será o **n8n**. Antes de construir, porém, vamos desenhar a lógica no papel: primeiro entender o "o quê", depois o "como".

> [!atenção] Guarde isto
> Desenhar o fluxo em linguagem clara **antes** de abrir a ferramenta é o que torna a construção simples depois.

## 🛠️ A lógica do fluxo

O fluxo descreve o caminho completo de um risco, do e-mail que o comunica até a resposta a quem o enviou. Imagine que você atribuiu a um agente a missão de analisar os riscos do projeto: ele trabalha em cinco passos.

```mermaid
flowchart LR
    A["Monitora o e-mail"] --> B{"Assunto contém 'risk' ou 'risco'?"}
    B -->|"Não"| C["Ignora o e-mail"]
    B -->|"Sim"| D["Agente de IA avalia o risco"]
    D --> E["Atualiza o registro de riscos"]
    E --> F["Responde a quem enviou"]
```

### Passo 1: monitorar o e-mail

O fluxo acompanha uma caixa de e-mail, que é a porta de entrada dos riscos.

> [!exemplo] Endereço monitorado
> `linkedin@ricardovargas.com`

### Passo 2: filtrar pelo assunto

O filtro separa os e-mails que tratam de risco dos demais. A pergunta é uma só: o assunto contém a palavra **"risk"/"risco"**?

| O assunto contém a palavra? | O que acontece |
|---|---|
| **Não** | O e-mail é ignorado |
| **Sim** | O fluxo é disparado |

> [!definicao] Gatilho (trigger)
> O **gatilho** é o evento que inicia o fluxo. Aqui, é um e-mail com "risco".
> Nota do termo: [[Gatilho (trigger)]]

### Passo 3: acionar o agente de IA

O agente de IA, baseado no plugin da OpenAI, transforma a mensagem recebida em uma análise de risco. Para isso, ele:

- consulta um **banco de dados histórico de riscos**;
- usa uma estrutura para **categorizar** o risco;
- cria uma **descrição** a partir do corpo da mensagem;
- monta uma **avaliação** estruturada (evento + impacto);
- dá nota de **probabilidade e impacto de 1 a 5**.

| Nota | Significado |
|:---:|---|
| **1** | Muito baixo |
| **5** | Muito alto |

### Passo 4: atualizar o registro de riscos

Com a análise pronta, o fluxo atualiza o registro de riscos automaticamente.

> [!definicao] Registro de riscos
> O **registro de riscos** é a planilha ou documento com todos os riscos do projeto.
> Nota do termo: [[Registro de riscos]]

### Passo 5: responder a quem enviou

Por fim, o fluxo fecha o ciclo com uma resposta ao remetente, que informa:

- o risco registrado;
- a probabilidade;
- o impacto;
- o plano de resposta proposto.

---

## 🧠 Por que isso importa para você

Este caso mostra o **agente como executor de processo**, um papel diferente do que vimos com o Manus.

| Caso | O que o agente faz |
|---|---|
| **Manus** | Produziu um documento |
| **n8n** | Roda um **processo contínuo e automático** |

É exatamente o tipo de "gestão proativa de riscos" da aula 05.

## 📌 Resumo para fixar

- **O que é:** um *workflow agent* é um fluxo de tarefas encadeadas com IA, aqui construído no n8n.
- **A lógica:** monitora e-mail → filtra "risco" → IA avalia (probabilidade e impacto de 1 a 5) → registra → responde.

## 🗝️ Palavras novas

| Termo | Em palavras simples |
|---|---|
| [[Agente de fluxo de trabalho]] | Fluxo automatizado que executa tarefas em sequência usando IA |
| [[Gatilho (trigger)]] | O evento que inicia o fluxo (aqui, um e-mail com "risco") |
| [[Registro de riscos]] | A planilha ou documento com todos os riscos do projeto |

## ✅ Teste-se

1. **P:** O que dispara o fluxo?
   **R:** Um e-mail cujo assunto contém a palavra "risco".
2. **P:** O que a IA faz com o e-mail?
   **R:** Categoriza, descreve, avalia (probabilidade e impacto de 1 a 5) e propõe resposta.
3. **P:** Quais os 2 últimos passos?
   **R:** Atualizar o registro de riscos e responder a quem enviou.

## 🔗 Para continuar

- [[09 - Caso Manus - Avaliando os Resultados]]
- [[11 - Caso n8n - Estruturando o Fluxo]]
- [[_Índice Como Criar Agentes de IA]]
