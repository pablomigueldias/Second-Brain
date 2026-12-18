---
tema: "Visão geral do caso: quando os dados de seu projeto estão caóticos"
curso: "Como Criar Agentes de IA"
fonte: "gravacao"
origem: "LinkedIn Learning — instrutor Ricardo Vargas"
data: 2026-06-17
tags: [estudo, ia, agentes-de-ia, claude, caso-pratico]
---

# Caso Claude — Dados Caóticos (Projeto Phoenix)

> Em uma frase: o terceiro projeto — usar o Claude para trazer ordem a uma pasta com mais de 100 arquivos contraditórios.

## 👋 Vamos começar

Este caso mostra o que acontece quando alguém herda um projeto cuja documentação não é confiável, e prepara o terreno para usar o Claude na solução.

Imagine o pesadelo: você é "jogado de paraquedas" num projeto em andamento porque o gerente anterior saiu de repente. Você junta toda a documentação que encontra e, em vez de clareza, encontra o **caos**.

Esse é o **Projeto Phoenix**.

## 🛠️ O problema: o caos do Phoenix

O problema do Phoenix é documental: a pasta do projeto tem **mais de 100 arquivos** sem organização, e eles se contradizem.

As contradições aparecem em quatro frentes:

| Frente | O que a pasta contém |
|---|---|
| **EAP/WBS** (estrutura analítica do projeto) | **12 versões** diferentes |
| **Termo de abertura** do projeto | **8 termos**, todos diferentes |
| **Orçamento** | **US$ 450 mil**, **US$ 500 mil** e **US$ 380 mil**, em documentos distintos |
| **Escopo** | Respostas **conflitantes** espalhadas pelos arquivos |

> [!exemplo] Uma dúvida de escopo sem resposta
> O app mobile entra ou não no projeto? Dependendo do arquivo consultado, a resposta muda.

### O diagnóstico: falta uma fonte única de verdade

Todos esses sintomas têm a mesma origem, e ela tem nome.

> [!definicao] Fonte única de verdade
> Uma referência consolidada e confiável.

O Phoenix é o caso clássico de projeto que **não tem uma fonte única de verdade**. O encadeamento é este:

```mermaid
flowchart LR
    A["100+ arquivos sem organização"] --> B["Versões, orçamentos e escopos conflitantes"]
    B --> C["Sem fonte única de verdade"]
    C --> D["Sem confiança na documentação"]
    D --> E["Impossível tomar decisões sólidas"]
```

> [!atenção] Guarde isto
> Sem confiar na própria documentação, é impossível tomar decisões sólidas: liderar sobre contradições não funciona.

---

## 🧠 Por que isso importa para você

O Phoenix não é uma exceção: documentação caótica é realidade em quase todo projeto herdado.

É aqui que a IA entra. Na próxima aula, o Claude vai ler e analisar cada arquivo e trazer clareza, um uso de IA que poupa dias de trabalho manual frustrante.

## 📌 Resumo para fixar

- **Cenário:** assumir um projeto e herdar 100+ arquivos contraditórios (Phoenix).
- **Sintomas:** várias versões de EAP, orçamentos e escopos conflitantes.
- **Diagnóstico:** falta de **fonte única de verdade**.

## 🗝️ Palavras novas (do jeito simples)

| Termo | O que significa |
|---|---|
| **[[Fonte única de verdade]]** | Uma referência consolidada e confiável. |
| **[[EAP / WBS]]** | Estrutura Analítica do Projeto: a decomposição do trabalho em partes. |
| **[[Termo de abertura]]** | Documento que autoriza e define o projeto (*project charter*). |

## ✅ Teste-se (para enraizar)

1. **P:** Qual o problema central do Projeto Phoenix?
   **R:** Caos documental: 100+ arquivos contraditórios, sem fonte única de verdade.

2. **P:** Dê 2 exemplos de contradição.
   **R:** Orçamento com 3 valores diferentes; escopo do app mobile com respostas conflitantes.

3. **P:** Por que isso impede liderar bem?
   **R:** Não dá para decidir com confiança sobre uma base de contradições.

## 🔗 Para continuar

- [[13 - Caso n8n - Teste Real]]
- [[15 - Caso Claude - Estruturando Pastas e Prompt]]
- [[_Índice Como Criar Agentes de IA]]
