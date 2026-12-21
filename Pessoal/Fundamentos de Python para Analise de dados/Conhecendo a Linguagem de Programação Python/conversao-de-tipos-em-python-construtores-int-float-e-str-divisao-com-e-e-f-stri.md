---
titulo: "Conversão de Tipos em Python: Construtores int(), float() e str(), Divisão com / e // e f-strings"
tags: [python, variaveis, operadores, fundamentos, conceitos]
data: 2026-12-21
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 13
conceitos: [Conversão de tipos, Construtor de tipo, int(), float(), str(), Divisão com / e //, Concatenação de strings, f-string]
---

# Conversão de Tipos em Python: Construtores int(), float() e str(), Divisão com / e // e f-strings

> [!resumo] Do que se trata
> A aula mostra por que converter tipos em Python, como no caso de um preço guardado como string que não pode ser multiplicado. Ela ensina a converter entre inteiro, float e string com os construtores int(), float() e str(), a usar f-strings para concatenar variáveis em mensagens e a reconhecer quando uma conversão não é possível. Também compara a divisão com / e com //, mostrando que o operador escolhido muda o tipo do resultado, e pratica tudo no VS Code conferindo os tipos com type().

## Para lembrar

- **int() não arredonda: corta a parte decimal, então int(1.9) resulta em 1 e int(10.30) resulta em 10.**
- **Cada tipo tem um construtor com o próprio nome: float(100) devolve 100.0, float("10.10") devolve 10.1 e str(valor) transforma número em texto.**
- **Divisão com uma barra (/) devolve float (10 / 2 = 5.0); com duas barras (//) devolve apenas o número inteiro.**
- **Para concatenar, a outra parte também precisa ser string; com f-string basta pôr f antes das aspas e as variáveis entre chaves: f"idade {idade}, preço {preco}".**
- **type() informa a classe de uma variável e serve para confirmar se a conversão funcionou (ex.: int antes, str depois de str(valor)).**

## O que esta nota responde

- Como converto uma string com número para int ou float em Python?
- Qual a diferença entre dividir com / e com // em Python?
- O int() arredonda ou corta as casas decimais de um float?

## Conceitos

**Conversão de tipos** · **Construtor de tipo** · **int()** · **float()** · **str()** · **Divisão com / e //** · **Concatenação de strings** · **f-string**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Conversão de tipos, construtores e divisão | ▪▪ |
| str, f-string e conversão de strings | ▪▪ |
| Construtores int, float, str e divisão | ▪▪ |
| Recado sobre comunidade do curso | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Conversão de tipos** | Transformar o tipo de dado de uma variável em outro. É necessária sempre que um valor está guardado num tipo que não serve para a operação desejada. |
| **Concatenar** | Juntar strings, como unir uma mensagem de texto ao valor de uma variável. |
| **Construtor sobrecarregado** | Construtor que aceita vários tipos de dados como entrada e sabe devolver o valor no tipo dele. O float aceita uma string ou um inteiro e devolve um float; o int também aceita vários tipos de dados. |
| **Operador //** | Operador de divisão que indica que queremos só a parte inteira do resultado, sem o ponto flutuante. |

## Pegadinhas

- int() não arredonda, corta a parte decimal: int(1.9) dá 1, não 2.
- Com / (uma barra) a divisão de inteiros dá float (10 / 2 = 5.0); com // (duas barras) devolve apenas o inteiro.
- // não significa 'dividir duas vezes'; é um único operador que retorna só a parte inteira.
- int() trabalha por padrão na base 10 e gera erro ao receber uma string com número de ponto flutuante; para isso o certo é float().
- str(10.10) não aparece entre aspas na saída; a mudança está no tipo, não na aparência, e se confirma com type().
- Uma variável pode ter valor numérico e ser do tipo string ("10.50"); aí multiplicar por 2 não dá o resultado esperado.

## Teste-se

> [!question]- Qual o resultado de int(1.9)?
> 1. O int() não arredonda: corta a parte decimal e a ignora.

> [!question]- Qual a diferença entre preco / 2 e preco // 2 com preco = 10?
> preco / 2 dá 5.0, um ponto flutuante. preco // 2 retorna apenas o número inteiro.

> [!question]- Como se escreve uma f-string?
> Coloca-se um f no início da string e escreve-se entre chaves {} o nome de cada variável, como f"idade {idade}, preço {preco}".

> [!question]- Como confirmar que str(10) virou string, se a saída não mostra aspas?
> Usando type(), que informa a classe da variável; aplicado ao resultado, mostra str.

> [!question]- O que acontece ao executar float("Python")?
> Ocorre um erro informando que não é possível converter a string Python para float, porque ela não é um número válido.

> [!question]- O que é um construtor sobrecarregado?
> É um construtor que aceita vários tipos de dados como entrada e devolve o valor no tipo dele, como o float, que aceita string ou inteiro.

## Conteúdo

### Conversão de tipos em Python

**Conversão de tipos** é transformar o tipo de dado de uma variável em outro. Ela é necessária sempre que um valor está guardado num tipo que não serve para a operação desejada. O objetivo desta aula é aprender a converter os tipos das variáveis em Python:

- converter uma string para um tipo numérico;
- converter um tipo numérico em string;
- converter um tipo numérico para booleano e vice-versa.

Para acompanhar, é preciso ter o Python instalado na máquina e o VS Code.

### Por que converter tipos

Em alguns momentos, uma variável precisa ser tratada de forma diferente do tipo em que foi armazenada. O caso típico são variáveis do tipo string que guardam números, mas com cujo valor precisamos fazer alguma operação matemática.

> [!exemplo] O preço do produto guardado como texto
> Imagine uma variável que armazena o valor de um produto, um número de ponto flutuante. Queremos descobrir quanto pagaríamos no total levando duas unidades. Ao fazer a multiplicação por 2, descobrimos que a variável é do tipo string, e a conta não dá certo. A variável tem um valor numérico, mas o seu tipo de dado é string, e isso impede que o operador matemático de multiplicação produza o resultado esperado.

### De inteiro para float

A conversão de inteiro para ponto flutuante usa o **construtor** do tipo. Cada tipo tem o seu construtor, e o do tipo float se chama `float`. Basta passar a ele um valor inteiro.

No exemplo, a variável `preco` recebe o valor `10`. Ao passá-la para o construtor `float`, ele devolve `10.0`, ou seja, o inteiro foi convertido em ponto flutuante:

```python
preco = 10
float(preco)
```

Outra forma de fazer essa conversão é pela divisão: quando se divide um valor inteiro por outro valor, o resultado é um ponto flutuante. Esse mecanismo é detalhado mais adiante.

### De float para inteiro

A conversão inversa segue a mesma lógica, agora com o construtor `int`, ao qual se passa um valor float.

No exemplo, `preco` vale `10.30`. Ao atribuir `int(preco)` à própria variável `preco` e exibi-la novamente, o resultado é `10`, sem os 30 centavos. O construtor cortou a parte decimal ao converter:

```python
preco = 10.30
preco = int(preco)
print(preco)
```

### Conversão por divisão: `/` e `//`

A divisão também altera o tipo do resultado, e o operador escolhido faz diferença. Declarando novamente a variável `preco` com valor `10`:

- `preco / 2`, com uma barra, dá como resultado `5.0`, um ponto flutuante;
- `preco // 2`, com duas barras, retorna apenas o número inteiro.

```python
preco = 10
preco / 2
preco // 2
```

| Operador | Exemplo | Resultado |
|---|---|---|
| `/` (uma barra) | `preco / 2` | ponto flutuante (`5.0`) |
| `//` (duas barras) | `preco // 2` | apenas o número inteiro |

Por isso, ao dividir um número inteiro por outro número inteiro usando duas barras, o resultado continua inteiro. Já com uma barra, ele vira float.

### De número para string

Converter um número em string é útil quando se quer fazer uma formatação ou exibir uma mensagem para o usuário. Nesse caso, é preciso juntar o texto da mensagem com a variável.

> [!definicao] Concatenar
> Juntar strings, como unir uma mensagem de texto ao valor de uma variável.

A concatenação exige que a outra parte também seja uma string; não é possível colocar um número diretamente nela.

### Converter número para string

No exemplo da aula, há duas variáveis: `preco`, com o valor `10.50`, e `idade`, com o valor `28`. Primeiro, os valores são exibidos para conferência e, em seguida, convertidos para string:

```python
preco = 10.50
idade = 28
print(preco)
print(idade)
print(str(preco))
print(str(idade))
```

Na tela, quase não há diferença entre o valor original e o convertido, porque o interpretador exibe os dois da mesma forma. A mudança está no tipo, não na aparência.

Essa é a primeira forma de conversão: usar o **construtor `str`**. O padrão é sempre o mesmo: chama-se o construtor do tipo desejado e passa-se a ele o valor a converter. A conversão entre todos os tipos funciona assim.

### Formatar a string com variáveis (f-string)

A segunda forma é formatar a string já inserindo as variáveis nela. Para isso, são necessárias duas coisas:

- definir a string colocando um `f` no início dela, para indicar que ela vai receber variáveis;
- escrever entre chaves `{}` o nome de cada variável que se quer concatenar.

```python
print(f"idade {idade}, preço {preco}")
```

Nesse exemplo, são concatenadas as variáveis `idade` e `preco`, e o resultado exibido é `idade 28, preço 10.5`.

| Forma | Como se escreve | Ideia |
|---|---|---|
| Construtor `str` | `str(preco)` | Passa-se o valor ao construtor do tipo desejado |
| f-string | `f"idade {idade}"` | `f` antes da string e variável entre chaves |

### Converter string para número

O caminho inverso também é possível e é muito usado no dia a dia. Com frequência um número chega ao programa em formato de string, e é preciso convertê-lo de volta para fazer operações com ele. Esse é o mesmo exemplo apresentado no primeiro slide, no início da aula.

```python
preco = "10.50"
idade = "28"
print(float(preco))
print(int(idade))
```

Aqui se usa novamente o construtor `float`, que devolve `10.50` como tipo `float`. Logo abaixo, `idade` é passada ao construtor `int`.

> [!definicao] Construtor sobrecarregado
> Construtor que aceita vários tipos de dados como entrada e sabe devolver o valor no tipo dele. O `float` aceita uma string ou um inteiro e devolve um `float`. O `int` também aceita vários tipos de dados.

### Quando a conversão não é possível

Nem sempre é possível converter um tipo em outro. No exemplo da aula, `preco` guarda o texto `"Python"`. Isso não é um número válido: é uma sequência de caracteres, uma palavra, sem nenhum valor numérico.

```python
preco = "Python"
print(float(preco))
```

Ao tentar converter `preco` para `float`, ocorre um erro. A mensagem informa que não é possível converter a string `Python` para `float`.

> [!atenção] O Python sempre tenta fazer a conversão. Se ela não for possível, ele lança um erro.

### Praticando no VS Code

Os exemplos passam então a ser codificados no VS Code. O primeiro passo é criar um novo arquivo e salvá-lo com um nome ligado ao assunto, começando por "Convertendo". Assim fica mais fácil associar o arquivo à aula correspondente.

O primeiro tema a codificar são os construtores, para converter uma variável.

Para converter uma variável do tipo `float` em número inteiro, usamos o construtor `int()`.

### Convertendo para inteiro com `int()`

O construtor `int()` recebe um valor e devolve só a **parte inteira** dele. Ao converter um `float` que começa em 1, o resultado é apenas `1`. Com o valor `1.9` acontece a mesma coisa:

```python
int(1.9)
```

O resultado continua sendo `1`. O `int()` não arredonda: ele corta a parte decimal e a ignora. Por isso, a quantidade de casas decimais não importa, e o resultado é sempre `1`.

O `int()` também aceita um valor em forma de string, desde que a string represente um número válido. Um número inteiro passado como string é convertido normalmente.

Esse construtor trabalha, por padrão, na **base 10**, a base decimal. É por isso que ele gerou erro ao receber uma string com número de ponto flutuante: ele não faz essa conversão.

### Convertendo para ponto flutuante com `float()`

Para converter uma string que representa um número com casas decimais, o construtor certo é o `float()`:

```python
float("10.10")
```

O resultado é `10.1`. O zero final é descartado porque `10.1` e `10.10` são o mesmo número.

O `float()` também aceita um número inteiro:

```python
float(100)
```

Nesse caso, o resultado é `100.0`.

### Convertendo para texto com `str()`

O último construtor visto é o `str()`, que converte um valor em string:

```python
str(10.10)
```

Na saída, não dá para ver que o resultado é uma string, porque ele não aparece entre aspas. Para confirmar o tipo de uma variável, usamos `type()`, que informa a sua classe. Aplicado ao resultado da conversão, ele confirma que o valor é uma string.

Para deixar a diferença mais clara, o exemplo pode ser separado em duas variáveis: o valor original e o valor convertido.

```python
valor = 10
valor_str = str(valor)
print(type(valor))
print(type(valor_str))
```

O primeiro `type()` informa que `valor` é um inteiro (`int`), o que está certo, porque foi atribuído o número `10`. O segundo informa que `valor_str` é uma `str`, ou seja, uma string, o que também está certo, porque foi esse o tipo para o qual convertemos.

| Construtor | Converte para | Exemplo da aula | Resultado |
|---|---|---|---|
| `int()` | inteiro | `int(1.9)` | `1` |
| `float()` | ponto flutuante | `float("10.10")` | `10.1` |
| `float()` | ponto flutuante | `float(100)` | `100.0` |
| `str()` | string | `str(valor)` com `valor = 10` | tipo `str` |

### Divisão: `/` e `//`

A divisão também envolve tipos. Dividir um número inteiro por outro número inteiro com o operador `/` resulta em um `float`.

Já com o operador `//`, a mesma divisão devolve um inteiro. Esse operador indica que queremos só a parte inteira do resultado, sem o ponto flutuante.

> [!atenção] Não confunda
> O `//` não significa "dividir duas vezes", o que daria a impressão de um resultado como 25. Ele é um único operador de divisão que retorna apenas a parte inteira do resultado.

### Fechamento

Essas são as principais conversões usadas no dia a dia. O link do repositório com o código da aula está disponível: vale pegar o arquivo, analisá-lo, alterá-lo e criar os próprios exemplos. Dúvidas podem ser enviadas na comunidade do curso.

Em caso de dúvida, envie sua pergunta na comunidade do curso, onde a equipe estará disponível para ajudar.

## Relacionado

- [[tipos-de-dados-em-python-inteiros-flutuantes-complexos-strings-e-booleanos]]
- [[tipos-de-dados-em-python-categorias-numericos-booleanos-strings-e-modo-interativ]]
- [[fundamentos-de-algoritmos-variaveis-tipos-de-dados-e-estruturas-de-controle]]
- [[variaveis-e-constantes-em-python-declaracao-atribuicao-convencoes-e-boas-pratica]]
