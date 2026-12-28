---
titulo: "Exploração inicial do dataset do Titanic com Pandas: head, info e describe"
tags: [python, pandas, dados, estudo, fundamentos, caso-pratico]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 11
conceitos: [Dataset do Titanic, DataFrame do Pandas, Leitura de CSV com `pd.read_csv()`, Visualização inicial com `df.head()`, Resumo da estrutura com `df.info()`, Valores ausentes, Resumo estatístico com `df.describe()`, Desvio padrão e quartis]
---

# Exploração inicial do dataset do Titanic com Pandas: head, info e describe

> [!resumo] Do que se trata
> A aula mostra como carregar o dataset do Titanic a partir de um CSV na internet com o Pandas e conhecer suas colunas com `df.head()`. Em seguida, usa o `df.info()` para ver a estrutura do DataFrame, os tipos de dados e os valores ausentes em colunas como `Age`, `Cabin` e `Embarked`. Por fim, explica como ler o resumo estatístico do `df.describe()`, com média, desvio padrão, valor mínimo, quartis e valor máximo, e por que explorar os dados antes de limpá-los.

## Para lembrar

- **`pd.read_csv(url)` lê um arquivo CSV diretamente da internet e carrega os dados em um DataFrame.**
- **`df.head()` retorna por padrão as 5 primeiras linhas (0 a 4); para ver outra quantidade, basta passar o número, como em `df.head(7)`.**
- **Comparar os valores não nulos de cada coluna no `df.info()` com o total de registros revela os dados ausentes: no Titanic, `Age` tem 177 idades faltando e `Cabin` só tem 204 valores preenchidos.**
- **A média de `Survived` é cerca de 0,38, o que indica que aproximadamente 38% dos passageiros sobreviveram.**
- **Quanto maior o desvio padrão (`std`), maior a variação dos dados em relação à média.**

## O que esta nota responde

- Como carrego um CSV da internet em um DataFrame do Pandas?
- Como descubro quais colunas têm valores ausentes usando o `df.info()`?
- Como interpreto a média, o desvio padrão, o mínimo e os quartis que aparecem no `df.describe()`?

## Conceitos

**Dataset do Titanic** · **DataFrame do Pandas** · **Leitura de CSV com `pd.read_csv()`** · **Visualização inicial com `df.head()`** · **Resumo da estrutura com `df.info()`** · **Valores ausentes** · **Resumo estatístico com `df.describe()`** · **Desvio padrão e quartis**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Carregar dataset e usar df.head() | ▪▪ |
| Colunas, dados ausentes e df.info() | ▪▪ |
| Tipos, valores ausentes e df.describe() | ▪▪ |
| Desvio padrão, quartis, extremos e utilidade | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **df.head()** | Função que mostra apenas as primeiras linhas do DataFrame. Permite visualizar rapidamente a estrutura da tabela, sem precisar imprimir todo o dataset. |
| **NaN** | Valor que indica que aquele dado está ausente. |
| **df.info()** | Função que fornece um resumo da estrutura do DataFrame. |
| **Non-null** | Significa simplesmente "não nulo": a contagem de registros que têm um valor preenchido naquela coluna. |
| **df.describe()** | Função que gera um resumo estatístico das colunas numéricas do DataFrame. |
| **Features** | Características úteis para nós. |
| **count** | Indica quantos valores existem em cada coluna. |
| **mean** | Mostra a média dos valores da coluna. |
| **Desvio padrão (std)** | Medida que indica o quanto os valores estão dispersos em relação à média. Quanto maior o desvio padrão, maior a variação dos dados. |
| **min** | Mostra o menor valor da coluna. |

## Pegadinhas

- df.info() resume a estrutura do DataFrame (linhas, colunas, não nulos, tipos); df.describe() resume as estatísticas das colunas numéricas.
- O número que o df.info() mostra por coluna é o de valores preenchidos, não o de ausentes: Age tem 714 não nulos, ou seja, 177 ausentes em 891.
- SibSp é o número de irmãos ou cônjuges a bordo; Parch é o número de pais ou filhos.
- df.head() sem argumento retorna 5 registros, nas linhas de 0 a 4, não de 1 a 5.
- "891 entries, 0 to 890" indica 891 linhas, não 890: o índice começa em 0.
- Cabin tem 204 valores preenchidos, não 204 ausentes: a maioria dos passageiros não possui informação de cabine.

## Teste-se

> [!question]- Quantas linhas o df.head() mostra por padrão e como ver mais?
> Mostra os cinco primeiros registros, linhas de 0 a 4. Para ver mais, coloca-se a quantidade nos parênteses, como em df.head(7).

> [!question]- Quais três informações o df.info() mostra para cada coluna?
> O nome da coluna, o número de valores não nulos e o tipo de dado armazenado nela.

> [!question]- Como identificar valores ausentes com o df.info()?
> Comparando o número de valores não nulos de cada coluna com o total de registros. Por exemplo, Age tem 714 de 891, então faltam 177 idades.

> [!question]- Quais colunas do Titanic a aula aponta com valores ausentes e qual é o caso mais grave?
> Age, Cabin e Embarked. O caso mais grave é Cabin, com apenas 204 valores preenchidos.

> [!question]- O que armazenam os tipos int64, float64 e object?
> int64 armazena números inteiros, float64 armazena números decimais e object geralmente armazena texto.

> [!question]- Por que explorar o dataset antes de limpar?
> Para descobrir se os dados são importantes, se são features e qual é a melhor estratégia para tratá-los.

## Conteúdo

### O dataset do Titanic

Para ver como a análise de dados funciona na prática, vamos trabalhar com um dataset real, disponível na internet: o **dataset do Titanic**. Ele reúne informações sobre os passageiros do navio e é muito utilizado em estudos de análise de dados e aprendizado de máquina.

É um conjunto de dados tão famoso que quem está começando na área com certeza vai, em algum momento, pegar esse dataset e tentar explorá-lo.

### Carregando os dados com o Pandas

O caminho do arquivo na internet até a tabela pronta para análise passa por estas etapas:

```mermaid
flowchart LR
    A["Importar o Pandas"] --> B["Guardar o endereço do CSV em url"]
    B --> C["Ler o arquivo com pd.read_csv(url)"]
    C --> D["Armazenar o DataFrame em df"]
    D --> E["Ver as primeiras linhas com df.head()"]
```

O primeiro passo é importar a biblioteca **Pandas**, responsável por ler e manipular os dados:

```python
import pandas as pd
```

Em seguida, criamos uma variável chamada `url`, que contém o endereço do arquivo CSV hospedado na internet. Esse arquivo está em um repositório público e traz as informações sobre os passageiros do Titanic. Não é um material criado para a aula: é um dataset que já existe online e que podemos utilizar para fazer análises.

Com o endereço guardado, usamos a função `pd.read_csv(url)`. Ela lê o arquivo CSV diretamente da internet e carrega os dados em uma estrutura já conhecida, o **DataFrame** do Pandas:

```python
df = pd.read_csv(url)
```

Isso significa que todas as informações do arquivo passam a estar organizadas em forma de tabela dentro do programa. O resultado fica armazenado na variável `df`, que agora representa o conjunto completo de dados do Titanic.

### Conhecendo o dataset com `df.head()`

Sempre que pegamos um dataset e começamos a análise, há alguns métodos e funções que usamos para conhecê-lo, verificando, por exemplo, se há valores faltantes ou inconsistentes. Entre os mais utilizados nessa etapa estão:

- `df.head()`
- `df.describe()`
- `df.info()`, já visto em aulas anteriores

> [!definicao] `df.head()`
> Função que mostra apenas as primeiras linhas do DataFrame. Permite visualizar rapidamente a estrutura da tabela, sem precisar imprimir todo o dataset.

Pode parecer bobagem, mas nunca é: essa função é muito útil durante a análise inicial.

```python
df.head()
```

Por padrão, ela retorna os cinco primeiros registros, ou seja, as linhas de `0` a `4`. Se quisermos mais linhas, basta definir a quantidade dentro dos parênteses. Para ver 7, 8 ou 9 registros, por exemplo, é só colocar o número desejado:

```python
df.head(7)
df.head(8)
df.head(9)
```

O retorno do `df.head()` é uma breve leitura das cinco primeiras linhas do dataset que acabou de ser importado. Com ela, já dá para conhecer as colunas disponíveis e o que cada uma representa.

### As colunas do dataset

| Coluna | O que representa |
|---|---|
| `PassengerId` | Identifica cada passageiro |
| `Survived` | Indica se a pessoa sobreviveu ou não |
| `Pclass` | Classe da passagem |
| `Name` | Nome do passageiro |
| `Sex` | Sexo (gênero) do passageiro |
| `Age` | Idade |
| `SibSp` | Número de irmãos ou cônjuges a bordo |
| `Parch` | Número de pais ou filhos |
| `Ticket` | Número do bilhete |
| `Fare` | Valor pago pela passagem |
| `Cabin` | Cabine |
| `Embarked` | Ponto de embarque |

Essas informações podem parecer bobagem à primeira vista. Durante a análise, porém, cada uma delas ajuda a ter insights diferentes sobre o que está acontecendo e sobre o que os dados têm a oferecer.

### Primeiros problemas: os dados ausentes

Mesmo observando os dados por cima, já é possível notar alguns problemas comuns em datasets, e eles aparecem logo nas primeiras linhas. Algumas delas apresentam o valor `NaN` justamente na coluna `Cabin`.

> [!definicao] NaN
> Valor que indica que aquele dado está ausente.

Pode surgir a dúvida: qual é o problema, por que não deixar o `NaN` lá em paz? A questão é que esse tipo de observação inicial já é um passo importante para a **limpeza dos dados**, porque ajuda a identificar possíveis problemas antes de partir para análises mais profundas.

Aqui ainda se trata de um dataset de estudos, por isso aparecem apenas alguns `NaN`. Dependendo do dataset, ele pode vir completamente bagunçado, com muitas informações faltantes e dados inconsistentes.

> [!exemplo] Detecção de ataques em navios
> A professora trabalha atualmente com detecção de ataques em navios e recebe dados coletados em tempo real. Em alguns momentos os sensores estão funcionando; em outros, não.
>
> Por isso, os datasets chegam cheios de inconsistências e problemas. Com base nesses problemas, ela precisa analisar os dados e verificar qual é a melhor informação e a melhor forma de tratar cada caso.

> [!atenção] Não ignore os problemas dos dados
> O que não se pode fazer é simplesmente ignorar as inconsistências e contar que o algoritmo vai fazer um milagre.

E que estratégia utilizar? Depende do caso. A seguir, serão vistas algumas das estratégias possíveis.

### Resumo da estrutura com `df.info()`

Depois de visualizar as primeiras linhas com o `df.head()`, o próximo passo comum na exploração de dados é utilizar o `df.info()`. Essa função fornece um **resumo da estrutura do DataFrame**.

```python
df.info()
```

Ao executar o comando, o Pandas mostra várias informações importantes sobre o conjunto de dados:

- **Tipo da estrutura:** neste caso, `pandas.core.frame.DataFrame`, o que confirma que os dados estão organizados em um DataFrame do Pandas.
- **Quantidade de linhas:** a informação `891 entries, 0 to 890` indica que o dataset possui 891 linhas.
- **Resumo geral das colunas:** existem 12 colunas, cada uma contendo um tipo específico.

Para cada coluna, o `df.info()` mostra três informações importantes. A primeira é o nome da coluna, e a segunda é o número de valores.

A segunda informação que o `df.info()` mostra para cada coluna é o número de valores não nulos, ou seja, quantos registros realmente possuem dados naquela coluna. A terceira é o tipo de dado armazenado nela.

> [!definicao] Non-null
> Significa simplesmente "não nulo": a contagem de registros que têm um valor preenchido naquela coluna.

### Os tipos de dados das colunas

No dataset, as colunas aparecem com três tipos:

| Tipo | O que armazena | Colunas de exemplo |
|---|---|---|
| `int64` | números inteiros | `PassengerId`, `Survived`, `Pclass` |
| `float64` | números decimais | `Age`, `Fare` |
| `object` | geralmente texto | `Name`, `Sex`, `Ticket`, `Cabin`, `Embarked` |

As colunas `PassengerId`, `Survived` e `Pclass` possuem 891 valores não nulos. Como o dataset tem 891 linhas, elas estão completas.

### Identificando valores ausentes com `df.info()`

Uma informação muito importante que o `df.info()` permite enxergar é a quantidade de **valores ausentes**. Basta comparar o número de valores não nulos de cada coluna com o total de registros:

| Coluna | Valores preenchidos | O que isso indica |
|---|---|---|
| `Age` | 714 | 177 registros não possuem idade registrada |
| `Cabin` | 204 | a maioria dos passageiros não possui informação de cabine |
| `Embarked` | 889 | dois registros estão com dados ausentes |

O caso da coluna `Cabin` é bem mais grave que o da `Age`, porque apenas 204 valores estão preenchidos. Já a `Embarked` tem só dois registros ausentes, mas ainda assim é diferente das primeiras colunas, que estavam completas.

Por isso, só com o `df.info()` já sabemos quais colunas vão precisar de uma análise, para decidir se é necessário tratá-las ou não.

### Resumo estatístico com `df.describe()`

Depois de analisar a estrutura do dataset com o `df.info()`, outro passo importante da exploração inicial dos dados é a função `df.describe()`, também muito utilizada. Ela gera um **resumo estatístico** das colunas numéricas do DataFrame.

```python
df.describe()
```

#### Por que explorar antes de limpar

O conteúdo é sobre limpeza e pré-processamento, mas, antes de limpar e de tomar a decisão mais apropriada para cada caso, é importante entender e analisar muito bem o dataset. Essa análise serve para descobrir:

- se aqueles dados são importantes;
- se são **features**, ou seja, características úteis para nós;
- qual é a melhor estratégia para tratá-los.

Funções como `df.info()` e `df.describe()` servem justamente para conhecer melhor o dataset.

#### Como ler o resultado

Quando executamos o `df.describe()`, o Pandas calcula automaticamente várias estatísticas importantes para cada coluna numérica. Isso ajuda a entender rapidamente a distribuição dos dados.

A primeira estatística é o **`count`**, que indica quantos valores existem em cada coluna. As colunas `PassengerId`, `Survived` e `Pclass` possuem 891 registros, enquanto a `Age` possui apenas 714. Isso confirma que existem valores ausentes na coluna de idade, como já tínhamos visto com o `df.info()`.

A segunda é o **`mean`**, que mostra a média dos valores da coluna.

> [!exemplo] Interpretando a média
> - A média de `Age` é aproximadamente 29,7: essa é a idade média dos passageiros, em anos.
> - A média de `Survived` é cerca de 0,38: isso indica que aproximadamente 38% dos passageiros sobreviveram.

Na sequência do resumo, aparece a linha `std`.

A linha `std` representa o **desvio padrão**, que indica o quanto os valores estão dispersos em relação à média.

> [!definicao] Desvio padrão (`std`)
> Medida que indica o quanto os valores estão dispersos em relação à média. Quanto maior o desvio padrão, maior a variação dos dados.

### Valor mínimo, quartis e valor máximo

Depois da média e do desvio padrão, as linhas seguintes do resumo mostram como os valores se distribuem, do menor ao maior.

A linha `min` mostra o **menor valor da coluna**. Na coluna de idade, por exemplo, o mínimo registrado é 0.42, o que indica que havia passageiros muito jovens a bordo.

Em seguida aparecem os **quartis**, que ajudam a entender a distribuição dos dados. O valor `25%` indica o primeiro quartil, ou seja, 25% dos dados estão abaixo desse valor. Os demais quartis seguem a mesma lógica.

Por fim, a linha `max` representa o **maior valor encontrado na coluna**. No caso da idade, o passageiro mais velho tinha 80 anos. Já na coluna `Fare`, a tarifa máxima registrada foi de aproximadamente 512, sinal de que quem a pagou tinha bastante dinheiro.

| Linha | O que mostra | Exemplo no dataset |
|---|---|---|
| `min` | Menor valor da coluna | Idade mínima de 0.42 |
| `25%` | Primeiro quartil: 25% dos dados estão abaixo desse valor | — |
| `max` | Maior valor da coluna | Idade máxima de 80 anos; tarifa máxima de aproximadamente 512 |

### Por que esses resumos são úteis

Métodos como `describe` e `info` oferecem um resumo muito útil na **análise exploratória dos dados**, porque permitem entender rapidamente características importantes do dataset. Com eles, é possível:

- identificar valores extremos;
- observar padrões gerais;
- verificar se há valores ausentes;
- verificar se há valores inconsistentes.

> [!atenção] O mais importante da aula
> Entre todos esses usos, o ponto central desta aula é verificar se o dataset tem valores ausentes ou valores inconsistentes.

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `data set → dataset`
