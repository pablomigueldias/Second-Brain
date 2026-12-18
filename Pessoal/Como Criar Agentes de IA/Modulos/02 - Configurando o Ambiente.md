---
tema: "Configurando seu ambiente para construir agentes de IA"
curso: "Como Criar Agentes de IA"
fonte: "gravacao"
origem: "LinkedIn Learning — instrutor Ricardo Vargas"
data: 2026-06-17
tags: [estudo, ia, agentes-de-ia, ferramentas, setup]
---

# Configurando o Ambiente

> Em uma frase: você vai deixar prontas as 3 ferramentas que usaremos no curso. Sem elas, não dá para acompanhar as demonstrações ao vivo.

## 👋 Vamos começar

Esta aula prepara o "laboratório" do curso: as contas e ferramentas necessárias antes de qualquer demonstração.

> [!exemplo] A cozinha montada
> Não dá para aprender a cozinhar só assistindo: você precisa da cozinha montada para cozinhar junto. Esta aula é exatamente isso, arrumar a sua cozinha.

Reserve alguns minutos agora para criar as contas. As próximas partes do curso (2, 3 e 4) são **demonstrações ao vivo**, e a ideia é que você faça cada passo **junto com o instrutor**.

---

## 📖 As três ferramentas, passo a passo

O ambiente é formado por três ferramentas, cada uma com um papel próprio no fluxo de trabalho. A tabela dá a visão geral; em seguida, cada uma é explicada em detalhe: **o que é** e **por que** ela entra no nosso fluxo.

| Ferramenta | Onde criar a conta | Papel no curso |
|---|---|---|
| [[Manus]] | `manus.im` | Criar e orquestrar os agentes de IA |
| [[n8n]] | `n8n.io` | Montar os pipelines que alimentam os agentes |
| [[Claude Code]] | `claude.ai` | Colaborar na organização de arquivos e nas análises |

### 1. Manus: quem comanda os agentes

O **[[Manus]]** (em `manus.im`) é a plataforma onde vamos **criar e orquestrar** os agentes de IA. É a primeira conta a criar.

A palavra importante aqui é "orquestrar":

> [!definicao] Orquestrar
> Reger, como um maestro. O Manus coordena os agentes e a ordem em que cada coisa acontece, para que juntos resolvam o problema.

### 2. n8n: a esteira de automação

O **[[n8n]]** (em `n8n.io`) é uma ferramenta poderosa de **automação de fluxos de trabalho**, nascida na Alemanha. É a segunda conta a criar, e é com ela que montamos os **pipelines** que alimentam os agentes.

> [!definicao] Pipeline
> Uma sequência de etapas encaixadas que roda sozinha, como uma **esteira de fábrica**: ninguém precisa ficar empurrando.

> [!exemplo] Uma esteira para e-mails
> Quando chega um e-mail, a esteira lê o conteúdo, analisa o risco e registra o resultado, tudo em sequência e de forma automática.

```mermaid
flowchart LR
    A["Chega um e-mail"] --> B["Ler o conteúdo"]
    B --> C["Analisar o risco"]
    C --> D["Registrar"]
```

> [!TIP] Na prática
> No n8n, você monta essa esteira arrastando blocos (**nós**) e ligando um no outro. É o que vai dar "braços e pernas" para os agentes agirem no mundo real.

### 3. Claude: o assistente colaborativo

O **[[Claude Code]]** (em `claude.ai`) é o nosso **assistente colaborativo** ("co-work"), e a terceira conta a criar. Ele ajuda em tarefas como **organizar arquivos** e **apoiar análises**. É o parceiro que pensa junto com você.

### E quanto custa?

Montar esse ambiente pesa pouco no bolso. A maioria dessas ferramentas é **gratuita** ou tem planos mensais de **custo bem baixo**.

Além disso, várias oferecem **versão de teste**, mais do que suficiente para os nossos exercícios.

---

## 🧠 Por que isso importa para você

O segredo do curso está na prática. O instrutor introduz os conceitos, mas o **coração** é a **prática**: você aprende de verdade **construindo, testando e experimentando** ao lado dele.

> [!atenção] Deixe tudo pronto agora
> Quem chega às demonstrações com as ferramentas configuradas aproveita o curso inteiro. Quem não chega fica só assistindo de fora.

## 📌 Resumo para fixar

- São três ferramentas: **Manus** (orquestra agentes), **n8n** (automação/pipelines) e **Claude** (assistente de análise e organização).
- A maioria é grátis ou de baixo custo, com versões de teste.
- O curso é **mão na massa**: configure tudo antes das partes 2, 3 e 4.

## 🗝️ Palavras novas (do jeito simples)

| Termo | O que significa |
|---|---|
| **[[Orquestração de agentes]]** | Coordenar quem faz o quê e em que ordem, como um maestro rege a orquestra. |
| **[[Pipeline de automação]]** | Uma "esteira" de etapas que rodam em sequência, automaticamente. |
| **[[n8n]]** | Ferramenta low-code para montar essas esteiras arrastando blocos. |

## ✅ Teste-se (para enraizar)

1. **P:** O que faz o Manus no curso?
   **R:** Cria e orquestra (coordena) os agentes de IA.
2. **P:** O que é um pipeline, na analogia da aula?
   **R:** Uma esteira de fábrica: etapas em sequência que rodam sozinhas.
3. **P:** Para que serve o n8n?
   **R:** Montar os pipelines de automação que alimentam os agentes.
4. **P:** Qual o papel do Claude aqui?
   **R:** Assistente colaborativo para organizar arquivos e apoiar análises.
5. **P:** Por que configurar tudo antes?
   **R:** As partes 2, 3 e 4 são demos ao vivo; sem as ferramentas, você não faz os exercícios junto.

## 🔗 Para continuar

- [[01 - Introdução]]
- [[_Índice Como Criar Agentes de IA]]
