---
titulo: "Métricas de avaliação para modelos de classificação e clustering"
tags: [machine-learning, python, dados, algoritmos, conceitos, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 13
conceitos: [Problema de classificação, Regressão logística, Matriz de confusão, "Acurácia, precisão, recall e F1 score", Coesão e separação de clusters, WSS e método do cotovelo, Índice de silhueta, "Índices de Calinski, Davies-Bouldin e Dunn"]
---

# Métricas de avaliação para modelos de classificação e clustering

> [!resumo] Do que se trata
> A aula transforma o problema de regressão do dataset House Price em classificação, criando a variável `high price` a partir da mediana dos preços e aplicando regressão logística. Em seguida, avalia o modelo com matriz de confusão, acurácia, precisão, recall e F1 score, comparando o que cada métrica revela. Por fim, usa os mesmos dados para agrupamento e apresenta WSS, método do cotovelo, índice de Calinski, silhueta, Davies-Bouldin e Dunn Index, mostrando como usar as métricas em conjunto.

## Para lembrar

- **Um problema de regressão vira classificação binária ao comparar o valor com uma referência: preço acima da mediana recebe classe 1 (alto), caso contrário classe 0 (baixo).**
- **A precisão considera apenas as previsões positivas do modelo e mede quantas delas estavam corretas, enquanto a acurácia mede a proporção de acertos em todas as previsões.**
- **O recall, também chamado de sensibilidade ou taxa de detecção, mede quantos dos casos realmente positivos o modelo conseguiu identificar.**
- **O índice de Calinski não deve ser interpretado isoladamente: ao comparar configurações, o maior valor tende a indicar clusters mais bem definidos.**
- **No índice de silhueta, valor próximo de 1 indica ponto bem definido, próximo de 0 indica clusters sobrepostos e negativo indica cluster mal definido.**

## O que esta nota responde

- Qual é a diferença entre acurácia, precisão e recall?
- Como transformar um problema de regressão em classificação usando o mesmo dataset?
- Quais métricas usar para saber se os clusters ficaram bem definidos e como interpretar cada uma?

## Conceitos

**Problema de classificação** · **Regressão logística** · **Matriz de confusão** · **Acurácia, precisão, recall e F1 score** · **Coesão e separação de clusters** · **WSS e método do cotovelo** · **Índice de silhueta** · **Índices de Calinski, Davies-Bouldin e Dunn**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Classificação, preparação e regressão logística | ▪▪ |
| Matriz de confusão e métricas derivadas | ▪▪ |
| Escolha de métricas, clustering e WSS | ▪▪ |
| Cotovelo, Calinski, silhueta e Davies-Bouldin | ▪▪ |
| Dunn Index e uso conjunto | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Problema de classificação** | Tarefa em que o objetivo não é prever um número, mas classificar as observações em categorias. |
| **Regressão logística** | Modelo usado especialmente em problemas binários, cuja ideia central é modelar a probabilidade de uma observação pertencer ou não a uma determinada classe. |
| **Matriz de confusão** | Tabela que organiza os resultados do modelo, mostrando quantas observações foram classificadas corretamente e quantas foram classificadas de forma incorreta. |
| **Acurácia** | Mede a proporção de previsões corretas entre todas as observações. |
| **Precisão (precision)** | Das previsões positivas feitas pelo modelo, quantas estavam corretas. |
| **Recall (sensibilidade ou taxa de detecção)** | Entre todos os casos que realmente pertencem à classe positiva, quantos o modelo conseguiu identificar corretamente. |
| **F1 score** | Média harmônica entre precisão e recall, funcionando como uma métrica complementar às duas. |
| **WSS** | Métrica que mede a variabilidade dentro dos clusters, ou seja, o quanto estão espalhados os pontos que pertencem a cada grupo. |
| **Método do cotovelo** | Técnica que ajuda a escolher o número adequado de clusters, com o resultado mostrado em um gráfico. |
| **Índice de Calinski** | Métrica que avalia a qualidade dos clusters comparando a dispersão entre os clusters e a dispersão dentro dos clusters. |

## Pegadinhas

- Apesar do nome, a regressão logística é usada para classificação, não para regressão.
- A regressão logística não prevê diretamente a classe 0 ou 1: ela estima a probabilidade de o evento de interesse acontecer.
- Precisão parte das previsões positivas feitas pelo modelo; recall parte dos casos realmente positivos nos dados.
- Acurácia olha para todas as previsões; precisão olha apenas para as previsões positivas.
- Falso positivo: a casa é de preço baixo e o modelo previu alto (380). Falso negativo: a casa é de preço alto e o modelo previu baixo (321).
- No WSS, valores menores indicam clusters mais coesos; no índice de Calinski, é o maior valor que tende a indicar clusters mais bem definidos.

## Teste-se

> [!question]- Como foi construída a variável `high price`?
> Comparando o preço da casa com a mediana dos preços do conjunto de dados. Acima da mediana, a casa recebe a classe 1 (preço alto); caso contrário, recebe a classe 0 (preço baixo).

> [!question]- Qual a diferença entre precisão e recall?
> A precisão diz quantas das previsões positivas do modelo estavam corretas. O recall diz quantos dos casos realmente positivos o modelo identificou.

> [!question]- O que o F1 score combina e quanto deu no exemplo?
> É a média harmônica entre precisão e recall. No exemplo foi de 83%, o que indica um bom equilíbrio ao identificar as casas de preço alto.

> [!question]- Como se calcula o WSS?
> Mede-se a distância entre cada ponto e o centroide do seu cluster e eleva-se cada distância ao quadrado. Depois somam-se os valores de todos os pontos e todos os clusters.

> [!question]- Como interpretar os valores do índice de silhueta?
> Próximo de 1, o ponto está bem definido; próximo de 0, há clusters sobrepostos; negativo, o cluster está mal definido.

> [!question]- Quais duas quantidades o Dunn Index compara?
> A menor distância entre clusters diferentes e o maior diâmetro encontrado dentro de qualquer cluster.

## Conteúdo

### Modelos de classificação

Os modelos de classificação servem para organizar observações em categorias. São modelos extremamente úteis e, na avaliação do professor, que trabalhou bastante com eles durante o doutorado, provavelmente os que mais têm resultados até então.

Na regressão, o objetivo era prever um valor contínuo, como o preço de uma casa. Em muitos problemas de ciência de dados, no entanto, o objetivo não é prever um número, e sim classificar as observações em categorias. Esse tipo de tarefa é conhecido como **problema de classificação**.

> [!definicao] Problema de classificação
> Tarefa em que o objetivo não é prever um número, mas classificar as observações em categorias.

Existem diversos exemplos desse tipo de problema em aplicações reais:

- classificar transações como fraude ou não;
- identificar se um cliente vai ou não cancelar um serviço.

### De regressão para classificação com o mesmo dataset

Para ilustrar esse tipo de problema, usamos o mesmo conjunto de dados de antes, o House Price, mas transformamos o problema de regressão em um problema de classificação.

Em vez de prever o preço exato das casas, criamos uma variável que indica se o preço está acima ou abaixo de um determinado valor de referência. Assim, o modelo passa a classificar as casas em duas categorias: casas de preço alto e casas de preço baixo.

Essa transformação permite aproveitar o mesmo dataset para introduzir as principais métricas de classificação.

| Aspecto | Regressão | Classificação |
|---|---|---|
| Objetivo | Prever um valor contínuo | Atribuir cada observação a uma categoria |
| No dataset de casas | Preço estimado do imóvel | Casa de preço alto ou de preço baixo |

### A variável resposta `high price`

A análise inicial dos dados é a mesma que já foi feita. A diferença é que agora existe uma outra variável, a `high price`, que aparece no final do conjunto de dados e será a nossa **variável resposta**.

Ela não vem pronta no dataset: foi construída pelo professor a partir do preço das casas. O critério é bem simples e consiste em comparar o preço da casa com a mediana dos preços do conjunto de dados:

- se o preço estiver acima desse valor de referência, a casa recebe a classe `1` (preço alto);
- caso contrário, recebe a classe `0` (preço baixo).

```mermaid
flowchart LR
    A["Preço da casa"] --> B{"Acima da mediana dos preços?"}
    B -->|"Sim"| C["Classe 1: preço alto"]
    B -->|"Não"| D["Classe 0: preço baixo"]
```

Todas as demais variáveis do dataset continuam representando as características das regiões, como a localização. A única diferença é que o modelo não vai mais produzir um valor contínuo, como o preço estimado: ele vai tentar atribuir a cada observação uma categoria.

### Preparação dos dados

O passo seguinte é preparar os dados para a classificação, com uma lógica muito semelhante à utilizada na regressão:

- separar as variáveis explicativas da variável resposta;
- reservar 20% dos dados para teste, por meio do parâmetro `test_size`;
- deixar os 80% restantes para os dados de treino.

### Regressão logística

Para resolver o problema de classificação, utilizamos um modelo chamado **regressão logística**. Ele é usado especialmente em problemas binários, como o deste exemplo, em que a resposta é sim ou não: a casa tem preço alto ou baixo, ou seja, `1` ou `0`.

> [!atenção] O nome engana
> Apesar de o nome conter "regressão", a regressão logística é utilizada para classificação.

A ideia central da regressão logística é modelar a probabilidade de uma observação pertencer a uma determinada categoria.

A ideia central da **regressão logística** é modelar a probabilidade de uma observação pertencer ou não a uma determinada classe. Ao invés de prever diretamente a classe 0 ou 1, o modelo estima a probabilidade de o evento de interesse acontecer.

No nosso caso, essa probabilidade representa a chance de uma casa pertencer à categoria preço alto.

### Avaliação do modelo de classificação

Depois de treinar o modelo, é preciso avaliar o quão bem ele está classificando as observações. É para isso que servem as métricas de classificação. Existem muitas; as apresentadas aqui são as mais conhecidas.

### Matriz de confusão

A ferramenta mais importante para essa avaliação é a **matriz de confusão**, que compara diretamente as classes reais com as classes previstas pelo modelo.

> [!definicao] Matriz de confusão
> Tabela que organiza os resultados do modelo, mostrando quantas observações foram classificadas corretamente e quantas foram classificadas de forma incorreta.

No nosso exemplo, o resultado do modelo de regressão logística foi este:

| | Previsto: preço baixo | Previsto: preço alto |
|---|---|---|
| **Real: preço baixo** | 1.685 (verdadeiros negativos) | 380 (falsos positivos) |
| **Real: preço alto** | 321 (falsos negativos) | 1.701 (verdadeiros positivos) |

Cada posição da matriz tem uma interpretação própria:

- **Canto superior esquerdo, verdadeiros negativos:** a casa realmente pertence à classe de preço baixo e o modelo previu preço baixo. O modelo acertou 1.685 observações desse tipo.
- **Canto superior direito, falsos positivos:** a casa pertence à classe de preço baixo, mas o modelo previu que ela seria de preço alto. Foram 380 observações.
- **Canto inferior esquerdo, falsos negativos:** a casa realmente pertence à classe de preço alto, mas o modelo a classificou como preço baixo. Isso aconteceu 321 vezes.
- **Canto inferior direito, verdadeiros positivos:** a casa pertence à classe de preço alto e o modelo a classificou corretamente nessa categoria. Foram 1.701 observações.

### Acurácia

Além da matriz de confusão, há a métrica mais famosa entre elas: a **acurácia**. Seu objetivo é medir a proporção de previsões corretas.

No nosso caso, a acurácia foi de aproximadamente 83%. Isso significa que cerca de 83% das observações foram classificadas corretamente.

### Precisão (precision)

A **precisão**, ou *precision*, responde à pergunta: das previsões positivas feitas pelo modelo, quantas estavam corretas?

Ela é um pouco diferente da acurácia. Ao invés de olhar para todas as previsões do modelo, a precisão foca apenas nas previsões positivas que ele fez.

No nosso caso, o resultado foi de 82%. Ou seja, quando o modelo classificou uma casa como sendo de preço alto, ele estava correto em 82% das vezes.

### Recall

O **recall**, também chamado de sensibilidade ou taxa de detecção, responde a uma pergunta complementar à da precisão: entre todos os casos que realmente pertencem à classe positiva, quantos o modelo conseguiu identificar corretamente?

A diferença está no ponto de partida. Enquanto a precisão analisa as previsões positivas feitas pelo modelo, o recall olha para todos os casos positivos realmente presentes nos dados.

No nosso exemplo, o recall foi de 84%. Isso quer dizer que, das casas que realmente pertencem à classe de preço alto, o modelo identificou corretamente 84%.

### F1 score

Por fim, o **F1 score** é a média harmônica entre precisão e recall, funcionando como uma métrica complementar às duas.

No nosso caso, o F1 score foi de 83%, o que indica que o modelo apresenta um bom equilíbrio ao identificar as casas de preço alto.

### Comparação entre as métricas

| Métrica | O que avalia | Resultado no exemplo |
|---|---|---|
| Acurácia | Proporção de previsões corretas entre todas as observações | aproximadamente 83% |
| Precisão | Das previsões positivas feitas pelo modelo, quantas estavam corretas | 82% |
| Recall | Dos casos realmente positivos, quantos o modelo identificou | 84% |
| F1 score | Média harmônica entre precisão e recall | 83% |

O F1 score de 83% indica que o modelo apresenta um bom equilíbrio entre identificar casas de preço alto e evitar classificações incorretas nessa categoria. Ou seja, ele consegue detectar uma boa parte dos casos positivos e, ao mesmo tempo, mantém uma taxa relativamente baixa de erros nas previsões positivas.

### Reunindo as métricas de classificação

O `classification report` permite visualizar juntas as métricas de precisão, recall e F1 score, em vez de consultar cada uma separadamente.

Para saber quando utilizar cada métrica, vale pensar na pergunta que ela responde:

| Métrica | O que ela responde |
|---|---|
| Acurácia | Qual é a taxa geral de acertos? |
| Precisão | Quantas previsões positivas estavam corretas? |
| Recall | Quantos positivos foram detectados? |
| F1 score | Qual é o equilíbrio entre precisão e recall? |

A melhor métrica depende do contexto. No geral, porém, utilizam-se todas elas juntas na avaliação, ao lado da matriz de confusão.

### Métricas de agrupamento (clustering)

Nos modelos de **agrupamento**, ou **clustering**, as métricas mudam completamente, porque agora o problema é de **aprendizado não supervisionado**.

Ao contrário dos modelos anteriores, aqui não há rótulos verdadeiros que indiquem a classificação correta de cada observação. Por isso, não se sabe previamente a qual grupo cada ponto deveria pertencer.

Esse tipo de modelo é muito utilizado em situações como:

- segmentação de clientes;
- padrões de consumo;
- agrupamento de documentos.

#### Os mesmos dados, com outro objetivo

As técnicas de clustering são aplicadas ao mesmo conjunto de dados já utilizado. A ideia é manter a consistência do exemplo, mas mudar o objetivo da análise: em vez de prever uma variável ou classificar observações, queremos explorar melhor os dados e identificar os grupos naturais que existem entre as regiões.

### WSS: medindo a coesão dos clusters

O WSS é uma das primeiras métricas utilizadas para avaliar modelos de cluster e está diretamente relacionado à ideia de coesão, discutida anteriormente.

> [!definicao] WSS
> Métrica que mede a variabilidade dentro dos clusters, ou seja, o quanto estão espalhados os pontos que pertencem a cada grupo.

O cálculo segue estas etapas:

- mede-se a distância entre cada ponto do cluster e o centroide do grupo;
- cada distância é elevada ao quadrado;
- os valores são somados para todos os pontos e todos os clusters.

O resultado representa a dispersão total dentro dos grupos formados pelo algoritmo.

A interpretação é simples: valores menores indicam clusters mais coesos, em que os pontos do mesmo grupo estão próximos entre si. Isso geralmente sugere um agrupamento mais consistente.

> [!atenção] O WSS tende a diminuir quando há mais clusters
> Quando aumentamos o número de clusters, o WSS tende naturalmente a diminuir, porque os dados passam a ser divididos em grupos menores e mais homogêneos.

### Método do cotovelo

O **método do cotovelo** é uma técnica que ajuda a escolher o número adequado de clusters, informação necessária para trabalhar com o algoritmo de agrupamento. Seu resultado é mostrado em um gráfico.

A análise começa com apenas um cluster. Nesse caso, todo o conjunto de dados é tratado como um único grupo e, por isso, a variabilidade dentro do cluster é muito grande.

O valor do **WSS** aparece bem alto quando há apenas um cluster. À medida que o número de clusters aumenta (2, 3, 4, 5, 6, 7, 8, 9), o algoritmo consegue dividir melhor os dados em grupos mais homogêneos, o que faz o WSS diminuir também.

Além dessa curva, outro gráfico mostra a dispersão dos dados. Nele é possível ver a distribuição de `Median Income` e de `Total Rooms`.

### Índice de Calinski

O **índice de Calinski** é uma métrica bastante utilizada para avaliar a qualidade dos clusters. A ideia é comparar duas quantidades importantes:

- a dispersão **entre** os clusters;
- a dispersão **dentro** dos clusters.

Com isso, o índice avalia ao mesmo tempo a separação entre os grupos e a compactação dos pontos dentro de cada grupo.

A lógica é a seguinte: se os clusters estiverem bem definidos, espera-se que os pontos de cada grupo estejam relativamente próximos entre si, ou seja, com baixa dispersão interna. Ao mesmo tempo, espera-se que os diferentes clusters estejam bem separados uns dos outros.

No nosso caso, o índice foi de aproximadamente 529. O valor absoluto dessa métrica não tem uma interpretação direta. Ela é útil principalmente para comparar diferentes configurações de cluster, como o número de clusters.

> [!atenção] Como ler o índice de Calinski
> Não interprete o valor isolado: compare configurações. Em geral, a configuração que produz o maior valor do índice tende a indicar uma estrutura de clusters mais bem definida.

### Índice de silhueta

O **índice de silhueta** é uma das métricas mais utilizadas para avaliar modelos de clustering, porque combina de forma direta duas ideias fundamentais: a coesão e a separação.

Em vez de olhar apenas para a estrutura global dos clusters, essa métrica avalia a qualidade do agrupamento para cada ponto. O valor obtido é lido assim:

| Valor da silhueta | Interpretação |
|---|---|
| Próximo de 1 | Ponto bem definido |
| Próximo de 0 | Clusters sobrepostos |
| Negativo | Cluster mal definido |

No nosso caso, o índice de silhueta foi de aproximadamente 62%. Esse valor é relativamente alto e sugere que os clusters apresentam uma boa estrutura, com pontos razoavelmente próximos dentro de cada grupo. Ainda assim, há bastante espaço para melhoria.

#### Distribuição dos valores de silhueta

Além do índice médio, também é interessante analisar como os valores de silhueta estão distribuídos entre os pontos do dataset. O gráfico de distribuição mostra justamente isso: os valores calculados para cada uma das observações.

### Índice de Davies-Bouldin

O **índice de Davies-Bouldin** é outra métrica bastante utilizada para avaliar a qualidade dos clusters. Ela tenta capturar o equilíbrio entre duas propriedades importantes:

- a dispersão interna dos clusters;
- a distância entre clusters diferentes.

No nosso caso, o valor foi de aproximadamente 57%, o que sugere que os clusters apresentaram uma boa separação em relação à dispersão interna.

Em geral, essa métrica é interessante para comparar diferentes modelos de clustering, quando se quer ver qual obteve o melhor desempenho. Ela também serve para comparar diferentes números de clusters e, assim, ajudar a identificar a configuração a ser usada.

Essa métrica ajuda, portanto, a identificar a configuração que vai produzir agrupamentos mais bem definidos.

### Dunn Index

O **Dunn Index** é outra métrica utilizada para avaliar a qualidade dos clusters. Assim como as anteriores, ele se baseia na ideia de coesão e separação, mas a sua lógica própria é comparar duas quantidades.

> [!definicao] Dunn Index
> Métrica de avaliação da qualidade dos clusters que compara duas quantidades:
> - a menor distância entre clusters diferentes;
> - o maior diâmetro encontrado dentro de qualquer cluster.

No exemplo da aula, o resultado foi de aproximadamente 0,089%.

O valor absoluto dessa métrica pode variar bastante, dependendo de fatores como o dataset e a escala das variáveis. Por isso, a sua principal utilidade está em comparar diferentes configurações de cluster.

### Como usar as métricas em conjunto

As métricas vistas até aqui são as principais para avaliar clusters, e também podem ser comparadas entre si. Todas são amplamente utilizadas, mas cada uma atende a um objetivo diferente. Por isso, vale sempre considerar cada métrica de acordo com o seu objetivo.

Ainda há espaço para aprender um pouco mais sobre o tema, mas com isso se encerra a etapa do curso dedicada às métricas de avaliação.
