---
titulo: "Transformação e normalização de dados com apply, lambda e Min-Max"
tags: [python, pandas, dados, machine-learning, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 6
conceitos: [Transformação de variáveis, Normalização, Min-Max, Método apply, Função lambda, Variáveis derivadas, Escala dos dados, Preenchimento de valores ausentes pela média]
---

# Transformação e normalização de dados com apply, lambda e Min-Max

> [!resumo] Do que se trata
> A aula explica por que transformar variáveis é uma etapa essencial da preparação dos dados, já que escalas diferentes dificultam a análise e prejudicam modelos de machine learning. Mostra como criar uma nova coluna no DataFrame com `apply` e `lambda`, usando a coluna `age` como exemplo, e como conferir o resultado com `print`, interpretando `Name`, `Length` e `dtype` no final da saída. Por fim, apresenta a normalização e a técnica Min-Max, aplicada à coluna `Fare` para gerar `Fare_normalized` com valores entre 0 e 1.

## Para lembrar

- **Algoritmos e modelos de machine learning não trabalham bem com variáveis em escalas diferentes, por isso a normalização faz parte da preparação dos dados.**
- **O método `apply` executa uma função sobre cada elemento da coluna, e `lambda` é uma forma curta de criar essa função em Python.**
- **`df["age"].apply(lambda x: x)` devolve os mesmos valores da coluna original, ou seja, gera apenas uma cópia, sem mudança de escala.**
- **Ao exibir uma coluna com `print`, o final da saída traz `Name` (nome da coluna) e `Length` (quantidade de registros, 891 no dataset da aula).**
- **Min-Max: valor normalizado = (valor original - mínimo) / (máximo - mínimo), o que deixa todos os valores entre 0 e 1.**

## O que esta nota responde

- Por que preciso colocar os dados na mesma escala antes de analisar ou treinar um modelo?
- Como crio uma nova coluna no DataFrame usando apply e lambda?
- Como funciona a fórmula do Min-Max e como aplico na coluna Fare?

## Conceitos

**Transformação de variáveis** · **Normalização** · **Min-Max** · **Método apply** · **Função lambda** · **Variáveis derivadas** · **Escala dos dados** · **Preenchimento de valores ausentes pela média**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Transformação de variáveis com apply e lambda | ▪▪ |
| Variáveis derivadas e normalização Min-Max | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Transformação de variáveis** | Etapa que consiste em modificar colunas ou criar novas colunas a partir das informações existentes no dataset, para facilitar a análise de dados ou melhorar o desempenho. |
| **apply** | Método usado para aplicar a transformação, pois permite executar uma função sobre cada elemento da coluna. |
| **lambda** | Forma curta de criar funções em Python; define a função que será executada. |
| **Normalização** | Processo de colocar os dados na mesma escala; também chamado de escala dos dados. |
| **Min-Max** | Técnica que transforma os valores de uma coluna para uma escala entre 0 e 1. |

## Pegadinhas

- Apesar do nome, age_log não contém logaritmo: com lambda x: x, a coluna é apenas uma cópia de age, sem mudança de escala.
- apply não é a função de transformação: ele executa uma função sobre cada elemento da coluna; quem define essa função é a lambda.
- O valor longo que começa em 29 e se repete em alguns registros não é idade original: é a média, colocada pelo fillna no lugar dos valores ausentes.
- Length e dtype não informam a mesma coisa: Length (891) é a quantidade de registros; dtype (float64) é o tipo de dado da coluna.
- No Min-Max, o denominador não é só o máximo: é o intervalo máximo − mínimo. O mínimo também é subtraído do valor original no numerador.

## Teste-se

> [!question]- O que faz df\["age_log"] = df\["age"].apply(lambda x: x)?
> Cria a coluna age_log a partir da coluna age. Como a lambda retorna o próprio x, a nova coluna é apenas uma cópia da original.

> [!question]- Qual é a fórmula do Min-Max?
> Valor normalizado = (valor original − mínimo) / (máximo − mínimo). O resultado fica entre 0 e 1.

> [!question]- Por que normalizar variáveis como Age e Fare?
> Porque têm escalas muito diferentes: Age fica normalmente entre 0 e 80, e Fare pode passar de 500. Essa diferença pode influenciar as análises e os algoritmos e prejudicar a precisão.

> [!question]- Por que um valor que começa em 29 se repete na saída de age_log?
> Ele é a média da idade no dataset. Aparece nos registros em que a idade estava ausente e foi preenchida pela média com o fillna.

> [!question]- O que indicam Length 891 e dtype float64 na saída?
> Length 891 mostra que há dados para 891 passageiros. O dtype float64 indica o tipo de dado da coluna.

> [!question]- Quais são os três passos para normalizar a coluna Fare?
> Selecionar a coluna Fare, aplicar a fórmula da normalização e armazenar o resultado na nova coluna Fare_normalized.

## Conteúdo

### Transformação, normalização e padronização dos dados

Depois de tratar os valores ausentes, outra etapa fundamental e comum na preparação dos dados é a **transformação das variáveis**, da qual fazem parte a normalização e a padronização.

> [!definicao] Transformação de variáveis
> Etapa que consiste em modificar colunas ou criar novas colunas a partir das informações existentes no dataset, para facilitar a análise de dados ou melhorar o desempenho.

#### Por que transformar os dados

Em muitos casos, os dados estão em escalas diferentes, e isso dificulta a análise. Algumas variáveis podem, por exemplo, ter valores muito grandes ou distribuições muito assimétricas. Transformá-las ajuda a tornar os dados mais equilibrados e fáceis de interpretar.

> [!atenção] Escalas diferentes prejudicam os modelos
> Os algoritmos e modelos de machine learning não trabalham bem com escalas diferentes. Por isso, a normalização e a transformação são etapas extremamente importantes.

### Criando uma nova coluna com `apply` e `lambda`

O exemplo cria uma nova coluna no DataFrame a partir dos dados de uma coluna já existente, a `age`:

```python
df["age_log"] = df["age"].apply(lambda x: x)
```

A instrução é grande, mas não é complicada. Ela pode ser lida em partes:

- **A nova coluna:** `age_log` é criada no DataFrame e preenchida a partir dos dados da coluna `age`.
- **O método `apply`:** é usado para aplicar a transformação, pois permite executar uma função sobre cada elemento da coluna.
- **A expressão `lambda`:** define a função que será executada. É uma forma curta de criar funções em Python.

```mermaid
flowchart LR
    A["Coluna age"] --> B["apply percorre cada elemento"]
    B --> C["lambda x: x retorna o próprio valor"]
    C --> D["Nova coluna age_log"]
```

Nesse exemplo específico, a função `lambda` retorna o próprio valor `x`. Isso significa que a nova coluna recebe exatamente os mesmos valores da coluna `age` e, na prática, funciona apenas como uma cópia da coluna original.

#### Para que essa estrutura costuma ser usada

Normalmente, esse tipo de estrutura serve para aplicar transformações reais nos dados, como:

- uma transformação logarítmica;
- uma normalização de valores;
- qualquer outro ajuste necessário para preparar os dados antes da análise ou da modelagem.

É por isso que a transformação é tão importante na preparação dos dados: ela permite adaptar as variáveis para que sejam mais adequadas à análise.

### Verificando o resultado

Depois de criar a coluna `age_log`, é possível visualizar seus valores com o comando `print`, para conferir como os dados ficaram e se estão na mesma escala:

```python
print(df["age_log"])
```

Esse comando seleciona a coluna criada e exibe seus valores. A saída apresenta os números correspondentes às idades dos passageiros.

Como a função aplicada foi `lambda x: x`, os valores de `age_log` são exatamente iguais aos de `age`. Ou seja, nesse exemplo, a nova coluna é apenas uma cópia, sem mudança de escala.

#### Informações adicionais no final da saída

Além dos valores, o final da saída mostra algumas informações sobre a coluna:

| Informação | Valor exibido | O que indica |
|---|---|---|
| `Name` | `age_log` | O nome da coluna exibida |
| `Length` | `891` | O DataFrame possui 891 registros |

O campo `length`, com valor 891, mostra que há dados para 891 passageiros. Já o `dtype`, que aparece como `float64`, indica o tipo de dado da coluna.

Outro detalhe importante é o valor longo, que começa em 29 e tem várias casas decimais, repetido em alguns registros. Ele é a média da idade no dataset e aparece porque, anteriormente, os valores ausentes da coluna `Age` foram substituídos pela média com o `fillna`. Nesses registros haveria um valor ausente, mas, como a técnica de preenchimento foi aplicada, o que retorna é a média.

Esse exemplo mostra como criar novas colunas para aplicar transformações que ajudam a analisar e a entender os dados. Esse tipo de operação é muito comum na preparação dos dados, porque permite criar **variáveis derivadas**, que podem ser úteis no momento das análises.

### Normalização: colocando os dados na mesma escala

Depois de tratar os valores ausentes e criar novas variáveis, outra etapa comum da preparação é colocar os dados na mesma escala. Esse processo é chamado de **normalização**, ou escala dos dados.

```mermaid
flowchart LR
    A["Tratar valores ausentes"] --> B["Criar novas variáveis"]
    B --> C["Normalizar a escala dos dados"]
```

A normalização é importante porque, em muitos datasets, as variáveis têm escalas muito diferentes entre si. No dataset da aula, por exemplo:

| Variável | Valores |
|---|---|
| `Age` | normalmente entre 0 e 80 |
| `Fare` | podem chegar acima de 500 |

> [!atenção] Escalas muito diferentes podem distorcer a análise
> Quando as variáveis possuem escalas muito diferentes, essas diferenças podem acabar influenciando as análises e os algoritmos. Isso pode ser um problema, porque pode trazer erro para a precisão.

Para resolver esse tipo de problema, os dados podem ser transformados para que todos fiquem dentro de um intervalo semelhante.

### A técnica Min-Max

Uma técnica muito conhecida e muito utilizada para isso é a **Min-Max**.

> [!definicao] Min-Max
> Técnica que transforma os valores de uma coluna para uma escala entre 0 e 1.

A fórmula pega o valor original, subtrai o valor mínimo da coluna e divide o resultado pelo intervalo entre o valor máximo e o valor mínimo:

$$
\text{valor normalizado} = \frac{\text{valor original} - \text{mínimo}}{\text{máximo} - \text{mínimo}}
$$

Como resultado, todos os valores ficam entre 0 e 1.

#### Aplicando na coluna `Fare`

No código da aula, a técnica é aplicada em três passos:

- primeiro, seleciona-se a coluna `Fare`, que representa o valor pago pela passagem;
- em seguida, aplica-se a fórmula da normalização;
- por fim, o resultado é armazenado em uma nova coluna, chamada `Fare_normalized`.

A nova coluna aparece no final da saída. Os valores de `Fare_normalized` são números decimais entre 0 e 1, o que significa que o preço das passagens foi convertido para uma escala padronizada.

Esse tipo de transformação é bem importante em ciência de dados, porque ajuda a tornar as variáveis comparáveis. Além disso, melhora o desempenho de vários algoritmos que dependem dessa escala.
