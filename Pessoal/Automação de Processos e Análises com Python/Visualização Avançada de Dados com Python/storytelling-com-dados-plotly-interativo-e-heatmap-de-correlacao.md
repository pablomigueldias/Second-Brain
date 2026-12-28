---
titulo: "Storytelling com Dados, Plotly Interativo e Heatmap de Correlação"
tags: [visualizacao-de-dados, python, dados, caso-pratico, storytelling, plotly]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 10
conceitos: [Storytelling com Dados, "Fluxo contexto, padrões e explicação", Boxplot, Mediana e outliers, Gráfico de dispersão interativo, Plotly, Gráfico estático x interativo, Heatmap de correlação]
---

# Storytelling com Dados, Plotly Interativo e Heatmap de Correlação

> [!resumo] Do que se trata
> A aula ensina a comunicar análises com Storytelling com Dados, seguindo o fluxo contexto, padrões e explicação, aplicado a um boxplot de gorjetas por dia da semana. Em seguida, apresenta o gráfico de dispersão interativo com Plotly, suas vantagens e os critérios para escolher entre gráfico estático e interativo. Por fim, mostra como ler um heatmap de correlação, interpretando cores, valores e a diagonal, e quando utilizá-lo.

## Para lembrar

- **O storytelling com dados segue sempre a mesma sequência: contexto (o que está sendo analisado), padrões (o que os gráficos mostram) e explicação (o que aquilo significa).**
- **No boxplot, a linha no meio da caixa é a mediana e os pontos fora da caixa são os valores extremos, chamados de outliers.**
- **Gráfico estático funciona bem em relatórios; gráfico interativo serve para explorar dados e para apresentações mais dinâmicas.**
- **No heatmap de correlação, quanto mais próximo de 1 o valor, mais forte é a correlação; cores mais quentes indicam correlação forte e cores mais frias, correlação fraca.**
- **A diagonal do heatmap de correlação é sempre 1, porque nela cada variável é comparada com ela mesma.**

## O que esta nota responde

- Como estruturar uma história com dados a partir de um gráfico?
- Quando vale a pena usar um gráfico interativo com Plotly em vez de um estático?
- Como interpretar os valores, as cores e a diagonal de um heatmap de correlação?

## Conceitos

**Storytelling com Dados** · **Fluxo contexto, padrões e explicação** · **Boxplot** · **Mediana e outliers** · **Gráfico de dispersão interativo** · **Plotly** · **Gráfico estático x interativo** · **Heatmap de correlação**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Storytelling com dados aplicado ao boxplot | ▪▪ |
| Dispersão interativa no Plotly e heatmap | ▪▪ |
| Leitura e uso do heatmap | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Storytelling com Dados** | Contar uma história usando os dados: explicar o que está acontecendo com eles e por que aquilo é importante. |
| **Heatmap de correlação** | Gráfico que mostra a relação entre as variáveis numéricas. Cada célula representa o nível de correlação entre as variáveis. |
| **Mediana (no boxplot)** | Linha no meio da caixa: o valor central entre as gorjetas. |
| **Outliers** | Os valores mais extremos, que aparecem como pontos fora da caixa. |

## Pegadinhas

- O objetivo da análise não é só calcular números ou gerar gráficos bonitos, é comunicar um insight ou uma decisão.
- Padrão é o que os gráficos mostram; explicação é o que aquilo significa.
- No boxplot, o sábado se destaca pela variação maior e pelos valores extremos, não pela mediana, que não muda muito entre os dias.
- No gráfico do Plotly, a cor do ponto indica o dia da semana; o tamanho indica a quantidade de pessoas, não o valor da conta nem da gorjeta.
- Gráfico estático funciona bem em relatórios; o interativo, em exploração dos dados e apresentações mais dinâmicas.
- A correlação mais forte com a gorjeta é a de total_bill (0,68), não a de size (0,49).

## Teste-se

> [!question]- Quais são as três etapas do fluxo do storytelling, em ordem?
> Contexto (o que está sendo analisado), padrões (o que os gráficos mostram) e explicação (o que aquilo significa).

> [!question]- Que história o boxplot das gorjetas por dia conta?
> As gorjetas são relativamente estáveis ao longo da semana, mas em alguns dias, como o sábado, há maior variação e aparecem valores mais altos.

> [!question]- O que representam a cor e o tamanho dos pontos no gráfico de dispersão do Plotly?
> A cor representa o dia da semana, descrito na legenda. O tamanho representa a quantidade de pessoas.

> [!question]- Quando usar gráfico interativo em vez de estático?
> Quando se quer explorar os dados de forma mais profunda ou permitir que a pessoa interaja em uma apresentação. O estático funciona bem em relatórios, e a escolha depende do contexto.

> [!question]- Quais são as correlações de total_bill e de size com tip, e o que indicam?
> total_bill e tip têm 0,68, relação de moderada a forte: contas maiores tendem a ter gorjetas maiores. size e tip têm 0,49, relação mais fraca.

> [!question]- Quando o heatmap é uma boa alternativa?
> Quando se quer uma visão geral das correlações entre variáveis numéricas, analisando várias ao mesmo tempo. Ele ajuda a identificar rapidamente quais estão mais relacionadas.

## Conteúdo

### Storytelling com Dados

Depois de analisar os dados, é preciso comunicar o que foi encontrado. É para isso que serve o **Storytelling com Dados**.

> [!definicao] Storytelling com Dados
> Significa contar uma história usando os dados: explicar o que está acontecendo com eles e por que aquilo é importante.

A ideia é simples, mas não se resume a mostrar o gráfico por mostrar, nem a escolher o mais complexo, o mais sofisticado ou o mais bonito.

Quando fazemos uma análise, o objetivo não é só calcular números ou gerar gráficos bonitos. O objetivo é comunicar um insight, uma decisão, aquilo que conseguimos encontrar, ou seja, algo relevante que foi descoberto.

O assunto é muito difundido, e uma busca na internet traz bastante material sobre ele.

### O fluxo do storytelling

O storytelling segue sempre a mesma sequência: primeiro contextualizamos, depois mostramos os dados e, por fim, explicamos o que aquilo quer dizer.

```mermaid
flowchart LR
    A["Contexto: o que está sendo analisado"] --> B["Padrões: o que os gráficos mostram"]
    B --> C["Explicação: o que aquilo significa"]
```

Tomando como exemplo a análise de gorjetas em um restaurante, cada etapa fica assim:

- **Contexto:** explicamos o que está sendo analisado. No caso, as gorjetas em um restaurante.
- **Padrões:** destacamos os padrões, e é aqui que entram os gráficos. Mostramos, por exemplo, que contas maiores tendem a gerar gorjetas maiores, ou que certos dias têm valores diferentes.
- **Explicação:** interpretamos o resultado e explicamos o que ele significa. Por exemplo, os finais de semana podem ter mais movimento, ou os clientes podem gastar mais em determinados dias, como aos sábados.

É esse fluxo que transforma a análise em algo realmente útil para a tomada de decisão, seja na indústria, seja na academia.

### Aplicando o storytelling a um boxplot

Para ver o fluxo na prática, vamos aplicá-lo ao último gráfico estudado, o boxplot das gorjetas por dia da semana.

#### Contexto

Estamos analisando como as gorjetas se comportam ao longo da semana. O gráfico é um **boxplot**, em que cada caixa representa um dia da semana. Para interpretá-lo, é preciso saber o que cada elemento mostra:

| Elemento do gráfico | O que representa |
|---|---|
| Caixa | Um dia da semana; mostra onde está a maior parte dos dados |
| Linha no meio da caixa | A **mediana**, ou seja, o valor central entre as gorjetas |
| Pontos fora da caixa | Os valores mais extremos, também chamados de **outliers** |

#### Padrão

Os valores de gorjeta são relativamente parecidos entre os dias, mas o sábado tem uma variação maior e alguns valores bem altos, que são os pontos visíveis fora das caixas. Isso indica que, em alguns casos, as gorjetas nesse dia podem ser maiores.

Também dá para notar que a mediana não muda muito entre os dias. Ou seja, o comportamento geral das gorjetas é parecido ao longo da semana.

#### Explicação

O valor típico da gorjeta é parecido durante a semana. Já em dias como o sábado, em que pode haver mais movimento ou contas maiores, aparecem valores mais altos.

> [!exemplo] A história contada pelo boxplot
> As gorjetas são relativamente estáveis ao longo da semana, mas em alguns dias, como o sábado, aparecem valores mais altos.

As gorjetas são relativamente estáveis ao longo da semana, mas alguns dias apresentam maior variação e picos mais altos. Essa é a história que o gráfico conta. E, na hora de contar histórias e apresentar dados, sempre dá para se divertir um pouco mais e recorrer a gráficos ainda mais complexos.

### Gráfico de dispersão interativo com Plotly

O próximo gráfico usa o mesmo dataset dos anteriores, mas agora em uma **visualização interativa**, feita com o `Plotly`.

Ele continua sendo um gráfico de dispersão, com a mesma leitura já vista:

- no eixo horizontal está a conta;
- no eixo vertical está a gorjeta;
- cada ponto representa uma observação.

A diferença, e o motivo de voltar a esse tipo de gráfico, é a interatividade. Ao passar o mouse sobre um ponto, vemos o registro correspondente com os valores exatos.

> [!exemplo] O que aparece ao passar o mouse sobre um ponto
> Um dos registros mostra uma sexta-feira em que a gorjeta foi de 1,58, com duas pessoas na mesa, sexo masculino, no momento do almoço (`lunch`).

#### Mais informação no mesmo gráfico

Além da posição dos pontos, outros dois elementos visuais carregam significado:

| Elemento visual | O que representa |
|---|---|
| Eixo horizontal | Valor da conta |
| Eixo vertical | Valor da gorjeta |
| Cor do ponto | Dia da semana, descrito na legenda |
| Tamanho do ponto | Quantidade de pessoas |

Por isso há bolinhas maiores e menores: um dos pontos grandes corresponde a seis pessoas, enquanto um dos menores corresponde a duas. Assim, o mesmo gráfico passa a reunir mais informação.

#### Vantagens da interatividade

Com esse gráfico, conseguimos:

- dar zoom para enxergar melhor as informações;
- filtrar os dados;
- explorar padrões de forma mais dinâmica, sem precisar criar gráficos diferentes.

#### Quando usar gráfico estático ou interativo

O gráfico interativo é utilizado quando queremos explorar os dados de forma mais profunda ou quando apresentamos algo a alguém e queremos permitir essa interação.

| Tipo de gráfico | Onde funciona bem |
|---|---|
| Estático | Relatórios |
| Interativo | Exploração dos dados, apresentações mais dinâmicas e situações em que se quer chamar a atenção e deixar a pessoa interagir com o gráfico |

A escolha depende sempre do contexto: é ele que diz se a interatividade faz sentido ou não.

### Heatmap de correlação

Outro tipo de gráfico bastante utilizado, e já um pouco mais complexo, é o **heatmap de correlação**.

> [!definicao] Heatmap de correlação
> Gráfico que mostra a relação entre as variáveis numéricas. Cada célula representa o nível de correlação entre as variáveis.

No nosso caso, as variáveis comparadas são `total_bill`, `tip` e `size`.

Neste exemplo, os valores das células vão de 0 a 1. Quanto mais próximo de 1, mais forte é a correlação.

As cores ajudam na interpretação:

- **cores mais quentes** indicam correlação mais forte;
- **cores mais frias** indicam correlação mais fraca.

Por exemplo, a variável `total_bill` (o total da conta) tem uma correlação de 0,68 com a gorjeta (`tip`). Isso indica uma relação de moderada a forte, ou seja, contas maiores tendem a ter gorjetas maiores.

Já a variável `size` tem uma correlação menor com a gorjeta, de 0,49, o que indica uma relação mais fraca.

| Variáveis comparadas | Correlação | Interpretação |
|---|---|---|
| `total_bill` e `tip` | 0,68 | Relação de moderada a forte |
| `size` e `tip` | 0,49 | Relação mais fraca |

A diagonal do gráfico, por sua vez, é sempre 1, porque nela cada variável é comparada com ela mesma.

### Quando usar o heatmap

O **heatmap** é utilizado quando queremos analisar várias variáveis ao mesmo tempo. Ele ajuda a identificar rapidamente quais delas estão mais relacionadas.

Por isso, sempre que você precisar de uma visão geral das correlações entre variáveis numéricas, o heatmap é uma boa alternativa.
