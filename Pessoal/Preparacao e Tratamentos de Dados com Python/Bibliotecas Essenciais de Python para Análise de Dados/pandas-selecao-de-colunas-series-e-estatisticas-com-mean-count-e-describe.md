---
titulo: "Pandas: seleção de colunas, Series e estatísticas com mean, count e describe"
tags: [python, dados, estruturas-de-dados, fundamentos, estudo, pandas]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 6
conceitos: [Seleção de coluna em DataFrame, Series, dtype (int64 e float64), Média com mean(), Contagem de valores válidos com count(), Estatísticas com describe(), Desvio padrão (std), Informações gerais do dataset com info()]
---

# Pandas: seleção de colunas, Series e estatísticas com mean, count e describe

> [!resumo] Do que se trata
> A aula mostra como selecionar uma coluna de um DataFrame do Pandas pelo nome entre aspas e colchetes, e explica que o retorno é uma Series, com índice, valores, nome e tipo de dado. Em seguida, aplica métodos prontos a essa coluna: mean() para a média e count() para a quantidade de valores válidos. Por fim, apresenta o describe(), que reúne várias estatísticas das colunas numéricas de uma só vez, e indica a documentação e o site W3C para consultar outras funções, como info e tail.

## Para lembrar

- **Para selecionar uma coluna do DataFrame, usa-se o nome entre aspas dentro de colchetes, como em df\["preco"]; sem as aspas, o Python responde com o erro name 'preco' is not defined.**
- **Selecionar uma única coluna de um DataFrame retorna uma Series, estrutura semelhante a uma coluna de tabela, com os valores de um único campo de dados.**
- **df\["preco"].mean() seleciona a coluna e calcula a média, que é a soma dos valores dividida pela quantidade de elementos.**
- **count() conta quantos valores válidos existem na coluna e dá uma noção do tamanho do dataset.**
- **df.describe() calcula de uma só vez count, mean, std, min, 25%, 50%, 75% e max das colunas numéricas; quanto maior o std, mais dispersos estão os dados.**

## O que esta nota responde

- Como eu seleciono só uma coluna de um DataFrame no Pandas e o que ele me retorna?
- Como calculo a média e conto os valores de uma coluna no Pandas?
- O que significa cada medida que aparece no resultado do describe()?

## Conceitos

**Seleção de coluna em DataFrame** · **Series** · **dtype (int64 e float64)** · **Média com mean()** · **Contagem de valores válidos com count()** · **Estatísticas com describe()** · **Desvio padrão (std)** · **Informações gerais do dataset com info()**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Seleção de colunas, Series, mean, count | ▪▪ |
| count, describe e outras funções | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Series** | Estrutura semelhante a uma coluna de tabela: contém os valores associados a um único campo de dados. |
| **mean()** | Método que calcula a média dos valores numéricos presentes na coluna. |
| **Média** | Soma dos valores dividida pela quantidade de elementos. |
| **count()** | Método que conta quantos valores válidos existem na coluna. |
| **describe()** | Método com que o Pandas analisa automaticamente as colunas numéricas do DataFrame e calcula várias estatísticas importantes. |
| **Desvio padrão (std)** | Medida que indica quanto os valores estão espalhados em relação à média. Quanto maior o desvio padrão, mais dispersos estão os dados. |
| **info()** | Mostra as informações gerais do dataset, como as colunas e os seus tipos. |
| **dtype** | Informa o tipo de dado armazenado na coluna. Em int64, os valores são inteiros de 64 bits. |

## Pegadinhas

- O nome da coluna vai entre aspas: df\["preco"] funciona; sem as aspas, o Python responde com o erro name 'preco' is not defined.
- Selecionar uma coluna com df\["preco"] retorna uma Series, não um DataFrame.
- A coluna preco é int64 (inteiros), mas o resultado de mean() aparece como float64 (ponto flutuante do NumPy).
- count() conta quantos valores válidos existem na coluna, não soma os valores: em produto, o resultado é 3.
- mean é a média dos dados; std é o quanto os valores estão espalhados em relação a essa média.
- describe() calcula estatísticas das colunas numéricas; info() mostra informações gerais do dataset, como as colunas e os seus tipos.

## Teste-se

> [!question]- Como exibir somente a coluna preco de um DataFrame df?
> Com print(df\["preco"]). O nome da coluna vai entre aspas, dentro de colchetes.

> [!question]- Que estrutura o Pandas retorna ao selecionar uma única coluna?
> Uma Series, estrutura semelhante a uma coluna de tabela, com os valores associados a um único campo de dados.

> [!question]- Quais são as duas etapas de df\["preco"].mean()?
> Primeiro, df\["preco"] seleciona a coluna e retorna uma Series. Depois, .mean() é aplicado a essa Series e calcula a média.

> [!question]- Por que o resultado da média aparece como float64?
> Porque o Pandas utiliza o NumPy internamente para realizar os cálculos. O resultado é armazenado como um número de ponto flutuante com precisão de 64 bits.

> [!question]- O que df\["produto"].count() retorna no exemplo da aula, e por quê?
> Retorna 3, porque a coluna produto tem três valores válidos: notebook, mouse e teclado.

> [!question]- Quais medidas aparecem no resultado de df.describe()?
> count, mean, std, min, 25%, 50%, 75% e max, calculadas para as colunas numéricas do DataFrame.

## Conteúdo

### Selecionar uma coluna do DataFrame

Depois de carregar os dados em um **DataFrame**, uma das operações básicas do Pandas é acessar colunas específicas da tabela. Para isso, usa-se o nome da coluna, entre aspas, dentro de colchetes.

Para exibir somente a coluna de preços:

```python
print(df["preco"])
```

> [!atenção] Não esqueça as aspas
> O nome da coluna precisa estar entre aspas. Se você escrever `preco` sem elas, o Python responde com o erro `name 'preco' is not defined`.

O mesmo vale para qualquer outra coluna, como a de produtos:

```python
print(df["produto"])
```

### A estrutura Series

Em `print(df["preco"])`, pedimos ao Pandas que selecione apenas a coluna chamada `preco` no DataFrame. O que ele retorna é uma estrutura chamada **Series**.

> [!definicao] Series
> Estrutura semelhante a uma coluna de tabela: contém os valores associados a um único campo de dados.

Na saída, cada índice corresponde a um valor da coluna:

| Índice | Preço |
|---|---|
| 0 | 3500 |
| 1 | 120 |
| 2 | 200 |

Logo abaixo dos valores, aparecem mais duas informações:

- `Name: preco` indica que os dados exibidos pertencem à coluna chamada `preco`;
- `dtype: int64` informa o tipo de dado armazenado na coluna. Nesse caso, os valores são inteiros de 64 bits, um formato comum utilizado pelo Pandas para armazenar dados numéricos.

### Calcular a média com `mean()`

Até aqui, a seleção da coluna serviu apenas para visualizar os dados. Ela também é o ponto de partida para operações estatísticas, e o Pandas tem várias funções prontas que facilitam esse tipo de análise. Uma delas é o método **`mean()`**, que calcula a média dos valores numéricos presentes na coluna.

```python
df["preco"].mean()
```

A instrução funciona em duas etapas:

- `df["preco"]` seleciona a coluna e retorna uma Series com os seus valores;
- `.mean()` é aplicado a essa Series e calcula a média.

> [!exemplo] Como a média da coluna `preco` é calculada
> A média é a soma dos valores dividida pela quantidade de elementos.
>
> - Os valores da coluna são 3.500, 120 e 200.
> - Primeiro, somam-se os valores: 3.500 + 120 + 200 = 3.820.
> - Depois, divide-se o total pelo número de registros: 3.820 ÷ 3.

Não é preciso fazer essa conta à mão, porque o Pandas já retorna o resultado pronto.

A saída mostra também `float64`. Isso indica que o resultado é armazenado como um número de ponto flutuante do NumPy, com precisão de 64 bits. Esse tipo aparece porque o Pandas utiliza o NumPy internamente para realizar os cálculos.

### Contar valores com `count()`

Outro método pronto é o **`count()`**, que conta quantos valores válidos existem na coluna. Desta vez, ele é aplicado à coluna `produto`:

```python
df["produto"].count()
```

A lógica é a mesma do exemplo anterior: primeiro, `df["produto"]` seleciona a coluna; em seguida, o método `count()` é aplicado a ela. O resultado retornado é `3`.

O método `count` conta quantos valores válidos existem na coluna, ou seja, responde à pergunta: quantos registros ela possui?

```python
df["produto"].count()
```

No nosso exemplo, a coluna `produto` tem três elementos: notebook, mouse e teclado. Por isso, o método retornou exatamente `3`, o mesmo que já tínhamos visto ao olhar os dados.

Esse tipo de operação é muito comum quando se trabalha com um dataset muito grande. A medida dá uma noção do tamanho do dataset: quantos elementos ele tem e quantas informações traz. Parece uma informação básica, mas é extremamente utilizada.

### Estatísticas de uma só vez com `describe`

Outro método muito usado no processamento de datasets grandes é o `describe`. Com ele, o Pandas analisa automaticamente as colunas numéricas do DataFrame e calcula várias estatísticas importantes.

```python
df.describe()
```

O resultado reúne estas medidas:

| Medida | O que indica |
|---|---|
| `count` | Quantos valores existem na coluna |
| `mean` | A média, ou seja, o valor médio dos dados da coluna; ajuda a entender a tendência central do conjunto |
| `std` | O desvio padrão, que indica quanto os valores estão espalhados em relação à média |
| `min`, `25%`, `50%`, `75%`, `max` | Outras medidas que também aparecem no resultado |

> [!definicao] Desvio padrão (`std`)
> Medida que indica quanto os valores estão espalhados em relação à média.
> Quanto maior o desvio padrão, mais dispersos estão os dados.

Todas essas informações são importantes na hora de analisar os dados.

### Onde encontrar outras funções

As operações vistas até aqui estão entre as mais importantes, mas existem muitas outras, que podem ser consultadas na documentação.

Uma boa fonte de consulta é o site W3C, que oferece gratuitamente conteúdo sobre todo tipo de assunto. Ele explica um pouco mais cada um dos pontos citados na aula e traz também:

- a leitura de arquivos CSV, com `read_csv`;
- a parte de JSON;
- a parte de análise de dados;
- funções que ainda não vimos, como `tail` e `info`.

Entre essas, o **`info`** também é muito utilizado. Ele mostra as informações gerais do dataset, como as colunas e os seus tipos.

```python
df.info()
```

Há muitas funções disponíveis, mas `count` e `describe` estão entre as mais utilizadas.

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `data set → dataset`
