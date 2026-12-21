---
titulo: "Tipos de Dados em Python: Categorias, Numéricos, Booleanos, Strings e Modo Interativo"
tags: [python, fundamentos, variaveis, estruturas-de-dados, conceitos, estudo]
data: 2026-12-20
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 14
conceitos: [Tipo de dado, Tipos padrão do Python, Números inteiros (int), Ponto flutuante (float), Booleano (bool), String (str), Tipos como classes, Modo interativo do Python]
---

# Tipos de Dados em Python: Categorias, Numéricos, Booleanos, Strings e Modo Interativo

> [!resumo] Do que se trata
> A aula define tipo como o que informa ao interpretador as características e os comportamentos de um valor, ou seja, quais operações ele permite e quanto de memória ocupa. Em seguida, apresenta as categorias de tipos padrão mais comuns do Python (texto, numérico, sequência, mapa, coleção, booleano e binário) e detalha inteiros, ponto flutuante, booleanos e strings, testando-os no VS Code. Por fim, mostra que os tipos são implementados como classes e usa o modo interativo do terminal para experimentar expressões sem precisar de print.

## Para lembrar

- **O tipo define duas coisas para o interpretador: quais operações são possíveis com o valor e quanto espaço ele ocupa na memória.**
- **Tipos padrão mais comuns: str (texto); int, float e complex (numérico); list, tuple e range (sequência); dict (mapa); set e frozenset (coleção); bool (booleano); bytes, bytearray e memoryview (binário).**
- **set e frozenset são parecidos com a lista, mas não permitem elementos repetidos.**
- **Em Python, bool é uma subclasse de int: o zero equivale a falso e qualquer número diferente de zero equivale a verdadeiro.**
- **Digitar `python` no terminal abre o modo interativo, que exibe o resultado de cada expressão sem precisar de print (ex.: 11 + 10 mostra 21).**

## O que esta nota responde

- Para que servem os tipos de dados em Python e o que eles definem para o interpretador?
- Por que o booleano em Python é uma subclasse de int e quais valores contam como verdadeiro ou falso?
- Como usar o modo interativo do Python no terminal para testar código sem criar arquivo?

## Conceitos

**Tipo de dado** · **Tipos padrão do Python** · **Números inteiros (int)** · **Ponto flutuante (float)** · **Booleano (bool)** · **String (str)** · **Tipos como classes** · **Modo interativo do Python**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Conceito de tipo e categorias padrão | ▪▪ |
| Numéricos, booleanos, strings e testes práticos | ▪▪ |
| Classes, modo interativo e papéis dos tipos | ▪▪ |
| Tipo informa memória ao interpretador | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Tipo** | Os tipos servem para definir, para o interpretador, as características e os comportamentos de um valor ou objeto. |
| **Inteiro (int)** | Os números inteiros são representados pela classe int e possuem precisão ilimitada. |
| **Ponto flutuante (float)** | Os números de ponto flutuante servem para representar os números racionais; sua implementação é feita pela classe float. |
| **Booleano (bool)** | Representa verdadeiro ou falso e é implementado pela classe bool; em Python é uma subclasse de int. |
| **String (str)** | As strings, também chamadas de cadeias de caracteres, representam valores alfanuméricos; em Python são definidas pela classe str. |
| **Sequência** | Um conjunto de elementos em série. |
| **Mapa** | Uma estrutura de chave e valor; em Python, o dict. |
| **Modo interativo** | Permite testar código diretamente no terminal, sem criar um arquivo; abre-se digitando python no terminal. |

## Pegadinhas

- bool não é um tipo à parte de int: em Python o booleano é uma subclasse de int.
- Não é só o 1 que vale verdadeiro: qualquer número diferente de zero equivale a verdadeiro, e só o zero equivale a falso.
- set e frozenset são parecidos com a lista, mas não permitem elementos repetidos.
- Uma conta com float cujo resultado é 3 é exibida como 3.0, não como 3.
- Dos tipos numéricos, o menos utilizado é o complex; int e float são os mais usados.
- No modo interativo não é preciso usar print, porque o resultado de cada expressão aparece automaticamente; no arquivo .py é preciso usar print.

## Teste-se

> [!question]- Quais as duas funções do tipo apontadas no início da aula?
> Definir quais operações são possíveis com o valor e quanto espaço ele ocupa na memória.

> [!question]- Quais são os tipos numéricos padrão de Python?
> int (inteiro), float e complex.

> [!question]- Por que o booleano é subclasse de int em Python?
> Porque qualquer número diferente de zero representa verdadeiro e o zero representa falso.

> [!question]- Quais formas de delimitação criam uma string em Python?
> Aspas duplas, aspas simples, três aspas duplas ou três aspas simples.

> [!question]- Qual a diferença entre set/frozenset e lista?
> As coleções set e frozenset são parecidas com a lista, mas não permitem elementos repetidos.

> [!question]- Quais os papéis dos tipos na recapitulação da aula?
> Delimitar as possibilidades de operação, oferecer métodos, por serem implementados por classes, e informar ao interpretador quanto de memória será gasto para alocar o valor.

## Conteúdo

## Tipos de dados em Python

O objetivo desta aula é conhecer os tipos de dados mais utilizados em Python.

**Pré-requisitos:**

- Python instalado;
- VS Code.

**Roteiro da aula:**

- entender o que são tipos;
- entender a subdivisão dos tipos em Python, como tipos numéricos, booleanos e strings.

### O que são tipos

> [!definicao] Tipo
> Os tipos servem para definir, para o interpretador, as características e os comportamentos de um valor ou objeto.

Um **tipo** diz ao interpretador, por exemplo, "com este tipo sou capaz de realizar operações matemáticas" ou "este tipo, para ser armazenado em memória, consome 24 bytes". O tipo tem, por isso, uma função muito importante dentro de uma linguagem de programação, e no caso desta aula, dentro do Python.

Essa função se desdobra em dois pontos:

- **Quais operações são possíveis com o valor.** O tipo separa o que se pode fazer com cada valor informado. Se ele é um número, posso fazer uma operação matemática. Se não é um número, o tipo define quais outras operações podem ser realizadas com aquele objeto.
- **Quanto espaço o valor ocupa na memória.** Durante a execução do programa há consumo de memória, e o tipo determina quanto cada variável vai gastar.

### Os tipos mais comuns da linguagem

Python tem muitos tipos. Esta aula trata apenas dos **tipos padrão da linguagem**, os que já vêm com o Python, e deixa de fora os tipos que nós mesmos criamos. Também não apresenta todos os tipos padrão, só os mais comuns, aqueles usados com mais frequência no dia a dia.

| Categoria | Tipos |
|---|---|
| Texto | `str` (string) |
| Numérico | `int` (inteiro), `float`, `complex` |
| Sequência | `list` (lista), `tuple` (tupla), `range` |
| Mapa | `dict` |
| Coleção | `set`, `frozenset` |
| Booleano | `bool` (verdadeiro ou falso) |
| Binário | `bytes`, `bytearray`, `memoryview` |

#### Texto

Para texto, Python tem o tipo `str`, que chamamos de **string**.

#### Numérico

Os tipos numéricos são os que armazenam números: inteiro (`int`), `float` e `complex`.

#### Sequências

Uma **sequência** é um conjunto de elementos em série. Ela pode assumir várias formas:

- numérica e em ordem, como 1, 2, 3, 4, 5;
- de letras, como A, B, C, D;
- fora de ordem, como 1, 23, 45, −2, 0, 23;
- alfanumérica, como um texto.

> [!exemplo] O nome "Guilherme" como sequência
> A string "Guilherme" é uma sequência de letras: G, U, I, L, H, E, R, M, E. São essas letras que compõem a string.
> Se eu armazenar esse nome dentro de uma lista, cada letra vira um item: um item G, um item U, um item I, um item L, e assim sucessivamente.

Os tipos de sequência que o Python oferece para guardar e devolver esses elementos são a lista, a tupla e o `range`.

#### Mapas

Um **mapa** é uma estrutura de chave e valor. Em um registro de pessoa, por exemplo, `nome` é a chave e "Guilherme" é o valor; da mesma forma, `idade` é uma chave com o seu respectivo valor. Python também tem esse tipo de mapa, o `dict`.

#### Coleções

As coleções são `set` e `frozenset`. A aula não entra em detalhe sobre elas, mas, vistas de modo geral, são parecidas com a lista descrita acima, com uma diferença: **não permitem elementos repetidos**.

#### Booleano

O tipo **booleano** armazena apenas dois valores, verdadeiro ou falso. Por isso é usado basicamente para guardar o resultado de condições.

#### Binário

Para dados binários, Python tem os tipos `bytes`, `bytearray` e `memoryview`.

Esses são os tipos mais utilizados em Python.

Dessa lista de tipos, o menos utilizado é o **complexo**. No trabalho com números, usam-se muito mais `int` e `float`; os complexos ficam para situações mais específicas.

### Tipos numéricos

#### Números inteiros

O primeiro tipo numérico, e muito comum, é o **inteiro**: números como 1, 2, 3, 50, 1000, 1050, -1, -10 e -25.

> [!definicao] Inteiro (`int`)
> Os números inteiros são representados pela classe `int` e possuem precisão ilimitada.

São exemplos válidos de números inteiros: `10`, `100`, `-1`, `-10` e `-100`.

#### Números de ponto flutuante

Já os **números de ponto flutuante** servem para representar os números racionais. Sua implementação é feita pela classe `float`.

São exemplos válidos de números de ponto flutuante: `1.5`, `-10.1543`, `0.76`, um número bem grande e `0.002`.

> [!exemplo] O preço na vendinha
> Imagine um programa para uma vendinha. Ao cadastrar um produto, é preciso informar quanto ele custa. Se um saco de arroz custa 12 reais e 50 centavos, esse valor é representado em programação por um número de ponto flutuante. Escreve-se `12.5`, e o computador faz a representação matemática desse valor.

### Tipos booleanos e strings

Os tipos booleano e string são outros tipos muito importantes no dia a dia da programação.

#### Booleano

O **tipo booleano** representa verdadeiro ou falso e é implementado pela classe `bool`.

Em Python, o booleano é uma subclasse de `int`, porque qualquer número diferente de zero representa verdadeiro e o zero representa falso. São exemplos válidos de booleanos `True` e `False`.

Os números também funcionam como booleanos: o zero equivale a falso e qualquer outro número equivale a verdadeiro.

#### Strings

As **strings**, também chamadas de **cadeias de caracteres**, representam valores alfanuméricos. Em Python, elas são definidas pela classe `str`.

São exemplos válidos de string:

- `"Python"`, entre aspas duplas;
- `'Python'`, entre aspas simples;
- `"""Python"""`, entre três aspas duplas;
- `'''Python'''`, entre três aspas simples;
- outra string, com conteúdo diferente, entre aspas duplas.

Para criar uma string em Python, é preciso usar uma dessas formas de delimitação.

#### Comparação entre os tipos

| Tipo | Classe | Representa | Exemplos |
|---|---|---|---|
| Inteiro | `int` | Números inteiros, com precisão ilimitada | `10`, `100`, `-1`, `-10`, `-100` |
| Ponto flutuante | `float` | Números racionais | `1.5`, `-10.1543`, `0.76`, `0.002` |
| Booleano | `bool` (subclasse de `int`) | Verdadeiro ou falso | `True`, `False` |
| String | `str` | Valores alfanuméricos | `"Python"`, `'Python'`, `"""Python"""`, `'''Python'''` |

### Explorando os tipos no VS Code

Os tipos podem ser explorados na prática dentro do editor. Uma opção é criar um arquivo novo com extensão `.py` (na aula, chamado *tipos de dado*), salvá-lo e testar os tipos nele.

#### Inteiros na prática

A função `print` exibe o resultado na tela. Para testar uma soma de inteiros, escreve-se:

```python
print(1 + 10)
```

Ao executar o arquivo pelo botão de execução, o resultado exibido é `11`. Trocando o primeiro número por 11 e salvando:

```python
print(11 + 10)
```

O resultado passa a ser `21`. Isso também funciona com um número inteiro bem grande.

#### Ponto flutuante na prática

Com um número de ponto flutuante, o `print` também exibe o valor na tela. É possível somar um `float` com um número inteiro ou com outro número de ponto flutuante.

Em uma conta cujo resultado é 3, o Python exibe `3.0`. Essa é a representação do resultado como número de ponto flutuante.

O resultado é `3.0`, a representação em ponto flutuante.

### O tipo booleano

Outro tipo muito comum é o **booleano**, que admite apenas dois valores: verdadeiro ou falso.

```python
True
False
```

### O tipo string

Por fim, temos o tipo **string**, usado para representar texto.

| Tipo | Classe em Python | Exemplo |
|---|---|---|
| Número inteiro | `int` | `11` |
| Ponto flutuante | `float` | `1.0` |
| Booleano | `bool` | `True`, `False` |
| String | `str` | um texto |

### Por trás dos tipos: as classes

Cada tipo é mantido por uma classe: o inteiro pela classe `int`, o ponto flutuante pela `float`, a string pela `str` e o booleano pela `bool`. Cada classe tem a sua própria implementação e o seu inicializador, que define como ela pode ser utilizada.

Esse já é um assunto um pouco mais avançado. Mesmo assim, vale entender o que acontece por baixo dos panos: quando você escreve em Python o número `11`, por exemplo, a linguagem usa a implementação da classe `int` para criar esse número.

A classe `int` também recebe uma **base**. A base decimal é a padrão e é usada quando nenhuma base é informada. Também é possível trabalhar com outras bases, como a hexadecimal.

Para ver mais detalhes, você pode abrir a implementação da classe no VS Code. Basta segurar `Ctrl` e clicar sobre o nome da classe para ver a implementação e todos os métodos disponíveis. Por agora, não é preciso chegar a esse nível de detalhe. Basta saber que é assim que os valores são representados dentro do Python.

### O modo interativo do Python

O **modo interativo** permite testar código diretamente no terminal, sem criar um arquivo. Para abri-lo, digite no terminal:

```bash
python
```

Nesse modo, não é preciso usar `print` o tempo todo, porque o resultado de cada expressão aparece automaticamente. Por exemplo:

```python
11 + 10
```

O terminal exibe `21`. Na prática, você ganha uma calculadora. Além da soma, há outras operações, como multiplicação, subtração e divisão. Se você digitar uma string, o modo interativo também a exibe na tela. Isso torna o modo interativo um bom lugar para fazer experimentos.

### Recapitulando: para que servem os tipos

Os tipos têm três papéis importantes.

- **Delimitar as possibilidades de operação.** O tipo define o que o interpretador pode fazer com cada valor. Um número inteiro pode ser somado com outro número inteiro, mas não com uma letra.
- **Oferecer métodos.** Como cada tipo é implementado por uma classe, ele traz um conjunto de métodos. Com eles, é possível extrair informações e funcionalidades que o Python oferece para inteiros, `float`, booleanos, strings e outros tipos. Esses métodos serão vistos com mais detalhes adiante.

> [!exemplo] Quanto é 1 + Guilherme?
> Somar `1` com `"Guilherme"` não faz sentido: não existe resposta para "1 mais Guilherme". É exatamente esse tipo de operação que os tipos impedem, ao limitar o que pode ser feito com cada valor.

Outra função muito importante do tipo é informar ao interpretador quanto de memória será gasto para alocar aquele valor. O interpretador, por sua vez, faz essa alocação de memória no computador, de fato.

O interpretador faz, portanto, o meio de campo: é pelo tipo que ele consegue saber quanto de memória será necessário.

### Encerramento

Com isso, conhecemos os principais tipos de Python e como utilizá-los, o que prepara o caminho para a próxima aula.

## Relacionado

- [[tipos-de-dados-em-python-inteiros-flutuantes-complexos-strings-e-booleanos]]
- [[tipos-de-dados-em-sql-texto-numero-data-e-nulo-no-sql-server]]
- [[fundamentos-de-algoritmos-variaveis-tipos-de-dados-e-estruturas-de-controle]]

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Python 3 → Python`
