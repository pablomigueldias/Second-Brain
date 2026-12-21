---
titulo: "Operadores Aritméticos e Precedência de Operadores em Python"
tags: [python, operadores, fundamentos, matematica, variaveis]
data: 2026-12-21
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 16
conceitos: [Operadores aritméticos, Divisão comum e divisão inteira, Operador de módulo, Exponenciação, Precedência de operadores, Desempate da esquerda para a direita, Uso de parênteses em expressões]
---

# Operadores Aritméticos e Precedência de Operadores em Python

> [!resumo] Do que se trata
> A aula apresenta os operadores aritméticos do Python: adição (+), subtração (-), multiplicação (*), divisão comum (/), divisão inteira (//), módulo (%) e exponenciação (**). Em seguida, explica a precedência de operadores herdada da matemática e a regra de desempate da esquerda para a direita quando dois operadores têm a mesma precedência. Por fim, testa tudo no VS Code com variáveis e expressões maiores e mostra como os parênteses deixam explícita a ordem de execução ou a alteram.

## Para lembrar

- **A divisão comum (/) sempre retorna um float, e a divisão inteira (//) retorna só a parte inteira do resultado.**
- **O módulo (%) retorna o resto da divisão: 10 % 3 dá 1, e 20 % 10 dá 0 porque não sobra resto.**
- **A exponenciação usa ** (2 ** 3 = 8), e o Python segue a precedência da matemática: em x = 10 - 5 * 2 a multiplicação vem antes e x vale 0.**
- **Operadores com a mesma precedência, como * e /, são resolvidos da esquerda para a direita: 10 / 2 * 4 dá 20.**
- **É boa prática deixar a ordem explícita com parênteses, como em (10 / 2) + (25 * 2) - (2 ** 2), e mudar os parênteses de lugar muda a ordem de execução e pode mudar o resultado.**

## O que esta nota responde

- Qual a diferença entre / e // no Python?
- Em que ordem o Python resolve uma expressão como 10 - 5 * 2 ou 10 / 2 * 4?
- Para que servem os parênteses numa expressão aritmética em Python, se ele já respeita a precedência?

## Conceitos

**Operadores aritméticos** · **Divisão comum e divisão inteira** · **Operador de módulo** · **Exponenciação** · **Precedência de operadores** · **Desempate da esquerda para a direita** · **Uso de parênteses em expressões**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Operadores aritméticos e precedência matemática | ▪▪ |
| Ordem de precedência, desempate e prática | ▪▪ |
| Operadores com variáveis e parênteses explícitos | ▪▪ |
| Parênteses mudam resultado; funções; prática | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Operadores aritméticos** | Operadores que executam operações matemáticas, como adição, subtração, multiplicação e divisão. |
| **Módulo** | O operador de módulo, `%`, retorna o resto da divisão. |
| **Divisão comum** | Usa a barra `/`; ao dividir um número por outro, o resultado é sempre um `float`. |
| **Divisão inteira** | Repete o caractere de divisão, `//`, e retorna apenas a parte inteira do resultado. |

## Pegadinhas

- `/` é a divisão comum e sempre devolve `float`; `//` é a divisão inteira e devolve só a parte inteira.
- `**` não é multiplicação: é exponenciação (2 ** 3 = 8); a multiplicação é um único `*`.
- `10 - 5 * 2` dá 0, não 10, porque a multiplicação vem antes da subtração.
- `10 ** 2 * 2` dá 200 (exponenciação primeiro), mas `10 ** (2 * 2)` dá 10 mil.
- Multiplicação e divisão têm a mesma precedência; no empate, lê-se da esquerda para a direita, por isso `10 / 2 * 4` dá 20.
- ⚠ `%` não dá o quociente, dá o resto: 10 % 3 = 1.

## Teste-se

> [!question]- Qual a ordem de precedência dos operadores, da primeira à última?
> Parênteses, expoentes, multiplicação e divisão, e por último soma e subtração.

> [!question]- O que o Python faz quando dois operadores têm a mesma precedência?
> Lê a expressão da esquerda para a direita. Em `10 / 2 * 4`, faz primeiro a divisão (5) e depois a multiplicação, resultando em 20.

> [!question]- Qual o resultado de `10 % 3` e por quê?
> Dá 1. O 3 cabe três vezes em 10 e sobra uma unidade, que é o resto da divisão.

> [!question]- Qual o tipo do resultado da divisão com `/`?
> Sempre um `float`.

> [!question]- Quanto vale `print(10 + 5 * 4)` e quanto vale `print((10 + 5) * 4)`?
> O primeiro dá 30, porque a multiplicação é feita antes da soma. O segundo dá 60, porque os parênteses forçam a soma primeiro (15 vezes 4).

> [!question]- Quais são as duas funções dos parênteses numa expressão?
> Mudar de fato a ordem de execução e deixar claro, para quem lê, como a conta será resolvida, mesmo quando a precedência já determinaria essa ordem.

## Conteúdo

## Operadores aritméticos em Python

O objetivo desta aula é entender o que são os operadores aritméticos e como usá-los em Python. Para acompanhar, é preciso ter o Python e o VS Code instalados.

A aula se divide em duas etapas:

- conhecer os operadores aritméticos;
- discutir a precedência de operadores dentro da linguagem.

### O que são os operadores aritméticos

> [!definicao] Operadores aritméticos
> Operadores que executam operações matemáticas, como adição, subtração, multiplicação e divisão.

Os **operadores aritméticos** seguem a mesma lógica aprendida na escola. Para realizar uma operação, é preciso ter no mínimo dois fatores, um de cada lado do operador.

### Adição, subtração e multiplicação

Estas são as operações mais simples:

- a **adição** usa o caractere `+`;
- a **subtração** usa o caractere `-`;
- a **multiplicação** usa o asterisco `*`.

```python
1 + 1
10 - 2
4 * 3
```

Essas expressões resultam, respectivamente, em `2`, `8` e `12`.

### Divisão comum e divisão inteira

A divisão já apareceu de passagem na aula sobre conversões. Aqui o foco é a operação em si. O Python oferece duas formas de dividir:

- a **divisão comum** usa a barra `/`. Ao dividir um número por outro, o resultado é sempre um `float`;
- a **divisão inteira** repete o caractere de divisão, `//`. Ela retorna apenas a parte inteira do resultado.

### Módulo e exponenciação

Além dos operadores mais comuns, o Python tem o módulo e a exponenciação. Eles são usados com menos frequência, mas são muito úteis.

> [!definicao] Módulo
> O operador de módulo, `%`, retorna o resto da divisão.

Em `10 % 3`, o resultado é `1`. O número 3 cabe três vezes dentro de 10, e sobra uma unidade, que é o resto da divisão.

A **exponenciação** repete o caractere da multiplicação, `**`. Com ele, o Python entende que o primeiro valor deve ser elevado ao expoente indicado pelo segundo. Assim, 2³ é igual a 8:

```python
10 % 3
2 ** 3
```

### Resumo dos operadores

| Operação | Operador | Exemplo | Resultado |
|---|---|---|---|
| Adição | `+` | `1 + 1` | `2` |
| Subtração | `-` | `10 - 2` | `8` |
| Multiplicação | `*` | `4 * 3` | `12` |
| Divisão comum | `/` | — | um `float` |
| Divisão inteira | `//` | — | só a parte inteira |
| Módulo | `%` | `10 % 3` | `1` |
| Exponenciação | `**` | `2 ** 3` | `8` |

### Precedência de operadores

Na matemática, uma regra indica quais operações devem ser executadas primeiro. Essa regra é importante porque, ao analisar uma expressão, o valor final pode mudar conforme a ordem em que as operações são feitas. O Python segue essa mesma **precedência** definida na matemática.

```python
x = 10 - 5 * 2
```

> [!exemplo] Qual é o valor de `x`?
> Existem duas leituras possíveis para `x = 10 - 5 * 2`:
> - resolver primeiro a subtração: 10 menos 5 dá 5, e 5 vezes 2 dá 10. Nesse caso, `x` seria `10`;
> - resolver primeiro a multiplicação: 5 vezes 2 dá 10, e 10 menos 10 dá 0. Nesse caso, `x` seria `0`.
>
> Pela regra padrão da matemática, a multiplicação vem antes da subtração, e o resultado é `0`. Uma calculadora confirma esse valor ao receber a expressão `10 - 5 * 2`.

O Python chega ao mesmo resultado, `x = 0`, porque respeita a precedência matemática.

Formalizando, a definição matemática indica a seguinte ordem de precedência, da que executa primeiro para a que executa por último:

| Ordem | Operação |
|---|---|
| 1º | Parênteses |
| 2º | Expoentes |
| 3º | Multiplicação e divisão |
| 4º | Soma e subtração (menor precedência) |

### Exemplos de precedência

A expressão do slide em que o assunto começou realmente dá zero, como na calculadora. Isso mostra que o Python segue a ordem definida pela regra da matemática:

```python
10 - 5 * 2
```

Já para **forçar a subtração a acontecer primeiro**, mesmo ela tendo a menor precedência, coloca-se essa parte da expressão entre parênteses. A subtração é executada primeiro e resulta em 5, e só depois é feita a multiplicação:

```python
(10 - 5) * 2
```

Com uma **exponenciação**, ela é executada antes da multiplicação. A expressão abaixo calcula 10 ao quadrado, ou seja, 10 vezes 10, que dá 100. Multiplicado por 2, o resultado é 200:

```python
10 ** 2 * 2
```

Por outro lado, para fazer primeiro a conta que define a potência e só depois exponenciar, é preciso usar parênteses. Neste caso, 2 vezes 2 é calculado antes, e 10 é elevado à quarta, o que dá 10 mil (10 × 10 × 10 × 10):

```python
10 ** (2 * 2)
```

### Desempate: da esquerda para a direita

O último exemplo combina uma divisão e uma multiplicação, que têm a **mesma precedência**. Para esses casos existe uma segunda regra de desempate.

> [!atenção] Empate de precedência
> Quando dois operadores têm a mesma precedência, como a multiplicação e a divisão, a expressão é lida da esquerda para a direita.

Assim, primeiro é feita a divisão, que está à esquerda, e depois a multiplicação. 10 dividido por 2 dá 5, e 5 vezes 4 dá 20:

```python
10 / 2 * 4
```

### Na prática no VS Code

No VS Code, os testes ficam em um arquivo de operadores aritméticos. Em vez de repetir exatamente o slide, o exemplo declara duas variáveis, `produto1` com valor 10 e `produto2` com valor 20.

#### Adição

Para somar os valores, usa-se o sinal de mais. Ao executar, o resultado é 30:

```python
produto1 = 10
produto2 = 20
print(produto1 + produto2)
```

A expressão pode ter vários valores. Ao acrescentar mais 3.5 no final, o resultado passa a ser 33.5:

```python
print(produto1 + produto2 + 3.5)
```

A regra é sempre a mesma: o Python analisa a expressão, identifica a precedência dos operadores e faz a conta respeitando a ordem da esquerda para a direita quando houver empate de precedência.

#### Subtração

Para subtrair, usa-se o sinal de menos. O resultado é -10, um valor negativo, porque `produto2` vale 20, que é maior que os 10 de `produto1`:

```python
print(produto1 - produto2)
```

#### Divisão e divisão inteira

Em seguida, são criadas duas linhas, uma para a divisão e outra para a divisão inteira. Para deixar o exemplo mais claro, os valores das variáveis são invertidos. Ao executar novamente, o resultado é 2, vindo de 20 dividido por 10.

20 dividido por 10 é 2. Já a divisão inteira, logo abaixo, devolveu apenas a parte inteira do resultado.

### Multiplicação, exponenciação e módulo

Além da divisão e da divisão inteira, o exemplo inclui a multiplicação, a exponenciação e o módulo, todos aplicados aos mesmos dois valores, 20 e 10:

```python
print(20 / 10)
print(20 // 10)
print(20 * 10)
print(20 ** 10)
print(20 % 10)
```

| Operação | Operador | O que acontece com 20 e 10 |
|---|---|---|
| Divisão | `/` | dá 2 |
| Divisão inteira | `//` | mostra só o valor inteiro |
| Multiplicação | `*` | multiplica os dois valores |
| Exponenciação | `**` | dá um número bem grande, porque é 20 elevado à décima potência |
| Módulo | `%` | dá zero, porque não há resto |

O módulo dá zero porque a divisão de 20 por 10 resulta em exatamente duas partes de 10 (2 vezes 10 é 20) e não sobra nada.

Essas são as operações mais simples: envolvem só dois valores e não têm muita complexidade.

### Expressões maiores e a ordem de execução

Uma expressão pode ter mais de duas operações, como `10 + 5 * 4`. Esta ainda é fácil, mas, numa conta maior, quem bate o olho demora um pouco para entender em que ordem as operações vão ser executadas. O Python não tem problema com isso: basta exibir o valor com `print`, e ele calcula o resultado sem dificuldade.

```python
print(10 + 5 * 4)
```

O resultado é 30. A multiplicação é feita primeiro (5 vezes 4 dá 20) e depois a soma (20 mais 10 dá 30). Isso comprova que o Python respeita a precedência dos operadores.

### Forçando a ordem com parênteses

Quando se quer uma ordem diferente da precedência natural, colocam-se os parênteses. Para que a conta acima seja 15 vezes 4, a soma vai entre parênteses:

```python
print((10 + 5) * 4)
```

O resultado é 60, isto é, 15 vezes 4.

### Um exemplo com vários operadores

Numa expressão um pouco maior, com divisão, soma, multiplicação, subtração e exponenciação (o exemplo começou com 100 ao quadrado e trocou por um número menor):

```python
print(10 / 2 + 25 * 2 - 2 ** 2)
```

O resultado é 51. O Python começa pela exponenciação, que tem a maior precedência, e depois segue a sequência abaixo:

| Etapa | Operação | Resultado |
|---|---|---|
| 1 | `2 ** 2` | 4 |
| 2 | `25 * 2` | 50 |
| 3 | `10 / 2` | 5 |
| 4 | 5 + 50 | 55 |
| 5 | 55 − 4 | 51 |

O resultado bate. Escrita dessa forma, porém, a conta é chata de fazer de olho: primeiro é preciso identificar qual operador tem maior precedência e só depois ir resolvendo.

> [!atenção] Deixe a ordem explícita
> Mesmo que o Python resolva a expressão corretamente sem parênteses, é uma boa prática, e muito importante, deixar explícita no código a ordem de execução, como se faz no caderno de matemática.

Como se sabe que a divisão, a multiplicação e a exponenciação são executadas primeiro, elas já ficam separadas entre parênteses:

```python
print((10 / 2) + (25 * 2) - (2 ** 2))
```

O restante não precisa ser dividido. Depois dessas partes vêm uma adição e uma subtração, que têm a mesma precedência e, por isso, são executadas da esquerda para a direita. Executada de novo, a expressão não muda de valor.

Os parênteses, no entanto, podem ser colocados em outras posições. Ao mudá-los de lugar, a ordem de execução muda, e o valor da expressão fica completamente diferente.

Com os parênteses agrupando a subtração, o interpretador passa a resolver primeiro `2 - 2`, e o resultado muda completamente:

| Etapa | Operação | Resultado |
|---|---|---|
| 1 | 2 menos 2 | 0 |
| 2 | 0 elevado ao quadrado | 0 |
| 3 | 0 vezes 25 | 0 |
| 4 | 0 mais 5 | 5 |

O valor final da expressão passa a ser 5.

### Para que servem os parênteses

Os parênteses numa expressão têm duas funções:

- **mudar de fato a ordem de execução**: forçar que uma parte da conta seja resolvida antes do que a precedência normal determinaria, como no exemplo acima;
- **deixar claro como a conta será resolvida**: mesmo quando você conhece a precedência e sabe em que ordem a expressão seria calculada, os parênteses tornam essa ordem explícita para quem lê.

### Para praticar

O arquivo com os exemplos da aula está disponível no repositório do curso. Baixe-o, crie seus próprios exemplos, faça outras contas e manipule os resultados até entender bem todos os operadores e a precedência entre eles. Se surgirem dúvidas, envie-as na comunidade do curso.

## Relacionado

- [[linguagem-r-ambiente-replit-operadores-aritmeticos-e-escopo-em-machine-learning]]
- [[operadores-variaveis-e-estruturas-de-controle-em-algoritmos]]
- [[instalando-sublime]]
- [[instalacao-operacoes-basicas-e-estruturas-de-programacao-no-scilab]]

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Python 3 → Python`
