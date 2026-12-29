---
titulo: "Regressão linear com Scikit-Learn: preparação dos dados, resíduos e métricas de erro"
tags: [machine-learning, python, pandas, dados, caso-pratico, regressao-linear]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 12
conceitos: [Problema de regressão, Regressão linear, Variáveis explicativas e variável resposta, Transformação de variáveis categóricas com get_dummies, Divisão em treino e teste, Resíduos, "Métricas de erro (MAE, MSE, RMSE e MAPE)", Coeficiente de determinação]
---

# Regressão linear com Scikit-Learn: preparação dos dados, resíduos e métricas de erro

> [!resumo] Do que se trata
> A aula constrói um modelo de regressão linear em Python para prever o preço de casas, começando pela importação das bibliotecas, pela visualização dos dados e pela distinção entre variáveis numéricas e categóricas. Em seguida, mostra a preparação dos dados, com tratamento de valores ausentes, transformação de categorias em números e definição de X e y, além da divisão em treino e teste e do ajuste do modelo. Por fim, ensina a avaliar o resultado pelo gráfico de resíduos, pelas métricas MAE, MSE, RMSE e MAPE e pelo coeficiente de determinação, e discute o que fazer com os resultados.

## Para lembrar

- **Na regressão, a variável prevista é um valor numérico contínuo; na classificação, o modelo retorna uma categoria.**
- **X reúne as variáveis explicativas usadas para prever, e y é a variável resposta, neste caso o valor mediano das casas.**
- **Avaliar o modelo só com os dados de treino pode dar uma impressão enganosa do desempenho; com test_size=0.2, 20% dos dados ficam reservados.**
- **O MAE é a média dos valores absolutos das diferenças entre o valor observado e o previsto, ignorando o sinal do erro.**
- **O MAPE divide o erro pelo valor observado e expressa o resultado em percentual; no modelo de casas, ficou em cerca de 28,6%.**

## O que esta nota responde

- Como criar um modelo de regressão linear em Python para prever o preço de uma casa?
- Por que preciso dividir os dados em treino e teste antes de avaliar o modelo?
- Qual é a diferença entre MAE, MSE, RMSE e MAPE na avaliação de um modelo de regressão?

## Conceitos

**Problema de regressão** · **Regressão linear** · **Variáveis explicativas e variável resposta** · **Transformação de variáveis categóricas com get_dummies** · **Divisão em treino e teste** · **Resíduos** · **Métricas de erro (MAE, MSE, RMSE e MAPE)** · **Coeficiente de determinação**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Problema de regressão, bibliotecas e dataset | ▪▪ |
| Preparação dos dados e regressão linear | ▪▪ |
| Resíduos, gráfico de resíduos e MAE | ▪▪ |
| Métricas MSE, RMSE e MAPE | ▪▪ |
| Coeficiente de determinação e análise conjunta | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Problema de regressão** | Problema em que a variável que se tenta prever é um valor numérico contínuo. |
| **Variáveis explicativas** | Informações que podem ajudar o modelo a entender quais fatores estão associados aos preços das casas; são as características usadas para fazer as previsões (X). |
| **Variável resposta** | O valor que queremos estimar (y); nesse caso, o valor mediano das casas. |
| **Regressão linear** | Modelo que assume que a variável que queremos prever pode ser descrita como uma combinação linear das variáveis explicativas presentes no conjunto de dados. |
| **Resíduo** | Diferença entre o valor observado no conjunto de dados e o valor previsto pelo modelo para aquela observação. |
| **MAE (erro absoluto médio)** | Mede o tamanho médio dos erros do modelo: a média dos valores absolutos das diferenças entre o valor observado e o previsto. |
| **MSE (erro quadrático médio)** | Média dos erros, entre valor observado e valor previsto, elevados ao quadrado. |
| **RMSE (Root Mean Squared Error)** | É simplesmente a raiz quadrada do MSE. |
| **MAPE (erro percentual absoluto médio)** | Expressa o erro em termos percentuais: mede-se o erro entre o valor observado e o previsto, divide-se pelo valor observado e calcula-se a média. |
| **Coeficiente de determinação** | Métrica que mede quanto da variabilidade da variável resposta é de fato explicada pelo modelo. |

## Pegadinhas

- Classificação retorna uma categoria; regressão retorna um número real.
- X contém as variáveis explicativas, sem a coluna median_house_value; y é a variável resposta, justamente o median_house_value.
- test_size=0.2 reserva 20% dos dados para teste, não para treino; o treino fica com os outros 80%.
- dropna remove observações com valores ausentes; get_dummies transforma categorias em representações numéricas.
- Padrão no gráfico de resíduos, como o formato de funil, é sinal de problema, não de bom ajuste; o ideal é a distribuição aleatória ao redor da linha zero.
- O MAE toma o valor absoluto do erro; o MSE eleva o erro ao quadrado, então um erro duas vezes maior contribui quatro vezes mais.

## Teste-se

> [!question]- Por que dividir os dados em treino e teste?
> Para avaliar o modelo em dados que ele não viu durante o treinamento. Avaliar só com os dados de treino pode dar uma impressão enganosa do desempenho.

> [!question]- Por que aplicar o get_dummies neste dataset?
> Porque a variável ocean_proximity é categórica e os modelos de regressão trabalham com números. O get_dummies transforma as categorias em representações numéricas.

> [!question]- Como é o gráfico de resíduos em um cenário ideal?
> Os resíduos se distribuem aleatoriamente ao redor da linha zero, sem formar padrões. Isso indica que o modelo captura adequadamente a relação entre as variáveis explicativas e a variável resposta.

> [!question]- Por que o RMSE é mais fácil de interpretar que o MSE?
> Porque a raiz quadrada corrige a escala do MSE, que está em unidades quadráticas. O resultado volta à mesma unidade da variável resposta.

> [!question]- Qual é a limitação do MAPE?
> Ele pode se tornar instável quando os valores observados são muito próximos de zero, já que o cálculo divide o erro pelo valor observado.

> [!question]- O que significa o coeficiente de determinação de cerca de 65% no exemplo?
> Que cerca de 65% da variabilidade dos preços é explicada pelas variáveis do modelo. Os 35% restantes correspondem a fatores que o modelo não conseguiu capturar.

## Conteúdo

### Modelo de regressão: prever o preço de uma casa

O primeiro modelo a estudar é o de **regressão**, explicado aqui a partir de um problema concreto: estimar o preço de um imóvel. O conteúdo é denso, por isso vale digitar o código no seu computador e concentrar a atenção na análise.

#### O conjunto de dados

O exemplo utiliza um dataset aberto chamado **House Prices**, que reúne características de diversos imóveis, como:

- tamanho da casa;
- qualidade da construção;
- número de garagens;
- outras variáveis estruturais.

Além dessas características, o conjunto também inclui o preço de venda das casas.

#### O objetivo do modelo

O objetivo é utilizar essas características para prever o preço de uma casa. Em outras palavras, queremos construir um modelo que consiga estimar o valor de um imóvel a partir das informações disponíveis sobre ele.

```mermaid
flowchart LR
    A["Características do imóvel"] --> B["Modelo de regressão"]
    B --> C["Preço estimado da casa"]
```

> [!definicao] Problema de regressão
> Problema em que a variável que se tenta prever é um valor numérico contínuo.

É isso que diferencia a regressão da classificação:

| Tipo de problema | O que o modelo retorna |
| --- | --- |
| Classificação | Uma categoria |
| Regressão | Um número real, por exemplo, o preço estimado da casa |

### Importação das bibliotecas

Antes de trabalhar com os dados, é preciso importar as bibliotecas que serão utilizadas ao longo da análise. Em ciência e análise de dados, grande parte do trabalho envolve a manipulação dos dados, a visualização e a construção de modelos, e cada uma dessas etapas costuma utilizar ferramentas específicas.

```python
import pandas
import matplotlib
import seaborn
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
```

#### Pandas

O **Pandas** é a biblioteca mais utilizada em Python para manipulação e organização de dados tabulares. É com ela que vamos:

- carregar os dados;
- selecionar os valores;
- tratar os valores ausentes;
- preparar os dados para o modelo.

#### Matplotlib e Seaborn

O **Matplotlib** e o **Seaborn** também são importados. As duas bibliotecas já são conhecidas, pois a utilidade delas foi discutida em aulas anteriores.

#### Scikit-Learn

A novidade é o **Scikit-Learn**, uma das bibliotecas mais utilizadas para Machine Learning em Python. Vale a pena pesquisar mais sobre ela na internet.

Dela são utilizados dois recursos:

- `train_test_split`: divide o conjunto de dados em duas partes, uma para treinar o modelo e outra para avaliar se ele aprendeu direito durante o treino;
- `LinearRegression`: classe utilizada para ajustar o modelo de regressão linear.

```mermaid
flowchart LR
    A["Conjunto de dados"] --> B["train_test_split"]
    B --> C["Parte para treinar o modelo"]
    B --> D["Parte para avaliar se ele aprendeu"]
```

### Visualização dos dados

Com as importações feitas, o comando `df.head()` permite visualizar as primeiras linhas do conjunto de dados:

```python
df.head()
```

O resultado é uma tabela organizada da seguinte forma:

- cada **linha** representa uma observação, que neste caso é uma região, ou seja, um conjunto de casas;
- cada **coluna** traz uma característica associada a essas casas.

Entre as variáveis, aparecem:

| Grupo | Variáveis |
| --- | --- |
| Informações geográficas | Latitude e longitude |
| Características da região | Idade média da casa, número total de quartos, número de dormitórios, população, entre outras |
| Valor das casas | `median_house_value` |

> [!atenção] A variável que queremos prever
> A coluna `median_house_value` representa o valor mediano das casas. É justamente ela que o modelo vai tentar prever.

Todas as outras variáveis, portanto, funcionam como **variáveis explicativas**: são informações que podem ajudar o modelo a entender quais fatores estão associados aos preços das casas. Já o preço funciona como **variável resposta**, que é o valor que queremos estimar.

### Variáveis numéricas e categóricas

Algumas variáveis do dataset são numéricas, enquanto outras são o que chamamos de **categóricas**. É o caso de `ocean_proximity`, que indica a proximidade da região em relação ao oceano e traz valores como `NEAR BAY`.

Esse tipo de variável exige alguns cuidados adicionais durante o pré-processamento. Por enquanto, porém, o objetivo é apenas entender a estrutura geral do dataset, e esses são os seus dados principais.

### Preparação dos dados

Antes de treinar o modelo, precisamos preparar os dados. O processo segue esta sequência:

```mermaid
flowchart LR
    A["Remover valores ausentes"] --> B["Separar X, sem median_house_value"]
    B --> C["Converter categorias em números"]
    C --> D["Definir y"]
    D --> E["Dividir em treino e teste"]
```

#### Valores ausentes

O primeiro passo é lidar com os valores ausentes. Para isso, usamos o `dropna`, que remove as observações que possuem valores faltantes.

Isso é importante porque a maioria dos algoritmos de machine learning, incluindo a regressão linear que vamos usar, não consegue lidar diretamente com dados ausentes. Por isso, é preciso garantir que o conjunto de dados esteja completo antes de prosseguir.

#### Variáveis explicativas: o objeto `X`

Depois, separamos as variáveis. O objeto `X` contém as variáveis explicativas, ou seja, todas as características que o modelo vai utilizar para fazer as previsões.

Para montá-lo, removemos a coluna `median_house_value`. O motivo é simples: ela é justamente o que queremos prever.

#### Transformação das categorias em números

Em seguida, aplicamos o `get_dummies`. Ele é necessário porque uma das variáveis do dataset, a `ocean_proximity`, é categórica, e os modelos de regressão trabalham com números. Precisamos, então, transformar as categorias em representações numéricas, e é exatamente isso que o `get_dummies` faz.

#### Variável resposta: o objeto `y`

Por fim, definimos `y`, que representa a variável resposta do problema: nesse caso, o valor mediano das casas.

| Objeto | Papel | Conteúdo |
|---|---|---|
| `X` | Variáveis explicativas | As características usadas para prever |
| `y` | Variável resposta | O valor que queremos estimar: o valor mediano das casas |

### Divisão em treino e teste

Com `X` e `y` definidos, dividimos os dados em dois conjuntos: um de treino e um de teste. Essa divisão é fundamental porque queremos avaliar o modelo em dados que ele não viu durante o treinamento.

> [!atenção] Não avalie o modelo apenas com os dados de treino
> Se a avaliação usar somente os dados que serviram para treinar o modelo, podemos ter uma impressão enganosa do seu desempenho.

A proporção é definida pelo parâmetro `test_size=0.2`:

- 20% dos dados ficam reservados para teste;
- os outros 80% são usados para treinar o modelo.

### O primeiro modelo: regressão linear

O primeiro modelo que vamos utilizar como exemplo é o de **regressão linear**.

> [!definicao] Regressão linear
> Modelo que assume que a variável que queremos prever pode ser descrita como uma combinação linear das variáveis explicativas presentes no conjunto de dados.

A ideia, portanto, é usar a regressão linear para prever o valor das casas a partir de uma combinação linear das variáveis explicativas do conjunto de dados.

### Resíduos: avaliando o ajuste do modelo

Depois de treinar o modelo e gerar as previsões, é possível avaliar o quão bem ele se ajusta aos dados. Uma das formas mais importantes de fazer isso, e o foco desta aula, é analisar os **resíduos** do modelo.

> [!definicao] Resíduo
> Diferença entre o valor observado no conjunto de dados e o valor previsto pelo modelo para aquela observação.

O cálculo é uma simples diferença, feita para todas as observações do conjunto de teste. Com esses resíduos em mãos, temos uma visão mais clara do comportamento do modelo.

### Como ler o gráfico de resíduos

Calculados os resíduos, o passo seguinte é colocá-los em um gráfico, que ajuda a entender como o modelo está funcionando. Ele é montado assim:

- no eixo vertical ficam os resíduos;
- no eixo horizontal ficam os valores preditos;
- cada ponto representa uma observação do conjunto de dados;
- a linha vermelha representa o valor zero.

Como o resíduo é a diferença entre o valor observado e o valor previsto, a distância de cada ponto até a linha vermelha mostra a qualidade da previsão:

- **ponto próximo da linha:** o modelo fez uma boa previsão, bastante próxima do valor real;
- **ponto muito acima ou muito abaixo da linha:** o modelo cometeu um erro maior naquela observação.

#### O cenário ideal e os sinais de problema

Em um cenário ideal, os resíduos se distribuem aleatoriamente ao redor da linha zero, sem formar padrões. Isso indica que o modelo está capturando adequadamente a relação entre as variáveis explicativas e a variável resposta.

Já quando aparecem estruturas ou padrões no gráfico, como acontece no exemplo da aula, há problemas no modelo. São exemplos desses sinais o formato de funil e os padrões sistemáticos.

Por isso esse diagnóstico visual é tão importante: muitas vezes ele revela limitações do modelo.

A título de curiosidade, também vale observar a distribuição desses mesmos resíduos, apresentada na aula em um gráfico complementar.

### MAE: erro absoluto médio

A primeira métrica utilizada em regressão é o **MAE**, o erro absoluto médio. Ele mede o tamanho médio dos erros do modelo, e sua ideia é bastante direta:

- para cada observação, calcula-se o erro do modelo, que é a diferença entre o valor observado e o valor previsto;
- em seguida, toma-se o valor absoluto desse erro, ou seja, ignora-se o sinal positivo ou negativo;
- por fim, calcula-se a média desses valores absolutos.

O sinal é ignorado porque o objetivo é medir apenas o tamanho do erro, independentemente da direção.

Se a parte matemática parecer difícil, não há problema: o mais importante é saber quando aplicar a métrica, que é quando estamos utilizando modelos de regressão.

> [!exemplo] Interpretando o MAE do modelo de casas
> O MAE obtido foi de aproximadamente 50 mil. Isso significa que, em média, as previsões do modelo diferem do valor real das observações em torno de 50 mil unidades monetárias.
>
> Em outras palavras, em uma previsão típica, podemos esperar que o modelo esteja aproximadamente 50 mil acima ou abaixo do valor real. É um erro considerável.

### MSE: erro quadrático médio

Além do MAE, há outra métrica: o **Mean Squared Error**, ou erro quadrático médio. A lógica dela também começa com o erro do modelo.

O **erro quadrático médio** (*Mean Squared Error*, MSE) também parte do erro entre o valor observado e o valor previsto pelo modelo. No entanto, em vez de tomar o valor absoluto do erro, como se faz no MAE, aqui o erro é elevado ao quadrado. Depois disso, calcula-se a média desses valores para obter o MSE.

Esse procedimento tem um efeito importante: os erros maiores passam a ter um peso muito maior na métrica.

> [!exemplo] O peso dos erros grandes no MSE
> Um erro que é duas vezes maior acaba contribuindo quatro vezes mais para o valor final do MSE.

No nosso caso, o MSE foi de 4,8 bilhões. O número pode parecer muito grande, mas isso acontece porque os erros foram elevados ao quadrado, o que aumenta bastante a escala da métrica.

Por isso, embora o MSE seja muito útil do ponto de vista matemático e amplamente utilizado em algoritmos de treinamento, sua interpretação nem sempre é tão intuitiva quanto a do MAE, que no nosso caso foi de 50 mil.

### RMSE: a raiz do erro quadrático médio

O **RMSE** (*Root Mean Squared Error*) é uma métrica muito famosa, que torna o erro quadrático médio mais fácil de interpretar, justamente o problema que havia no MSE. Ele é simplesmente a raiz quadrada do MSE.

No MSE, os erros são elevados ao quadrado. Com isso, a métrica fica em unidades quadráticas e resulta em valores muito grandes. Ao aplicar a raiz quadrada, corrigimos essa escala e voltamos à mesma unidade da variável resposta, o que facilita bastante a interpretação.

```mermaid
flowchart LR
    A["Erro: observado e previsto"] --> B["Elevar ao quadrado"]
    B --> C["Calcular a média"]
    C --> D["MSE"]
    D --> E["Tirar a raiz quadrada"]
    E --> F["RMSE"]
```

No nosso caso, o RMSE ficou em 69 mil. Isso significa que, considerando o efeito da penalização maior para erros grandes, o modelo apresenta um erro típico em torno de 69 mil unidades monetárias no preço da casa.

Em geral, o RMSE tende a ser maior que o MAE, justamente porque penaliza mais fortemente as previsões mais distantes.

### MAPE: o erro em termos percentuais

O **MAPE** (*Mean Absolute Percentage Error*), ou erro percentual absoluto médio, é outra métrica bastante utilizada em regressão. Diferente das métricas anteriores, que medem o erro com base nas unidades da variável resposta, o MAPE expressa o erro em termos percentuais.

O cálculo tem várias etapas, e é importante saber aplicá-las:

- primeiro, mede-se o erro entre o valor observado e o previsto;
- depois, divide-se esse erro pelo valor observado;
- por fim, calcula-se a média.

No nosso caso, o resultado foi 28,59, que arredondamos para 28,6%. Isso significa que, em média, as previsões do modelo apresentam um erro de cerca de 28% em relação ao valor real das casas. Em outras palavras, a previsão típica do modelo tende a se desviar do valor verdadeiro em aproximadamente um quarto dos preços observados.

Essa métrica é bastante intuitiva, mas também possui limitações.

> [!atenção] Valores próximos de zero
> O MAPE pode se tornar instável quando os valores observados são muito próximos de zero, já que o cálculo divide o erro pelo valor observado.

### Comparação entre as métricas de erro

| Métrica | Como trata o erro | Resultado no nosso caso | Interpretação |
|---|---|---|---|
| MAE | Usa o valor absoluto do erro | 50 mil | Intuitiva |
| MSE | Eleva o erro ao quadrado e tira a média | 4,8 bilhões | Pouco intuitiva, em unidades quadráticas |
| RMSE | Tira a raiz quadrada do MSE | 69 mil | Mais fácil que a do MSE, na unidade da variável resposta |
| MAPE | Divide o erro pelo valor observado e tira a média | 28,6% | Bastante intuitiva, em termos percentuais |

### Coeficiente de determinação

Além dessas métricas, há também o **coeficiente de determinação**. Entre elas, talvez seja a menos conhecida, mas ainda assim é bem útil.

### Coeficiente de determinação

> [!definicao] Coeficiente de determinação
> Métrica que mede quanto da variabilidade da variável resposta é de fato explicada pelo modelo.

O **coeficiente de determinação** talvez seja a menos conhecida entre as métricas de regressão, mas ainda assim é bastante útil. Ele tem uma interpretação diferente das demais: enquanto as métricas anteriores medem diretamente o tamanho do erro do modelo, esta mede quanto da variabilidade da variável resposta o modelo consegue explicar.

No exemplo da aula, o resultado foi de 64,88%, ou aproximadamente 65%. A leitura desse valor se divide em duas partes:

- **cerca de 65%** da variabilidade dos preços da caixa é explicada pelas variáveis do modelo;
- **os 35% restantes** correspondem a fatores que o modelo não conseguiu capturar.

### O que fazer com os resultados

Calculadas as diferentes métricas, o passo seguinte é olhar para o conjunto. Cada uma descreve o desempenho do modelo sob uma perspectiva diferente e, por isso, elas precisam ser analisadas lado a lado.

Essa análise conjunta serve para duas coisas:

- dar uma visão mais completa da qualidade das previsões;
- indicar se o modelo deve ser melhorado ou não.

No caso do exemplo, os 65% são um bom resultado para começar. Para o modelo ficar mais sofisticado, porém, seria necessário fazer mais pré-tratamentos.

Além dos números, também é possível comparar visualmente os valores preditos com os valores reais, o que ajuda a enxergar o desempenho do modelo.

Com isso, ficam concluídas as principais métricas de regressão.

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `data set → dataset`

> [!quote]- 1 frase(s) descartadas como ruído de vídeo (inscrição, saudação, despedida)
> - Tchau.
