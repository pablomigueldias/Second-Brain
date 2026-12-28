---
titulo: "NumPy, Pandas e Matplotlib: funções, importação e apelidos"
tags: [python, dados, ferramentas, fundamentos, conceitos, estruturas-de-dados]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 6
conceitos: [Biblioteca, NumPy, Array, Pandas, DataFrame, Matplotlib, Módulo pyplot, Importação com apelido (as)]
---

# NumPy, Pandas e Matplotlib: funções, importação e apelidos

> [!resumo] Do que se trata
> A aula apresenta o conceito de biblioteca e as três mais fundamentais do Python para análise de dados: NumPy, Pandas e Matplotlib. Explica o foco de cada uma: arrays para computação numérica, DataFrame para dados em tabela e gráficos para visualização. Mostra também como importá-las com os apelidos np, pd e plt, por que essa convenção é usada e o que o programa passa a conseguir fazer depois da importação.

## Para lembrar

- **Biblioteca é um conjunto de funções e recursos prontos usados para resolver determinados tipos de problemas, sem escrever todo o código do zero.**
- **Os arrays do NumPy são semelhantes às listas, mas muito mais eficientes em operações matemáticas e cálculos de grande escala.**
- **O DataFrame é a estrutura do Pandas para dados em tabela e funciona de forma parecida com uma planilha ou uma tabela de banco de dados.**
- **O módulo pyplot, importado com `import matplotlib.pyplot as plt`, é a parte do Matplotlib responsável por criar e exibir gráficos.**
- **Os apelidos np, pd e plt não são obrigatórios, mas são convenções da comunidade Python que deixam o código mais curto, legível e padronizado.**

## O que esta nota responde

- Qual é a diferença entre NumPy, Pandas e Matplotlib?
- Como importar NumPy, Pandas e Matplotlib em Python?
- Por que todo mundo usa os apelidos np, pd e plt, e eles são obrigatórios?

## Conceitos

**Biblioteca** · **NumPy** · **Array** · **Pandas** · **DataFrame** · **Matplotlib** · **Módulo pyplot** · **Importação com apelido (as)**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Bibliotecas: NumPy, Pandas e Matplotlib | ▪▪ |
| Importação das bibliotecas e apelidos | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Biblioteca** | Conjunto de funções e recursos prontos que podem ser utilizados para resolver determinados tipos de problemas. |
| **NumPy** | Biblioteca focada em computação numérica, que fornece estruturas para trabalhar com conjuntos de números. |
| **Arrays** | Principal recurso do NumPy: estruturas semelhantes às listas, mas muito mais eficientes em operações matemáticas e em cálculos de grande escala. |
| **Pandas** | Biblioteca especializada na manipulação de dados organizados em tabela. |
| **DataFrame** | Estrutura que o Pandas oferece para dados em tabela; funciona de forma parecida com uma planilha ou com uma tabela de banco de dados. |
| **Matplotlib** | Biblioteca utilizada para criar gráficos e visualizações de dados. |
| **pyplot** | Módulo do Matplotlib que contém várias funções que podem ser usadas para criar e exibir gráficos. |
| **as (na importação)** | Trecho da instrução de importação que cria um apelido para a biblioteca, como em `import numpy as np`. |

## Pegadinhas

- Array é a estrutura do NumPy (cálculo numérico); DataFrame é a estrutura do Pandas (dados em tabela).
- Arrays são semelhantes às listas, mas não equivalentes: são muito mais eficientes em operações matemáticas e em cálculos de grande escala.
- Os apelidos `np`, `pd` e `plt` não são obrigatórios; são convenções amplamente utilizadas.
- O apelido `plt` é dado a `matplotlib.pyplot`, a parte responsável pela criação de gráficos, e não a `matplotlib` sozinho.
- `pd` é o apelido do Pandas; `plt` é o do `matplotlib.pyplot`.

## Teste-se

> [!question]- O que é uma biblioteca em Python?
> É um conjunto de funções e recursos prontos que podem ser utilizados para resolver determinados tipos de problemas.

> [!question]- Qual é o foco de cada uma das três bibliotecas da aula?
> NumPy: cálculos numéricos. Pandas: manipulação de dados tabulares. Matplotlib: visualização de dados.

> [!question]- Qual é a vantagem dos arrays do NumPy sobre as listas?
> São muito mais eficientes em operações matemáticas e em cálculos de grande escala.

> [!question]- Com o que o DataFrame do Pandas se parece?
> Com uma planilha ou com uma tabela de banco de dados.

> [!question]- Quais são as três linhas de importação, com os apelidos convencionais?
> `import numpy as np`, `import pandas as pd` e `import matplotlib.pyplot as plt`.

> [!question]- Se os apelidos não são obrigatórios, por que usá-los?
> Porque tornam o código mais legível, mais padronizado e mais simples de ler. Ao ver `np`, `pd` e `plt`, já se sabe quais bibliotecas o programa utiliza.

## Conteúdo

### Bibliotecas essenciais de Python para análise de dados

Depois de aprender a trabalhar com arquivos, APIs, banco de dados e tratamento de erros, o próximo passo é avançar para uma ferramenta mais poderosa, muito utilizada na análise de dados: as **bibliotecas**.

> [!definicao] Biblioteca
> Conjunto de funções e recursos prontos que podem ser utilizados para resolver determinados tipos de problemas.

Em vez de escrever todo o código do zero, o programador usa uma biblioteca para realizar tarefas de forma mais simples. Ele importa as funções que já estão prontas dentro dela e se concentra somente na lógica do problema.

Assim como acontece com os módulos já vistos, como os de JSON e CSV, existe uma ampla gama de bibliotecas disponíveis. Como não é viável estudar todas, o foco fica nas principais e mais utilizadas, presentes no trabalho de quem está começando e também no dos mais avançados.

No contexto de análise de dados, ciência de dados e computação científica, o Python possui várias bibliotecas especializadas. Entre elas, três são consideradas as mais fundamentais e são amplamente utilizadas em projetos de análise de dados:

- NumPy
- Pandas
- Matplotlib

### NumPy: computação numérica

O **NumPy** é uma biblioteca focada em computação numérica. Ela fornece estruturas para trabalhar com conjuntos de números.

Seu principal recurso são os **arrays**, estruturas semelhantes às listas, mas muito mais eficientes em operações matemáticas e em cálculos de grande escala.

Por isso, o NumPy é muito utilizado em ciência de dados, desde os iniciantes até os mais avançados.

### Pandas: manipulação de dados em tabela

Enquanto o NumPy trabalha principalmente com arrays numéricos, o **Pandas** é especializado na manipulação de dados organizados em tabela.

A estrutura que essa biblioteca oferece para isso é chamada de **DataFrame**. Ela funciona de forma parecida com uma planilha ou com uma tabela de banco de dados.

Com o Pandas, é possível:

- filtrar dados;
- organizar informações;
- realizar cálculos em colunas;
- analisar conjuntos de dados de forma organizada.

### Matplotlib: gráficos e visualização

A terceira biblioteca, também muito famosa, é o **Matplotlib**, utilizado para criar gráficos e visualizações de dados.

Com ele, dados numéricos são transformados em diferentes tipos de gráfico:

- de linhas;
- de barras;
- de dispersão;
- outros tipos de visualização.

Isso é importante na análise de dados porque, ao final do processo, é preciso interpretar os resultados obtidos e também comunicar essas informações de forma visual.

### As três bibliotecas em conjunto

NumPy, Pandas e Matplotlib estão entre as bibliotecas mais conhecidas e mais importantes da área. Cada uma cobre uma parte do trabalho, e juntas elas formam um conjunto de ferramentas muito interessante.

| Biblioteca | Foco | Recurso ou resultado principal |
|---|---|---|
| NumPy | Cálculos numéricos | Arrays |
| Pandas | Manipulação de dados tabulares | DataFrame |
| Matplotlib | Visualização de dados | Gráficos |

### Importando as bibliotecas

Para utilizar essas bibliotecas, a primeira coisa a fazer é importá-las no código. A importação começa pelo NumPy:

```python
import numpy
```

### Importando as bibliotecas

Para utilizar o NumPy, o Pandas e o Matplotlib, o primeiro passo é importá-los. Assim como qualquer outro módulo já visto, essas bibliotecas precisam ser importadas antes de serem usadas no código.

Neste exemplo, há três instruções de importação, uma para cada biblioteca:

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

#### NumPy e o papel do `as`

A primeira linha, `import numpy as np`, importa a biblioteca NumPy. A novidade está no trecho `as np`, que cria um **apelido** para a biblioteca.

Isso é muito comum em Python, porque o nome `numpy` pode aparecer várias vezes no código, em diferentes momentos. Com o apelido `np`, o código fica mais curto e mais fácil de escrever: cada vez que quisermos utilizar a biblioteca, em vez de escrever `numpy`, podemos chamá-la de `np`.

#### Pandas

A segunda linha, `import pandas as pd`, importa a biblioteca Pandas, com "s" no final. A lógica é a mesma: o apelido `pd` é uma convenção muito conhecida pela comunidade Python.

Por isso, ao trabalhar com Pandas, quase sempre veremos funções sendo chamadas pelo prefixo `pd`. Isso não vale só para este código ou para este curso: é algo que se encontra bastante na internet, em diferentes códigos.

#### Matplotlib

Por fim, a terceira linha, `import matplotlib.pyplot as plt`, importa a parte da biblioteca Matplotlib responsável pela criação de gráficos.

O módulo `pyplot` contém várias funções que podem ser usadas para criar e exibir gráficos. O apelido `plt` também é uma convenção muito utilizada e facilita a escrita do código.

### Por que usar os apelidos

> [!atenção] Os apelidos não são obrigatórios
> Mesmo assim, são amplamente utilizados, porque tornam o código mais legível, mais padronizado e mais simples de ler.

Quando vemos `np`, `pd` e `plt` em um programa Python, normalmente já sabemos de imediato quais bibliotecas ele está utilizando:

| Biblioteca | Importação | Apelido |
|---|---|---|
| NumPy | `import numpy as np` | `np` |
| Pandas | `import pandas as pd` | `pd` |
| Matplotlib | `import matplotlib.pyplot as plt` | `plt` |

### O que muda depois da importação

Depois que as bibliotecas são importadas, o programa passa a ter acesso às funções e ferramentas que elas oferecem. Com isso, conseguimos:

- realizar cálculos numéricos, que tendem a ser mais avançados;
- manipular os dados e as tabelas;
- criar visualizações gráficas, que são uma parte bem interessante do trabalho.
