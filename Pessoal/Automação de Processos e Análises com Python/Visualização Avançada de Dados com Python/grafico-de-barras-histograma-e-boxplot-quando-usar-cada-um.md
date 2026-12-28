---
titulo: "Gráfico de barras, histograma e boxplot: quando usar cada um"
tags: [python, dados, visualizacao-de-dados, conceitos, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 4
conceitos: [Gráfico de barras, Histograma, Boxplot, Dashboard, Agregação de dados, Distribuição de uma variável numérica, Comparação entre categorias, Valores extremos]
---

# Gráfico de barras, histograma e boxplot: quando usar cada um

> [!resumo] Do que se trata
> A aula mostra como ler um gráfico de barras com as gorjetas por dia da semana e por que ele compara categorias com mais clareza do que o gráfico de dispersão. Em seguida, apresenta um dashboard com dois gráficos: um histograma da distribuição da conta total e um boxplot das gorjetas por dia. Por fim, compara os três gráficos e indica em que situação usar cada um.

## Para lembrar

- **O gráfico de barras serve para comparar grupos ou categorias: a altura de cada barra mostra o valor associado àquela categoria.**
- **O gráfico de barras funciona melhor com dados já agregados: some ou calcule a média por categoria antes de plotar.**
- **O histograma parece um gráfico de barras, mas mostra a distribuição de uma variável numérica: cada barra indica quantas vezes um intervalo de valores aparece.**
- **No boxplot, a caixa mostra onde está a maior parte dos dados e os pontos fora dela representam os valores extremos.**
- **Para comparar distribuições entre grupos, usa-se o boxplot; para comparar valores entre categorias, o gráfico de barras.**

## O que esta nota responde

- Qual é a diferença entre um histograma e um gráfico de barras?
- Como eu leio um boxplot e o que significam os pontos fora da caixa?
- Quando devo usar gráfico de barras, histograma ou boxplot?

## Conceitos

**Gráfico de barras** · **Histograma** · **Boxplot** · **Dashboard** · **Agregação de dados** · **Distribuição de uma variável numérica** · **Comparação entre categorias** · **Valores extremos**

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Gráfico de barras** | Serve para comparar grupos ou categorias. Cada barra representa uma categoria, e a altura mostra o valor associado a ela. |
| **Histograma** | Gráfico usado para entender a distribuição de uma variável numérica. Cada barra mostra quantas vezes um intervalo de valores aparece. |
| **Boxplot** | Gráfico utilizado para comparar distribuições entre categorias. A caixa mostra onde está a maior parte dos dados, e os pontos fora dela representam os valores extremos. |

## Pegadinhas

- O histograma parece um gráfico de barras, mas não é: no de barras, cada barra é uma categoria; no histograma, cada barra mostra quantas vezes um intervalo de valores aparece.
- Barras e boxplot trabalham com categorias, mas o de barras compara o valor de cada grupo, enquanto o boxplot compara a distribuição dentro de cada grupo.
- Histograma e boxplot mostram distribuição, mas o histograma mostra a de uma variável numérica, enquanto o boxplot compara distribuições entre grupos.
- No histograma, o eixo vertical é a quantidade de ocorrências, não o valor da conta; os valores das contas ficam no eixo horizontal.
- No boxplot, a caixa não mostra todos os dados: mostra onde está a maior parte deles, e os pontos fora dela são os valores extremos.

## Teste-se

> [!question]- Quando usar um gráfico de barras?
> Quando o objetivo é comparar grupos ou categorias, como o valor das gorjetas por dia da semana.

> [!question]- O que fazer com os dados antes de plotar um gráfico de barras?
> O ideal é agregá-los, somando ou calculando a média por categoria. Assim, cada barra representa um valor mais consolidado.

> [!question]- O que cada barra de um histograma mostra?
> Mostra quantas vezes um intervalo de valores aparece.

> [!question]- O que o histograma da conta total revelou no exemplo?
> Que a maioria das contas está concentrada nos valores mais baixos.

> [!question]- No boxplot, o que representam a caixa e os pontos fora dela?
> A caixa mostra onde está a maior parte dos dados. Os pontos fora dela representam os valores extremos.

> [!question]- Por que o gráfico de dispersão deixava dúvida sobre o sábado?
> Porque o sábado parecia ter a maior concentração de gorjetas, mas também apareciam gorjetas baixas nesse mesmo dia. O gráfico de barras tira a dúvida ao comparar diretamente o quanto foi registrado em cada dia.

## Conteúdo

### Gráfico de barras: gorjetas por dia

O **gráfico de barras** serve para comparar grupos ou categorias. Um exemplo um pouco mais simples do que o anterior, que era um gráfico de dispersão, é o gráfico de gorjetas por dia.

Ele se lê assim:

- **Eixo horizontal:** as categorias, que são os dias da semana: domingo (*Sunday*), sábado (*Saturday*), quinta (*Thursday*) e sexta (*Friday*).
- **Eixo vertical:** o valor das gorjetas, na escala 0, 2, 4, 6, 8 e 10.
- **Barras:** cada barra representa um dia da semana, e a altura mostra o valor associado àquele dia.

#### O que ele esclarece em relação à dispersão

No gráfico de dispersão, o sábado parecia ter a maior concentração de gorjetas, mas também apareciam gorjetas baixas nesse mesmo dia, nos pontos vermelhos mais abaixo. Isso deixava a leitura em dúvida.

No gráfico de barras, a dúvida desaparece, porque ele compara diretamente o quanto de gorjeta foi registrado em cada dia. Com ele, conseguimos responder a perguntas como:

- Qual categoria tem o maior valor?
- Qual dia teve mais gorjetas?

> [!atenção] Agregue os dados antes de plotar
> O gráfico de barras funciona melhor quando os dados já estão agregados. O ideal é somar ou calcular a média das gorjetas por dia antes de plotar, para que cada barra represente, de fato, um valor mais consolidado.

### Dashboard: dois gráficos com objetivos diferentes

Dá para ir além e utilizar um dashboard. Neste exemplo, ele reúne dois gráficos diferentes, cada um com o seu objetivo: à esquerda, um histograma; à direita, um boxplot.

#### Histograma: a distribuição da conta total

O gráfico da esquerda parece um gráfico de barras, mas não é: trata-se de um histograma.

> [!definicao] Histograma
> Gráfico usado para entender a distribuição de uma variável numérica. Cada barra mostra quantas vezes um intervalo de valores aparece.

Neste caso, ele mostra a distribuição da conta total:

- **Eixo horizontal:** os valores das contas.
- **Eixo vertical:** a quantidade de ocorrências.

Isso ajuda a entender como os dados estão distribuídos e, por exemplo, quais valores são mais comuns. Aqui, a maioria das contas está concentrada nos valores mais baixos.

#### Boxplot: as gorjetas por dia da semana

Já o gráfico da direita é um boxplot, que mostra a distribuição das gorjetas por dia da semana. O professor o considera mais difícil de entender, por isso vale olhá-lo com calma.

> [!definicao] Boxplot
> Gráfico utilizado para comparar distribuições entre categorias. A caixa mostra onde está a maior parte dos dados, e os pontos fora dela representam os valores extremos.

No exemplo, cada caixa representa um dia. Assim, conseguimos ver como as gorjetas variam em cada dia e identificar as diferenças entre os valores fora do padrão.

### Quando usar cada gráfico

Os três gráficos respondem a necessidades diferentes:

| Gráfico | Quando usar | No exemplo |
|---|---|---|
| Barras | Comparar grupos ou categorias | Valor das gorjetas por dia |
| Histograma | Entender a distribuição de uma variável numérica | Distribuição da conta total |
| Boxplot | Comparar distribuições entre grupos | Distribuição das gorjetas por dia da semana |
