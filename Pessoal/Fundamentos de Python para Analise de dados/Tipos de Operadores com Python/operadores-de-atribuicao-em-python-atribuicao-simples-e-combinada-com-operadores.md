---
titulo: "Operadores de Atribuição em Python: Atribuição Simples e Combinada com Operadores Aritméticos"
tags: [python, operadores, variaveis, fundamentos, estudo]
data: 2026-12-21
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 10
conceitos: [Operadores de atribuição, Atribuição simples (=), Sobrescrita de variável, Atribuição com adição (+=), Atribuição combinada com operadores aritméticos, Divisão comum vs. divisão inteira (/= e //=), Atribuição com módulo (%=), Atribuição com exponenciação (**=)]
---

# Operadores de Atribuição em Python: Atribuição Simples e Combinada com Operadores Aritméticos

> [!resumo] Do que se trata
> A aula define operadores de atribuição como os usados para dar um valor inicial a uma variável ou sobrescrever o valor dela, e apresenta a atribuição simples com `=` e as atribuições combinadas `+=`, `-=`, `*=`, `/=`, `//=`, `%=` e `**=`, cada uma com exemplo. Na prática no VS Code, mostra a declaração e a sobrescrita de uma variável e encadeia operações sobre o mesmo valor, evidenciando que a divisão inteira aplicada a um float continua devolvendo float. Por fim, trata o módulo e a exponenciação com atribuição e resume os dois tipos de atribuição: a simples e a combinada com operador aritmético.

## Para lembrar

- **Operadores de atribuição servem para definir o valor inicial ou sobrescrever o valor de uma variável; o `=` tanto declara uma variável nova quanto substitui o valor de uma já existente.**
- **`saldo += 200` equivale a `saldo = saldo + 200`: a operação é feita sobre o valor atual e o resultado é guardado na própria variável (vale também para -=, *=, /=, //=, %=, **=).**
- **`/=` devolve ponto flutuante (500 /= 5 → 100.0), enquanto `//=` devolve o mesmo resultado sem a parte flutuante (500 //= 5 → 100).**
- **A divisão inteira só devolve inteiro quando o número dividido é inteiro; se o valor já é float (ex.: 102.5), `//= 2` resulta em 51 mas o tipo continua float.**
- **`%=` guarda o resto da divisão (510 %= 3 → 0, pois a divisão é exata; 510 %= 4 → 2) e `**=` eleva à potência (80 **= 2 → 6400).**

## O que esta nota responde

- Qual a diferença entre usar `=` e `+=` em Python?
- Por que `//=` às vezes devolve um float em vez de um inteiro?
- O que fazem os operadores `%=` e `**=` numa variável?

## Conceitos

**Operadores de atribuição** · **Atribuição simples (=)** · **Sobrescrita de variável** · **Atribuição com adição (+=)** · **Atribuição combinada com operadores aritméticos** · **Divisão comum vs. divisão inteira (/= e //=)** · **Atribuição com módulo (%=)** · **Atribuição com exponenciação (**=)**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Operadores de atribuição: tipos e exemplos | ▪▪ |
| Prática: sobrescrita, float e operadores | ▪▪ |
| Recado: repositório e comunidade | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Operadores de atribuição** | São operadores utilizados para definir um valor inicial ou sobrescrever o valor de uma variável. |
| **Operador de atribuição (=)** | O sinal de atribuição serve tanto para declarar uma variável que ainda não existe, atribuindo um valor a ela, quanto para substituir o valor de uma variável que já existe. |

## Pegadinhas

- Com saldo valendo 500, saldo /= 5 devolve 100.0 (ponto flutuante); saldo //= 5 devolve 100 (inteiro).
- A divisão inteira (//=) não devolve sempre um inteiro: se o número já for float, o resultado continua float (102.5 //= 2 dá 51, mas como float).
- Invertendo a ordem das divisões, os valores ficam os mesmos e só o tipo muda: 205 //= 2 dá 102 inteiro, em vez do 102.5 obtido com /= primeiro.
- saldo += 200 não é uma operação diferente de saldo = saldo + 200; é só a forma reduzida dela.
- Na atribuição simples (=) nenhuma operação é feita sobre o valor; na atribuição combinada a operação é feita sobre o valor atual e o resultado fica na própria variável.
- %= não guarda o quociente, guarda o resto da divisão: 500 %= 480 dá 20; 510 %= 3 dá 0.

## Teste-se

> [!question]- O que são operadores de atribuição?
> São operadores utilizados para definir um valor inicial ou sobrescrever o valor de uma variável.

> [!question]- A que equivale saldo += 200?
> Equivale a saldo = saldo + 200. O += é uma forma reduzida de somar o valor ao que já está na variável.

> [!question]- Qual a diferença entre /= e //= com saldo valendo 500 e divisor 5?
> saldo /= 5 resulta em 100.0, em ponto flutuante. saldo //= 5 resulta em 100, apenas o número inteiro.

> [!question]- A divisão inteira sempre devolve um valor do tipo inteiro?
> Não. Ela só devolve inteiro quando o número dividido é inteiro. Se o número já for float, como 102.5, o resultado continua float.

> [!question]- O que o operador %= guarda na variável?
> Guarda o resto da divisão. Com saldo valendo 500, saldo %= 480 resulta em 20.

> [!question]- Com saldo valendo 80, quanto vale saldo depois de saldo **= 2?
> Vale 6400, porque **= eleva o valor ao quadrado (exponenciação).

## Conteúdo

### Operadores de atribuição em Python

O objetivo desta aula é entender o que são os operadores de atribuição em Python e como utilizá-los. Como pré-requisito, é preciso ter o **Python** e o **VS Code** instalados.

> [!definicao] Operadores de atribuição
> São operadores utilizados para definir um valor inicial ou sobrescrever o valor de uma variável.

Existem vários tipos de atribuição. A seguir, cada um é apresentado com um exemplo de código.

### Atribuição simples

A **atribuição simples** usa o sinal de igual (`=`). Do lado esquerdo fica a variável; do lado direito, o valor que ela vai receber.

```python
saldo = 500
```

Aqui, o valor `500` é atribuído à variável `saldo`. Nenhuma operação é feita sobre o valor: ele apenas é guardado na variável. Ao exibir `saldo`, o resultado é `500`.

### Atribuição com adição

Na **atribuição com adição**, o valor é modificado no mesmo momento em que é atribuído. Primeiro, declara-se `saldo` com o valor inteiro `500`; depois, usa-se o operador `+=` para somar `200` a ele:

```python
saldo = 500
saldo += 200
```

O resultado é `700`. Por baixo dos panos, `saldo += 200` equivale a escrever:

```python
saldo = saldo + 200
```

O `+=` é, portanto, uma forma reduzida de somar o valor da atribuição ao valor que já está na variável.

### Os demais operadores de atribuição

Da mesma forma que existe a atribuição com adição, existem as atribuições com os outros operadores aritméticos:

- **subtração**: com `saldo` valendo `500`, `saldo -= 100` resulta em `400`;
- **multiplicação**: com `saldo` valendo `500`, `saldo *= 2` resulta em `1000`;
- **divisão**: com `saldo` valendo `500`, `saldo /= 5` resulta em `100`, porém em ponto flutuante (`100.0`);
- **divisão inteira**: dá o mesmo resultado da divisão, só que sem o ponto flutuante, retornando apenas o número inteiro (`100`);
- **módulo**: com `saldo` valendo `500`, `saldo %= 480` guarda o resto da divisão entre `500` e `480`, que é `20`;
- **exponenciação**: com `saldo` valendo `80`, `saldo **= 2` eleva o valor ao quadrado, resultando em `6400`.

```python
saldo = 500
saldo -= 100
```

```python
saldo = 500
saldo *= 2
```

```python
saldo = 500
saldo /= 5
```

```python
saldo = 500
saldo //= 5
```

```python
saldo = 500
saldo %= 480
```

```python
saldo = 80
saldo **= 2
```

| Operador | Operação | Valor inicial | Exemplo | Resultado |
|---|---|---|---|---|
| `=` | Atribuição simples | — | `saldo = 500` | `500` |
| `+=` | Adição | `500` | `saldo += 200` | `700` |
| `-=` | Subtração | `500` | `saldo -= 100` | `400` |
| `*=` | Multiplicação | `500` | `saldo *= 2` | `1000` |
| `/=` | Divisão | `500` | `saldo /= 5` | `100.0` (ponto flutuante) |
| `//=` | Divisão inteira | `500` | `saldo //= 5` | `100` (inteiro) |
| `%=` | Módulo (resto da divisão) | `500` | `saldo %= 480` | `20` |
| `**=` | Exponenciação | `80` | `saldo **= 2` | `6400` |

> [!atenção] A divisão com `/=` devolve um número em ponto flutuante (`100.0`); já a divisão inteira com `//=` devolve o mesmo resultado sem a parte flutuante (`100`).

### Praticando no VS Code

O sinal de atribuição é um conceito bem simples, e pode ser testado no VS Code, em um arquivo criado previamente para os operadores de atribuição.

Nesse arquivo, define-se uma variável e, em seguida, sobrescreve-se o seu valor. Para acompanhar o que acontece, coloca-se um `print(saldo)` depois da primeira atribuição e outro `print(saldo)` mais abaixo, começando pela atribuição simples:

```python
saldo = 500
print(saldo)
```

### Atribuição simples: declarar e sobrescrever

Nos dois casos o `print(saldo)` exibe a mesma variável. O objetivo aqui é mostrar a definição do operador de atribuição.

> [!definicao] Operador de atribuição (`=`)
> O sinal de atribuição serve tanto para declarar uma variável que ainda não existe, atribuindo um valor a ela, quanto para substituir o valor de uma variável que já existe.

O exemplo declara `saldo`, exibe o valor, atribui um novo valor à mesma variável e exibe de novo:

```python
saldo = 500
print(saldo)
saldo = 200
print(saldo)
```

Ao executar, o programa exibe primeiro `500` e depois `200`. Como se trata da mesma variável, `saldo`, a segunda atribuição sobrescreveu o valor anterior.

Se a execução der algum erro no terminal, basta fechá-lo pelo ícone da lixeira e mandar executar de novo. Um novo terminal é aberto e o código roda corretamente.

### Atribuição com operadores aritméticos

Os operadores aritméticos também podem ser combinados com a atribuição. Dessa forma, a operação é feita sobre o valor atual da variável e o resultado é guardado nela mesma. Funcionam assim:

- a adição;
- a subtração;
- a multiplicação;
- a divisão;
- a divisão inteira.

O exemplo continua com `saldo` valendo `200`. A sequência soma 10, subtrai 5, divide por 2, faz a divisão inteira por 2 e multiplica por 10. Há um `print(saldo)` depois de cada passo, separado por linhas em branco para ficar fácil de ler:

```python
saldo += 10
print(saldo)

saldo -= 5
print(saldo)

saldo /= 2
print(saldo)

saldo //= 2
print(saldo)

saldo *= 10
print(saldo)
```

Apesar do nome `saldo`, os valores não representam dinheiro. São números comuns.

| Operação | Valor exibido |
|---|---|
| `saldo += 10` | `210` |
| `saldo -= 5` | `205` |
| `saldo /= 2` | `102.5` |
| `saldo //= 2` | `51` (continua float) |
| `saldo *= 10` | `510` |

### Divisão inteira sobre um número float

Na primeira execução, a divisão comum (`/=`) já tinha transformado o valor em `102.5`, que é um float. A divisão inteira aplicada em seguida não devolveu um inteiro. O resultado foi `51`, mas o tipo continuou float. Depois, ao multiplicar por 10, o programa exibiu `510`.

> [!atenção] A divisão inteira só devolve um valor inteiro quando o número dividido é inteiro. Se o número já for float, como no exemplo anterior, o resultado continua sendo um float.

Para comprovar, a ordem das duas divisões foi invertida, com a divisão inteira antes da comum:

```python
saldo //= 2
print(saldo)

saldo /= 2
print(saldo)
```

Os valores ficam os mesmos e só o tipo muda. A sequência exibida foi `210`, `205` e depois `102`. Agora a divisão inteira foi aplicada sobre `205`, que é inteiro, e por isso retornou um valor inteiro em vez do `102.5` da primeira versão. Em seguida veio `51` e, por fim, `510`, como esperado.

### Módulo e exponenciação

Além desses operadores, há a atribuição com módulo, que guarda o resto da divisão. Partindo de `510`, o exemplo calcula o módulo por 3:

```python
saldo %= 3
print(saldo)
```

A divisão de 510 por 3 é exata, então o resto foi `0`. Trocando o divisor para 4, que não divide 510 de forma exata, o resto foi `2`:

```python
saldo %= 4
print(saldo)
```

O último operador é a exponenciação. Com `saldo` valendo `2`, o exemplo eleva o valor ao quadrado:

```python
saldo **= 2
print(saldo)
```

O valor exibido no final foi `4`.

### Resumo dos dois tipos de atribuição

Há, portanto, duas formas de atribuir valores:

- a **atribuição simples**, com `=`, que declara a variável ou substitui o valor dela;
- a **atribuição com operador aritmético** (`+=`, `-=`, `*=`, `/=`, `//=`, `%=`, `**=`), que faz a operação sobre o valor atual e guarda o resultado na própria variável.

O arquivo do exemplo está no repositório do curso. Vale baixá-lo, executá-lo localmente e fazer alterações para testar.

Para fixar esse conhecimento, baixe o arquivo disponível no repositório da aula, execute-o localmente e faça alterações nele. Se surgirem dúvidas, publique-as na comunidade, onde serão respondidas.

## Relacionado

- [[operadores-aritmeticos-e-precedencia-de-operadores-em-python]]
- [[linguagem-r-objetos-atribuicao-case-sensitivity-e-constantes-internas]]
- [[variaveis-e-constantes-em-python-declaracao-atribuicao-convencoes-e-boas-pratica]]
- [[operadores-de-comparacao-em-python]]

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Python 3 → Python`
