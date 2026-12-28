---
titulo: "Limpeza de dados em Python: qualidade e problemas comuns nos datasets"
tags: [python, dados, fundamentos, conceitos, estudo, limpeza-de-dados]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 5
conceitos: [Limpeza de dados (Data Cleaning), Qualidade dos dados, Dataset, Valores ausentes, Dados duplicados, Valores inconsistentes, Formatos incorretos]
---

# Limpeza de dados em Python: qualidade e problemas comuns nos datasets

> [!resumo] Do que se trata
> A aula apresenta a limpeza de dados (Data Cleaning) como a etapa anterior à análise em que se examina o conjunto de dados para identificar e corrigir problemas. Mostra por que a qualidade dos dados determina a qualidade dos resultados e detalha os quatro problemas mais comuns nos datasets: valores ausentes, dados duplicados, valores inconsistentes e formatos incorretos. Conclui que só com dados organizados, consistentes e completos é possível fazer análises confiáveis e treinar bem um modelo de previsão.

## Para lembrar

- **Limpeza de dados (Data Cleaning) é a etapa anterior à análise em que se examina o conjunto de dados para identificar possíveis problemas e corrigi-los.**
- **Valores ausentes são células sem informação, porque o dado não foi coletado ou se perdeu no armazenamento, e afetam médias e análises estatísticas.**
- **Registros duplicados surgem de importações de arquivos, integrações entre sistemas ou erros de processamento e alteram contagens e médias.**
- **Valores sem padrão uniforme, como 'São Paulo', 'Sao Paulo' e 'SP', podem ser interpretados pelo sistema como valores diferentes, embora representem a mesma cidade.**
- **Datas armazenadas como texto, números misturados com caracteres e valores monetários com símbolos são exemplos de formatos incorretos.**

## O que esta nota responde

- O que é limpeza de dados e por que ela vem antes da análise?
- Quais são os problemas mais comuns em um dataset e como reconhecer cada um?
- Como dados duplicados, ausentes ou inconsistentes afetam os resultados da análise e o modelo de previsão?

## Conceitos

**Limpeza de dados (Data Cleaning)** · **Qualidade dos dados** · **Dataset** · **Valores ausentes** · **Dados duplicados** · **Valores inconsistentes** · **Formatos incorretos**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Qualidade, limpeza e problemas dos dados | ▪▪ |
| Tipos de problemas e limpeza essencial | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Limpeza de dados (Data Cleaning)** | Etapa anterior à análise em que se examina o conjunto de dados para identificar possíveis problemas e corrigi-los. |
| **Datasets** | Conjuntos de dados. |
| **Valores ausentes** | Acontecem quando determinadas células da tabela, como a de um arquivo CSV, não possuem informação. |
| **Dados duplicados** | Ocorrem quando o mesmo registro aparece mais de uma vez no conjunto de dados. |
| **Valores inconsistentes** | Aparecem quando os dados não seguem um padrão uniforme. |
| **Formatos incorretos** | Acontecem quando os dados estão armazenados em um formato diferente do esperado. |

## Pegadinhas

- Valor inconsistente não é o mesmo que formato incorreto: inconsistente é a falta de padrão uniforme (São Paulo, Sao Paulo, SP); formato incorreto é o dado armazenado em formato diferente do esperado (data como texto).
- `São Paulo`, `Sao Paulo` e `SP` representam a mesma cidade, mas o sistema pode interpretá-los como valores diferentes.
- A limpeza vem antes da análise e dos gráficos, não depois: só com os dados organizados, consistentes e completos a análise fica mais confiável.
- Valor ausente é célula sem informação; dado duplicado é o mesmo registro aparecendo mais de uma vez.

## Teste-se

> [!question]- O que é limpeza de dados (Data Cleaning)?
> É a etapa anterior à análise em que se examina o conjunto de dados para identificar possíveis problemas e corrigi-los.

> [!question]- Quais tarefas podem ser feitas durante a limpeza?
> Remover registros duplicados, tratar valores faltantes, corrigir o formato dos dados e identificar valores inconsistentes.

> [!question]- Por que uma coluna de idade pode ter registros vazios?
> Porque os dados não foram coletados ou porque foram perdidos durante o processo de armazenamento.

> [!question]- Em que situações podem surgir dados duplicados?
> Em importações de arquivos, integrações entre sistemas e erros de processamento.

> [!question]- Quais são exemplos de formatos incorretos?
> Datas que aparecem como texto, números misturados com caracteres e valores monetários com símbolos ou separadores inconsistentes.

> [!question]- Por que a limpeza é uma das etapas mais importantes da análise?
> Porque a qualidade dos resultados depende da qualidade dos dados utilizados.

## Conteúdo

### Limpeza e preparação de dados em Python

A limpeza e a preparação de dados são a etapa que garante a qualidade dos dados antes da análise. Com esse tópico, o estudo da programação em Python avança em direção ao objetivo principal, que é a análise de dados.

Quando se começa a aprofundar nessa área, a qualidade dos dados passa a ser uma parte muito importante do trabalho, e existem diversas ferramentas para cuidar dela e da limpeza.

### Por que a qualidade dos dados importa

Depois de aprender a ler, manipular e visualizar os dados, surge uma etapa muito importante do processo de análise: a limpeza. Antes de realizar qualquer análise ou criar gráficos, é fundamental verificar se os dados possuem boa qualidade.

Na prática, os dados raramente chegam perfeitamente organizados. No mundo real, é comum que eles contenham:

- erros;
- valores faltando;
- registros duplicados;
- formatos inconsistentes.

Esse é praticamente o estado normal dos dados: difícil é encontrar um conjunto em que tudo esteja perfeito.

Se esses problemas não forem tratados, as análises podem gerar resultados incorretos. Por isso, trabalhar com dados de baixa qualidade traz o risco de produzir e divulgar interpretações erradas. Cada tipo de problema tem o seu efeito:

| Problema nos dados | Consequência na análise |
|---|---|
| Valores errados | Podem distorcer os cálculos estatísticos |
| Dados incompletos | Podem afetar inclusive o modelo de previsão |
| Registros duplicados | Podem alterar contagens, médias e outros dados |

### O que é a limpeza de dados

Por esse motivo, antes de iniciar qualquer análise, existe uma etapa chamada **limpeza de dados**, também conhecida como **Data Cleaning**.

> [!definicao] Limpeza de dados (Data Cleaning)
> Etapa anterior à análise em que se examina o conjunto de dados para identificar possíveis problemas e corrigi-los.

Durante a limpeza, é possível realizar diversas tarefas:

- remover registros duplicados;
- tratar valores faltantes;
- corrigir o formato dos dados;
- identificar valores inconsistentes.

O objetivo, no fim das contas, é sempre o mesmo: garantir que o conjunto de dados esteja confiável, claro e simples o suficiente para permitir uma boa análise, sem confundir o modelo.

> [!atenção] A qualidade do resultado depende da qualidade dos dados
> A limpeza é considerada uma das etapas mais importantes do processo de análise, porque a qualidade dos resultados depende da qualidade dos dados utilizados.

### Problemas comuns nos datasets

Entendida a importância da qualidade dos dados, que afeta diretamente o resultado final e a previsão, o passo seguinte é conhecer os problemas mais comuns nos conjuntos de dados, chamados de **datasets**.

Os datasets comumente vêm com valores:

- ausentes;
- duplicados;
- inconsistentes;
- incorretos.

Esses problemas podem comprometer a análise, e por isso é necessário saber reconhecê-los.

#### Valores ausentes

Os **valores ausentes** são um dos problemas mais frequentes. Eles acontecem quando determinadas células da tabela, como a de um arquivo CSV, não possuem informação.

Uma coluna de idade, por exemplo, pode ter registros vazios porque os dados não foram coletados ou porque foram perdidos durante o processo de armazenamento. Esses **valores ausentes** afetam os cálculos, como as médias, e as análises estatísticas.

### Dados duplicados

Outro problema são os **dados duplicados**, que ocorrem quando o mesmo registro aparece mais de uma vez no conjunto de dados. As duplicações podem surgir em situações como:

- importações de arquivos;
- integrações entre sistemas;
- erros de processamento.

Se os registros duplicados não forem removidos, eles podem distorcer os resultados, que é justamente o que se quer evitar.

### Valores inconsistentes

Já os **valores inconsistentes** aparecem quando os dados não seguem um padrão uniforme.

> [!exemplo] A mesma cidade escrita de três formas
> Em uma coluna de cidade, podemos encontrar registros como:
> - `São Paulo`, com acento;
> - `Sao Paulo`, sem acento;
> - `SP`.
>
> Embora todos representem a mesma cidade, o sistema pode interpretá-los como valores diferentes, o que dificulta a análise.

### Formatos incorretos

Também muito comuns, os **formatos incorretos** acontecem quando os dados estão armazenados em um formato diferente do esperado. Por exemplo:

- datas que aparecem como texto;
- números misturados com caracteres;
- valores monetários que contêm símbolos ou separadores inconsistentes.

### Por que a limpeza de dados é essencial

A etapa de qualidade e limpeza de dados facilita a nossa vida, mas facilita também a vida do modelo.

> [!exemplo] O modelo aprende com o que recebe
> É como se estivéssemos dando as informações para o modelo. Se entregamos uma informação ruidosa, cheia de problemas e inconsistente, como ele vai aprender corretamente? Assim fica difícil até para nós, humanos, quanto mais para um modelo, um algoritmo de previsão.

Por isso, identificar e corrigir esses problemas é uma parte essencial da limpeza de dados. Somente depois que os dados estão organizados, consistentes e completos é que podemos realizar as análises de forma mais confiável e construir resultados mais precisos.

```mermaid
flowchart LR
    A["Dados com problemas"] --> B["Identificar os problemas"]
    B --> C["Corrigir os problemas"]
    C --> D["Dados organizados, consistentes e completos"]
    D --> E["Análises mais confiáveis"]
    E --> F["Resultados mais precisos"]
```
