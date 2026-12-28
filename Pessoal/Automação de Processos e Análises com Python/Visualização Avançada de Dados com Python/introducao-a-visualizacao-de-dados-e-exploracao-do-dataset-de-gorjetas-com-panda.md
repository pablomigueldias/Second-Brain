---
titulo: "Introdução à visualização de dados e exploração do dataset de gorjetas com Pandas"
tags: [python, dados, pandas, fundamentos, conceitos, caso-pratico]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 9
conceitos: [Visualização de dados, Identificação de padrões, Comunicação de resultados, Fluxo de dados, Dataset de gorjetas, DataFrame, Leitura de CSV com read_csv, Exploração inicial com df.head()]
---

# Introdução à visualização de dados e exploração do dataset de gorjetas com Pandas

> [!resumo] Do que se trata
> A aula explica o que é visualização de dados, por que gráficos revelam padrões que números e tabelas escondem e em que momentos do fluxo de análise eles entram. Em seguida apresenta um dataset real de gorjetas em restaurantes e mostra como carregá-lo com Pandas, usando a variável url e o comando read_csv para gerar um DataFrame. Por fim, explora os dados com df.head(), interpreta o significado de cada coluna e amplia a visualização para mais linhas.

## Para lembrar

- **Gráfico de linha mostra se os valores crescem ou diminuem; gráfico de barras evidencia qual categoria tem o maior ou o menor valor.**
- **A visualização costuma ser a etapa final do fluxo (coletar, limpar, analisar, visualizar), mas na prática está presente no início, no meio e no final da análise.**
- **pd.read_csv(url) lê um arquivo CSV direto de um endereço da internet e o transforma em um DataFrame.**
- **df.head() exibe as cinco primeiras linhas por padrão; para ver outra quantidade, basta informar o número nos parênteses, como df.head(8).**
- **No dataset de gorjetas, total_bill é o valor total da conta, tip é a gorjeta, time indica almoço ou jantar e size é o número de pessoas.**

## O que esta nota responde

- Por que usar gráficos em vez de só olhar números e tabelas?
- Como carrego um dataset da internet com Pandas e vejo as primeiras linhas?
- O que significa cada coluna do dataset de gorjetas?

## Conceitos

**Visualização de dados** · **Identificação de padrões** · **Comunicação de resultados** · **Fluxo de dados** · **Dataset de gorjetas** · **DataFrame** · **Leitura de CSV com read_csv** · **Exploração inicial com df.head()**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Visualização de dados e dataset gorjetas | ▪▪ |
| Variáveis, carregamento e primeiras linhas | ▪▪ |
| Colunas restantes e mais linhas | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Visualização de dados** | Parte da análise que transforma números em gráficos, para que se entenda o que os dados realmente significam. |
| **DataFrame** | A tabela em que o Pandas transforma os dados lidos do arquivo CSV. |
| **Pandas** | A biblioteca usada para trabalhar com os dados. |
| **read_csv** | Lê o arquivo CSV diretamente da internet e transforma os dados em uma tabela. |
| **df.head()** | Comando que mostra as primeiras linhas do dataset; por padrão, as cinco primeiras. |
| **total_bill** | Valor total da conta. |
| **tip** | Valor da gorjeta. |
| **sex** | Sexo do cliente, ou seja, o gênero. |
| **smoker** | Se a pessoa é fumante ou não. |
| **day** | Mostra o dia da semana. |

## Pegadinhas

- A visualização costuma aparecer como etapa final do fluxo de dados, mas na prática está presente no início, no meio e no final da análise.
- A coluna `time` não traz a hora: indica se a refeição foi almoço ou jantar.
- A coluna `size` não é o tamanho da conta: é o número de pessoas; o valor total da conta está em `total_bill`.
- `total_bill` é o valor total da conta; `tip` é o valor extra pago, a gorjeta.
- `url` guarda o endereço do dataset; quem guarda os dados já lidos (o DataFrame) é `df`.
- `df.head()` sem número mostra 5 linhas, não a tabela inteira; para outra quantidade, define-se o número nos parênteses, como `df.head(3)` ou `df.head(8)`.

## Teste-se

> [!question]- Quais são os três ganhos da visualização em relação a números e tabelas?
> Identificar padrões rapidamente, comparar valores com facilidade e comunicar melhor os resultados.

> [!question]- Qual é a ordem das etapas do fluxo de dados?
> Coletar, limpar, analisar e, por último, visualizar em gráficos, para entendimento e tomada de decisão.

> [!question]- Que tipo de gráfico a aula associa a ver crescimento e qual a comparar categorias?
> O gráfico de linha mostra se os valores estão crescendo ou diminuindo. O gráfico de barras evidencia qual categoria tem o maior ou o menor valor.

> [!question]- Quais são os três passos para carregar o dataset?
> Importar o Pandas, definir a variável `url` com o endereço do dataset e ler o arquivo com `read_csv`, guardando o resultado em `df`.

> [!question]- Quantas linhas `df.head()` mostra por padrão e como mudar isso?
> Mostra as cinco primeiras linhas. Para ver outra quantidade, coloca-se o número dentro dos parênteses, como `df.head(8)`.

> [!question]- Qual é sempre o primeiro passo em qualquer análise?
> Carregar os dados e entender sobre eles.

## Conteúdo

### O que é visualização de dados e para que serve

A **visualização de dados** é a parte da análise que transforma números em gráficos, para que se entenda o que os dados realmente significam. Neste curso de análise de dados, ela é trabalhada com a linguagem Python e é um tópico um pouco mais leve que os anteriores.

Visualizar é também contar a história dos dados. De nada adianta fazer uma grande análise se, depois, não soubermos a forma mais interessante de examinar os resultados e de comunicar o que foi encontrado.

### Por que não bastam números e tabelas

Quando trabalhamos apenas com números, tabelas, resultados e cálculos, fica difícil enxergar o comportamento geral dos dados. É preciso ler linha por linha, interpretar mentalmente e tentar imaginar o que está acontecendo, um processo lento e propenso a erros.

A visualização resolve esse problema ao transformar os números em gráficos. Em vez de analisar valores isolados, passamos a enxergar o conjunto como um todo.

Com isso, ganhamos três coisas:

- **Identificar padrões rapidamente:** em um gráfico de linha, dá para ver se os valores estão crescendo ou diminuindo sem calcular nada manualmente.
- **Comparar valores com facilidade:** em um gráfico de barras, fica evidente qual categoria tem o maior ou o menor valor. Em uma tabela, a mesma comparação exigiria mais atenção e seria mais custosa, ainda mais em análise de dados, que envolve uma série de informações.
- **Comunicar melhor os resultados:** nem todas as pessoas que vão ver os resultados entendem de tabelas e cálculos. Um gráfico bem feito, sempre prezando pela simplicidade, transmite a informação de forma direta e fácil de interpretar.

### Onde a visualização entra no fluxo de dados

No fluxo de dados, a visualização costuma aparecer como a etapa final: primeiro coletamos os dados, depois limpamos, analisamos e, por último, transformamos tudo em gráficos para entendimento e tomada de decisão.

```mermaid
flowchart LR
    A["Coletar os dados"] --> B["Limpar"]
    B --> C["Analisar"]
    C --> D["Visualizar em gráficos"]
    D --> E["Entendimento e tomada de decisão"]
```

Na prática, porém, ela está presente no início, no meio e no final da análise. Desde os primeiros passos, quando começamos a examinar as informações, remover dados faltantes e entender o dataset, já podemos usar gráficos para compreender melhor os dados.

### O dataset de gorjetas em restaurantes

Para estudar os principais gráficos na prática, o exemplo usado é um dataset de gorjetas em restaurantes, já utilizado anteriormente no curso e disponível online para praticar as análises.

Trata-se de um dataset real: os dados vêm de situações reais, não são fictícios. Isso torna o estudo mais interessante, mas também deixa a análise mais complexa.

Entre as informações que ele possui, estas são as que interessam aqui:

| Informação | O que representa |
|---|---|
| Valor da conta | Quanto foi gasto no total pelo cliente |
| Valor da gorjeta | O valor extra pago |
| Dia da semana | O dia a que o registro se refere |

O dia da semana é importante porque o comportamento pode mudar dependendo do dia.

O dia da semana importa porque o comportamento pode mudar conforme o dia: os finais de semana costumam ter mais movimento, enquanto as segundas-feiras ou o final do mês tendem a ter menos, porque o dinheiro já está próximo de terminar.

Outro dado disponível é o **número de pessoas na mesa**, que ajuda a entender se grupos maiores gastam mais ou deixam gorjetas maiores.

Há também o **horário da refeição**, almoço ou jantar. Ele permite comparar se as pessoas se comportam de forma diferente em horários distintos, por exemplo, se tendem a deixar mais gorjeta à noite ou não.

De todos esses detalhes é possível extrair algum tipo de informação. Com eles, dá para fazer uma série de análises e, principalmente, criar gráficos para entender melhor os padrões dos dados.

### Carregando o dataset

A parte prática começa pela importação do dataset, que já foi feita anteriormente e é retomada aqui como ponto de partida da análise. São três passos:

- importar o **Pandas**, a biblioteca usada para trabalhar com os dados;
- definir a variável `url`, que guarda o endereço do dataset;
- ler o arquivo com `read_csv` e guardar o resultado na variável `df`.

```python
import pandas as pd
url = "endereço do dataset"
df = pd.read_csv(url)
```

Como a variável `url` guarda um endereço da internet, basta abri-lo no navegador para encontrar o dataset disponível. Ele é um bom material de estudo porque traz dados reais, o que aproxima o exercício do que se faria na prática dentro de uma empresa.

Já o `read_csv` lê o arquivo CSV diretamente da internet e transforma os dados em uma tabela.

> [!definicao] DataFrame
> A tabela em que o Pandas transforma os dados lidos do arquivo CSV.

Esse **DataFrame** fica armazenado na variável `df`. A partir daí, todos os dados estão disponíveis para análise.

### Conhecendo os dados com `df.head()`

O comando `df.head()` mostra as primeiras linhas do dataset. Ele serve para conhecer rapidamente quais informações existem na tabela e quais características podem ser utilizadas.

Por padrão, são exibidas as cinco primeiras linhas. Para ver outra quantidade, basta defini-la dentro dos parênteses, como três ou oito:

```python
df.head()
df.head(3)
df.head(8)
```

Só com essa primeira visualização já aparecem algumas informações: há mulheres e homens entre os clientes, há a indicação de quem fuma (nenhum fumante nas cinco primeiras linhas) e o momento em que cada um esteve no restaurante.

> [!exemplo] A curiosidade na análise de dados
> A partir dessas poucas linhas já dá para pensar em uma série de padrões a investigar. Por exemplo: as pessoas que vão à noite tendem a fumar menos que as que vão de dia?
> Pode ser que uma coisa não tenha nada a ver com a outra, mas surge a vontade de investigar. Essa é a magia da análise de dados para quem é curioso: pegar os dados, explorar e tentar identificar muitas coisas.

### O que cada coluna significa

Observando a saída do comando, é possível identificar o significado das primeiras colunas:

| Coluna | O que indica |
|---|---|
| `total_bill` | Valor total da conta (é a primeira coluna) |
| `tip` | Valor da gorjeta |
| `sex` | Sexo do cliente, ou seja, o gênero |
| `smoker` | Se a pessoa é fumante ou não |

As demais colunas da saída completam a descrição de cada conta:

- `day` mostra o dia da semana;
- `time` indica se a refeição foi almoço ou jantar;
- `size` indica o número de pessoas. Nas primeiras linhas, os valores são 2, 3, 3, 2 e 4.

> [!atenção] O primeiro passo de qualquer análise
> Carregar os dados e entender sobre eles é sempre o primeiro passo, em qualquer análise.

### Observando mais linhas

Por curiosidade, vale ampliar a visualização para 10 linhas. Com mais registros na saída, já dá para notar algumas características dos clientes:

- aparecem vários não fumantes;
- há duas mulheres;
- há uma predominância maior de homens.

Por enquanto, essas observações são apenas questões de curiosidade.

---

## Revisão da transcrição

> [!quote]- 1 frase(s) descartadas como ruído de vídeo (inscrição, saudação, despedida)
> - Tchau.
