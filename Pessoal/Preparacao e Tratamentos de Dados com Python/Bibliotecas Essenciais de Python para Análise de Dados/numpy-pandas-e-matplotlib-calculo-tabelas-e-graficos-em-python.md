---
titulo: "NumPy, Pandas e Matplotlib: cálculo, tabelas e gráficos em Python"
tags: [python, dados, ferramentas, estruturas-de-dados, fundamentos, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 13
conceitos: [NumPy, Array NumPy, Pandas, DataFrame, Conversão de dicionário em DataFrame, Convenção de apelidos na importação (np e pd), Matplotlib, Visualização de dados]
---

# NumPy, Pandas e Matplotlib: cálculo, tabelas e gráficos em Python

> [!resumo] Do que se trata
> A aula apresenta três bibliotecas de Python para análise de dados, começando pelo NumPy, que converte listas em arrays otimizados para operações numéricas. Em seguida, mostra o Pandas e sua estrutura principal, o DataFrame, criado a partir de um dicionário em que as chaves viram colunas e os elementos das listas formam as linhas. Por fim, apresenta o Matplotlib como a biblioteca de visualização, explicando por que transformar dados em gráficos ajuda a interpretar e comunicar resultados e quais são os tipos de gráfico.

## Para lembrar

- **A função np.array converte uma lista comum do Python em um array NumPy, estrutura mais otimizada para operações numéricas.**
- **Na impressão, os valores de um array NumPy aparecem separados por espaços, e não por vírgulas.**
- **DataFrame é a principal estrutura de dados do Pandas: uma tabela em que cada coluna tem um nome e cada linha representa um registro.**
- **Em pd.DataFrame(dados), cada chave do dicionário vira o nome de uma coluna e os elementos das listas formam as linhas, com posições contadas a partir de 0.**
- **O Matplotlib entra depois da manipulação dos dados com NumPy ou Pandas e serve tanto para comunicar resultados quanto para identificar padrões.**

## O que esta nota responde

- Qual é a diferença entre NumPy, Pandas e Matplotlib e quando uso cada um?
- Como crio um DataFrame no Pandas a partir de um dicionário?
- Por que vale a pena visualizar os dados em gráficos em vez de só olhar a tabela?

## Conceitos

**NumPy** · **Array NumPy** · **Pandas** · **DataFrame** · **Conversão de dicionário em DataFrame** · **Convenção de apelidos na importação (np e pd)** · **Matplotlib** · **Visualização de dados**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Arrays NumPy e introdução ao Pandas | ▪▪ |
| DataFrame: estrutura, vantagens e criação | ▪▪ |
| Operações no DataFrame e gráficos Matplotlib | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **NumPy** | Biblioteca do Python criada para facilitar o trabalho com grandes quantidades de dados numéricos. Fornece estruturas de dados e funções matemáticas que tornam mais fácil a realização dos cálculos. |
| **np.array** | Função que recebe uma sequência de valores e a transforma em um array NumPy. |
| **Pandas** | Biblioteca desenvolvida para facilitar o trabalho com dados organizados, como os que aparecem em arquivos CSV e em planilhas. |
| **DataFrame** | Principal estrutura de dados do Pandas. Pode ser entendido como uma tabela, em que os dados estão organizados em linhas e colunas. |
| **Matplotlib** | Biblioteca utilizada para criar gráficos e diferentes tipos de visualizações de dados. Com ela, conjuntos de dados são transformados em representações visuais. |

## Pegadinhas

- O NumPy é mais focado em cálculos com dados numéricos; o Pandas é voltado para dados organizados em tabelas (dados estruturados)
- Na impressão, os valores de um array NumPy são separados por espaços, não por vírgulas: \[1 2 3 4 5]
- A primeira linha do DataFrame fica na posição 0, não na posição 1
- Em pd.DataFrame, as chaves do dicionário viram os nomes das colunas; são os elementos das listas que formam as linhas
- No DataFrame, cada coluna representa um tipo de informação; cada linha representa um registro
- Os apelidos são diferentes: np é a convenção do NumPy; pd é a do Pandas

## Teste-se

> [!question]- O que a função np.array faz com uma lista comum do Python?
> Converte a lista para a estrutura de array do NumPy, que é mais otimizada para operações numéricas.

> [!question]- Qual é a principal estrutura de dados do Pandas e como ela se organiza?
> É o DataFrame, que pode ser entendido como uma tabela organizada em linhas e colunas. Cada coluna tem um nome, e cada linha representa um registro diferente.

> [!question]- Ao converter um dicionário com pd.DataFrame, o que vira coluna e o que vira linha?
> As chaves do dicionário se tornam os nomes das colunas. Os elementos das listas formam as linhas.

> [!question]- Quais formatos e fontes de dados o Pandas suporta nativamente?
> CSV, Excel, JSON e bancos de dados.

> [!question]- No DataFrame do exemplo, em que posição aparece Ana e por quê?
> Na posição 0, porque em programação a contagem começa em 0.

> [!question]- Quais tipos de gráfico do Matplotlib a aula cita?
> Gráfico de linha, gráfico de barras e gráfico de dispersão. O importante é aplicar o gráfico correto para cada tipo de problema.

## Conteúdo

### NumPy: cálculos com dados numéricos

O **NumPy** é uma biblioteca muito conhecida do Python, criada para facilitar o trabalho com grandes quantidades de dados numéricos. Ele fornece estruturas de dados e funções matemáticas que tornam mais fácil a realização dos cálculos. Por isso, para usá-lo, basta recorrer a algumas estruturas básicas da linguagem.

#### Criando o primeiro array

O exemplo abaixo importa a biblioteca, cria um array e imprime o resultado:

```python
import numpy as np
array = np.array([1, 2, 3, 4, 5])
print(array)
```

Resultado:

```text
[1 2 3 4 5]
```

O código funciona em três passos:

- **Importação:** a primeira linha importa o NumPy com o apelido `np`. Esse apelido é uma convenção, usada para deixar o código mais curto, mais legível e mais fácil de escrever.
- **Criação do array:** a segunda linha cria uma variável chamada `array` por meio da função `np.array`. Essa função recebe uma sequência de valores e a transforma em um array NumPy.
- **Verificação:** o `print` mostra o conteúdo do array.

Se a biblioteca já foi importada antes no mesmo código, não é preciso importá-la de novo. Aqui a importação se repete apenas por motivo didático, para separar cada parte do código.

#### O que acontece com a lista

No exemplo, a entrada é uma lista comum: `[1, 2, 3, 4, 5]`. A função `np.array` converte essa lista para a estrutura de array do NumPy, que é mais otimizada para operações numéricas.

```mermaid
flowchart LR
    A["Lista comum do Python"] --> B["np.array"]
    B --> C["Array NumPy"]
    C --> D["Operações matemáticas"]
```

Uma diferença interessante aparece na impressão: os valores de um array do NumPy são separados por espaços, e não por vírgulas. Essa é uma característica da forma como o NumPy exibe os arrays.

O exemplo mostra, portanto, que para trabalhar com o NumPy é preciso criar um array a partir da lista de valores. A partir daí, é possível aplicar várias operações matemáticas diretamente sobre o array, muitas vezes de forma mais rápida do que com as listas comuns do Python.

### Pandas: trabalho com dados organizados

O **Pandas** também é uma biblioteca muito conhecida e muito utilizada. Enquanto o NumPy é mais focado em cálculos, o Pandas foi desenvolvido para facilitar o trabalho com dados organizados.

Em muitas situações, os dados aparecem em arquivos CSV e em planilhas. O Pandas foi criado exatamente para manipular esse tipo de informação.

A principal estrutura de dados do Pandas é o **DataFrame**.

> [!definicao] DataFrame
> Principal estrutura de dados do Pandas. Pode ser entendido como uma tabela, em que os dados estão organizados em linhas e colunas.

Um **DataFrame** organiza os dados em linhas e colunas, de maneira muito semelhante a uma planilha do Excel ou a uma tabela de banco de dados.

Cada coluna de um DataFrame possui um nome e geralmente representa um tipo específico de informação. Já cada linha representa um registro diferente.

> [!exemplo] Uma tabela de pessoas
> Em uma tabela de pessoas, poderíamos ter colunas chamadas `nome`, `idade` e `cidade`.
> Cada linha dessa tabela representaria um registro diferente, ou seja, uma pessoa com seus respectivos dados.

### Por que usar o Pandas

Uma das grandes vantagens do Pandas é permitir uma série de operações diretamente sobre essas tabelas. Com ele, é possível:

- filtrar dados;
- selecionar colunas específicas;
- ordenar informações;
- calcular estatísticas;
- transformar dados de maneiras diferentes.

Além disso, o Pandas possui suporte nativo para trabalhar com CSV, Excel, JSON e bancos de dados, o que facilita muito a vida dos analistas de dados.

Por causa dessas características, ele se tornou uma das bibliotecas mais utilizadas em ciência de dados: permite trabalhar com conjuntos de dados de forma mais organizada.

### Primeiro exemplo: criando um DataFrame

O exemplo a seguir cria uma pequena tabela com o nome e a idade de três pessoas e a exibe na tela:

```python
import pandas as pd

dados = {
    "nome": ["Ana", "Carlos", "Maria"],
    "idade": [25, 30, 28]
}

df = pd.DataFrame(dados)

print(df)
```

O caminho dos dados, do dicionário até a tabela exibida, é este:

```mermaid
flowchart LR
    A["Importar o pandas"] --> B["Criar o dicionário dados"]
    B --> C["Converter com pd.DataFrame"]
    C --> D["Guardar em df"]
    D --> E["Exibir com print"]
```

#### Importação da biblioteca

Se a biblioteca ainda não tiver sido importada, o primeiro passo é sempre a importação, com a instrução `import pandas as pd`. O apelido `pd` é uma convenção muito utilizada; por isso, na dúvida, pode usá-lo à vontade.

#### O dicionário com os dados

Em seguida, criamos uma variável chamada `dados`, que contém um dicionário do Python. Dentro dele, cada chave representa o nome de uma coluna da tabela, e cada valor é uma lista com os dados dessa coluna.

Neste exemplo, são criadas duas colunas:

- `nome`, que contém Ana, Carlos e Maria;
- `idade`, que contém os valores 25, 30 e 28.

Cada posição nas listas corresponde a uma linha da tabela.

#### A conversão em DataFrame

Depois disso, utilizamos `pd.DataFrame` para transformar o dicionário em um DataFrame do Pandas. Essa função organiza automaticamente os dados em uma estrutura de tabela, na qual:

- as chaves do dicionário se tornam os nomes das colunas;
- os elementos das listas formam as linhas.

O resultado fica guardado na variável `df`, que contém o DataFrame criado.

#### O resultado

Por fim, o `print(df)` permite visualizar a tabela. O Pandas exibe de forma organizada os nomes das colunas, `nome` e `idade`, e, abaixo deles, cada registro com a sua posição:

| Posição | nome | idade |
|---|---|---|
| 0 | Ana | 25 |
| 1 | Carlos | 30 |
| 2 | Maria | 28 |

> [!atenção] A contagem começa em 0
> Em programação, sempre começamos a contar em 0. Por isso, a primeira informação da tabela, Ana com 25, aparece na posição 0, e não na posição 1.

O Pandas exibe os registros (Ana, Carlos e Maria) exatamente na ordem em que foram salvos.

A partir desse ponto, já é possível realizar diversas operações sobre o DataFrame, como:

- filtrar dados;
- calcular estatísticas;
- modificar informações.

Por enquanto, o essencial é memorizar que o **Pandas** é utilizado para **dados estruturados**. O exemplo anterior foi uma visualização simples, feita com `pd`, que é a convenção de nome da biblioteca. Mais adiante, ela será usada de forma mais profunda e sofisticada.

### Matplotlib: gráficos e visualização de dados

Outra biblioteca que não pode ficar de fora é o **Matplotlib**, uma das mais famosas nesse ramo.

> [!definicao] Matplotlib
> Biblioteca utilizada para criar gráficos e diferentes tipos de visualizações de dados. Com ela, conjuntos de dados são transformados em representações visuais.

Ela entra em cena logo depois da manipulação dos dados: uma vez que se aprende a manipulá-los com NumPy ou Pandas, o próximo passo natural é visualizar essas informações.

```mermaid
flowchart LR
    A["Manipular os dados (NumPy ou Pandas)"] --> B["Visualizar em gráficos (Matplotlib)"]
    B --> C["Interpretar e encontrar insights"]
    C --> D["Comunicar os resultados"]
```

### Por que visualizar os dados

Em muitas situações, observar os dados em gráficos facilita muito a interpretação. Além disso, quem trabalha com análise de dados e encontra insights precisa apresentá-los, e os gráficos são uma das formas mais utilizadas de comunicar à equipe e às pessoas interessadas quais foram os resultados obtidos.

Por isso, o Matplotlib não serve apenas para comunicar o que foi encontrado. Ele também ajuda a identificar:

- padrões;
- tendências;
- relações entre as variáveis.

### Tipos de gráfico

A biblioteca permite criar diversos tipos de gráficos, entre eles:

- gráfico de linha;
- gráfico de barras;
- gráfico de dispersão.

Cada tipo de gráfico é interessante para representar um tipo de informação.

> [!atenção] Gráfico bonito não basta
> Não se trata simplesmente de sair gerando um monte de gráficos bonitos. O importante é saber aplicar o gráfico correto para cada tipo de problema.

Sobre esse tema, há muito conteúdo disponível para aprender.
