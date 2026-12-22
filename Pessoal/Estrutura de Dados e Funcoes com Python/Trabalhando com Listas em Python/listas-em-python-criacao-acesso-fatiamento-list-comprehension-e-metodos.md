---
titulo: "Listas em Python: criação, acesso, fatiamento, list comprehension e métodos"
tags: [python, estruturas-de-dados, fundamentos, conceitos, estudo]
data: 2026-12-22
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 18
conceitos: [Lista, Construtor list e iteráveis, Índices positivos e negativos, Listas aninhadas (matriz), Fatiamento, Iteração com for e enumerate, List comprehension, "Métodos da lista (append, clear, copy)"]
---

# Listas em Python: criação, acesso, fatiamento, list comprehension e métodos

> [!resumo] Do que se trata
> A aula explica o que é uma lista em Python e como declará-la com colchetes, com o construtor `list` e com `range`, inclusive com tipos diferentes e listas aninhadas em forma de matriz. Mostra como acessar valores por índices positivos e negativos, fatiar com início, final e step, copiar e espelhar a sequência e percorrê-la com `for` e `enumerate`. Também ensina a filtrar e modificar valores com list comprehension e apresenta os métodos `append`, `clear` e `copy`.

## Para lembrar

- **Uma lista em Python é uma sequência que pode armazenar qualquer tipo de objeto, inclusive tipos diferentes e outras listas.**
- **O construtor `list` pede um argumento iterável: `list("python")` gera uma lista com seis elementos, um para cada letra.**
- **Em uma matriz, um colchete recupera a linha inteira e dois colchetes recuperam um elemento: `matriz[-1][-1]` é o último elemento da última linha.**
- **`lista[::]` retorna uma cópia exata da lista e `lista[::-1]` retorna a lista espelhada (invertida).**
- **No list comprehension, o retorno e o `for` são obrigatórios; o `if` é opcional e serve para filtrar os valores.**

## O que esta nota responde

- Como eu crio uma lista em Python e qual a diferença entre usar colchetes e o construtor `list`?
- Como funciona o fatiamento com início, final e step, e como uso isso para copiar ou inverter uma lista?
- Como filtro ou modifico os valores de uma lista usando list comprehension?

## Conceitos

**Lista** · **Construtor list e iteráveis** · **Índices positivos e negativos** · **Listas aninhadas (matriz)** · **Fatiamento** · **Iteração com for e enumerate** · **List comprehension** · **Métodos da lista (append, clear, copy)**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Conceito e declaração de listas | ▪▪ |
| Construtor, tipos mistos e acesso direto | ▪▪ |
| Índices negativos, matrizes e fatiamento básico | ▪▪ |
| Fatiamento com início, final e step | ▪▪ |
| Cópia, espelhamento, iteração e comprehension | ▪▪ |
| List comprehension: filtrar e modificar valores | ▪▪ |
| Métodos append, clear e copy | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Lista** | Em Python, é uma sequência que pode armazenar qualquer tipo de objeto. |
| **Sequência baseada em zero** | A contagem dos elementos não começa de um, começa de zero. Portanto, o primeiro elemento está no índice 0. |
| **Lista aninhada** | Lista que armazena outras listas como elementos. |
| **Fatiamento** | Forma de acessar um conjunto de elementos de uma sequência passando um valor inicial e um valor final. É preciso informar pelo menos um dos dois. |
| **Step** | O passo, ou seja, de quanto em quanto o Python pula para fazer cada acesso. |
| **List comprehension** | Também chamada de compressão de listas, é uma sintaxe usada principalmente para criar uma lista nova com base nos valores de uma lista existente. |
| **Objeto mutável** | Se temos uma lista e a passamos para alguém utilizar em outra parte do código, tudo o que for feito nessa lista será refletido nela. |

## Pegadinhas

- list("python") não cria uma lista com o texto inteiro como único elemento; cria uma lista com seis elementos, um por letra.
- Da esquerda para a direita a contagem começa em 0; com índice negativo, começa em -1, no último item.
- A posição final do fatiamento não entra no resultado: lista\[1:3] retorna as posições 1 e 2, não a 3.
- lista\[2:] vai da posição 2 até o final; lista\[:2] vai do começo até a posição 1.
- matriz\[0] recupera a linha zero inteira; para um elemento específico são dois colchetes, o primeiro com a linha e o segundo com a coluna.
- lista\[::] retorna uma cópia exata da lista; lista\[::-1] retorna a lista espelhada.

## Teste-se

> [!question]- Por que list("python") gera uma lista com seis elementos?
> Porque o construtor list pede um argumento iterável, e uma string é iterável. Assim, cada letra vira um elemento da lista.

> [!question]- Na lista \["P", "y", "t", "h", "o", "n"], o que retorna lista\[0:3:2] e por quê?
> Retorna P e t. O passo 2 pula a posição 1, e a posição 3 é o ponto de parada, que não é incluído.

> [!question]- Como espelhar uma lista usando fatiamento?
> Com lista\[::-1]: início vazio, fim vazio e -1 como passo. O Python vai para o final da sequência e volta lendo a lista ao contrário.

> [!question]- Quais são os dois valores que o enumerate retorna?
> Um contador, que começa em zero, e o item da iteração.

> [!question]- Quais são as três partes de uma list comprehension e quais são obrigatórias?
> Retorno, iteração (for) e condição (if). Só o retorno e a iteração são obrigatórios; o if entra quando se quer filtrar.

> [!question]- O que fazem os métodos append e clear?
> O append adiciona um novo elemento à lista, que pode ser qualquer objeto. O clear limpa a lista, deixando-a vazia.

## Conteúdo

### Listas em Python: objetivo da aula

O objetivo desta aula é conhecer as **listas** mais a fundo. Essa estrutura de dados já apareceu na parte de fundamentos, mas apenas em uma utilização básica. Agora é o momento de entender com mais profundidade:

- para que a lista é usada;
- como utilizá-la melhor;
- se existem métodos que podem ajudar no dia a dia.

Os pré-requisitos continuam os mesmos: o Python instalado na máquina e o VS Code configurado. Não há nada de novo para preparar.

### O que é uma lista

Antes de criar uma lista, é preciso entender o que é essa estrutura de dados e como ela é organizada.

> [!definicao] Lista
> Em Python, a lista é uma sequência que pode armazenar qualquer tipo de objeto.

Essa capacidade vem de uma característica da linguagem: Python é orientada a objetos, e nela tudo é considerado objeto. Por isso, a lista consegue armazenar qualquer item.

Na prática, não é preciso declarar uma lista que só armazena inteiros, outra que só armazena ponto flutuante, e assim sucessivamente. Uma mesma lista pode conter:

- objetos do tipo inteiro;
- objetos do tipo `float`;
- outras listas dentro dela, o que recebe o nome de **listas aninhadas**;
- objetos criados por você: é possível criar uma classe, instanciar um objeto e guardar essa referência na lista, algo que será visto mais à frente no curso.

### Como declarar uma lista

A lista tem duas formas básicas de declaração:

- **com colchetes**: os valores que vão estar dentro da lista ficam entre `[` e `]`, separados por vírgula;
- **com o construtor `list`**.

Os colchetes são um açúcar sintático e são muito mais utilizados do que a construção com `list`. Em 99,9% dos códigos que você olhar, a lista vai estar declarada dessa forma.

#### Com colchetes

O primeiro exemplo da aula é a variável `frutas`, declarada com colchetes e com os valores dentro deles. Essa é a forma mais comum.

Os mesmos colchetes também servem para declarar uma **lista vazia**, pois não é obrigatório colocar valores na lista para fazer a declaração. Basta não escrever nada entre eles:

```python
[]
```

Assim, para declarar uma lista com valores, coloque-os entre os colchetes; para declarar uma lista vazia, use apenas os colchetes.

#### Com o construtor `list`

Outro exemplo é a variável `letras`, declarada com o construtor `list`:

```python
letras = list("python")
```

Aqui o comportamento é um pouco diferente do que se poderia esperar. O `list` não coloca o texto `python` inteiro dentro da lista, como um único objeto. Ele cria uma lista em que cada letra é um elemento, e é por isso que a variável se chama `letras`: o nome faz mais sentido para o código.

O resultado é uma lista com seis elementos:

```python
["p", "y", "t", "h", "o", "n"]
```

Cada letra vira um elemento porque o construtor `list` pede um **argumento iterável**, e uma string é um elemento iterável. Por isso podemos passá-la pelo construtor:

```python
letras = list("Python")
```

Ao executar o exemplo, o resultado confirma a explicação: cada letra da palavra Python é um valor dentro da nova lista.

```python
['P', 'y', 't', 'h', 'o', 'n']
```

### Criando uma lista com `range`

A mesma lógica do construtor funciona com a função built-in `range`, que já conhecemos. Neste caso, ela gera os valores de 0 a 9, e o construtor cria um elemento da lista para cada número retornado:

```python
list(range(10))
```

O resultado é:

```python
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

### Uma lista com valores de tipos diferentes

O último exemplo de declaração é uma lista que reúne todos os atributos de um carro. Observe que ela mistura vários tipos de dados:

| Atributo do carro | Tipo do valor |
|---|---|
| Marca | string |
| Modelo | string |
| Valor do veículo | número inteiro |
| Ano de fabricação | número inteiro |
| Total de quilômetros rodados | número inteiro |
| Estado em que se encontra | string |
| Se foi revisado | booleano |

Poderia haver ali até um valor de ponto flutuante, mas, neste caso, os números foram declarados como inteiros.

Todas essas formas de declarar uma lista são válidas: o computador passa por elas e as aceita sem problema.

### Acesso direto aos valores

Depois de criar os valores na lista, precisamos de uma forma de acessá-los, já que eles estão guardados ali. Uma das formas é pegar o valor diretamente, e o nome desse princípio é **acesso direto**.

> [!definicao] Sequência baseada em zero
> A lista é uma sequência baseada em zero: a contagem dos elementos não começa de um, começa de zero. Portanto, o primeiro elemento está no índice 0.

Considere uma lista de frutas em que o primeiro elemento é maçã. Para obtê-lo, usamos o índice 0. Já para obter uva, usamos o índice 2, pois a contagem é 0, 1, 2:

```python
frutas[0]  # maçã
frutas[2]  # uva
```

Essa é a mesma lógica de algumas sintaxes de fatiamento que já vimos no módulo 1.

### Índices negativos

Outro recurso interessante das listas, e de qualquer sequência em Python, é o uso de **índices negativos**. Com eles, fica muito fácil pegar o último item da mesma lista de frutas: basta usar o índice `-1`.

```python
frutas[-1]  # último elemento da lista
```

O ponto de partida da contagem depende do sentido da leitura:

- **da esquerda para a direita**, a contagem começa de `0`, no primeiro item;
- **com índice negativo**, a contagem não começa de zero, e sim de `-1`, no último item da lista.

Por isso, não importa quantos elementos a lista tem. Ela poderia ter mil itens, e o índice `-1` pegaria sempre o último elemento.

O índice negativo também não se limita ao `-1`: dá para continuar voltando pelos valores da lista. Com `-3`, por exemplo, a contagem parte do fim e passa por `-1`, `-2` e `-3`. Na lista do exemplo, o valor obtido é `laranja`.

### Listas aninhadas

A lista é um objeto e, ao mesmo tempo, uma estrutura de dados que consegue armazenar outros objetos. Por isso, ela também consegue armazenar outras listas.

> [!definicao] Lista aninhada
> Lista que armazena outras listas como elementos.

O principal motivo para usar uma **lista aninhada** é representar matrizes. Uma matriz pode ter mais dimensões, mas o caso mais comum é o da matriz bidimensional, isto é, organizada em linhas e colunas.

#### Como declarar uma matriz

A declaração é simples: abrem-se colchetes para criar a lista externa e, dentro dela, colocam-se as outras listas. Cada lista interna é uma linha da matriz.

No exemplo da aula, a lista externa contém três listas. São três linhas e três colunas, ou seja, uma matriz 3 por 3.

#### Como acessar os valores

O acesso depende do que se quer recuperar:

- **uma linha inteira:** usa-se o colchete uma só vez, com a posição da linha;
- **um elemento específico:** usam-se dois colchetes, o primeiro com a linha e o segundo com a coluna.

Também é possível combinar um índice positivo com um negativo, ou usar dois índices negativos:

| Acesso | O que recupera |
|---|---|
| `matriz[0]` | A linha zero inteira |
| `matriz[0][-1]` | O último item da linha zero, que no exemplo é `2` |
| `matriz[-1][-1]` | O último elemento da última linha |

É dessa forma que se representa uma matriz em Python sem utilizar nenhuma biblioteca externa, de terceiros.

### Fatiamento

Além do acesso direto por índice, a lista permite usar a sintaxe de fatiamento do Python, porque ela é uma sequência.

> [!definicao] Fatiamento
> Forma de acessar um conjunto de elementos de uma sequência passando um valor inicial e um valor final. É preciso informar pelo menos um dos dois.

Para relembrar como o **fatiamento** funciona, vale usar a string `"fatiamento"`, que é uma sequência de letras: `F`, `A`, `T`, `I`, `A`, `M`, `E`, `N`, `T`, `O`.

Para pegar só o `F` e o `A`, são necessários os elementos das posições zero e um. O Python tem uma sintaxe que facilita isso: basta escrever, entre colchetes, o valor inicial, dois-pontos e o valor final.

```python
"fatiamento"[0:2]
```

O resultado são as letras `F` e `A`. O valor final é `2`, a posição do `T`, mas o fatiamento chega até ela sem incluí-la. O último elemento obtido é, portanto, o da posição dois menos um, ou seja, a posição `1`, onde está o `A`.

Além da posição inicial e da posição final, a sintaxe de fatiamento com colchetes também aceita o **step**: o passo, ou seja, de quanto em quanto o Python pula para fazer cada acesso.

Os exemplos a seguir usam uma lista com a palavra Python dividida em letras:

```python
lista = ["P", "y", "t", "h", "o", "n"]
```

Como a contagem da lista começa em zero, as posições ficam assim:

| Posição | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Letra | P | y | t | h | o | n |

### O que é obrigatório informar

É obrigatório passar o inicial ou o final. Não é preciso passar os dois, mas, sem nenhum deles, ocorre um erro. Há um caso de exceção, usado para algo bem específico: tirar cópia. Ele aparece no fim desta explicação.

### Só o início: do ponto escolhido até o final

```python
lista[2:]
```

Contando 0, 1, 2, a posição 2 é o `t`, e é ali que o fatiamento começa. Quando não há nada depois dos dois pontos, o Python vai até o final da sequência. Por isso, o resultado é o `t` e todo o resto da lista: `t`, `h`, `o`, `n`.

### Só o final: do começo até o ponto de parada

```python
lista[:2]
```

Aqui, o espaço vazio está no começo, antes dos dois pontos. Nesse caso, o Python parte da posição 0 e segue até o ponto de parada informado, que é o 2, a posição do `t`.

O `t`, porém, não é retornado. É como se o final fosse sempre a posição informada menos 1: como 2 menos 1 dá 1, entram apenas as posições 0 e 1. O resultado é `P`, `y`.

> [!atenção] A posição final não é retornada
> A posição que você coloca no final nunca entra no resultado. Pense sempre nela como "a posição informada menos 1".

### Início e final juntos

```python
lista[1:3]
```

O fatiamento começa no `y`, na posição 1, e vai até o `h`, na posição 3. O `h` não é retornado, porque 3 menos 1 dá 2. O resultado é `y`, `t`.

### Início, final e step

```python
lista[0:3:2]
```

O primeiro argumento, por ser 0, poderia ser omitido: se ele fica vazio, o Python começa do 0 de qualquer forma.

Sem a última informação, o fatiamento de 0 a 3 andaria de 1 em 1, que é o padrão. Com o step 2, ele anda de 2 em 2:

- **posição 0**: é onde começa, então o `P` entra;
- **posição 1**: é pulada, porque o passo não é de 1 em 1;
- **posição 2**: o `t` entra;
- **posição 3**: é o ponto de parada e não é incluída, pois 3 menos 1 dá 2.

Por esse motivo, o resultado é apenas `P`, `t`.

### O caso de exceção: tudo vazio

```python
lista[:]
```

Este é o único caso em que não se passa o início, o fim nem o step. Com tudo vazio, o fatiamento vai da posição 0 até o fim da sequência e usa o passo padrão, já que nada foi informado. É essa a forma usada para tirar cópia.

Quando início, fim e passo ficam todos vazios, cada um assume o seu valor padrão:

| Parte do fatiamento | Quando fica vazia |
|---|---|
| Início | Começa no índice zero |
| Fim | Vai até o fim da string |
| Passo | É opcional e vale `1` |

Por isso, nesse caso, o fatiamento retorna uma **cópia exata** da lista, ou seja, da sequência:

```python
lista[::]
```

### Espelhando uma lista

Um truque útil do Python é inverter a lista, o que se costuma chamar de **espelhar** a sequência. Para isso, deixe o início vazio, o fim vazio e use `-1` como passo:

```python
lista[::-1]
```

O `-1` vai para o final da sequência e, a partir dali, volta lendo a lista ao contrário.

### Percorrendo uma lista com `for`

Depois de colocar os valores na lista, é preciso acessá-los. Para ver todos os valores que existem dentro dela, usamos um comando já conhecido: o `for`.

Passamos a lista, que é o iterável, e acessamos cada item pela variável declarada dentro do `for`:

```python
for carro in lista:
    print(carro)
```

Aqui, `carro` representa cada item da lista declarada antes, e o `print` exibe o seu conteúdo.

### Obtendo o índice com `enumerate`

Em alguns momentos, é necessário saber também o índice que está sendo percorrido no iterável. Para isso serve a função `enumerate`, que já apareceu antes no curso.

Ela recebe o iterável entre parênteses e retorna dois valores:

- um contador, que também começa em zero;
- o item da iteração.

```python
for indice, carro in enumerate(lista):
    print(f"{indice}: {carro}")
```

O resultado exibido é o índice, seguido de dois pontos e do item que está dentro da lista.

### Compressão de listas (list comprehension)

> [!definicao] List comprehension
> Também chamada de compressão de listas, é uma sintaxe usada principalmente para criar uma lista nova com base nos valores de uma lista existente.

A **list comprehension** é um bom recurso em dois cenários:

- **Filtro:** a partir de uma lista que já existe, criar uma nova lista removendo alguns valores. Um exemplo é partir de uma lista numérica e deixar parte dos números de fora.
- **Modificação dos valores:** gerar uma nova lista a partir de uma existente, aplicando uma função ou alguma modificação em todos os valores dela.

O filtro também pode ser feito com o `for`, como já vimos. A comprehension, porém, é um jeito melhor de fazer isso e é até mais performática quando o interpretador Python lê e executa o código.

#### Cenário de filtro: números pares

Imagine que queremos pegar todos os números pares de uma lista fornecida. Uma das formas de fazer isso começa com duas declarações:

- a lista de números, de onde sairão os valores pares;
- uma segunda lista, onde o resultado será armazenado.

Na versão tradicional do filtro de valores pares, declaramos a lista `numeros` e uma segunda lista, `pares`, que vai armazenar o resultado. Depois, fazemos uma iteração sobre a lista de números e, dentro dela, um `if` que verifica se o número mod 2 é igual a zero.

Se o número atende a essa condição, ele é par, e por isso é adicionado à lista `pares` com o `append`. O `append`, que ainda será visto com mais detalhe, é uma forma de adicionar novos valores a uma lista.

```python
numeros = [...]
pares = []

for numero in numeros:
    if numero % 2 == 0:
        pares.append(numero)
```

O resultado é a lista filtrada, só com os pares. Perceba, porém, quanto código foi necessário só para fazer esse filtro:

- duas listas declaradas;
- um `for`;
- um `if` dentro do `for`;
- uma instrução de `append`.

O Python tem uma versão muito mais interessante para isso: o *comprehension*.

### Filtrando com list comprehension

O **list comprehension** é uma forma de escrever, em uma única linha, o `for` e a função de filtro que geram uma nova lista. No primeiro momento ele parece mais complicado, mas fica claro quando é lido por partes.

A lista de números continua a mesma. O que muda é a instrução que gera a lista de pares:

```python
numeros = [...]
pares = [numero for numero in numeros if numero % 2 == 0]
```

Cada parte da instrução tem um papel:

| Parte | No exemplo | O que faz | Obrigatória? |
|---|---|---|---|
| Primeira: retorno | `numero` | Define o que vai compor a lista gerada | Sim |
| Segunda: iteração | `for numero in numeros` | Percorre o iterável; é exatamente o mesmo `for` da versão tradicional | Sim |
| Terceira: condição | `if numero % 2 == 0` | Filtra os valores que serão retornados | Não |

> [!atenção] Só as duas primeiras partes são obrigatórias
> É preciso retornar um valor para a lista que vai ser gerada e declarar um `for` passando o iterável desejado. Só com isso o comprehension já funciona. O `if` entra quando queremos fazer um filtro.

#### Como o Python lê a instrução

Embora o retorno apareça primeiro na escrita, ele é a última coisa a acontecer. O Python começa pela iteração e atribui cada item à variável `numero`. Antes de retornar o número, ele executa o `if`, porque há um declarado, e calcula o mod 2. Somente se o resultado for igual a zero, ou seja, se a condição for atendida, o valor é retornado.

```mermaid
flowchart LR
    A["Itera sobre numeros"] --> B["Atribui o item a numero"]
    B --> C{"numero % 2 == 0?"}
    C -->|"Sim"| D["Retorna numero para a nova lista"]
    C -->|"Não"| E["Não retorna o valor"]
```

### Modificando valores com list comprehension

Além de filtrar, o comprehension também serve para modificar os valores de uma lista. Imagine um código que eleve todos os números da lista ao quadrado.

Na versão tradicional, da mesma forma que antes, é preciso ter a lista de números e uma lista `quadrado`, que vai armazenar os valores elevados ao quadrado. O `for` passa por cada número da lista, e o `append` adiciona esse número já elevado ao quadrado:

```python
numeros = [...]
quadrado = []

for numero in numeros:
    quadrado.append(numero ** 2)
```

É um código normal e fácil de entender, mas que também pode ser escrito com comprehension:

```python
numeros = [...]
quadrado = [numero ** 2 for numero in numeros]
```

Aqui aparecem apenas as duas partes obrigatórias, o retorno e o `for`. Não há `if`, o que mostra que a terceira parte é mesmo opcional.

A modificação acontece no retorno: o `for` percorre cada número em `numeros` e, antes de retorná-lo, o eleva ao quadrado. Dessa forma, ao final de todo o laço, a nova lista já contém todos os números elevados ao quadrado.

### Métodos da lista

Além do que já vimos sobre listas, vale conhecer mais a fundo o que elas trazem pronto. A lista é uma **classe**, e essa classe tem vários métodos já prontos, que podemos simplesmente sair utilizando.

### Adicionar elementos: `append`

O método **`append`**, que já tinha aparecido antes, serve para adicionar um novo elemento à lista. Para usá-lo, executamos `lista.append` e passamos, entre parênteses, o elemento que queremos adicionar.

Aqui vale a mesma regra de sempre: a lista pode armazenar um objeto, por isso podemos passar qualquer objeto para o `append`, e ele será armazenado.

No exemplo da aula, são adicionados três objetos de tipos diferentes, um de cada vez:

- o objeto `1`;
- um objeto do tipo string, a palavra `"Python"`;
- um objeto do tipo lista, com os valores `40`, `30` e `20`.

```python
lista.append(1)
lista.append("Python")
lista.append([40, 30, 20])
```

No final, a lista contém os três objetos adicionados, inclusive a outra lista, que foi passada como um único objeto.

### Limpar a lista: `clear`

O método **`clear`** é utilizado quando queremos limpar a lista.

No exemplo, a lista é declarada e exibida, mostrando todos os seus valores. Em seguida, chamamos o `clear` e pedimos para exibir a lista novamente: agora ela está vazia.

```python
print(lista)
lista.clear()
print(lista)
```

### Copiar a lista: `copy`

Para entender o método **`copy`**, é preciso lembrar que a lista é um objeto **mutável**.

> [!definicao] Objeto mutável
> Se temos uma lista e a passamos para alguém utilizar em outra parte do código, tudo o que for feito nessa lista será refletido nela.

Isso ficará mais claro com o estudo de funções, que ainda será visto, pois uma lista também pode ser passada para uma função.

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Python 3 → Python`
