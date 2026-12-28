---
titulo: "Agrupamento com Pandas e gráficos com Matplotlib na análise de dados"
tags: [python, dados, estudo, fundamentos, ferramentas, pandas, matplotlib]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 6
conceitos: [Agrupamento de dados, groupby, Média por grupo com mean, DataFrame, Gráficos com Matplotlib, Gráfico de barras com plt.bar, Fluxo de análise de dados, Escolha do tipo de gráfico]
---

# Agrupamento com Pandas e gráficos com Matplotlib na análise de dados

> [!resumo] Do que se trata
> A aula mostra como agrupar dados por categoria no Pandas com `groupby` e calcular a média de cada grupo com `mean`, a partir de uma tabela de produtos e preços. Em seguida apresenta os gráficos de barras, linhas e dispersão do Matplotlib e explica como as bibliotecas se integram em um fluxo de leitura, processamento, análise e visualização. Por fim, traz um exemplo de Pandas e Matplotlib juntos com `plt.bar` e `plt.show` e mostra que a escolha do gráfico depende do problema a tratar.

## Para lembrar

- **`df.groupby("produto").mean()` junta as linhas com o mesmo produto e calcula a média dos valores numéricos de cada grupo.**
- **Todas as listas do dicionário usado para criar um DataFrame precisam ter o mesmo tamanho; se faltar um valor, o código dá erro.**
- **Um projeto de análise de dados costuma seguir quatro etapas: leitura (CSV, banco de dados ou APIs), processamento, análise e visualização.**
- **No exemplo integrado, o Pandas manipula os dados em tabela e o Matplotlib cria o gráfico: `plt.bar` monta as barras e `plt.show` exibe o resultado.**
- **Cada gráfico é apropriado para um tipo de problema, então não se deve utilizar todos: a escolha depende do que se quer tratar.**

## O que esta nota responde

- Como agrupo os dados por categoria no Pandas e calculo a média de cada grupo?
- Como uso Pandas e Matplotlib juntos para criar um gráfico de barras?
- Quais são as etapas de um fluxo completo de análise de dados?

## Conceitos

**Agrupamento de dados** · **groupby** · **Média por grupo com mean** · **DataFrame** · **Gráficos com Matplotlib** · **Gráfico de barras com plt.bar** · **Fluxo de análise de dados** · **Escolha do tipo de gráfico**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Agrupamento e média com Pandas | ▪▪ |
| Gráficos Matplotlib e integração entre bibliotecas | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Agrupamento** | Permite separar os dados por categorias e aplicar cálculos sobre cada um desses grupos separadamente. |
| **groupby** | Função usada para agrupar os dados com base em uma coluna específica. |
| **mean()** | Função que calcula a média dos valores numéricos; depois do agrupamento, calcula a média dentro de cada grupo. |
| **DataFrame** | Transforma o dicionário em uma tabela, na qual cada linha representa um registro. |
| **plt.bar** | Comando que cria um gráfico de barras usando os dados do DataFrame. |

## Pegadinhas

- groupby não calcula a média: ele só junta as linhas com o mesmo valor na coluna; quem calcula a média de cada grupo é o mean().
- As listas do dicionário precisam ter o mesmo tamanho: se faltar um valor em uma delas, o código dá erro.
- plt.bar cria o gráfico de barras; plt.show exibe o gráfico.
- No gráfico de barras do exemplo, os nomes dos produtos ficam no eixo horizontal e as quantidades de venda no eixo vertical, não o contrário.
- Pandas manipula os dados em tabela; quem cria os gráficos é o Matplotlib.
- ⚠ No resultado de df.groupby("produto").mean(), cada produto aparece uma única vez, mesmo que se repita na tabela original: 5 linhas viram 3.

## Teste-se

> [!question]- O que faz df.groupby("produto").mean()?
> Agrupa as linhas que têm o mesmo produto e calcula a média dos valores numéricos dentro de cada grupo. O resultado é uma nova tabela com cada produto aparecendo uma única vez.

> [!question]- No exemplo, qual é a média de preço do teclado e por quê?
> É 175, a média entre os dois registros de teclado, 150 e 200.

> [!question]- O que acontece se faltar um valor em uma das listas do dicionário ao criar o DataFrame?
> O código dá erro, porque as colunas precisam ter o mesmo tamanho. Ao acrescentar o valor que falta, ele funciona.

> [!question]- Quais são as quatro etapas do processo comum em projetos de análise de dados?
> Leitura, processamento, análise e visualização. Os dados são lidos de uma fonte (CSV, banco de dados ou APIs), organizados, analisados e mostrados em gráficos.

> [!question]- Qual é o papel do Pandas e o do Matplotlib no exemplo conjunto?
> O Pandas manipula os dados em tabela e o Matplotlib cria os gráficos.

> [!question]- Como escolher qual gráfico utilizar?
> A escolha depende do problema que se quer tratar, pois cada gráfico é apropriado para um tipo de problema. Não se deve utilizar todos.

## Conteúdo

### Agrupamento de dados no Pandas

O **agrupamento** permite separar os dados por categorias e aplicar cálculos sobre cada um desses grupos separadamente. Ele é o passo seguinte às estatísticas mais simples: depois de calculá-las, podemos realizar análises mais interessantes agrupando os dados por categoria.

### Montando o conjunto de dados

O exemplo parte de um dicionário com duas colunas, `produto` e `preço`. Alguns produtos se repetem, e é essa repetição que permite ver o agrupamento funcionando: há dois mouses, dois teclados e apenas um notebook.

```python
dados = {
    "produto": ["notebook", "mouse", "teclado", "mouse", "teclado"],
    "preço": [3500, 120, 150, 120, 200]
}
df = pd.DataFrame(dados)
```

O `DataFrame` transforma o dicionário em uma tabela, na qual cada linha representa um registro:

| produto | preço |
|---|---|
| notebook | 3500 |
| mouse | 120 |
| teclado | 150 |
| mouse | 120 |
| teclado | 200 |

> [!atenção] As colunas precisam ter o mesmo tamanho
> Se faltar um valor em uma das listas do dicionário, o código dá erro. Foi o que aconteceu na primeira tentativa da aula: faltava um preço na coluna `preço`. Ao acrescentar o valor, o código funcionou.

### Agrupando com `groupby` e calculando a média

A parte mais importante do exemplo é o agrupamento em si:

```python
df.groupby("produto").mean()
```

> [!definicao] `groupby`
> Função usada para agrupar os dados com base em uma coluna específica.

Neste caso, as linhas são agrupadas pelo valor da coluna `produto`. Isso significa que todas as linhas que possuem o mesmo produto ficam juntas: os registros de mouse formam um grupo, os de teclado formam outro, e o notebook forma o seu próprio grupo.

Depois do agrupamento, entra a função `mean()`, que calcula a **média** dos valores numéricos dentro de cada grupo.

```mermaid
flowchart LR
    A["Tabela com produto e preço"] --> B["groupby separa por produto"]
    B --> C["Grupo mouse: 120 e 120"]
    B --> D["Grupo notebook: 3500"]
    B --> E["Grupo teclado: 150 e 200"]
    C --> F["mean calcula a média de cada grupo"]
    D --> F
    E --> F
```

O resultado é uma nova tabela, em que cada produto aparece uma única vez, acompanhado pela média do preço correspondente:

| produto | preço (média) |
|---|---|
| mouse | 120 |
| notebook | 3500 |
| teclado | 175 |

### Por que isso é útil na análise de dados

Esse tipo de operação é muito comum em análise de dados, porque oferece uma visão geral com poucos comandos. Os motivos ficam mais claros ao longo do curso, mas já dá para perceber a vantagem: logo depois de importar o dataset, podemos usar funções como `describe`, `count` e `mean` para obter informações sobre ele.

Com isso, conseguimos responder a perguntas como:

- com que tipo de dado estamos trabalhando;
- se são muitos ou poucos dados;
- se há desbalanceamento, questão que também aparecerá mais adiante;
- qual é a natureza desses dados;
- quais informações e características dos dados podemos utilizar.

### Gráficos com Matplotlib

Além dos cálculos, também é possível utilizar gráficos aqui, por meio do Matplotlib, já apresentado anteriormente.

Os gráficos do Matplotlib podem ser montados em diferentes formatos, por exemplo:

- em **barras**;
- em **linhas**;
- em **dispersão**.

O gráfico de barras serve, por exemplo, para visualizar produtos e suas vendas: notebook, mouse e teclado aparecem lado a lado, cada um com a sua quantidade. Com alguns dados aleatórios, também é possível montar outros tipos, como o de dispersão. Tudo isso é feito com a mesma ferramenta, o Matplotlib.

Por enquanto, os gráficos aparecem só de passagem, porque haverá uma parte específica dedicada a eles.

### Integração entre as bibliotecas

Até aqui, Pandas, Matplotlib e NumPy foram vistos um pouco de cada vez. Na prática, porém, eles não trabalham separadamente: em geral, são utilizados juntos, em um fluxo completo de análise de dados.

Por isso, muitos projetos de ciência de dados ou de análise de informações seguem um processo comum, com várias etapas:

- **Leitura:** os dados são lidos de alguma fonte, como arquivo CSV, banco de dados ou APIs.
- **Processamento:** os dados são processados e organizados.
- **Análise:** os dados são analisados para extrair as informações.
- **Visualização:** os resultados são visualizados por meio de gráficos.

```mermaid
flowchart LR
    A["Leitura (CSV, banco de dados, APIs)"] --> B["Processamento e organização"]
    B --> C["Análise"]
    C --> D["Visualização em gráficos"]
```

### Exemplo: Pandas e Matplotlib juntos

Um exemplo simples, só para testar, mostra as duas bibliotecas atuando em conjunto. Cada uma tem o seu papel:

| Biblioteca | Responsabilidade no exemplo |
|---|---|
| Pandas | Manipular os dados em tabela |
| Matplotlib | Criar os gráficos |

O código segue esta sequência:

- importar as bibliotecas, tanto o Pandas quanto o Matplotlib;
- criar um conjunto de dados com produtos e vendas;
- criar o gráfico de barras com `plt.bar`;
- exibir o gráfico com `plt.show`.

A novidade aqui é o `plt.bar`, comando que cria um gráfico de barras usando os dados do DataFrame. É nele que se indica onde cada coisa deve ser posicionada:

- os **nomes dos produtos** aparecem no eixo horizontal;
- as **quantidades de venda** aparecem no eixo vertical.

Como resultado, obtém-se um gráfico de barras com notebook, mouse e teclado e a distribuição das vendas entre eles.

### Qual gráfico utilizar em cada momento?

Já se sabe que existem análises básicas que podem ser feitas com Matplotlib, Pandas e NumPy, e que existem vários tipos de gráficos. Surge então a dúvida: qual utilizar em cada momento? Dá para utilizar todos?

> [!atenção] Não utilize todos os gráficos
> Cada gráfico é apropriado para um tipo de problema. A escolha depende do problema que se quer tratar.

Esse é o assunto que será visto muito em breve. Por ora, o foco é conhecer essas bibliotecas e entender que elas podem ser utilizadas juntas.

Apesar de algumas dessas análises parecerem básicas, elas são primordiais no começo da análise de dados: é com elas que se começa a explorar o conjunto de dados quando ainda não se tem nenhuma informação sobre ele.
