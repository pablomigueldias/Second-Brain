---
titulo: "Tratamento de Exceções em Python com try, except e finally"
tags: [python, depuracao, fundamentos, conceitos, estudo, tratamento-de-excecoes]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 8
conceitos: [Tratamento de exceções, Bloco try, Bloco except, Bloco finally, ZeroDivisionError, ValueError, Fluxo de execução do try-except-finally]
---

# Tratamento de Exceções em Python com try, except e finally

> [!resumo] Do que se trata
> A aula explica por que tratar exceções em Python e como o bloco try monitora um trecho de código que pode falhar, enquanto o except captura o erro e evita a interrupção abrupta do programa. Com o exemplo da divisão por zero, mostra como trocar o traceback por uma mensagem definida pelo programador usando except ZeroDivisionError. Em seguida apresenta o finally, executado com ou sem erro, e percorre o caminho da execução em um exemplo de conversão de valor com except ValueError.

## Para lembrar

- **Quando ocorre uma exceção dentro do try, o Python interrompe o bloco imediatamente e procura um except associado.**
- **No try os dois-pontos vêm logo após a palavra (try:); no except vêm no final da linha, após o nome da exceção (except ZeroDivisionError:).**
- **Dividir um número por zero gera a exceção ZeroDivisionError, e o except correspondente permite exibir uma mensagem própria em vez do traceback.**
- **Se o try termina sem erro, o except é ignorado e o programa segue direto para o finally.**
- **O finally é sempre executado, com ou sem erro, e por isso serve para fechar arquivos, encerrar conexões com bancos de dados e liberar recursos do sistema.**

## O que esta nota responde

- Como uso try e except em Python para o programa não parar quando dá erro?
- Para que serve o finally e quando ele é executado?
- O que acontece com o except quando o código do try roda sem nenhum erro?

## Conceitos

**Tratamento de exceções** · **Bloco try** · **Bloco except** · **Bloco finally** · **ZeroDivisionError** · **ValueError** · **Fluxo de execução do try-except-finally**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Bloco try-except e divisão por zero | ▪▪ |
| Captura com except e bloco finally | ▪▪ |
| Prática com try, except e finally | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **try** | Bloco usado para envolver uma parte do código que pode gerar algum tipo de erro; dentro dele ficam as instruções que o programa deve tentar executar normalmente. |
| **except** | Bloco responsável por capturar a exceção que ocorreu. Em vez de deixar o programa parar com uma mensagem de erro, ele permite tratar a situação de uma forma mais controlada. |
| **finally** | Bloco utilizado para definir um trecho do código que será sempre executado, independentemente do que aconteça no bloco try. |

## Pegadinhas

- No try, os dois-pontos vêm logo depois da palavra (try:); no except com exceção nomeada, vêm no final da linha, após o nome da exceção (except ZeroDivisionError:).
- O finally não roda só quando há erro: ele é executado também quando o try termina com sucesso.
- O except só é executado se ocorrer a exceção; sem erro, ele é ignorado. O finally é executado nos dois casos.
- Quando ocorre um erro no try, o Python não volta para terminar o bloco: o restante do try é ignorado e a execução vai para o except correspondente.
- Tratar a exceção não elimina o problema: a divisão por zero continua sendo inválida; a diferença é que o programa não é interrompido de forma abrupta.
- int("10") funciona, porque o texto representa um número válido; com "ABC" a conversão falha e cai no except ValueError.

## Teste-se

> [!question]- O que o Python faz quando ocorre uma exceção dentro do try?
> Interrompe imediatamente o try, ignorando o restante do código dele, e procura um bloco except associado que trate aquele tipo de erro.

> [!question]- No exemplo de 10 / 0 com except ZeroDivisionError, por que o valor de numero não é impresso?
> Porque o erro acontece na divisão, antes do print, e o restante do try é ignorado. O que aparece é a mensagem do except: "Erro: divisão por zero".

> [!question]- Qual é a ordem de execução quando há erro e quando não há?
> Sem erro: try → finally, com o except ignorado. Com erro: try interrompido → except correspondente → finally.

> [!question]- Para que tipo de operação o finally é útil?
> Para operações que sempre precisam acontecer no final de um processo, como fechar arquivos, encerrar conexões com bancos de dados e liberar recursos do sistema.

> [!question]- O que aparece na tela no exemplo com int("10"), except ValueError e finally?
> Aparecem 10 e, em seguida, "Execução finalizada". O except é ignorado porque a conversão funcionou.

> [!question]- No mesmo exemplo, o que seria exibido se o valor fosse "ABC"?
> A conversão falharia e o except ValueError exibiria "Erro de conversão". Depois, o finally exibiria "Execução finalizada".

## Conteúdo

### Tratamento de exceções: por que ele é necessário

Exceções podem acontecer durante a execução do programa, e por isso precisamos de uma forma de lidar com elas. Já vimos que existem vários tipos, como `SyntaxError`, `TypeError`, `ValueError`, `ZeroDivisionError` e `FileNotFoundError`, além de outros listados na documentação.

A questão agora é como lidar com esses erros sem interromper completamente o funcionamento do código. Em Python, isso é feito com um mecanismo de **tratamento de exceções**, por meio do bloco `try-except`.

### O bloco `try`

O **`try`** é usado para envolver uma parte do código que pode gerar algum tipo de erro. Dentro dele ficam as instruções que o programa deve tentar executar normalmente. A ideia é permitir que o Python execute esse trecho enquanto monitora se alguma exceção ocorre.

A partir daí, há dois caminhos possíveis:

- **Nenhuma exceção ocorre:** o código dentro do `try` é executado normalmente e o programa continua o fluxo sem problemas.
- **Ocorre algum problema:** o Python interrompe imediatamente o `try` e procura um bloco `except` associado.

```mermaid
flowchart LR
    A["Python executa o try"] --> B{"Ocorreu exceção?"}
    B -->|"Não"| C["O try é executado até o fim"]
    C --> D["O programa continua"]
    B -->|"Sim"| E["O try é interrompido"]
    E --> F["Python procura o except associado"]
```

### O bloco `except`

> [!definicao] except
> Bloco responsável por capturar a exceção que ocorreu. Em vez de deixar o programa parar com uma mensagem de erro, ele permite tratar a situação de uma forma mais controlada.

Dentro do **`except`**, podemos:

- mostrar uma mensagem para o usuário;
- registrar o erro;
- executar alguma alternativa que permita que o programa continue funcionando.

### Quando o tratamento de exceções é importante

Esse mecanismo é muito importante quando lidamos com:

- dados externos;
- entradas de usuários;
- operações que podem falhar.

Sem o tratamento, o programa encerra inesperadamente, como acontece em uma série de aplicativos e sites. Com ele, o sistema lida com o problema e continue executando de uma forma mais segura, mais estável e mais controlada.

### Exemplo: tratando a divisão por zero

Quando fizemos a divisão por zero sem tratamento, o programa retornou apenas o erro `division by zero` e foi interrompido. Nem o `print` que vinha depois foi exibido.

Agora, a mesma operação pode ser escrita com `try-except`, usando as exceções a nosso favor:

```python
try:
    numero = 10 / 0
    print(numero)
except ZeroDivisionError:
    print("Erro: divisão por zero")
```

O resultado passa a ser a mensagem que nós definimos:

```text
Erro: divisão por zero
```

> [!atenção] Cuidado com a posição dos dois-pontos
> No `try`, os dois-pontos vêm logo depois da palavra: `try:`. Já no `except`, eles não ficam logo depois da palavra, e sim no final da linha, após o nome da exceção: `except ZeroDivisionError:`.

#### Entendendo o código

No início, o bloco `try` indica que o Python deve tentar executar o código que está dentro dele. Nesse caso, o programa tenta:

- executar a operação `numero = 10 / 0`;
- depois, imprimir o valor da variável `numero`.

Como não é possível dividir 10 por zero, o Python gera uma exceção chamada `ZeroDivisionError` ao encontrar essa expressão. Como a operação está dentro de um bloco `try`, porém, o programa não é interrompido imediatamente: o Python procura um bloco `except` preparado para lidar com esse tipo de erro.

### Capturando o erro com `except`

O bloco **`except`** indica o que o programa deve fazer caso ocorra uma exceção de determinado tipo. No exemplo, ele foi escrito para o `ZeroDivisionError`:

```python
try:
    numero = 10 / 0
    print(numero)
except ZeroDivisionError:
    print("Erro: divisão por zero")
```

Quando o erro acontece, o Python ignora o restante do código dentro do `try` e executa o código dentro do `except`. Por isso, o valor de `numero` não é impresso, e o que aparece é a mensagem:

```text
Erro: divisão por zero
```

Como o erro foi tratado pelo `except`, o programa não é interrompido de forma abrupta. Em vez do traceback visto anteriormente, ele apresenta uma mensagem.

O problema ainda existe, e essa operação não deveria ser feita. A diferença é que o programa não é interrompido e mostra o erro de uma forma mais apresentável.

Assim, `try` e `except` permitem capturar os erros mais previsíveis e definir como lidar com eles. Essa técnica é muito utilizada em programas reais, nos sistemas do dia a dia, e pode ficar ainda mais sofisticada com o bloco `finally`.

### O bloco `finally`

Enquanto o `try` tenta executar um código e o `except` captura os erros, o **`finally`** cuida do que precisa acontecer em qualquer situação.

> [!definicao] `finally`
> Bloco utilizado para definir um trecho do código que será sempre executado, independentemente do que aconteça no bloco `try`.

Isso significa que o código dentro do `finally` é executado nas duas situações: quando ocorre um erro e quando o código do `try` é executado com sucesso.

#### A sequência de execução

O funcionamento segue uma sequência lógica. Primeiro, o Python tenta executar o código do bloco `try`. A partir daí, há dois caminhos:

- **Se nenhum erro acontecer**, o programa ignora o bloco `except` e segue a execução normalmente. Antes de continuar o restante do programa, porém, o Python executa o bloco `finally`.
- **Se ocorrer um erro dentro do `try`**, o Python interrompe esse bloco e executa o `except` correspondente para tratar a exceção. Quando o `except` termina, o bloco `finally` também é executado.

```mermaid
flowchart LR
    A["Executa o try"] --> B{"Ocorreu erro?"}
    B -->|"Não"| D["Executa o finally"]
    B -->|"Sim"| C["Executa o except correspondente"]
    C --> D
    D --> E["Continua o programa"]
```

#### Quando usar o `finally`

Esse comportamento torna o `finally` bastante útil para operações que sempre precisam acontecer no final de um processo, como:

- o fechamento de arquivos;
- o encerramento de conexões com bancos de dados;
- a liberação de recursos do sistema.

Mesmo que ocorra um erro durante a execução do programa, o `finally` garante que essas etapas finais sejam executadas. Com isso, ele ajuda a manter o programa mais organizado e mais seguro, pois ações importantes sempre acontecem, independentemente das falhas durante a execução.

> [!atenção] O `finally` é interessante, mas também é perigoso.

### O bloco `finally` na prática

O `finally` garante que uma ação aconteça sempre, independentemente das falhas durante a execução. Para ver como se trabalha com ele, montamos um programa com três blocos: `try`, `except` e `finally`.

```python
try:
    numero = int("10")
    print(numero)
except ValueError:
    print("Erro de conversão")
finally:
    print("Execução finalizada")
```

O resultado na tela é:

```text
10
Execução finalizada
```

### O que acontece em cada bloco

#### `try`: a tentativa

O código começa com o bloco `try`. Dentro dele, o programa tenta executar duas instruções:

- **`int("10")`**: converte o texto para um número inteiro. Como o valor `10` representa um número válido, a conversão funciona. Já com `ABC`, que não representa número nenhum, ela falharia.
- **`print(numero)`**: executado depois da conversão, exibe o valor da variável na tela.

Por isso, o primeiro resultado mostrado na saída é o número `10`.

#### `except ValueError`: o tratamento do erro

Em seguida aparece o bloco `except ValueError`, que serve para capturar o erro caso a conversão falhe. Se o valor fosse `ABC`, por exemplo, como visto anteriormente, a mensagem exibida seria "Erro de conversão".

Como aqui o valor utilizado foi `10`, esse tipo de problema não ocorreu. O `except` é simplesmente ignorado, e o programa segue para o `finally`.

#### `finally`: a execução garantida

Por fim, o programa chega ao `finally`.

> [!definicao] finally
> Bloco executado independentemente de ocorrer um erro ou não.

Isso significa que, mesmo que o `try` tenha sido executado com sucesso, o Python ainda vai executar o código presente no `finally`. Neste exemplo, ele contém a mensagem "Execução finalizada". Por isso, depois de imprimir o número `10`, o programa também exibe a mensagem indicando que a execução foi finalizada.

### O caminho da execução

O diagrama mostra os dois caminhos possíveis, com e sem erro de conversão. Ambos terminam no `finally`:

```mermaid
flowchart LR
    A["try: converter o texto"] --> B{"A conversão funcionou?"}
    B -->|"Sim"| C["Exibe o número"]
    B -->|"Não"| D["except ValueError: Erro de conversão"]
    C --> E["finally: Execução finalizada"]
    D --> E
```

Assim, tenha o código do `try` gerado uma exceção ou não, o `finally` permite definir o que será executado ao final do processo.
