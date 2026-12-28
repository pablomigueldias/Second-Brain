---
titulo: "Matplotlib, NumPy e Pandas: gráficos, arrays, DataFrames e CSV"
tags: [python, dados, estruturas-de-dados, ferramentas, fundamentos, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 9
conceitos: [Pyplot (Matplotlib), Gráfico de linha, Array do NumPy, Operação vetorizada, DataFrame do Pandas, Conversão de dicionário em DataFrame, Exportação para CSV, Leitura de CSV com read_csv]
---

# Matplotlib, NumPy e Pandas: gráficos, arrays, DataFrames e CSV

> [!resumo] Do que se trata
> A aula mostra como criar um gráfico de linha com o Pyplot, da biblioteca Matplotlib, a partir de duas listas que representam os eixos X e Y. Em seguida, apresenta as operações matemáticas com arrays do NumPy e o conceito de operação vetorizada, que dispensa loops para percorrer os elementos. Por fim, explica os DataFrames do Pandas, seus tipos de dados por coluna e operações, a criação a partir de um dicionário, o envio para um arquivo CSV e a leitura com read_csv.

## Para lembrar

- **plt.plot(x, y) cria um gráfico de linha associando cada valor de x ao valor correspondente de y, e plt.show() ao final do código é o que exibe o gráfico na tela.**
- **Operação vetorizada é a operação aplicada sobre o array inteiro, em vez de usar loops para percorrer cada elemento.**
- **Multiplicar um array do NumPy por 2 multiplica cada elemento automaticamente: \[1, 2, 3, 4, 5] * 2 resulta em 2, 4, 6, 8 e 10.**
- **Em pd.DataFrame(dados), cada chave do dicionário vira o nome de uma coluna e o valor associado a ela traz os dados dessa coluna.**
- **pd.read_csv("dados.csv") lê um arquivo CSV com o Pandas, que também trabalha com Excel, JSON e banco de dados.**

## O que esta nota responde

- Como faço um gráfico de linha simples com Matplotlib a partir de duas listas?
- O que é uma operação vetorizada no NumPy e por que ela dispensa loops?
- Como transformo um dicionário em DataFrame, salvo em CSV e depois leio o arquivo com o Pandas?

## Conceitos

**Pyplot (Matplotlib)** · **Gráfico de linha** · **Array do NumPy** · **Operação vetorizada** · **DataFrame do Pandas** · **Conversão de dicionário em DataFrame** · **Exportação para CSV** · **Leitura de CSV com read_csv**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Gráfico no Matplotlib e arrays NumPy | ▪▪ |
| Operação vetorizada e DataFrames no Pandas | ▪▪ |
| DataFrame de dicionário e arquivos CSV | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Pyplot** | Módulo da biblioteca Matplotlib que reúne várias funções usadas para criar gráficos. |
| **Operação vetorizada** | Operação aplicada sobre o array inteiro, em vez de usar loops para percorrer cada elemento. |
| **DataFrame** | Estrutura que representa uma tabela de dados organizada por linhas e colunas, muito semelhante a uma planilha do Excel ou do Google Sheets. |
| **Coluna (do DataFrame)** | Possui um nome, que identifica o tipo de informação armazenada. |
| **Linha (do DataFrame)** | Representa um registro dentro da tabela. |
| **read_csv** | Função usada para abrir um arquivo no formato CSV e carregar o conteúdo dentro de um DataFrame Pandas. |

## Pegadinhas

- plt.plot() cria o gráfico de linha; quem o exibe na tela é plt.show(). Sem o plt.show(), o gráfico não é mostrado.
- O apelido plt não é obrigatório: é só uma convenção extremamente utilizada.
- Multiplicar por 2 aplica a operação a cada elemento no array do NumPy; as listas do Python não permitem essa operação matemática direta.
- numeros * 2 não altera o array original: o resultado é armazenado em um novo array.
- No dicionário passado ao pd.DataFrame, cada chave é o nome de uma coluna, não de uma linha; a linha corresponde à posição dentro das listas.
- NumPy trabalha com arrays, Matplotlib com visualização de gráficos e Pandas com DataFrames.

## Teste-se

> [!question]- O que acontece se você esquecer o plt.show() no final do código?
> O gráfico não é mostrado. É essa função que exibe o gráfico na tela.

> [!question]- Qual é o resultado de np.array(\[1, 2, 3, 4, 5]) * 2 e por quê?
> Um novo array com 2, 4, 6, 8 e 10. O NumPy aplica a multiplicação a cada elemento automaticamente.

> [!question]- Qual é a vantagem da operação vetorizada?
> Ela atua sobre o array inteiro, sem loops para percorrer cada elemento. O código fica mais simples e legível, e a vantagem cresce com grande quantidade de dados.

> [!question]- Em pd.DataFrame(dados), o que viram as chaves e os valores do dicionário?
> Cada chave vira o nome de uma coluna, e o valor associado traz os dados dessa coluna. Cada posição nas listas corresponde a uma linha da tabela.

> [!question]- Quais três coisas o Pandas faz automaticamente ao executar read_csv?
> Lê o arquivo, identifica as colunas e organiza tudo em formato de tabela.

> [!question]- De quais fontes de dados um DataFrame pode ser carregado, segundo a aula?
> De arquivos CSV, Excel e JSON, e até de bancos de dados.

## Conteúdo

### Primeiro gráfico com Matplotlib

Com poucas linhas de código, a biblioteca Matplotlib já produz uma visualização interessante. O exemplo a seguir cria um gráfico de linha a partir de duas listas, uma para cada eixo:

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [10, 20, 25, 30, 32]

plt.plot(x, y)
plt.show()
```

#### Importação do módulo

O primeiro passo é importar o módulo **Pyplot** da biblioteca Matplotlib, usando o `import`. Esse módulo reúne várias funções usadas para criar gráficos.

O apelido `plt` não é obrigatório, mas é uma convenção extremamente utilizada.

#### As listas dos eixos

Em seguida, criamos duas listas:

- `x` representa os valores do eixo horizontal do gráfico, também chamado de **eixo X**;
- `y` representa os valores do eixo vertical, o **eixo Y**: 10, 20, 25, 30 e 32.

#### Criação do gráfico com `plt.plot()`

Com as listas prontas, usamos o apelido `plt` para chamar a função `plot`. Ela cria um gráfico de linha, conectando os pontos definidos pelas duas listas.

Para isso, cada valor de `x` é associado ao valor correspondente de `y`, formando os pares de coordenadas:

| x | y |
|---|---|
| 1 | 10 |
| 2 | 20 |
| 3 | 25 |
| 4 | 30 |
| 5 | 32 |

#### Exibição com `plt.show()`

Por fim, a função `plt.show()` exibe o gráfico na tela.

> [!atenção] Não esqueça o `plt.show()`
> Sem esse comando, o gráfico não é mostrado. Por isso, é preciso utilizá-lo ao final do código.

O resultado é um gráfico de linha com as coordenadas exatamente como foram definidas: o eixo X vai até 5, e a linha termina em 32, um pouco acima da marca de 30 no eixo Y.

### Operações matemáticas com arrays do NumPy

Avançando para algo um pouco mais complexo, chegamos às operações com arrays. Uma das maiores vantagens de criar um array com o NumPy é a facilidade de realizar operações matemáticas sobre todos os elementos ao mesmo tempo.

No exemplo, criamos um array com os números de 1 a 5 e multiplicamos esse array por 2:

```python
numeros = np.array([1, 2, 3, 4, 5])
resultado = numeros * 2
print(resultado)
```

Ao contrário das listas do Python, o NumPy permite aplicar operações matemáticas diretamente sobre o array. Isso significa que, em `numeros * 2`, o valor 2 é multiplicado por cada elemento automaticamente.

Internamente, o NumPy percorre todos os elementos do array e aplica a multiplicação a cada um, individualmente. Dessa forma:

- o 1 se torna 2;
- o 2 se torna 4;
- o 3 se torna 6, e assim por diante.

O resultado dessas operações é armazenado em um novo array, aqui chamado de `resultado`, que o `print` mostra na tela.

O resultado dessa multiplicação mostra uma das facilidades do NumPy: realizar operações de forma simplificada. Não foi preciso escrever 1 vezes 2, 2 vezes 2, 3 vezes 2, 4 vezes 2 e 5 vezes 2. Bastou usar a variável que guardava o array e multiplicá-la por 2.

O resultado exibido é cada elemento do array original multiplicado por 2:

| Elemento original | Operação | Resultado |
|---|---|---|
| 1 | 1 × 2 | 2 |
| 2 | 2 × 2 | 4 |
| 3 | 3 × 2 | 6 |
| 4 | 4 × 2 | 8 |
| 5 | 5 × 2 | 10 |

### Operação vetorizada

Esse comportamento é chamado de **operação vetorizada**.

> [!definicao] Operação vetorizada
> Operação aplicada sobre o array inteiro, em vez de usar loops para percorrer cada elemento.

Por isso, o código se torna mais simples e mais legível. A vantagem fica ainda mais interessante quando se trabalha com grande quantidade de dados.

### DataFrames no Pandas

O NumPy trabalha com arrays, e o Matplotlib é usado para a visualização de gráficos. Já no Pandas, a estrutura que interessa aqui é o **DataFrame**, também muito utilizado, que serve para representar tabelas de dados.

> [!definicao] DataFrame
> Estrutura que representa uma tabela de dados organizada por linhas e colunas, muito semelhante a uma planilha do Excel ou do Google Sheets.

Cada parte da tabela tem um papel:

- **Coluna**: possui um nome, que identifica o tipo de informação armazenada.
- **Linha**: representa um registro dentro da tabela.

Por exemplo, uma tabela de pessoas poderia ter as colunas `nome`, `idade` e `cidade`. Cada linha representaria uma pessoa diferente, com os valores correspondentes a cada coluna.

#### Tipos de dados por coluna

Uma característica importante dos DataFrames é que cada coluna pode armazenar um tipo específico de dado. Algumas podem conter textos, outras números, outras datas.

O Pandas organiza essas informações de forma mais inteligente e eficiente, o que permite trabalhar com diferentes tipos de dados dentro da mesma tabela.

#### Operações sobre os dados

Outra vantagem é que os DataFrames permitem realizar várias operações diretamente sobre os dados, entre elas:

- selecionar colunas;
- filtrar linhas que atendem a determinadas condições;
- ordenar os dados;
- calcular médias e estatísticas.

A lista de operações possíveis é bem maior, e é fácil encontrar na internet o que mais dá para fazer com DataFrames.

#### Importação e exportação de dados

Além disso, e este é o nosso foco, os DataFrames são amplamente utilizados para importar e exportar dados de diferentes fontes. Arquivos CSV, Excel e JSON, e até bancos de dados, podem ser carregados dentro de um DataFrame.

```mermaid
flowchart LR
    A["CSV"] --> E["DataFrame"]
    B["Excel"] --> E
    C["JSON"] --> E
    D["Bancos de dados"] --> E
```

### Exemplo prático: criando um DataFrame

O exemplo a seguir monta uma pequena tabela de produtos de informática com seus preços:

```python
import pandas as pd

dados = {
    "Produto": ["Notebook", "Mouse", "Teclado"],
    "Preço": [3500, 120, 200]
}

df = pd.DataFrame(dados)

print(df)
```

O código segue estas etapas:

- importa a biblioteca Pandas com o `import`, usando o apelido `pd`;
- cria a variável `dados`, que contém um dicionário do Python;
- transforma esses dados em um DataFrame com `pd.DataFrame(dados)` e o guarda em `df`;
- exibe o conteúdo com `print(df)`, para conferir o resultado.

Dentro do dicionário, cada chave representa o nome de uma coluna da tabela, e o valor associado a ela traz os dados dessa coluna. Neste exemplo, são duas colunas:

- `Produto`, a primeira, com os nomes dos produtos de informática: notebook, mouse e teclado;
- `Preço`, a segunda, com os valores de cada produto, a começar por 3.500, associado ao notebook.

A segunda coluna, `preço`, guarda os valores na mesma ordem dos produtos: 3.500 para o notebook, 120 para o mouse e 200 para o teclado. São preços de exemplo, propositalmente baixos: um notebook novo por 3.500 é barato, assim como um teclado mais sofisticado por 200.

Cada posição dentro dessas listas corresponde a uma linha da tabela. Por isso, a primeira linha apresenta o notebook com o preço 3.500, e assim por diante:

| Produto | Preço |
|---|---|
| Notebook | 3.500 |
| Mouse | 120 |
| Teclado | 200 |

### Do dicionário ao DataFrame

Com os dados prontos, a função `pd.DataFrame(dados)` transforma o dicionário em um DataFrame Pandas. Ela organiza automaticamente os dados em forma de tabela, e é como tabela que o resultado aparece quando o visualizamos.

```python
import pandas as pd

dados = {
    "produto": ["notebook", "mouse", "teclado"],
    "preço": [3500, 120, 200]
}

df = pd.DataFrame(dados)
```

### Enviando os dados para um arquivo CSV

O mesmo exemplo pode ir além da visualização e ser salvo em um arquivo CSV. A única diferença está no final, quando os dados são encaminhados para o arquivo. A sequência é esta:

- importar a biblioteca;
- criar a coluna `produto`;
- criar a coluna `preço`;
- enviar o resultado para um arquivo chamado `dados.csv`.

O CSV é apenas uma das possibilidades. Com o Pandas, conseguimos trabalhar com diferentes tipos de dados, entre eles:

- CSV;
- Excel;
- JSON;
- banco de dados.

### Lendo um arquivo CSV com o Pandas

Depois de criar e salvar um arquivo CSV, o passo seguinte é aprender a lê-lo. Imagine um novo momento, já fora do código que criou o arquivo, em que queremos visualizar com o Python a planilha gerada. Para isso, usamos a função `read_csv`, informando o nome da planilha criada:

```python
df = pd.read_csv("dados.csv")
```

> [!definicao] `read_csv`
> Função usada para abrir um arquivo no formato CSV e carregar o conteúdo dentro de um DataFrame Pandas.

Ao executar a **`read_csv`**, o Pandas faz três coisas automaticamente: lê o arquivo, identifica as colunas e organiza tudo em formato de tabela.

```mermaid
flowchart LR
    A["Arquivo dados.csv"] --> B["Pandas lê o arquivo"]
    B --> C["Identifica as colunas"]
    C --> D["Organiza em tabela"]
    D --> E["DataFrame"]
```

O resultado é o conteúdo do arquivo, ou seja, exatamente os dados que criamos antes.

Essa forma de trabalhar é diferente da que vimos anteriormente, com as funções `open` e `write`. Aqui, é o próprio Pandas que nos ajuda a visualizar o arquivo.
