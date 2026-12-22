---
titulo: "Estruturas de Repetição em Python: for, range, while, break e continue"
tags: [python, fundamentos, algoritmos, conceitos, estudo]
data: 2026-12-22
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 33
conceitos: [Estruturas de repetição, Laço for, Função range e argumento step, for ... else, Laço while, Loop infinito, break, continue]
---

# Estruturas de Repetição em Python: for, range, while, break e continue

> [!resumo] Do que se trata
> A aula define estruturas de repetição como forma de repetir um trecho de código por um número conhecido de vezes ou até uma expressão lógica ser satisfeita, e mostra por que elas evitam código duplicado. Apresenta o comando for percorrendo textos e a função range (com início, fim e step, como na tabuada do 5), além do for ... else. Em seguida cobre o while com um menu de caixa eletrônico, o else no while, o uso de break em laços infinitos e no for, e o continue para pular situações, comparando break e continue.

## Para lembrar

- **Estruturas de repetição repetem um trecho de código um número de vezes que pode ser conhecido previamente (for) ou determinado por uma expressão lógica (while).**
- **O bloco else do for é executado quando o laço termina, mesmo que o laço não rode nenhuma vez (ex.: texto vazio).**
- **Use for quando se conhece o tamanho do objeto iterável a percorrer (texto, range); use while para repetir enquanto uma condição for verdadeira, sem número fixo de repetições.**
- **O uso mais comum do break é encerrar um laço infinito, geralmente feito com while, a partir de uma condição de parada definida dentro dele.**
- **break interrompe o laço inteiro; continue pula apenas a iteração atual e segue para a próxima (ex.: exibir só os números ímpares).**

## O que esta nota responde

- Quando devo usar for e quando devo usar while em Python?
- Como funciona a função range com o argumento step?
- Qual a diferença entre break e continue dentro de um laço?

## Conceitos

**Estruturas de repetição** · **Laço for** · **Função range e argumento step** · **for ... else** · **Laço while** · **Loop infinito** · **break** · **continue**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Conceito e motivação das repetições | ▪▪ |
| Comando for e objetos iteráveis | ▪▪ |
| Vogais, for else e range | ▪▪ |
| Range: limites, range object, step | ▪▪ |
| Parâmetro end e comando while | ▪▪ |
| If×while, else, loop infinito, break | ▪▪ |
| Break no for e continue | ▪▪ |
| Ordem de continue e break | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Estruturas de repetição** | Estruturas usadas para repetir um trecho de código um determinado número de vezes. Esse número pode ser conhecido previamente ou determinado por meio de uma expressão lógica. |
| **Comando for** | Comando utilizado para percorrer um objeto iterável. Faz sentido usá-lo quando sabemos o número exato de vezes que o bloco de código deve ser executado, ou quando queremos percorrer um objeto iterável. |
| **Objeto iterável** | Estrutura cujos itens podem ser visitados um de cada vez, em sequência, como uma string percorrida letra a letra. |
| **Laço** | Cada repetição de uma estrutura de repetição. |
| **range** | Função built-in do Python usada para produzir uma sequência de números inteiros a partir de um início inclusivo até um fim exclusivo. Com range(i, j), são produzidos i, i + 1, i + 2, …, até j - 1. |
| **Range object** | Objeto do tipo range que a função range retorna. Ele representa a sequência de números, mas não exibe os valores quando é mostrado no terminal. |
| **while** | Comando usado para repetir um bloco de código várias vezes, com a mesma ideia do for. Faz sentido usá-lo quando não sabemos o número exato de vezes que o bloco deve ser executado. |
| **Loop infinito** | Um laço que executa enquanto a condição for verdadeira, com uma condição que nunca deixa de ser verdadeira. A forma mais comum de escrevê-lo é while True:. |
| **break** | Palavra reservada que corta a execução de um laço de repetição quando alguma condição é atendida. |

## Pegadinhas

- O fim do range é exclusivo: range(0, 10) gera 0 a 9, não até 10. O último número é sempre o valor final menos 1.
- range não devolve uma lista, devolve um range object. Para ver os valores é preciso converter com list(range(...)).
- range(10) e range(0, 10) têm o mesmo efeito, porque o início omitido é 0.
- Em range(0, 51, 5), o stop é 51 para que o 50 entre na sequência.
- O repita não é sintaxe de Python. Ele serve apenas para entender a ideia de repetição.
- O if testa a condição e executa o bloco uma única vez. O while executa o bloco toda vez que a condição for atendida.

## Teste-se

> [!question]- Quando usar for e quando usar while?
> Use o for quando se sabe de antemão o número de repetições ou quando se quer percorrer um objeto iterável. Use o while quando não se sabe quantas vezes o bloco vai executar e se quer repetir até algo acontecer.

> [!question]- Quais números range(0, 51, 5) gera?
> Gera 0, 5, 10, 15, 20, 25, 30, 35, 40, 45 e 50. Para no 50 porque o 51 é exclusivo.

> [!question]- O que aparece ao digitar só range(4) no terminal, e como ver os valores?
> Aparece apenas o range object, sem os números. Para ver os valores, converta com list(range(4)), que exibe 0, 1, 2 e 3.

> [!question]- Qual a diferença entre break e continue?
> O break encerra a estrutura de repetição quando a condição é atendida. O continue ignora o restante do bloco naquela volta e segue para a próxima.

> [!question]- Por que o while com continue para pares antes do teste do 10 nunca termina?
> Porque 10 é par: ele cai no continue, que pula o restante do bloco, e o if numero == 10 com o break nunca é executado. A correção é testar o 10 antes.

> [!question]- Para que serve o parâmetro end no print?
> Ele define o caractere que vai depois de cada valor. Assim, os números ficam um ao lado do outro em vez de cada um ficar em uma linha.

## Conteúdo

## Estruturas de repetição

Esta aula apresenta as estruturas de repetição e mostra quando devemos usá-las. São duas: o `for` e o `while`.

### Pré-requisitos e roteiro

Para acompanhar, é preciso ter o Python e o VS Code instalados e configurados na máquina.

A aula está dividida em três etapas:

- entender o que são as estruturas de repetição;
- conhecer o comando `for` e a função built-in `range`;
- conhecer o comando `while`.

### O que são as estruturas de repetição

> [!definicao] Estruturas de repetição
> Estruturas usadas para repetir um trecho de código um determinado número de vezes. Esse número pode ser conhecido previamente ou determinado por meio de uma expressão lógica.

As **estruturas de repetição** permitem repetir um trecho de código de duas formas.

Na primeira, já se sabe de antemão quantas vezes o código deve rodar. Por exemplo, quero executar um trecho de código 100 vezes seguidas.

Na segunda, esse número não é conhecido. O código se repete até que um valor seja informado, ou até que uma variável alcance o valor especificado na condição.

> [!exemplo] O incrementador
> Imagine um código que funciona como incrementador: a cada execução, ele soma 1 a um contador. Você quer repeti-lo até que o valor do contador chegue a 10. Nesse caso, a repetição não é definida por um número fixo de vezes, e sim pela condição de o contador atingir 10.

| Forma de repetir | Como se decide quantas vezes repetir | Exemplo |
|---|---|---|
| Número conhecido previamente | O número de repetições já é sabido antes da execução | Executar um trecho 100 vezes |
| Expressão lógica | Repete até que um valor seja informado ou uma variável alcance o valor da condição | Somar 1 até o contador atingir 10 |

### Um exemplo sem repetição

Para ver por que essas estruturas são necessárias, considere um programa sem repetição. O comentário do código descreve o objetivo: "recebo o número do teclado e exibo os dois números seguintes".

O usuário informa um número inteiro. O programa exibe esse número e, em seguida, os dois próximos números da sequência. Se o usuário informar `3`, por exemplo, o programa deve exibir `4` e `5`.

A primeira forma de resolver é pedir o valor ao usuário e guardá-lo em `a`. Depois, usa-se o operador de adição para somar 1 a `a` e exibir o resultado, e repete-se essa operação mais uma vez:

```python
a = int(input())
print(a)
a = a + 1
print(a)
a = a + 1
print(a)
```

Esse exemplo simples funciona. Agora suponha que o programa precise ser alterado para exibir os quatro próximos números em vez de dois. Será preciso repetir o trecho de soma e exibição mais duas vezes, somando 1 quatro vezes no total.

Com quatro números, o problema ainda é pequeno. Se forem os 100 próximos números da sequência, porém, o mesmo trecho teria de ser escrito 100 vezes, e o programa ficaria enorme. Por isso precisamos de um jeito melhor de resolver o problema, e é aí que entram as estruturas de repetição.

### O mesmo exemplo com repetição

Para mostrar a ideia, o mesmo exemplo é reescrito com uma estrutura de repetição genérica, chamada `repita`.

> [!atenção] O `repita` não é sintaxe de Python. Ele não é escrito dessa forma na linguagem e serve apenas para entender a ideia da repetição.

O programa começa da mesma forma, pedindo o valor ao usuário. A diferença está no passo seguinte: em vez de escrever um `print` atrás do outro, repetindo a soma e a exibição várias vezes, usa-se a estrutura de repetição.

Em vez de exibir um monte de `print`, repetindo e somando várias vezes, eu escrevo o algoritmo de forma que ele repita duas vezes só o trecho de código que precisa ser repetido. Nesse trecho, pego a variável `a`, incremento seu valor em um e exibo o resultado, e faço isso *n* vezes. É isso que define uma **estrutura de repetição**: um bloco de código que é executado repetidamente, sem precisar ser reescrito a cada vez.

### A estrutura `for` no Python

Agora vamos ver como fazer isso em Python. A primeira estrutura de repetição que vamos estudar é o `for`.

> [!definicao] Comando `for`
> Comando utilizado para percorrer um objeto iterável. Faz sentido usar o `for` quando sabemos o número exato de vezes que o bloco de código deve ser executado, ou quando queremos percorrer um objeto iterável.

Por isso, o `for` funciona bem em duas situações: quando sabemos de antemão quantas vezes o código vai ser executado, ou quando temos uma estrutura passível de repetição, que pode ser percorrida item a item.

### Exemplo: percorrendo um texto

No exemplo da aula, o programa pede ao usuário que informe um texto. Ele pode digitar qualquer coisa: "Python", "Guilherme", outro texto qualquer ou até uma poesia. Além disso, o código tem uma constante com as vogais. Em seguida, o programa percorre o texto que o usuário informou.

Isso é possível porque uma string em Python é um **objeto iterável**, ou seja, uma estrutura cujos itens podem ser visitados um de cada vez, em sequência. A string `Python`, por exemplo, é formada pelos itens P, Y, T, H, O, N. Cada posição dessa string pode ser percorrida sequencialmente: primeiro o P, depois o Y, depois o T, depois o H, depois o O e, por fim, o N. O `for` sabe fazer exatamente isso: se passarmos o texto para ele, o `for` percorre item a item, letra a letra.

### As duas partes do `for`

O `for` tem basicamente duas partes:

- **o objeto iterável** que se quer percorrer (no exemplo, o texto);
- **a variável que representa o item** que está sendo iterado naquele momento (no exemplo, `letra`).

Cada repetição é chamada de **laço**. Com o texto `Python`, a variável `letra` recebe um valor diferente a cada laço:

| Laço | Valor de `letra` |
|------|------------------|
| 1º | P |
| 2º | Y |
| 3º | T |
| 4º | H |
| 5º | O |
| 6º | N |

Para visualizar isso no VS Code, crie um arquivo e salve-o com o nome "estrutura repetição for". Ainda sem código Python, escreva nele só o texto `Python` e acompanhe a sequência acima. Na primeira execução do laço, `letra` vale P. Na segunda vale Y, na terceira T, na quarta H, depois O e, por último, N.

Nessa parte, portanto, o `for` faz uma atribuição: ele lê sequencialmente cada item da estrutura iterável e o coloca, um a um, dentro da variável definida no comando.

> [!atenção] `letra` é só o nome que foi dado à variável. Ela pode ter qualquer nome, porque não existe um nome fixo obrigatório.

Continuando o exemplo, o programa percorre o texto letra a letra, atribui cada item à variável `letra` e transforma essa letra em maiúscula com `upper`, que pega o que está em minúsculo e o converte para maiúsculo.

e converte para maiúsculo. Assim, o `p` minúsculo de `python` vira `P`, e o mesmo acontece com cada uma das letras seguintes (`Y`, `T`, `H`, `O`, `N`).

### Verificando se a letra é vogal

Depois de converter a letra, o código verifica se ela pertence à sequência de vogais. Para isso, usa o operador de pertencimento visto anteriormente nos operadores: ele testa se a letra está **dentro** da sequência de vogais.

Aplicando o teste à palavra `PYTHON`:

| Letra | Está nas vogais? |
|---|---|
| `P` | Não |
| `Y` | Não |
| `T` | Não |
| `H` | Não |
| `O` | Sim |
| `N` | Não |

No caso de `Python`, portanto, o resultado é apenas a letra `O`.

Cada letra que passa no teste é exibida ao lado da anterior, na mesma linha. Ao final do laço, o programa exibe uma quebra de linha.

```mermaid
flowchart LR
    A["Texto digitado"] --> B["Percorre letra a letra"]
    B --> C["Converte para maiúsculo"]
    C --> D{"Está nas vogais?"}
    D -- "Sim" --> E["Exibe a letra na mesma linha"]
    D -- "Não" --> B
    E --> B
    B -- "Fim do texto" --> F["Quebra de linha"]
```

### Executando o exemplo no VS Code

Ao executar o código no VS Code e informar o texto `python` em minúsculo, a saída contém apenas a letra `O`.

Numa segunda execução, informando o nome do professor como texto, o programa separa todas as vogais desse nome: a letra `U`, a letra `I`, a letra `A` e a letra `E` duas vezes.

Em resumo, esse código recebe um texto e separa todas as vogais dele. Esse é o caso ideal para o `for`, porque o tamanho do iterável é conhecido de antemão: existe um objeto a ser percorrido. Nesse cenário, a melhor estrutura de repetição que o Python oferece é o `for`.

### O `for ... else`

O `for` possui mais uma instrução, o **`for else`**, que executa um bloco de código ao final do laço. Essa é a única diferença em relação ao `for` comum.

O código dentro do `else` funciona como um código "solto" depois do laço, no sentido de que ele roda quando o `for` termina. O efeito é o mesmo de escrever esse código logo abaixo do `for`, fora dele.

No exemplo das vogais, a quebra de linha passa a ficar no `else`, acompanhada de uma mensagem. Ao executar o programa e informar um texto, as vogais são exibidas e, ao final do laço, a quebra de linha e a mensagem aparecem.

Para confirmar esse comportamento, a leitura do texto foi comentada e a variável `texto` recebeu um valor vazio. Como não há nada para percorrer, o programa não entra no laço. Mesmo assim, o bloco do `else` é executado: primeiro o `print` que faz a quebra de linha e, em seguida, o que exibe a mensagem.

O `else` no `for` não é muito comum no dia a dia, mas é importante saber que ele existe.

### A função `range`

Outra ferramenta muito usada junto com o `for` é a função `range`, uma função *built-in* (nativa) do Python.

> [!definicao] range
> Função *built-in* do Python usada para produzir uma sequência de números inteiros a partir de um início **inclusivo** até um fim **exclusivo**. Com `range(i, j)`, são produzidos `i`, `i + 1`, `i + 2`, `i + 3`, …, até `j - 1`.

A função recebe três argumentos:

| Argumento | Obrigatoriedade |
|---|---|
| `stop` | Obrigatório |
| `start` | Opcional |
| `step` | Opcional |

Quando dizemos que o início é inclusivo e o fim é exclusivo, significa que, em um intervalo de 0 a 10, o número 0 entra na sequência, porque é o início, e o 10 fica de fora. Por isso, `range(0, 10)` gera os números de 0 a 9.

### A assinatura de `range` na documentação

Na documentação, a função `range` aparece com o início, o fim e o passo. Os argumentos entre colchetes são **opcionais**: podem ser omitidos na chamada. A função não devolve uma lista pronta, e sim um **range object**.

> [!definicao] Range object
> Objeto do tipo `range` que a função `range` retorna. Ele representa a sequência de números, mas não exibe os valores quando é mostrado no terminal.

### Vendo os valores: convertendo para lista

Ao digitar só `range(4)` no terminal, os números não aparecem. O que aparece é o próprio objeto do tipo `range`. Para enxergar os valores que estão dentro dele, é preciso converter o range object em lista com `list`, que força os valores para uma lista:

```python
range(4)
list(range(4))
```

O primeiro comando mostra apenas o objeto `range`. Já o segundo exibe os números de 0 a 3.

Como o início, quando omitido, é 0, não é preciso escrever `range(0, 10)`. Basta `range(10)` para obter o mesmo efeito: os números de 0 a 9.

| Chamada | Sequência gerada |
|---|---|
| `range(4)` | 0, 1, 2, 3 |
| `range(0, 10)` | 0 a 9 |
| `range(10)` | 0 a 9 (mesmo efeito do anterior) |
| `range(0, 11)` | 0 a 10 |
| `range(0, 51, 5)` | 0, 5, 10, … 50 |

### Usando `range` com o `for`

O uso mais comum do `range` é junto com o laço `for`, que percorre a sequência de valores um a um:

```python
for numero in range(0, 11):
    print(numero)
```

Nessa forma, o argumento de início `0` é totalmente opcional, porque a contagem já começaria em 0. O `for` percorre a sequência: começa em 0, depois vem 1, depois 2, 3, 4, 5 e assim sucessivamente. A contagem para em 10 porque o 11 é exclusivo.

> [!atenção] O último número gerado é sempre o valor final menos 1. Em `range(0, 11)`, o último número é 11 − 1 = 10.

### O argumento `step`: a tabuada do 5

O terceiro argumento, `step`, define o **passo**, isto é, de quanto em quanto a sequência avança. Para exibir a tabuada do 5, os três argumentos são usados: o início (`start`) 0, o fim (`stop`) 51 e o passo (`step`) 5.

```python
for numero in range(0, 51, 5):
    print(numero)
```

> [!exemplo] Como o passo 5 percorre a sequência
> A sequência começa em 0. O próximo número não é 1, porque a contagem caminha de 5 em 5: vai de 0 para 5, depois para 10, 15, 20, 25, 30, 35, 40, 45 e 50.
> Ela para no 50 porque o 51 é exclusivo: 51 − 1 = 50. Assim se reproduz a tabuada do 5.

O passo pode ser qualquer valor. Com `2` no lugar de `5`, a contagem vai de 2 em 2. Com `3`, vai de 3 em 3, e assim sucessivamente. Basta informar o valor desejado como último argumento, o `step`.

### Montando o exemplo da tabuada passo a passo

Para montar o exemplo da tabuada, escreve-se `for numero in range(...)`, passando o `start`, o `stop` e o `step`, e em seguida `print(numero)`. Esse exemplo também serve para entender por que se usa o argumento `end` no `print`. O ponto de partida é ver como a saída fica quando se deixa apenas `print(numero)`, sem o `end`.

Se o `print(numero)` ficar sem o `end`, cada número aparece em uma linha separada. Com o parâmetro `end`, você escolhe o caractere que vai depois de cada valor, e assim os números ficam um ao lado do outro. Por isso o `end` foi usado no exemplo.

```python
for numero in range(start, stop, step):
    print(numero, end=" ")
```

### Os dois exemplos com `for`

Os exemplos anteriores usam o `for` de duas formas: um percorre um objeto iterável e o outro usa o `range`. Nos dois casos, sabemos de antemão o que será percorrido:

- no **texto**, sabemos exatamente qual é o tamanho e quais letras ele contém. É um objeto conhecido e iterável;
- o **`range`** gera um *range object*, que também é uma estrutura iterável (como visto antes, ele pode ser convertido em lista). Por isso é possível passar por ele item a item.

E quando não temos isso? Às vezes queremos repetir algo **até que alguma coisa aconteça**: até que uma variável atinja um determinado valor, ou até que o usuário digite um determinado valor. Nesse cenário o `for` até poderia ser usado, mas não é a melhor escolha. Para esse caso existe o comando `while`.

### O comando `while`

> [!definicao] `while`
> Comando usado para repetir um bloco de código várias vezes, com a mesma ideia do `for`. Faz sentido usá-lo quando não sabemos o número exato de vezes que o bloco deve ser executado.

Em uma execução, o bloco pode rodar 10 vezes, na seguinte 20 e na próxima apenas uma. Não existe um número fixo de repetições.

| | `for` | `while` |
|---|---|---|
| O que percorre | Um objeto conhecido e iterável (texto, `range`) | Repete enquanto uma condição for verdadeira |
| Número de repetições | Conhecido de antemão | Variável, sem regra fixa |
| Quando usar | Quando se sabe o tamanho do que será percorrido | Quando se repete até algo acontecer |

### Exemplo: menu de caixa eletrônico

O exemplo funciona assim:

- a variável `opcao` começa com o valor `-1`;
- o laço é `while opcao != 0`, em que `!=` é o sinal de diferença. Enquanto a opção for diferente de zero, todo o bloco de dentro é executado;
- dentro do laço, o programa pergunta ao usuário qual é a opção: `1` para sacar, `2` para ver o extrato e `0` para sair, ou seja, encerrar a execução;
- se `opcao == 1`, exibe a mensagem de saque;
- senão, com `elif opcao == 2`, exibe o extrato;
- se o valor não for nenhum desses, nenhuma mensagem aparece, mas o laço roda de novo, porque a opção continua diferente de zero.

```python
opcao = -1

while opcao != 0:
    opcao = int(input("[1] Sacar \n[2] Extrato \n[0] Sair \n: "))

    if opcao == 1:
        print("Sacando...")
    elif opcao == 2:
        print("Exibindo o extrato...")
```

```mermaid
flowchart LR
    A["opcao = -1"] --> B{"opcao != 0?"}
    B -- "sim" --> C["Pede a opção"]
    C --> D["1: saca / 2: extrato"]
    D --> B
    B -- "não" --> E["Fim"]
```

### Testando o exemplo

Para testar, o código foi colado em um novo arquivo, chamado estrutura de repetição, e executado:

- **Primeira execução:** digitando `3` várias vezes, o programa repete sem exibir mensagem. O laço rodou muitas vezes e só terminou quando foi digitado `0`.
- **Segunda execução:** foi escolhida a opção de sacar e, logo depois, `0` para sair. Houve uma única operação antes do fim.

O número de repetições é variável e não segue nenhuma regra. É justamente nessa situação que vale a pena usar o `while`.

Observe também que o `while` é muito parecido com o `if`: ele tem uma condição e executa o bloco quando essa condição é atendida.

A diferença entre o `if` e o `while` é que o `if` testa a condição e executa o bloco **uma única vez**. Já o `while` executa o bloco **toda vez** que a condição for atendida, e só para quando ela deixa de ser verdadeira.

| Estrutura | Testa a condição? | Quantas vezes executa o bloco |
|---|---|---|
| `if` | Sim | Uma única vez, se a condição for atendida |
| `while` | Sim | Repetidamente, enquanto a condição for atendida |

### O `else` no `while`

Assim como o `for`, o `while` também aceita um `else`, com a mesma lógica: o bloco do `else` roda quando o laço termina. No programa do sistema bancário, o `print` final poderia ficar simplesmente depois do laço, sem `else`. Mesmo assim, o `else` faz parte da estrutura e pode ser usado ali.

Na prática, esse recurso não é muito utilizado, mas vale saber que ele existe.

No teste, ao digitar `0` direto, o programa encerrou e exibiu uma mensagem agradecendo por ter utilizado o sistema. Ao executar de novo, exibindo o extrato, sacando dinheiro e pedindo para sair, o programa também terminou exibindo a mensagem.

### A palavra reservada `break`

Há uma palavra reservada muito importante no trabalho com estruturas de repetição: o `break`. Para mostrar como ela funciona, um novo arquivo foi criado, reaproveitando o código anterior. Nele, a variável começa com `-1`, como no programa anterior.

A ideia do programa é esta:

- pedir um número ao usuário;
- se o número for `10`, interromper a execução do laço;
- se for qualquer outro número, exibi-lo e continuar pedindo.

#### Loop infinito

Para esse exemplo, o laço foi transformado em um **loop infinito**: um `while` cuja condição é sempre verdadeira e que, por isso, executa o bloco para sempre.

> [!definicao] Loop infinito
> Um laço que executa enquanto a condição for verdadeira, com uma condição que nunca deixa de ser verdadeira. A forma mais comum de escrevê-lo é `while True:`, porque `True` é sempre verdadeiro.

Outra forma de chegar ao mesmo resultado seria escrever `while 1 == 1:`. A comparação `1 == 1` é sempre verdadeira, porque nenhum dos dois valores muda. Mesmo assim, nos programas o mais comum é encontrar `while True`.

#### O programa com `break`

Dentro do loop infinito existe uma condição de saída. A variável `opcao` foi renomeada para `numero`. Se `numero` for igual a `10`, o `break` interrompe o laço. Caso contrário, o número é exibido e o laço continua indefinidamente.

```python
numero = -1
while True:
    numero = int(input())
    if numero == 10:
        break
    print(numero)
```

```mermaid
flowchart LR
    A["Pede um número"] --> B{"numero == 10?"}
    B -- "Não" --> C["Exibe o número"]
    C --> A
    B -- "Sim" --> D["break: sai do laço"]
```

No teste, os números `100`, `1`, `23` e `12` foram digitados e exibidos um a um. Ao digitar `10`, o laço de repetição foi interrompido.

> [!definicao] `break`
> Palavra reservada que corta a execução de um laço de repetição quando alguma condição é atendida. No exemplo, a condição é o número ser igual a `10`.

Esse é o uso mais comum do `break`: uma estrutura de repetição que roda para sempre, com uma condição que, quando atendida, interrompe o laço.

### O uso mais comum do `break`: o laço infinito

O uso mais comum do `break` é dentro de uma estrutura de repetição que roda para sempre, o chamado **laço infinito**. Nesse cenário, o laço não tem fim previsto, e é uma condição de parada, avaliada lá dentro, que decide o momento de interromper a execução.

Isso não impede o uso do `break` em outras situações. Numa estrutura como a anterior, com um menu de opções, pode haver um motivo para interromper tudo no meio de uma operação.

> [!exemplo] O saque suspeito no banco
> Num sistema de banco, o cliente escolhe a opção de saque. Logo depois, o programa faz uma checagem e identifica uma situação suspeita. Nesse ponto, um `break` corta toda a operação no meio do saque. Como o laço é o próprio menu, ele encerra o menu inteiro, como se o sistema fosse desligado.

Esse uso é possível, mas não costuma fazer muito sentido. No dia a dia, o que realmente faz sentido é usar o `break` com o laço infinito. Geralmente esse laço é feito com o `while`, e dentro dele existe uma condição de parada.

### `break` dentro do `for`

O `break` também funciona no `for`. No exemplo, o `range` gera uma sequência de 0 a 99, e o laço é interrompido quando o número atinge um valor definido:

```python
for numero in range(100):
    if numero == 12:
        break
    print(numero)
```

Com a condição `numero == 10`, o programa exibe os números de 0 a 9. Isso acontece porque a condição é verificada antes do `print`: quando o número chega a 10, o `break` corta o laço e o 10 já não é exibido.

Trocando a condição para 12 e exibindo a saída toda na mesma linha para facilitar a leitura, o resultado é:

```
0 1 2 3 4 5 6 7 8 9 10 11
```

Quando chega no 12, o laço é cortado. Sem essa condição, o programa exibiria todos os números de 0 a 99. Com o `break`, ele exibe os números somente até a condição ser atendida.

### `continue`: pular uma situação dentro do laço

O `continue` é uma variação do `break`. Ele serve para pular, ou desviar, de uma situação específica dentro do laço, sem interromper a repetição.

Por exemplo, o objetivo é exibir todos os números de 0 a 99, exceto o 12:

```python
for numero in range(100):
    if numero == 12:
        continue
    print(numero)
```

Ao executar, o programa exibe 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 e 11. O 12 não é exibido. Em seguida aparecem 13, 14, 15 e assim por diante, até o 99.

#### Exemplo: exibir só os números ímpares

Com o `continue`, é possível escrever um programa que exibe apenas os números ímpares da sequência. A regra é pular todo número cujo resto da divisão por 2 seja igual a 0:

```python
for numero in range(100):
    if numero % 2 == 0:
        continue
    print(numero)
```

Essa é uma forma de resolver o problema. Outra forma seria testar se o resto da divisão é diferente de zero e colocar o `print` dentro desse `if`:

```python
for numero in range(100):
    if numero % 2 != 0:
        print(numero)
```

### `break` × `continue`

O importante é conhecer as duas variações e não confundir o efeito de cada uma:

| Comando | O que faz | Quando |
|---|---|---|
| `break` | Para o laço e corta a execução | No momento em que a condição é atendida |
| `continue` | Pula a execução daquela passagem pelo laço e segue para a próxima | Sempre que a condição é atendida |

O `continue` também pode ser usado dentro do `while`, e o mesmo exemplo pode ser montado com essa estrutura.

### `continue` e `break` dentro do `while`

O `continue` também funciona dentro do `while`. Para mostrar isso, o exemplo anterior é refeito com um laço `while` que continua exibindo números até que o `break` o interrompa. Sem o `break`, esse laço nunca pararia.

A lógica do exemplo é esta:

- o usuário informa um número;
- se o número for par (`numero % 2 == 0`), a execução é pulada com `continue`, e o número não é exibido;
- se o número for igual a `10`, o laço é cortado com `break`;
- se o número for ímpar, ele é exibido.

Nesta primeira versão, a verificação de número par vem antes da verificação do `10`:

```python
while True:
    numero = int(input())
    if numero % 2 == 0:
        continue
    if numero == 10:
        break
    print(numero)
```

Ao executar e digitar alguns valores, o resultado é:

| Número digitado | Resultado |
|---|---|
| `1` | exibido |
| `3` | exibido |
| `2` | não exibido |
| `10` | não exibido, e o laço **não** é cortado |

Isso cria um problema: a execução nunca termina. O motivo é que `10` é um número par. Ele entra na condição do `continue`, que pula o restante do bloco, e o `if numero == 10` que vem abaixo nunca chega a ser executado.

> [!atenção] A ordem das condições importa
> O `continue` pula tudo o que está abaixo dele dentro do laço. Se a condição de parada (`break`) vier depois de um `continue` que também é atendido pelo mesmo valor, o `break` nunca é alcançado e o laço não termina.

### Corrigindo a ordem das condições

Para o exemplo funcionar, basta trocar a ordem e verificar o `10` antes de verificar se o número é par:

```python
while True:
    numero = int(input())
    if numero == 10:
        break
    if numero % 2 == 0:
        continue
    print(numero)
```

Antes de rodar de novo, a execução anterior, que estava presa no laço infinito, precisa ser cancelada à força. Executando novamente:

| Número digitado | Resultado |
|---|---|
| `1` | exibido |
| `2` | nada exibido |
| `3` | exibido |
| `4` | nada exibido |
| `5` | exibido |
| `10` | a execução é cortada |

```mermaid
flowchart LR
    A["Lê o número"] --> B{"É igual a 10?"}
    B -- "sim" --> C["break: sai do laço"]
    B -- "não" --> D{"É par?"}
    D -- "sim" --> E["continue: volta ao início"]
    D -- "não" --> F["Exibe o número"]
    F --> A
```

### Diferença entre `continue` e `break`

É dessa forma que os dois comandos são usados:

| Comando | Quando usar | Efeito |
|---|---|---|
| `continue` | quando você quer pular uma execução | ignora o restante do bloco naquela volta e segue para a próxima |
| `break` | quando você quer cortar definitivamente a execução | encerra a estrutura de repetição |

### Para praticar

O repositório da aula traz todos os exemplos feitos, em três arquivos: o do `for`, o do `while` e o do `break`. A sugestão é pegar esses arquivos, alterá-los, refazer os exemplos e customizar o código com ideias novas, para se acostumar de verdade com as estruturas de repetição. As dúvidas podem ser enviadas no Discord do curso.

Com isso, fecham-se as estruturas de repetição em Python.

## Relacionado

- [[estruturas-de-repeticao-em-algoritmos-loops-for-e-while]]
- [[estruturas-de-repeticao-em-algoritmos-tipos-funcionamento-e-aplicacoes]]
- [[estruturas-de-repeticao-com-while-no-scilab-e-introducao-ao-processamento-de-ima]]

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Python 3 → Python`
