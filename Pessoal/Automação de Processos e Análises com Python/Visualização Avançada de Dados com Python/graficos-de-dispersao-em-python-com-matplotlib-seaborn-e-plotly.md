---
titulo: "Gráficos de dispersão em Python com Matplotlib, Seaborn e Plotly"
tags: [python, dados, matplotlib, seaborn, plotly, visualizacao-de-dados]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 11
conceitos: [Gráfico de dispersão, Matplotlib, Seaborn, Plotly, Relação entre variáveis, Personalização de gráficos, Gráficos interativos, Cores como representação de categorias]
---

# Gráficos de dispersão em Python com Matplotlib, Seaborn e Plotly

> [!resumo] Do que se trata
> A aula apresenta três bibliotecas de visualização em Python (Matplotlib, Seaborn e Plotly) e compara quando usar cada uma. O mesmo gráfico de dispersão, que relaciona o valor da conta ao valor da gorjeta, é construído nas três ferramentas, com explicação dos comandos, da personalização e dos casos em que esse tipo de gráfico é indicado. Por fim, mostra como as cores no Plotly representam os dias da semana e como interpretar o gráfico para comparar contas e gorjetas entre os dias.

## Para lembrar

- **O gráfico de dispersão mostra a relação entre duas variáveis e ajuda a identificar correlações, padrões, tendências e valores fora do padrão.**
- **No Matplotlib, plt.scatter(x, y) cria os pontos, plt.xlabel e plt.ylabel nomeiam os eixos, plt.title define o título e plt.show() fica por último para exibir o gráfico.**
- **O Seaborn é construído em cima do Matplotlib: use Seaborn para gráficos mais rápidos e bonitos com código curto, e Matplotlib quando quiser mais controle.**
- **O Plotly cria gráficos interativos, com zoom e mouse sobre o gráfico, e a exibição é feita com fig.show() em vez de plt.show().**
- **No Plotly, o parâmetro color="day" dá uma cor a cada dia da semana e permite ver se o dia tem relação com gorjetas mais altas.**

## O que esta nota responde

- Quando devo usar Matplotlib, Seaborn ou Plotly?
- Como faço um gráfico de dispersão em Python e para que ele serve?
- Como uso cores no Plotly para comparar os dias da semana em um gráfico de dispersão?

## Conceitos

**Gráfico de dispersão** · **Matplotlib** · **Seaborn** · **Plotly** · **Relação entre variáveis** · **Personalização de gráficos** · **Gráficos interativos** · **Cores como representação de categorias**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Bibliotecas e dispersão com Matplotlib | ▪▪ |
| Uso da dispersão, Seaborn e Plotly | ▪▪ |
| Cores por dia no Plotly | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Gráfico de dispersão** | Gráfico que serve para mostrar a relação entre duas variáveis, muito usado para identificar relações entre elas. Cada ponto é uma observação do dataset. |
| **Matplotlib** | Uma das bibliotecas mais utilizadas e a base para visualização em Python. Permite criar desde os gráficos mais básicos, como os de linhas e os de dispersão. |
| **Seaborn** | Biblioteca construída em cima do Matplotlib, que facilita a criação de gráficos mais bonitos, voltados para análises estatísticas. |
| **Plotly** | Biblioteca usada para criar gráficos interativos, em que é possível passar o mouse sobre o gráfico, dar zoom e explorar os dados de forma mais dinâmica. |
| **Relação positiva** | Quando o valor de uma variável sobe, a outra também tende a subir; no exemplo, quando a conta sobe, a gorjeta também tende a subir. |

## Pegadinhas

- No Matplotlib e no Seaborn a exibição é feita com plt.show(); no Plotly é fig.show(), porque se trabalha com uma figura.
- O Seaborn é construído em cima do Matplotlib, e não o contrário: a base é o Matplotlib.
- Matplotlib é para quando se quer mais controle, com código mais longo; Seaborn é para gráficos mais rápidos e bonitos, com código mais curto.
- Interatividade (zoom, mouse sobre o gráfico) é a característica do Plotly; a do Seaborn são as análises estatísticas.
- O sábado tem a maior gorjeta, mas isso não basta para dizer que é o melhor dia para trabalhar: ele também aparece na parte de baixo do gráfico.
- No gráfico com color="day", a cor representa o dia da semana, não o valor da gorjeta; cada ponto continua sendo uma conta.

## Teste-se

> [!question]- Para que serve um gráfico de dispersão?
> Para mostrar a relação entre duas variáveis. Ele ajuda a identificar correlações, padrões, tendências e valores fora do padrão.

> [!question]- Por que o plt.show() fica no final do código?
> Porque, antes de exibir o gráfico, queremos definir como as informações serão apresentadas: os nomes dos eixos e o título.

> [!question]- Que relação aparece entre conta e gorjeta no dataset?
> Uma relação positiva: conforme o valor da conta aumenta, maior tende a ser a gorjeta.

> [!question]- Quando escolher Matplotlib, Seaborn ou Plotly?
> Matplotlib para gráficos mais simples ou quando se quer mais controle. Seaborn para visualizações mais avançadas, análises estatísticas e gráficos mais rápidos e bonitos. Plotly quando é preciso interatividade.

> [!question]- O que faz o parâmetro color="day" no Plotly?
> Usa cores para separar as categorias: cada cor representa um dia da semana. Assim dá para observar se existe diferença entre os dias.

> [!question]- No plt.scatter do exemplo, o que fica em cada eixo?
> O valor da conta (total_bill) fica no eixo X, na horizontal, e o valor da gorjeta (tip) fica no eixo Y, na vertical.

## Conteúdo

### Bibliotecas de visualização em Python

Para tirar insights visuais de um dataset, usamos bibliotecas de criação de gráficos. Elas transformam os dados em imagens, o que os torna mais fáceis de entender, pelo menos para a grande maioria das pessoas.

Três bibliotecas entram nesse contexto: o Matplotlib, que já apareceu em aulas anteriores, e duas novas, o Seaborn e o Plotly.

O **Matplotlib** é uma das mais utilizadas e é a base para visualização em Python. Ele permite criar desde os gráficos mais básicos, como os de linhas e os de dispersão.

O **Seaborn** já é uma evolução: ele é construído em cima do Matplotlib e facilita a criação de gráficos mais bonitos, voltados para análises estatísticas.

Já o **Plotly** é usado para criar gráficos interativos. Com ele é possível, por exemplo, passar o mouse sobre o gráfico, dar zoom e explorar os dados de forma mais dinâmica.

Na prática, a escolha entre as três fica assim:

| Biblioteca | Característica | Quando usar |
|---|---|---|
| Matplotlib | Base para visualização em Python | Gráficos mais simples |
| Seaborn | Construído em cima do Matplotlib | Visualizações mais avançadas e análises estatísticas |
| Plotly | Gráficos interativos, com zoom e mouse sobre o gráfico | Quando é preciso interatividade |

O foco da aula está em Matplotlib e Seaborn, que são atualmente as mais utilizadas em análise de dados.

### Primeiro gráfico: dispersão com Matplotlib

O primeiro exemplo é um gráfico simples, que mostra a relação entre o valor total da conta e o valor da gorjeta.

> [!definicao] Gráfico de dispersão
> Gráfico que serve para mostrar a relação entre duas variáveis.

Como sempre, o código começa pela importação da biblioteca. Depois vêm a criação dos pontos, os nomes dos eixos, o título e, por fim, a exibição:

```python
import matplotlib.pyplot as plt

plt.scatter(df["total_bill"], df["tip"])
plt.xlabel("Conta total")
plt.ylabel("Valor da gorjeta")
plt.title("Relação entre conta e gorjeta")
plt.show()
```

#### O que cada comando faz

- `plt.scatter(...)` cria os pontos no gráfico, a partir das colunas `total_bill` e `tip` do `df`. O valor da conta fica no eixo X, na horizontal, e o valor da gorjeta fica no eixo Y, na vertical.
- `plt.xlabel(...)` e `plt.ylabel(...)` nomeiam os eixos. É por isso que "Conta total" e "Valor da gorjeta" aparecem escritos no gráfico.
- `plt.title(...)` coloca um título no gráfico, aqui indicando a relação entre conta e gorjeta.
- `plt.show()`, já visto em aulas anteriores, exibe o gráfico.

O `plt.show()` fica para o final porque, antes de exibir o gráfico, queremos definir como as informações serão apresentadas: os nomes dos eixos e o título.

#### Personalização

Tudo no gráfico pode ser personalizado, e o céu é o limite. É possível mudar, entre outras coisas:

- a cor;
- a forma como as informações aparecem;
- o ângulo;
- o tipo de informação e as características que se quer mostrar.

#### Como ler o gráfico

No gráfico pronto, cada ponto representa uma conta. Observando o conjunto dos pontos, já é possível enxergar um padrão nos dados.

Nesse gráfico, em que cada ponto representa uma conta, já se vê um padrão: conforme o valor da conta aumenta, maior tende a ser a gorjeta. Ou seja, pelo menos neste dataset, quem gasta mais deixa uma gorjeta maior.

Esse é um insight que o gráfico entrega com muita facilidade. Existe uma **relação positiva** entre as duas variáveis: quando o valor da conta sobe, a gorjeta também tende a subir.

> [!definicao] Gráfico de dispersão
> Tipo de gráfico muito usado para identificar relações entre variáveis. Cada ponto é uma observação do dataset; neste caso, uma conta feita no restaurante.

### Quando usar o gráfico de dispersão

O **gráfico de dispersão** é utilizado quando se quer analisar a relação entre duas variáveis. No exemplo, a intenção era avaliar se o valor da conta influencia o valor da gorjeta, isto é, se as duas têm, de fato, uma relação.

Ele é muito útil para identificar:

- correlações;
- padrões;
- tendências;
- valores fora do padrão.

Por isso, ele é uma boa escolha sempre que a análise precisar responder a perguntas como:

- Como uma variável influencia a outra?
- Existe uma relação entre esses dois valores?

### O mesmo gráfico com o Seaborn

O segundo gráfico também é de dispersão, igual ao anterior, mas feito com o **Seaborn**, que é mais simples de implementar. O código informa os dados (`data=df`) e a coluna `tip`, e termina com a mesma instrução de exibição já conhecida:

```python
plt.show()
```

A leitura do resultado não muda:

- cada ponto continua representando uma observação;
- o eixo horizontal traz a conta total;
- o eixo vertical traz a gorjeta (`tip`).

A interpretação também é a mesma, pois a análise continua sendo sobre a relação entre essas duas variáveis. Novamente aparece uma tendência de crescimento: contas maiores têm gorjetas maiores.

### Matplotlib ou Seaborn?

A principal diferença entre os dois gráficos é a ferramenta usada. O Seaborn facilita a criação de gráficos mais organizados, e isso aparece no tamanho do código: no Matplotlib foi preciso escrever bem mais coisas, enquanto no Seaborn o código ficou mais curto.

| Biblioteca | Código no exemplo | Quando usar na prática |
|---|---|---|
| Matplotlib | Mais longo, com mais itens a informar | Quando se quer ter mais controle |
| Seaborn | Mais curto | Quando se quer criar gráficos mais rápidos e mais bonitos para a análise |

### O gráfico de dispersão com o Plotly

A última das ferramentas é o **Plotly**. O gráfico usa as colunas `total_bill` e `tip`, recebe também uma cor e mostra a relação entre conta e gorjeta.

Aqui a estrutura muda um pouco em relação ao Matplotlib e ao Seaborn. Neles, a exibição era feita com `plt.show()`; já no Plotly usa-se `fig.show()`, porque se está trabalhando com uma figura:

```python
fig.show()
```

O resultado também é um gráfico de dispersão, agora com um visual mais bonito. Cada ponto continua representando uma conta.

Neste gráfico de dispersão, cada ponto continua representando uma conta. A diferença importante é que agora ele usa **cores para separar as categorias**, e é para isso que serve o parâmetro `color="day"`. Um simples parâmetro já deixa o gráfico mais bonito e mais visual.

### O que as cores representam

Com `color="day"`, cada cor representa um dia da semana: uma para domingo, outra para sábado, outra para quinta e outra para sexta. O próprio gráfico permite ver a que dia cada cor corresponde. Neste caso, por exemplo:

- **vermelho**: sábado;
- **roxo**: domingo, que aparece como `Sunday`.

### Como interpretar o gráfico

Assim como nos gráficos anteriores, este tipo de gráfico é útil para analisar duas variáveis: aqui, a relação entre o valor da conta e o da gorjeta.

Com as cores, dá para observar também se existe diferença entre os dias. Alguns deles têm pontos mais altos de gorjeta e também de conta. Por isso, conseguimos visualizar inclusive se o dia tem a ver com gorjetas mais altas.

> [!exemplo] Qual é o melhor dia para trabalhar e ganhar gorjeta?
> À primeira vista, sábado parece ser o melhor dia para trabalhar, porque é nele que aparece a maior gorjeta.
>
> Ao mesmo tempo, o sábado aparece em vários pontos do gráfico: está no valor mais alto, mas também na parte de baixo. Por isso, é preciso pensar melhor antes de decidir qual é o melhor dia para trabalhar e ganhar gorjeta.
