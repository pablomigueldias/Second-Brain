---
titulo: "Raise, Técnicas de Depuração e Leitura do Stack Trace em Python"
tags: [python, tratamento-de-excecoes, depuracao, fundamentos, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 11
conceitos: [raise, "Exceções (ValueError, TypeError, ZeroDivisionError)", Validação e integridade dos dados, Depuração (debugging), Print debug, Duck Debugging, Stack trace]
---

# Raise, Técnicas de Depuração e Leitura do Stack Trace em Python

> [!resumo] Do que se trata
> A aula ensina a gerar erros manualmente com `raise`, escolhendo o tipo de exceção e a mensagem para validar dados e proteger sua integridade, como no exemplo da idade negativa. Em seguida apresenta a depuração e suas técnicas, com destaque para o print debug, que mostra os valores durante a execução, e o Duck Debugging, que consiste em explicar o código em voz alta. Por fim, mostra como ler o stack trace, o relatório de erro do Python, usando a função `dividir` e a exceção `ZeroDivisionError`.

## Para lembrar

- **`raise` lança uma exceção manualmente e interrompe o fluxo normal do programa naquele ponto.**
- **Se houver um `try`/`except` que trate o erro gerado pelo `raise`, ele é capturado; caso contrário, o programa exibe a mensagem e encerra a execução.**
- **No print debug, se o programa parar antes de determinado `print`, o erro provavelmente aconteceu antes daquele ponto.**
- **Duck Debugging consiste em explicar o código e o problema em voz alta para um patinho.**
- **O stack trace mostra o tipo da exceção, como `ZeroDivisionError` ou `ValueError`, acompanhado de uma mensagem que explica o motivo do erro.**

## O que esta nota responde

- Como e quando usar o `raise` para gerar um erro de propósito em Python?
- Como usar o `print` e o Duck Debugging para descobrir onde está o problema no código?
- Como ler o stack trace do Python para entender o que causou o erro?

## Conceitos

**raise** · **Exceções (ValueError, TypeError, ZeroDivisionError)** · **Validação e integridade dos dados** · **Depuração (debugging)** · **Print debug** · **Duck Debugging** · **Stack trace**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Raise: gerar erros manualmente | ▪▪ |
| Depuração, print debug e Duck Debugging | ▪▪ |
| Print debugging prático e stack trace | ▪▪ |
| Leitura do stack trace | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **raise** | Instrução do Python que permite lançar uma exceção manualmente dentro do programa. |
| **Depuração (debugging)** | Encontrar e corrigir erros no código: analisar o comportamento do programa para descobrir a causa do erro e corrigi-lo. |
| **Print debug** | Técnica de depuração que consiste em inserir comandos print em diferentes partes do código. |
| **Duck Debugging** | Estratégia que consiste em explicar o código e o problema em voz alta para um patinho de plástico. |
| **Stack trace** | Relatório que o Python mostra quando a execução é interrompida por um erro não tratado. Ajuda a entender exatamente onde o problema ocorreu. |

## Pegadinhas

- O objetivo do raise não é bugar nem derrubar o sistema; é sinalizar que o programa detectou algo incorreto ou fora das condições esperadas.
- O raise nem sempre encerra o programa: se existir um try/except que trate o erro, ele é capturado; só sem esse tratamento a execução é interrompida com a mensagem de erro.
- O raise gera a exceção; quem captura e trata é o bloco try/except.
- Nem todo problema gera erro explícito: o código pode rodar e ainda assim produzir resultados incorretos, e isso também é caso de depuração.
- Se o programa para antes de determinado print, o erro provavelmente aconteceu antes daquele ponto, não depois.
- No stack trace da função dividir, a linha onde a função foi chamada não é a linha onde o problema ocorreu: primeiro aparece a chamada, depois a linha do erro de fato.

## Teste-se

> [!question]- O que o Python faz ao encontrar um raise?
> Interrompe o fluxo normal do programa naquele ponto e gera a exceção especificada. Se houver um try/except que a trate, ela é capturada; caso contrário, o programa exibe a mensagem de erro e interrompe a execução.

> [!question]- No exemplo da idade igual a -5, qual exceção é gerada e com qual mensagem?
> Um ValueError com a mensagem "idade não pode ser negativa". Ele é gerado porque a condição idade \< 0 é verdadeira.

> [!question]- Quais são os três caminhos citados para investigar um problema no código?
> Conversar com o pato (Duck Debugging), utilizar os próprios print (print debug) e utilizar sistemas mais automatizados.

> [!question]- Por que explicar o código para um pato pode ajudar?
> Porque, ao explicar, você reflete sobre o código e consegue entender melhor o que está acontecendo.

> [!question]- Quais são as três principais informações do stack trace?
> O local do erro (arquivo e ponto da execução), a linha específica que causou o problema e o tipo de erro, acompanhado de uma mensagem.

> [!question]- Por que dividir(10, 0) faz o Python exibir o stack trace?
> Porque b vale 0, e a divisão por zero gera a exceção ZeroDivisionError. Como nenhum try/except trata o erro, o Python interrompe a execução e mostra o stack trace.

## Conteúdo

### Gerando erros manualmente com `raise`

A palavra `raise` permite **gerar um erro manualmente** em Python. Depois de aprender a capturar erros, este é o passo seguinte, um pouco mais sofisticado: saber que, em algumas situações, o próprio programador, analista ou cientista de dados pode decidir gerar um erro de forma intencional.

> [!definicao] `raise`
> Instrução do Python que permite lançar uma exceção manualmente dentro do programa.

#### Por que alguém iria querer gerar um erro?

À primeira vista, a ideia parece absurda. O objetivo, porém, não é bugar nem derrubar o sistema da empresa. O que se quer é criar uma situação de erro quando o programa detecta algo incorreto ou fora das condições esperadas.

Isso é bastante útil quando o programa precisa:

- validar os dados;
- garantir que certas regras sejam obrigatoriamente respeitadas.

Por exemplo, se uma função espera receber apenas números positivos, o programador pode verificar o valor recebido e, caso ele seja negativo, gerar um erro informando que o valor é inválido.

### O que acontece quando o Python encontra um `raise`

Ao encontrar um `raise`, o Python interrompe o fluxo normal do programa naquele ponto e gera a exceção especificada. O erro não é lançado de qualquer jeito: é o programador quem especifica o que será gerado.

A partir daí, há dois caminhos:

- se existir um bloco `try`/`except` que trate esse erro, ele é capturado e tratado normalmente;
- caso contrário, o programa exibe a mensagem de erro e interrompe a execução.

```mermaid
flowchart LR
    A["Python encontra o raise"] --> B["Interrompe o fluxo normal"]
    B --> C["Gera a exceção especificada"]
    C --> D{"Existe try/except que trate o erro?"}
    D -->|"Sim"| E["Erro capturado e tratado"]
    D -->|"Não"| F["Exibe a mensagem e encerra a execução"]
```

#### Escolhendo o tipo do erro

O `raise` permite especificar qual tipo de erro deve ser gerado, como `ValueError`, `TypeError` ou outros tipos de exceções.

Por isso, ele é mais uma forma de deixar o código controlado. Mesmo que estejamos colocando um erro de propósito, o código fica mais claro, porque identifica exatamente qual tipo de problema foi detectado.

### Exemplo: impedindo uma idade negativa

O código abaixo verifica se a idade é válida e gera um erro quando ela é negativa:

```python
idade = -5
if idade < 0:
    raise ValueError("idade não pode ser negativa")
```

O funcionamento, passo a passo:

- primeiro, criamos uma variável chamada `idade` e atribuímos a ela o valor `-5`;
- em seguida, a estrutura condicional, que é bem importante aqui, verifica se a idade é menor que 0;
- como a condição é verdadeira, o Python chega ao comando `raise`, interrompe imediatamente a execução normal do programa e cria uma exceção do tipo `ValueError`;
- por fim, a mensagem fornecida entre parênteses é exibida.

#### Lendo o resultado

Na saída, o traceback continua indicando a linha onde ocorreu o problema. Logo depois, aparece a exceção com a mensagem definida no código:

```text
ValueError: idade não pode ser negativa
```

Essa mensagem ajuda a entender exatamente por que o erro foi gerado.

### Para que serve na prática

São várias as aplicações do `raise` ligadas à integridade dos dados. Entre elas, ele ajuda a:

- impedir valores inválidos;
- evitar cálculos incorretos;
- proteger a integridade dos dados.

### Depuração (debugging)

Depois de entender como tratar os erros, e até como gerá-los de propósito para nos ajudar, o próximo conceito importante é a **depuração**, também conhecida pelo termo em inglês *debugging*.

> [!definicao] Depuração (debugging)
> Depurar significa encontrar e corrigir erros no código: analisar o comportamento do programa para descobrir a causa do erro e corrigi-lo.

Durante o desenvolvimento, é muito comum que o programa não funcione conforme o esperado. Isso pode aparecer de formas diferentes:

- o código não gera um erro explícito, mas produz resultados incorretos;
- o programa para de funcionar em determinado ponto.

É aí que entra a depuração: ela é o processo utilizado para investigar essas situações e descobrir onde está o problema.

### Print debug: depurar com a função `print`

Uma das formas mais simples de depurar um programa é utilizar a função `print`, técnica chamada de **print debug**. Ela consiste em inserir comandos `print` em diferentes partes do código.

Parece bobo, mas muitos programadores trabalham dessa forma: vão distribuindo `print` pelo código até achar o ponto que está produzindo uma saída inesperada ou incorreta.

Ao imprimir os valores na tela, o programador consegue acompanhar o fluxo do programa e verificar onde eles estão sendo processados corretamente e onde está ocorrendo o problema. Por exemplo, é possível imprimir o valor de uma variável antes e depois de uma operação e confirmar se a transformação ocorreu como se queria.

Além disso, a técnica ajuda a identificar em qual ponto do código está o problema. Se o programa parar antes de determinado `print`, o erro provavelmente aconteceu antes daquele ponto.

```mermaid
flowchart LR
    A["Inserir print em diferentes partes do código"] --> B["Executar o programa"]
    B --> C["Acompanhar os valores na tela"]
    C --> D{"A saída é a esperada?"}
    D -->|"Sim"| E["Esse trecho está correto"]
    D -->|"Não"| F["O problema está próximo desse ponto"]
```

Existem, claro, ferramentas mais avançadas para isso, como ambientes de desenvolvimento, plataformas e ferramentas automatizadas. Mesmo assim, o `print` continua sendo uma estratégia muito comum.

### Duck Debugging: explicar o código para um pato

Outra estratégia é o **Duck Debugging**, que consiste em explicar o código e o problema em voz alta para um patinho de plástico. A própria DIO tem um conteúdo sobre o tema, chamado "Duck Debugging: o método simples que pode revolucionar a sua depuração".

> [!exemplo] A história do patinho de plástico
> Conta-se na área de tecnologia que, quando você tem um problema de código no seu sistema ou no seu trabalho, pode recorrer a um patinho de plástico. Você explica para ele o seu código, o que implementou, qual é o problema e o que está acontecendo.
>
> Ao explicar para o pato, você reflete sobre o código e consegue entender melhor o que está acontecendo.
>
> O professor tem o seu próprio patinho, que até faz barulhinho. Ele não garante que o método funcione, mas, por via das dúvidas, explica o código para o pato quando precisa.

É uma brincadeira, uma história, mas, para quem é de tecnologia, é importante conhecer essas coisas, até por uma questão de integração.

### As formas de depurar

Em resumo, há três caminhos para investigar um problema no código:

- conversar com o pato (Duck Debugging);
- utilizar os próprios `print` (print debug);
- utilizar sistemas mais automatizados.

### Exemplo prático

Para ver a depuração em um exemplo, partimos de duas variáveis: um número igual a 10 e um divisor igual a zero.

```python
numero = 10
divisor = 0
```

### Print debugging na prática

Um exemplo simples mostra como o **print debugging** ajuda na depuração. O código abaixo exibe os valores das variáveis antes de fazer uma divisão:

```python
numero = 10
divisor = 0
print("número:", numero)
print("divisor:", divisor)
resultado = numero / divisor
```

O código começa criando duas variáveis: `numero`, que recebe o valor 10, e `divisor`, que recebe o valor 0. Em seguida, usa duas instruções `print` para mostrar esses valores na tela.

Quando o programa é executado, acontece o seguinte:

- primeiro aparece a mensagem com o valor de `numero`, que é 10;
- depois aparece a mensagem com o valor de `divisor`, que é 0;
- por fim, o programa tenta executar a operação `numero / divisor`, e o Python gera a exceção `ZeroDivisionError`.

As mensagens permitem verificar quais valores estão sendo utilizados no momento em que o cálculo é realizado. Essa é a vantagem dos prints, por mais simples que pareçam: eles deixam claro quais eram os valores envolvidos na operação que falhou.

Em um código pequeno como esse, o problema é identificado com muita facilidade. Já em códigos bem maiores, com funções mais complexas, torna-se mais prudente usar os prints, e eles podem até acelerar a correção. A estratégia do patinho também ajuda bastante na depuração.

Ao imprimir valores em pontos estratégicos, o programador consegue:

- acompanhar o fluxo da execução;
- identificar rapidamente onde os dados estão incorretos;
- perceber onde a lógica do programa está falhando.

Por isso, fica mais fácil localizar e corrigir o problema.

### Stack trace: o relatório de erro do Python

Depois de observar como os erros aparecem durante a execução, é importante entender melhor a mensagem detalhada que o Python exibe quando algo dá errado. Essa mensagem é chamada de **stack trace**.

> [!definicao] Stack trace
> Relatório que o Python mostra quando ocorre uma exceção. Ele fornece informações importantes, que ajudam a identificar exatamente onde o problema ocorreu no código.

As principais informações do stack trace são:

| Informação | O que mostra | Como ajuda |
|---|---|---|
| Local do erro | O arquivo e o ponto da execução em que a exceção foi gerada | Permite localizar rapidamente o programa que precisa ser analisado |
| Linha específica | O número da linha que causou o problema e, geralmente, a instrução que gerou o erro em destaque | Permite ir diretamente àquela parte do código e investigar o que aconteceu |
| Tipo de erro | O nome da exceção, como `ZeroDivisionError`, `ValueError` ou `FileNotFoundError`, acompanhado de uma mensagem | Explica o motivo do erro |

Saber ler essas informações, portanto, também faz parte do trabalho de depuração.

### Exemplo: o stack trace da função `dividir`

Para entender melhor como o stack trace funciona, vale retomar a função `dividir`:

```python
def dividir(a, b):
    return a / b

dividir(10, 0)
```

Primeiro, o código define a função `dividir`, que recebe os valores `a` e `b`. Dentro dela existe apenas uma instrução, que retorna o resultado da divisão entre esses valores.

Depois da definição, o programa chama `dividir(10, 0)`. Isso significa pedir ao Python que divida o número 10 pelo número 0.

Ao executar essa chamada, o Python entra na função `dividir` e tenta executar a operação `return a / b`. Como o valor de `b` é 0, ocorre uma divisão por zero, que não é permitida.

```mermaid
flowchart LR
    A["Chamada dividir(10, 0)"] --> B["Python entra na função dividir"]
    B --> C["Tenta executar return a / b"]
    C --> D["b vale 0: divisão por zero"]
    D --> E["Python exibe o stack trace"]
```

Nesse momento, a divisão por zero dentro da função `dividir` gera, durante a execução, uma **exceção** chamada `ZeroDivisionError`. Como o erro não está sendo tratado por um bloco `try`/`except`, o Python interrompe a execução e mostra o stack trace.

### Como ler o stack trace

> [!definicao] Stack trace
> Relatório que o Python mostra quando a execução é interrompida por um erro não tratado. Ele ajuda a entender exatamente onde o problema ocorreu.

Duas informações desse relatório são as mais importantes aqui, nesta ordem:

- primeiro, a linha onde a função foi chamada;
- depois, a linha onde o problema de fato ocorreu.

Além da localização, o stack trace mostra também o tipo do erro e a mensagem associada a ele. No caso, o tipo é `ZeroDivisionError`, e a mensagem deixa claro que o problema foi causado por uma tentativa de divisão por zero.

O caminho completo, da chamada até o relatório, fica assim:

```mermaid
flowchart LR
    A["Chamada da função dividir com 10 e 0"] --> B["Tentativa de dividir a por b"]
    B --> C["Exceção ZeroDivisionError"]
    C --> D["Nenhum try/except trata o erro"]
    D --> E["Python interrompe a execução"]
    E --> F["Stack trace é exibido"]
```
