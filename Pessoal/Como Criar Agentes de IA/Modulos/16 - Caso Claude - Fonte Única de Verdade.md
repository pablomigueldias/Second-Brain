---
tema: "Avaliando os resultados: geração de uma fonte única de verdade no projeto"
curso: "Como Criar Agentes de IA"
fonte: "gravacao"
origem: "LinkedIn Learning — instrutor Ricardo Vargas"
data: 2026-06-17
tags: [estudo, ia, agentes-de-ia, claude, caso-pratico]
---

# Caso Claude — Gerando a Fonte Única de Verdade

> Em uma frase: o agente analisa, mostra os achados, pede aprovação e reorganiza 111 arquivos em uma estrutura limpa e confiável.

## 👋 Vamos começar

Esta é a etapa de execução: o prompt preparado antes agora vira trabalho feito.

O ponto a observar é que o Claude segue **exatamente** o prompt em fases: analisar, perguntar, mostrar, confirmar e agir. Enquanto isso, você acompanha tudo pelo painel de progresso, à direita.

```mermaid
flowchart LR
    A["Analisar"] --> B["Perguntar"]
    B --> C["Mostrar"]
    C --> D["Confirmar"]
    D --> E["Agir"]
```

> [!definicao] Fonte única de verdade
> Uma **fonte única de verdade** é o ponto de chegada deste caso: em vez de 100+ arquivos contraditórios, uma estrutura limpa e confiável, com uma "versão oficial" dos documentos.

## 🛠️ O que aconteceu, passo a passo

O trabalho se dividiu em seis momentos, da leitura dos arquivos ao resultado final. Em cada ponto importante, o agente parou para ouvir você.

### 1. Indexação e plano

O agente **indexou e leu** os arquivos. Com isso, montou um plano de **6 etapas**, visível no painel.

### 2. As perguntas certas

Antes de analisar, o agente alinhou o objetivo com três perguntas:

| Pergunta do agente | Resposta |
|---|---|
| O que você quer ver? | "contradições" |
| Priorizar algo? | "não, tudo igual" |
| Formato final? | "um PDF com o resumo" |

### 3. Análise dos 10 primeiros arquivos

Como o prompt mandou, o agente **analisou só os 10 primeiros** arquivos e **mostrou 5 padrões** de contradição.

> [!exemplo] Os 5 padrões encontrados
> - **Orçamento:** 3 orçamentos diferentes ao mesmo tempo.
> - **Escopo:** app mobile ora dentro, ora fora do escopo.
> - **Prazo:** pelo menos 3 datas de *go-live* diferentes.
> - **Metas:** metas de sucesso reescritas sem referência às anteriores.
> - **Liderança:** até o nome do líder da equipe variava (Sarah Chen / Dave Kim…).

### 4. Parada para confirmação

Com os padrões na mesa, o agente **parou e pediu confirmação** antes de seguir:

- **Agente:** "estou no caminho certo, posso analisar o resto?"
- **Resposta:** "pode analisar tudo".

### 5. Reorganização

Com o sinal verde, o agente **reorganizou** os arquivos e **pediu autorização** para remover as pastas vazias.

> [!atenção] A aprovação continua até o fim
> O "pode analisar tudo" não dispensou novos checkpoints: para remover pastas, o agente pediu autorização de novo.

### 6. Resultado final

Ao final, eram **111 arquivos organizados**, distribuídos assim:

| Item | Resultado |
|---|---|
| Documentos na "versão oficial" | **13** |
| Documentos em "delete" | **97** |
| Resumo executivo, na raiz | **1** |
| **Total de arquivos organizados** | **111** |

Além disso, 39 pastas foram removidas e foi gerado mais um PDF, com a análise detalhada.

> 💡 **Guarde isto:** de 100+ arquivos contraditórios para uma **fonte única de verdade**, com você aprovando em cada checkpoint. O Cowork ainda está em beta, mas já é um aliado enorme.

---

## 🧠 Por que isso importa pra você

Este caso fecha os 3 casos práticos do curso. São três sabores diferentes de agente para três problemas reais:

| Agente | Problema que resolve |
|---|---|
| **Manus** | Criar artefatos |
| **n8n** | Automatizar um processo |
| **Claude** | Organizar e analisar |

## 📌 Resumo pra fixar

- O agente seguiu o prompt em fases e respeitou os checkpoints.
- Saída: "versão oficial" (13) + "delete" (97) + resumo executivo = 111 organizados.
- Resultado: uma fonte única de verdade, com aprovação humana no caminho.

## 🗝️ Palavras novas (do jeito simples)

> [!definicao] [[Indexação]]
> O agente "lê e cataloga" os arquivos para poder analisá-los.

> [!definicao] [[Painel de progresso]]
> A visão em tempo real das etapas que o agente executa.

> [!definicao] [[Beta]]
> Versão ainda em testes, sujeita a melhorias.

## ✅ Teste-se (pra enraizar)

1. **P:** O que o agente fez antes de reorganizar tudo?
   **R:** Analisou os 10 primeiros, mostrou 5 padrões e pediu confirmação.
2. **P:** Qual foi o resultado em números?
   **R:** 13 oficiais, 97 em "delete", 39 pastas removidas, 111 organizados + resumo.
3. **P:** Quais os 3 casos práticos do curso?
   **R:** Manus (artefatos), n8n (processo automatizado), Claude (organizar/analisar).

## 🔗 Para continuar

- [[15 - Caso Claude - Estruturando Pastas e Prompt]]
- [[17 - A Força de Trabalho de Silício]]
- [[_Índice Como Criar Agentes de IA]]
