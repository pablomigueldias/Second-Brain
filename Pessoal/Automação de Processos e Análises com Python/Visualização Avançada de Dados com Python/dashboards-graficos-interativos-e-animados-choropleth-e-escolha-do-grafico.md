---
titulo: "Dashboards, gráficos interativos e animados, choropleth e escolha do gráfico"
tags: [visualizacao-de-dados, python, dados, plotly, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 11
conceitos: [Dashboard, Gráfico interativo, Gráfico animado, Storytelling com dados, Mapa de calor geográfico (choropleth), Gráficos lado a lado, Exploração de dados, Escolha do gráfico]
---

# Dashboards, gráficos interativos e animados, choropleth e escolha do gráfico

> [!resumo] Do que se trata
> A aula mostra como reunir vários gráficos em um dashboard simples e como ler um gráfico interativo e animado que relaciona PIB per capita, expectativa de vida, população e continente ao longo dos anos. Em seguida, liga esses gráficos ao storytelling e apresenta o mapa de calor geográfico (choropleth), os gráficos lado a lado para comparar almoço e jantar e um gráfico interativo com separação por gênero. Por fim, trata da escolha do gráfico mais apropriado para cada problema e da atualização constante na área.

## Para lembrar

- **Um dashboard junta diferentes visões dos dados em um único lugar e é uma boa opção quando é preciso analisar várias métricas ao mesmo tempo.**
- **No gráfico de bolhas animado, cada ponto é um país: o eixo horizontal é o PIB per capita, o vertical é a expectativa de vida, o tamanho é a população e a cor é o continente.**
- **Países com maior PIB tendem a ter maior expectativa de vida, o que indica uma relação entre riqueza e qualidade de vida.**
- **O choropleth (mapa de calor geográfico) analisa dados por localização e revela rapidamente padrões geográficos entre regiões do mundo.**
- **Não existe gráfico certo, existe o gráfico mais apropriado para o problema em que se está trabalhando.**

## O que esta nota responde

- Quando vale a pena usar um dashboard em vez de olhar um gráfico de cada vez?
- Como eu leio um gráfico de bolhas animado com PIB per capita, expectativa de vida e população?
- Para que serve um mapa choropleth e como interpretar as cores dele?

## Conceitos

**Dashboard** · **Gráfico interativo** · **Gráfico animado** · **Storytelling com dados** · **Mapa de calor geográfico (choropleth)** · **Gráficos lado a lado** · **Exploração de dados** · **Escolha do gráfico**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Dashboards e gráfico interativo animado | ▪▪ |
| Choropleth, comparação lado a lado, gênero | ▪▪ |
| Exploração, escolha do gráfico e atualização | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Dashboard** | Junta diferentes visões dos dados em um único lugar, permitindo analisar padrões, comparar os dados e tirar conclusões de forma mais completa do que olhando um gráfico de cada vez. |
| **Mapa de calor geográfico (choropleth)** | Mapa em que cada país é colorido de acordo com um valor. As cores representam a intensidade desse valor. |

## Pegadinhas

- No choropleth da aula, tom mais claro indica MAIOR expectativa de vida e tom mais escuro indica MENOR, não o contrário
- No gráfico de bolhas, o tamanho representa a população e a cor representa o continente; o PIB per capita está no eixo horizontal, não no tamanho da bolha
- Cada ponto representa um país no gráfico animado, mas representa uma mesa nos gráficos de almoço e jantar e no gráfico por gênero
- Não existe gráfico certo; existe o gráfico mais apropriado para o problema em que você está trabalhando
- O gráfico animado não mostra só o estado atual dos dados, mostra também como eles mudam ao longo do tempo
- Os vermelhos predominam na segunda e no sábado, mas isso não indica uma relação muito forte entre gênero e dia da semana no conjunto dos dados

## Teste-se

> [!question]- Quando o dashboard é uma boa opção?
> Quando é preciso analisar várias métricas gráficas ao mesmo tempo. Ele facilita a tomada de decisão porque os gráficos são vistos juntos.

> [!question]- No gráfico animado de países, o que representam os eixos, o tamanho e a cor da bolha?
> O eixo horizontal é o PIB per capita e o vertical é a expectativa de vida. O tamanho da bolha é a população e a cor é o continente.

> [!question]- Que tendência o gráfico de PIB e expectativa de vida revela?
> Países com maior PIB tendem a ter maior expectativa de vida. A aula conclui que há uma relação entre riqueza e qualidade de vida.

> [!question]- Qual é a principal vantagem do choropleth?
> Mostrar padrões geográficos. No exemplo, identifica-se rapidamente quais regiões do mundo têm maior e menor expectativa de vida.

> [!question]- O que a comparação lado a lado entre almoço e jantar mostra?
> O jantar tem muito mais pontos e valores maiores, indicando maior movimento e contas mais altas. Os maiores valores de gorjeta também aparecem no jantar.

> [!question]- Por que gráficos mais completos são importantes na exploração de dados?
> Porque ajudam a identificar padrões mais complexos, que não aparecem nos gráficos mais simples. Isso não descarta a importância dos gráficos simples.

## Conteúdo

### Dashboards simples: vários gráficos em um só lugar

Um **dashboard** junta diferentes visões dos dados em um único lugar. Com ele, conseguimos analisar padrões, comparar os dados e tirar conclusões de uma forma mais completa do que olhando um gráfico de cada vez.

O exemplo da aula é um dashboard simples, com quatro gráficos diferentes sobre contas, gorjetas e clientes:

| Gráfico | O que mostra | Para que serve |
|---|---|---|
| 1º | Distribuição das contas | Entender quais valores são mais comuns |
| 2º | Gorjetas por dia, em boxplot | Comparar como as gorjetas variam entre os dias |
| 3º | Relação entre conta e gorjeta | Identificar se existe uma relação entre essas duas variáveis |
| 4º | Relação de clientes por dia | Comparar o movimento de cada dia da semana |

Esse tipo de visualização é muito utilizado em empresas, porque facilita a tomada de decisão: olhamos os quatro gráficos juntos e já analisamos o que está acontecendo.

Por isso, sempre que for preciso analisar várias métricas gráficas ao mesmo tempo, o dashboard é uma boa opção.

### Gráfico avançado: interativo e animado

Além do dashboard, é possível ir mais longe com um gráfico mais avançado, que é ao mesmo tempo **interativo** e **animado**. Ele é usado quando queremos analisar várias variáveis ao mesmo tempo e também observar a evolução delas ao longo do tempo.

#### Como ler o gráfico

No exemplo da aula, cada ponto representa um país, e cada elemento visual carrega uma informação:

| Elemento do gráfico | O que representa |
|---|---|
| Eixo horizontal | PIB per capita |
| Eixo vertical | Expectativa de vida |
| Cada ponto (bolha) | Um país |
| Tamanho da bolha | População |
| Cor da bolha | Continente: Ásia, Europa, África, América ou Oceania |

Tudo isso é definido dentro do próprio gráfico.

#### A animação

A principal diferença em relação aos outros gráficos é a animação. Na parte de baixo há um controle que pode ser usado de duas formas:

- movimentando o próprio controle para percorrer o tempo;
- acionando o play, que faz o gráfico se mover sozinho.

Com isso, vemos a evolução ao longo do tempo, ou seja, como os países mudam ao longo dos anos.

#### A interatividade

Aqui também é possível dar zoom, maior ou menor, para enxergar melhor uma região do gráfico. Além disso, podemos inverter a ordem em que queremos enxergar os dados.

#### O que o gráfico permite concluir

> [!exemplo] Riqueza e qualidade de vida
> O gráfico revela uma tendência: países com maior PIB tendem a ter maior expectativa de vida.
> Podemos concluir, dessa forma, que há uma relação entre riqueza e qualidade de vida.

Outro ponto que aparece é a diferença entre continentes: alguns grupos ficam mais concentrados em regiões específicas do gráfico.

Acompanhando a animação por continente, vemos as Américas avançando ao longo do tempo. Já a Europa se mantém mais quieta, enquanto a Ásia é a que mais chama atenção.

### Relação com o storytelling

Esse tipo de gráfico também é bem útil na hora de montar o **storytelling**, porque não mostra só o estado atual dos dados.

Esse tipo de gráfico animado mostra não só o estado atual, mas também como os dados mudam, e isso torna a análise mais rica e fácil de entender.

### Mapa de calor geográfico (choropleth)

O **mapa de calor geográfico**, também chamado de **choropleth**, serve para analisar dados por localização, comparando países, regiões ou outras informações.

> [!definicao] Mapa de calor geográfico (choropleth)
> Mapa em que cada país é colorido de acordo com um valor. As cores representam a intensidade desse valor.

No exemplo da aula, o valor representado é a expectativa de vida. A leitura das cores funciona assim:

| Tom da cor | O que indica |
|---|---|
| Mais claro | Maior expectativa de vida |
| Mais escuro | Menor expectativa de vida |

Ao lado do mapa há uma barra, que funciona como legenda: ela mostra a escala e ajuda a interpretar os valores.

O gráfico também é interativo e animado. É possível dar zoom, passar por cima dos países para ver as informações e usar o controle na parte de baixo para dar o play ao longo dos anos. Assim, dá para ver como a expectativa de vida muda com o tempo em diferentes países.

> [!exemplo] O Brasil no mapa
> Ao dar o play e observar o Brasil, a cor do país vai clareando ao longo dos anos, o que indica melhora na expectativa de vida. Depois há uma pequena piora, mas o país continua bem.

A principal vantagem desse tipo de gráfico é mostrar **padrões geográficos**: rapidamente se identifica quais regiões do mundo têm maior e menor expectativa de vida. Regiões mais desenvolvidas, por exemplo, tendem a ter cores mais claras, enquanto regiões com mais dificuldades aparecem mais escuras.

### Gráficos lado a lado: comparando cenários

Outra possibilidade, mais completa para a análise, é colocar dois gráficos lado a lado. Esse formato é interessante para comparar múltiplos cenários ao mesmo tempo.

No exemplo, um gráfico representa o jantar e o outro representa o almoço. A leitura dos dois é a mesma:

- o eixo horizontal mostra o valor da conta;
- o eixo vertical mostra o valor da gorjeta;
- cada ponto representa uma mesa.

Com os dois cenários lado a lado, a diferença fica evidente. O jantar tem muito mais pontos e também valores maiores, o que indica que o maior movimento e as contas mais altas acontecem nesse período. Os maiores valores de gorjeta também aparecem no jantar, onde são mais evidentes do que no almoço.

### Gráfico interativo com mais detalhes

O último gráfico da conversa sobre storytelling é um gráfico interativo com mais detalhes, que se movimenta bastante.

Nele, cada ponto também representa uma mesa, mas as cores acrescentam uma informação: a separação por gênero, feminino e masculino.

Com isso, é possível observar como os grupos se distribuem pelos dias da semana. Há maior concentração de pontos vermelhos na segunda e também no sábado, já na quinta parece haver mais mulheres.

Na sexta, a divisão entre homens e mulheres parece equilibrada. Por isso, não se vê uma relação muito forte entre gênero e dia da semana no conjunto dos dados: a predominância dos vermelhos aparece especialmente na segunda e também no sábado.

Este é mais um tipo de gráfico muito importante na **exploração de dados**, porque ajuda a identificar padrões mais complexos, que não aparecem nos gráficos mais simples. Isso não descarta a importância dos gráficos simples, mas os mais completos permitem obter insights adicionais.

### Como escolher o gráfico

Os gráficos vistos até aqui não são os únicos que existem: há outros tipos, e vale conhecê-los.

> [!atenção] Não existe gráfico certo
> Existe o gráfico mais apropriado para o problema em que você está trabalhando.

Por isso, vale pesquisar na internet e estudar por fora quais tipos de gráficos existem e quais são interessantes para o seu tipo de problema.

### Atualização constante na área

O que foi visto na aula é uma base. No mundo da análise de dados, a cada dia surgem recursos novos, interessantes e mais modernos para aplicar.

Com certeza sai na frente no mercado de trabalho o profissional que:

- se atualiza e estuda mais;
- procura novas tecnologias;
- busca novas formas de apresentar os dados;
- comunica e fala muito bem.
