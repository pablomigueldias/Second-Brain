---
titulo: "Tratamento de valores ausentes (NaN) com Pandas: identificação, remoção e preenchimento"
tags: [python, pandas, dados, estudo, caso-pratico]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 8
conceitos: [Valores ausentes (NaN), Limpeza de dados, Contagem de ausentes com isnull().sum(), Remoção de registros com dropna(), Preenchimento com fillna(), Média e mediana como estimativas, Verificação do tratamento com isna().sum()]
---

# Tratamento de valores ausentes (NaN) com Pandas: identificação, remoção e preenchimento

> [!resumo] Do que se trata
> A aula explica o que são valores ausentes (NaN) em um dataset, por que eles prejudicam cálculos e modelos de aprendizado de máquina e como contá-los por coluna com df.isnull().sum(). Em seguida, mostra duas formas de tratá-los no Pandas: remover as linhas incompletas com dropna() ou preencher os campos com média, mediana ou valor mais comum usando fillna(), com o exemplo da coluna Age. Por fim, verifica o resultado com df.isna().sum() e discute a importância da etapa e a escolha da técnica conforme o tipo de dado e o objetivo da análise.

## Para lembrar

- **NaN (Not a Number) é o valor especial que representa dados ausentes ou desconhecidos; o Pandas o atribui automaticamente aos campos vazios ao carregar arquivos CSV ou Excel.**
- **df.isnull().sum() retorna a quantidade de valores ausentes por coluna, porque isnull() gera booleanos e sum() os soma como números.**
- **df.dropna() remove qualquer linha com pelo menos um NaN, o que pode reduzir muito a quantidade de dados quando há muitos valores ausentes.**
- **df\["Age"] = df\["Age"].fillna(df\["Age"].mean()) substitui as idades ausentes pela média das idades disponíveis.**
- **A escolha entre média, mediana e valor mais comum para preencher ausentes depende do tipo de dado e do objetivo da análise; a média é comum em variáveis numéricas.**

## O que esta nota responde

- Como descubro quantos valores ausentes existem em cada coluna de um DataFrame?
- Quando devo remover as linhas com NaN e quando é melhor preencher os valores?
- Como preencho os valores ausentes de uma coluna numérica com a média no Pandas?

## Conceitos

**Valores ausentes (NaN)** · **Limpeza de dados** · **Contagem de ausentes com isnull().sum()** · **Remoção de registros com dropna()** · **Preenchimento com fillna()** · **Média e mediana como estimativas** · **Verificação do tratamento com isna().sum()**

## Mapa da aula

| Assunto | Prova |
|---|---|
| NaN: conceito, motivos e contagem | ▪▪ |
| Decisão, remoção e preenchimento de ausentes | ▪▪ |
| Preenchimento com média, verificação e escolha | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **NaN (Not a Number)** | Valor especial que representa os valores ausentes ou desconhecidos em um dataset. Indica que um determinado campo não possui informação disponível. |
| **df.isnull()** | Analisa todo o DataFrame e verifica, célula por célula, se existe um valor ausente. O resultado é uma tabela de valores booleanos: True indica valor ausente e False indica valor presente. |
| **Remoção dos valores ausentes** | Excluir os registros que possuem dados faltantes. No Pandas, é feita com a função dropna(). |
| **Preenchimento de valores ausentes** | Estratégia que substitui os dados faltantes por outro valor, que pode ser a média, a mediana ou o valor mais comum. |
| **fillna()** | Substitui os valores NaN por outro valor. |

## Pegadinhas

- Em df.isnull(), True indica valor ausente, não valor presente; False é que indica valor presente.
- df.isnull() sozinho não conta nada: devolve uma tabela de booleanos. Quem soma os ausentes de cada coluna é o .sum().
- dropna() remove a linha com pelo menos um NaN, não só as linhas totalmente vazias.
- dropna() exclui os registros com dados faltantes; fillna() mantém os registros e substitui os NaN por outro valor.
- Preencher Age com a média zera os ausentes só dessa coluna; a instrução não trata Cabin nem Embarked.
- Cabin é a coluna com mais ausentes (687), não Age (177); Embarked tem apenas 2.

## Teste-se

> [!question]- Por que valores ausentes atrapalham a análise?
> Porque operações como média e soma podem ser afetadas pela presença de NaN. Além disso, muitos modelos de aprendizado de máquina normalmente não conseguem trabalhar bem com valores ausentes.

> [!question]- Qual comando conta os valores ausentes por coluna e por que a soma funciona?
> df.isnull().sum(). A soma funciona porque os valores booleanos gerados por isnull() podem ser tratados como números.

> [!question]- Quantos valores ausentes há em Age, Cabin e Embarked?
> Age tem 177, Cabin tem 687 e Embarked tem 2.

> [!question]- Quando remover linhas com dropna() não é uma boa estratégia?
> Quando o dataset possui muitos valores ausentes, porque remover todas essas linhas pode reduzir muito a quantidade de dados disponíveis.

> [!question]- Como preencher os ausentes de Age com a média?
> Com df\["Age"] = df\["Age"].fillna(df\["Age"].mean()). O mean() calcula a média da coluna e o fillna() usa esse valor no lugar dos NaN.

> [!question]- Para que tipo de variável o preenchimento com a média é bastante comum, e por quê?
> Para variáveis numéricas. A média funciona como uma estimativa que preenche os ausentes sem distorcer muito a distribuição dos dados.

## Conteúdo

### Tratamento de valores ausentes

O tratamento de valores ausentes é um dos próximos passos da limpeza de dados, logo depois de explorar a estrutura do dataset e identificar os possíveis problemas. Ele serve para lidar com os campos sem informação antes de realizar análises mais sofisticadas.

Esses valores aparecem com frequência em datasets reais e, em muitos casos, são representados pelo termo **NaN**.

> [!definicao] NaN (*Not a Number*)
> Valor especial que representa os valores ausentes ou desconhecidos em um dataset. Ele indica que um determinado campo não possui informação disponível.

Em um dataset, por exemplo, alguns registros podem não ter idade, valor de pagamento ou qualquer outra informação. Em vez de deixar o campo vazio, o sistema utiliza o `NaN` para indicar que aquele valor é ausente ou desconhecido.

No Pandas, isso acontece automaticamente. Ao carregar arquivos CSV, Excel ou outro tipo de dataset, ele identifica os campos vazios e os representa internamente como `NaN`.

### Por que tratar os valores ausentes

Os valores ausentes podem causar ruídos e problemas durante a análise, por dois motivos principais:

- **Cálculos afetados:** muitas operações, como média e soma, podem ser afetadas pela presença de `NaN`.
- **Modelos prejudicados:** muitos modelos de aprendizado de máquina normalmente não conseguem trabalhar bem com valores ausentes.

Por isso, durante a limpeza, é preciso identificar onde existem valores `NaN` e decidir como tratá-los. Há dois caminhos possíveis, conforme o caso:

- **remover** os registros completos;
- **substituir** os valores ausentes por estimativas, como a média ou a mediana da coluna.

```mermaid
flowchart LR
    A["Identificar os valores NaN"] --> B{"Como tratar?"}
    B --> C["Remover os registros completos"]
    B --> D["Substituir por estimativas"]
    D --> E["Média ou mediana da coluna"]
```

> [!atenção] Etapa fundamental
> O mais importante é identificar e tratar os `NaN`, porque essa é uma etapa fundamental na preparação dos dados.

### Contando os valores ausentes por coluna

Para descobrir quantos valores ausentes existem em cada coluna do DataFrame, usa-se o comando:

```python
df.isnull().sum()
```

Ele funciona em duas partes:

- **`df.isnull()`**: o Pandas analisa todo o DataFrame e verifica, célula por célula, se existe um valor ausente. O resultado é uma tabela de valores booleanos, em que `True` indica que o valor está ausente e `False` indica que o valor está presente.
- **`.sum()`**: aplicado em seguida, soma quantos valores ausentes existem em cada coluna. Isso é possível porque valores booleanos podem ser tratados como números.

O resultado final é, portanto, a quantidade de valores `NaN` em cada coluna do dataset.

### Interpretando o resultado

Várias colunas do dataset não possuem valores ausentes, o que é ótimo para a análise: todas elas têm 891 valores preenchidos.

Por outro lado, algumas colunas têm dados faltantes:

| Coluna | Valores ausentes |
|---|---|
| `Age` | 177 |
| `Cabin` | 687 |
| `Embarked` | 2 |

No caso de `Age`, isso significa que a idade de vários passageiros não foi registrada.

Essa análise é importante também porque permite identificar rapidamente quais colunas possuem valores ausentes.

Essa análise identifica rapidamente quais colunas possuem problemas de dados incompletos e, a partir dessa informação, permite decidir como tratar esses valores.

A decisão depende do objetivo da análise que está sendo feita com o dataset. Vale se perguntar:

- `Age` é uma característica importante para a nossa análise?
- `Cabin` é uma informação importante?
- Apenas dois dados faltantes em `Embarked` vão realmente fazer diferença no nosso código?

Quando entendemos o problema, o nosso objetivo e o que é importante para ele, conseguimos decidir como trabalhar com essas informações.

### Remoção de valores ausentes

Existem diversas formas de tratar dados faltantes. Uma das mais rápidas e simples, depois de identificar que eles existem, é a **remoção dos valores ausentes**: excluir os registros que possuem dados faltantes.

No Pandas, isso é feito com a função `dropna()`:

```python
df_limpo = df.dropna()
df_limpo.head()
```

O primeiro comando cria um novo DataFrame, chamado `df_limpo` (nome de variável escolhido na aula), contendo apenas as linhas que possuem todos os valores preenchidos. Ou seja, qualquer linha com pelo menos um valor `NaN` é removida. Por isso, os registros que tinham dados ausentes em colunas como `Age`, `Cabin` e `Embarked` não são incluídos no novo DataFrame.

Já o segundo comando usa a função `head()`, que, como visto anteriormente, mostra apenas as cinco primeiras linhas do dataset. Com ela, vemos rapidamente como ficou o conjunto de dados após a limpeza.

Na saída aparecem alguns dos registros que permaneceram no dataset. Todos eles possuem informações completas em todas as colunas, incluindo idade, cabine e porto de embarque.

> [!atenção] Use a remoção com cautela
> Embora a técnica seja simples, se o dataset possui muitos valores ausentes, remover todas essas linhas pode reduzir muito a quantidade de dados disponíveis. Nesse caso, não é uma estratégia interessante.

### Preenchimento de valores ausentes

Como a remoção pode reduzir muito o conjunto de dados, em muitos casos se utiliza uma estratégia mais interessante: o **preenchimento de valores ausentes**, que substitui os dados faltantes por outro valor. Esse valor pode ser:

- a média;
- a mediana;
- o valor mais comum.

A escolha depende muito do tipo de dado e do objetivo da análise.

#### Exemplo: preenchendo a coluna `Age` com a média

Para preencher as idades que não foram registradas, a instrução é:

```python
df["Age"] = df["Age"].fillna(df["Age"].mean())
```

A instrução é grande, mas não é difícil. Ela pode ser lida por partes:

- `df["Age"]` seleciona a coluna `Age` do DataFrame, que é a idade;
- `fillna()` substitui os valores `NaN` por outro valor;
- `df["Age"].mean()` calcula a média da coluna `Age`, que é o valor usado nessa substituição.

Com `fillna`, calculamos a média das idades disponíveis no dataset e a usamos para substituir todos os valores ausentes da coluna `Age`.

Esse tipo de abordagem é bastante comum em análise de dados, principalmente quando trabalhamos com **variáveis numéricas**. A média funciona como uma estimativa para preencher os valores ausentes sem distorcer muito a distribuição dos dados.

### Verificando o resultado

Depois do preenchimento, verificamos quantos valores ausentes ainda existem:

```python
df.isna().sum()
```

Como todos os valores ausentes de `Age` foram preenchidos pela média, o resultado agora é zero: não existem mais valores faltantes nessa coluna.

### Por que essa etapa importa

O tratamento de valores ausentes é uma etapa muito importante da limpeza de dados, porque garante que as análises posteriores possam ser realizadas sem problemas causados por dados incompletos.

### Qual técnica escolher

As técnicas utilizadas para lidar com valores ausentes incluem:

- a remoção;
- o preenchimento com a média;
- o preenchimento com a mediana;
- o preenchimento com a moda.

Além dessas, há sempre outras técnicas, mais sofisticadas e mais complexas. Por isso, a melhor escolha depende do seu tipo de problema.

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `data set → dataset`
