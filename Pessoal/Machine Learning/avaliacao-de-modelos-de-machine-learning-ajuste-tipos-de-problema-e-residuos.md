---
titulo: "Avaliação de modelos de Machine Learning: ajuste, tipos de problema e resíduos"
tags: [machine-learning, ia, dados, conceitos, fundamentos, avaliacao-de-modelos]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 6
conceitos: [Avaliação de modelos, Acurácia, Superajuste (overfitting), Subajuste, Regressão, Classificação, Agrupamento (clustering), Erro e resíduo]
---

# Avaliação de modelos de Machine Learning: ajuste, tipos de problema e resíduos

> [!resumo] Do que se trata
> A aula explica por que avaliar modelos é tão importante quanto treiná-los, como compará-los com critérios objetivos além da acurácia e como reconhecer superajuste e subajuste. Em seguida, diferencia os três grandes tipos de problema (regressão, classificação e agrupamento) e mostra que cada um é avaliado de uma forma própria. Por fim, distingue erro de resíduo e apresenta a análise de resíduos como forma de verificar o ajuste do modelo.

## Para lembrar

- **Acurácia é a proporção de avaliações corretas do modelo e nem sempre basta para decidir: um modelo com acurácia menor pode se sair melhor nas outras métricas.**
- **Superajuste (overfitting) é quando o modelo aprende até o ruído do treino e vai mal nos dados novos; subajuste é quando ele é simples demais para capturar os padrões.**
- **Regressão prevê valores numéricos contínuos, classificação prevê categorias e agrupamento descobre padrões em dados sem rótulos definidos.**
- **Resíduo é a diferença entre o valor observado e o previsto (y − ŷ); o erro verdadeiro é teórico e não pode ser observado diretamente.**
- **Em um modelo bem especificado, os resíduos se distribuem aleatoriamente em torno de zero, sem padrões e com variância aproximadamente constante.**

## O que esta nota responde

- Como escolher entre dois modelos que têm a mesma acurácia?
- Qual é a diferença entre superajuste e subajuste?
- Qual é a diferença entre erro e resíduo, e o que os resíduos dizem sobre o ajuste do modelo?

## Conceitos

**Avaliação de modelos** · **Acurácia** · **Superajuste (overfitting)** · **Subajuste** · **Regressão** · **Classificação** · **Agrupamento (clustering)** · **Erro e resíduo**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Por que avaliar e problemas de ajuste | ▪▪ |
| Tipos de modelo, erro e resíduo | ▪▪ |
| Conclusão da análise de resíduos | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Avaliar um modelo** | Analisar o desempenho das previsões que o modelo produz e verificar se elas são confiáveis para o problema que se está tentando resolver. |
| **Acurácia** | A proporção de avaliações corretas que o modelo teve. |
| **Superajuste (overfitting)** | Acontece quando o modelo aprende demais com os dados de treino e acaba capturando também o ruído presente neles. |
| **Subajuste** | Ocorre quando o modelo é simples demais e não consegue capturar os padrões existentes nos dados. |
| **Regressão** | Tipo de problema em que o objetivo é prever valores numéricos contínuos. |
| **Classificação** | Tipo de problema em que o objetivo é prever categorias ou classes. |
| **Agrupamento (clustering)** | Pertence ao aprendizado não supervisionado, sem rótulos previamente definidos. O objetivo é identificar estruturas ou padrões naturais dos dados, agrupando as observações semelhantes entre si. |
| **Erro** | Em teoria, a diferença entre o valor observado e o valor previsto. O erro verdadeiro não é diretamente observável, porque o modelo é apenas uma aproximação do processo que gera os dados. |
| **Resíduo** | Diferença entre o valor observado e o valor previsto pelo modelo: y - ŷ. |

## Pegadinhas

- Erro não é resíduo: o erro verdadeiro é teórico e não pode ser observado diretamente; o resíduo é o que de fato se calcula.
- O resíduo é observado menos previsto (y - ŷ), não previsto menos observado; y é o valor observado e ŷ é o previsto.
- Superajuste é aprender demais com o treino, inclusive o ruído; subajuste é o modelo ser simples demais e não capturar os padrões.
- Ir muito bem no treino não prova que o modelo é bom: no superajuste, ele vai bem no treino e mal nos dados novos.
- Acurácia maior não significa modelo melhor: um modelo com acurácia menor pode se sair melhor nas outras métricas.
- Classificação retorna uma classe, não um número contínuo; quem prevê valor contínuo é a regressão.

## Teste-se

> [!question]- Qual é a diferença entre erro e resíduo?
> O erro verdadeiro é teórico e não é diretamente observável, porque o modelo é apenas uma aproximação do processo que gera os dados. O resíduo é o que se calcula na prática: y - ŷ.

> [!question]- Como se comportam os resíduos de um modelo bem especificado?
> Distribuem-se aleatoriamente em torno de zero, não apresentam padrões e têm variância aproximadamente constante.

> [!question]- Por que um modelo com superajuste vai mal em dados novos?
> Porque aprendeu demais com os dados de treino, capturando também o ruído. Diante de novas informações, não consegue generalizar.

> [!question]- O que se avalia em cada um dos três tipos de modelo?
> Na regressão, a diferença entre o valor observado e o previsto. Na classificação, a quantidade de acertos e os tipos de erro. No agrupamento, a coesão dentro dos grupos e a separação entre eles.

> [!question]- Por que o agrupamento é avaliado de forma diferente dos outros dois tipos?
> Porque pertence ao aprendizado não supervisionado: não há rótulos previamente definidos nem uma resposta conhecida para comparar.

> [!question]- Dois modelos têm 98% de acurácia. Como decidir qual é o melhor?
> A acurácia sozinha não basta nesse caso. É preciso considerar outras métricas adequadas àquele tipo de problema.

## Conteúdo

### Por que avaliar modelos

A **avaliação de modelos** é a etapa que mostra se o que foi construído realmente funciona. De nada adianta saber implementar um modelo sem conhecer a forma mais adequada de avaliá-lo. Essa forma não é única: ela sempre depende de vários fatores, a começar pelo tipo de modelo.

Quando começamos a trabalhar com Machine Learning, é normal focar muito no processo de treinamento: escolher o algoritmo, ajustar os dados e gerar previsões. Em ciência de dados, porém, treinar um modelo é apenas uma parte do trabalho. A pergunta que realmente importa é se o modelo construído é, de fato, bom ou não.

> [!definicao] Avaliar um modelo
> Analisar o desempenho das previsões que o modelo produz e verificar se elas são confiáveis para o problema que se está tentando resolver.

### Comparar modelos com critérios objetivos

Muitas vezes temos vários modelos diferentes para o mesmo problema. Por isso, precisamos de critérios objetivos para compará-los.

Um desses critérios é a **acurácia**, a proporção de avaliações corretas que o modelo teve. Mas ela nem sempre basta para decidir. Imagine dois modelos, ambos com 98% de acurácia: como saber qual é o melhor?

É nesse ponto que se destaca quem tem um aprendizado mais profundo, pois é preciso saber quais outras métricas considerar para aquele tipo de problema. Às vezes, um modelo tem acurácia menor, mas se sai melhor nas outras métricas. Por isso, é importante conhecer em baixo nível como avaliar esses modelos.

### Identificar problemas de ajuste

Além de comparar modelos, a avaliação ajuda a identificar problemas de ajuste, que podem ocorrer em dois sentidos opostos.

O primeiro é o **superajuste** (*overfitting*), que acontece quando o modelo aprende demais com os dados de treino e acaba capturando também o ruído presente neles. Nesse caso, ele funciona muito bem no treino, mas tem desempenho ruim nos dados de teste, isto é, nos dados novos. O modelo se ajusta tão bem à parcela de dados que recebeu que, diante de novas informações, não consegue generalizar.

> [!exemplo] A analogia de decorar para a prova
> O mesmo acontece com nós, humanos. Às vezes, ao estudar para uma prova, decoramos todo o conteúdo. Quando surgem novas informações, com alguns critérios diferentes, já não conseguimos desenvolver a resposta, porque memorizamos o conteúdo em vez de aprender de fato o padrão.

O segundo é o **subajuste**, que ocorre quando o modelo é simples demais e não consegue capturar os padrões existentes nos dados.

| Problema | O que acontece | Consequência |
|---|---|---|
| Superajuste (*overfitting*) | O modelo aprende demais com os dados de treino, inclusive o ruído | Vai muito bem no treino, mas mal nos dados novos, pois não generaliza |
| Subajuste | O modelo é simples demais | Não captura os padrões existentes nos dados |

Por isso, ao longo da aula, serão estudadas diferentes métricas que ajudam a medir o erro do modelo.

### Os três grandes tipos de problema

As métricas de avaliação serão discutidas em três grandes tipos de problema que aparecem com frequência em ciência de dados. Cada um possui objetivos diferentes e, por consequência, formas diferentes de avaliar o desempenho.

O primeiro tipo é o de **regressão**, no qual queremos prever valores numéricos contínuos.

Nos problemas de **regressão**, o objetivo é prever valores numéricos contínuos. Um exemplo clássico é prever o valor de uma casa. Outros são estimar a demanda futura de um produto ou a temperatura de amanhã.

### Os três tipos de modelo

Além da regressão, há os modelos de classificação e os de agrupamento. Distinguir os três importa porque, além de serem diferentes entre si, eles são avaliados com métricas diferentes.

#### Classificação

Na **classificação**, o objetivo é prever categorias ou classes. Ao contrário da regressão, o modelo não retorna um número contínuo, mas sim uma classe. Por exemplo:

- dizer se um sistema tem fraude ou não tem;
- dizer se uma pessoa foi aprovada ou reprovada.

Por isso, avaliar um modelo de classificação envolve analisar quantas classificações foram feitas corretamente e quais tipos de erro estão ocorrendo.

#### Agrupamento

O **agrupamento**, ou *clustering*, pertence a um campo chamado **aprendizado não supervisionado**. Nesse caso, não existem rótulos previamente definidos. O objetivo do modelo é identificar estruturas ou padrões naturais dos dados, agrupando as observações semelhantes entre si.

Como não há uma resposta conhecida, diferentemente dos dois tipos anteriores, a avaliação envolve analisar propriedades como:

- a coesão dentro dos grupos;
- a separação entre grupos diferentes.

#### Comparação entre os três

| Tipo | O que faz | Exemplo | O que se avalia |
|---|---|---|---|
| Regressão | Prevê valores contínuos | Prever o valor de uma casa com base no lugar onde ela vai ser construída | A diferença entre o valor observado e o previsto |
| Classificação | Prevê categorias | Dizer se é gato ou cachorro, ou se um e-mail é spam ou não | Quantidade de acertos e tipos de erro |
| Agrupamento | Descobre padrões nos dados | Agrupar clientes de um site com comportamento similar | Coesão dentro dos grupos e separação entre eles |

> [!exemplo] Agrupando clientes de um site
> O modelo reúne clientes que têm comportamentos similares. Um grupo pode ser o dos clientes que tendem a comprar mais na segunda-feira; outro, o dos que tendem a comprar mais no final de semana.

### Erro e resíduo

Antes de discutir as métricas de avaliação, é importante entender dois conceitos diferentes, de natureza mais matemática: o erro e o resíduo.

Sempre que o modelo faz uma previsão, podemos comparar dois valores:

- o **valor observado** nos dados, representado por $y$;
- o **valor previsto** pelo modelo, representado por $\hat{y}$ (lê-se "y chapéu").

Em teoria, essa diferença é chamada de **erro**. O erro verdadeiro, porém, não é diretamente observável, porque o modelo é apenas uma aproximação do processo que gera os dados. Na prática, o que conseguimos calcular é o **resíduo**.

> [!definicao] Resíduo
> Diferença entre o valor observado e o valor previsto pelo modelo:
> $$y - \hat{y}$$

> [!atenção] Não confunda erro com resíduo
> O erro verdadeiro é teórico e não pode ser observado diretamente. O resíduo é o que de fato se calcula, a partir do valor observado e do valor previsto.

### Análise de resíduos

A **análise de resíduos** é fundamental para avaliar o ajuste do modelo. Quando o modelo está bem especificado, espera-se que os resíduos:

- estejam distribuídos aleatoriamente em torno de zero;
- não apresentem padrões;
- tenham variância aproximadamente constante.

Quando os resíduos se distribuem aleatoriamente em torno de zero, sem padrões e com variância aproximadamente constante, isso indica que o modelo está capturando de forma adequada a relação entre os dados.

Essa parte pode parecer um pouco mais difícil à primeira vista, mas na verdade é simples, e o aprendizado vem na prática, com os diferentes modelos.
