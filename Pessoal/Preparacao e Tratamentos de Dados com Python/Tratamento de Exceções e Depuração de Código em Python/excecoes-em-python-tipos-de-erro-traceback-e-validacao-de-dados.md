---
titulo: "Exceções em Python: tipos de erro, traceback e validação de dados"
tags: [python, depuracao, tratamento-de-excecoes, fundamentos, conceitos, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 11
conceitos: [Exceção, Tratamento de exceções, Traceback, ZeroDivisionError, SyntaxError, TypeError, ValueError, Validação de dados]
---

# Exceções em Python: tipos de erro, traceback e validação de dados

> [!resumo] Do que se trata
> A aula explica o que são exceções em Python, por que elas interrompem o fluxo normal do programa e como o tratamento de exceções permite lidar com os erros de forma controlada. Apresenta os tipos comuns de erro, como SyntaxError, TypeError e ValueError, e usa a divisão por zero e a conversão de texto com int para mostrar como ler o traceback e o que acontece com o restante do programa. Também destaca a consulta à documentação, a necessidade de uma boa base para usar inteligência artificial e a importância de validar os dados.

## Para lembrar

- **Exceção é a situação que acontece quando o interpretador encontra uma operação que não pode ser executada da maneira solicitada, interrompendo o fluxo normal do programa.**
- **Tratamento de exceções é o recurso que permite ao programa lidar com os erros de forma controlada, evitando que a aplicação pare inesperadamente.**
- **Dividir um número por zero, como em 10 / 0, gera a exceção ZeroDivisionError com a mensagem 'division by zero'.**
- **SyntaxError ocorre quando o código não segue as regras da linguagem Python.**
- **ValueError ocorre quando o tipo de dado é correto, mas o valor não é apropriado para a operação, como passar a string 'abc' para int.**

## O que esta nota responde

- O que é uma exceção em Python e o que acontece com o programa quando ela ocorre?
- Qual é a diferença entre SyntaxError, TypeError e ValueError?
- Por que int('abc') gera um ValueError e como leio a mensagem desse erro?

## Conceitos

**Exceção** · **Tratamento de exceções** · **Traceback** · **ZeroDivisionError** · **SyntaxError** · **TypeError** · **ValueError** · **Validação de dados**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Conceito, causas e tratamento de exceções | ▪▪ |
| Traceback, interrupção e tipos de erro | ▪▪ |
| Mais erros, documentação, IA e ValueError | ▪▪ |
| Mensagem do ValueError e validação | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Exceção** | Situação que acontece quando o interpretador encontra uma operação que não pode ser executada da maneira solicitada. |
| **Tratamento de exceções** | Recurso que permite ao programa lidar com os erros de forma controlada, evitando que a aplicação pare de funcionar inesperadamente. |
| **Traceback** | Relatório que o Python fornece quando ocorre um erro. Ele mostra onde o erro ocorreu no código e qual foi o tipo de exceção gerada. |
| **SyntaxError** | Ocorre quando existe um problema na sintaxe do código, ou seja, quando o programa não segue as regras da linguagem Python. |
| **TypeError** | Acontece quando tentamos realizar uma operação entre tipos de dados incompatíveis. |
| **ValueError** | Erro que ocorre quando o tipo de dado é correto, mas o valor em si não é apropriado para a operação solicitada. |
| **ZeroDivisionError** | Acontece quando tentamos dividir um número por zero, operação que não é definida matematicamente. |
| **FileNotFoundError** | Erro de arquivo não encontrado: aparece quando o programa tenta acessar um arquivo que não existe no local especificado. |

## Pegadinhas

- TypeError é operação entre tipos incompatíveis (somar número com texto); ValueError é tipo correto com valor inadequado (int("abc")).
- int("abc") gera ValueError, não TypeError: a função int normalmente recebe uma string, o problema é o valor não representar um número.
- No SyntaxError o Python nem consegue começar a executar o programa; no ZeroDivisionError e no ValueError dos exemplos, a execução é interrompida na linha do erro.
- Em numero = 10 / 0 seguido de print(numero), o erro ocorre na linha da divisão, não na do print, que nunca é executado.
- FileNotFoundError não significa só que o arquivo não existe: o nome pode estar errado, o arquivo pode estar em outra pasta ou o caminho informado pode estar incorreto.
- Traceback não é um tipo de exceção: é o relatório que mostra onde o erro ocorreu e qual exceção foi gerada.

## Teste-se

> [!question]- O que o Python faz quando encontra uma operação que não pode ser executada?
> Interrompe o fluxo normal do programa e gera uma exceção, com uma mensagem que indica o tipo de problema encontrado.

> [!question]- Quais duas informações o traceback mostra?
> Onde o erro ocorreu no código e qual foi o tipo de exceção gerada.

> [!question]- Qual é a diferença entre TypeError e ValueError?
> O TypeError acontece em operações entre tipos de dados incompatíveis, como somar um número com um texto. O ValueError ocorre quando o tipo está correto, mas o valor não é apropriado para a operação.

> [!question]- Por que int("abc") falha e int("10") funciona?
> A string "10" contém apenas dígitos e pode ser transformada em número inteiro. Já "abc" contém letras e não representa um número válido, então o Python gera ValueError.

> [!question]- Cite três situações que causam SyntaxError.
> Esquecer os dois pontos após um if, deixar um parêntese aberto sem fechar e escrever uma instrução de forma incorreta.

> [!question]- Por que validar dados vindos de usuários ou arquivos?
> Porque nem sempre é garantido que os valores estejam no formato esperado. Verificações e tratamento de exceções evitam que o programa pare de funcionar inesperadamente.

## Conteúdo

### Erros fazem parte da programação

Esta aula trata das **exceções**: os diferentes tipos de erro que podem surgir em um programa e como lidar com eles. Quem tem mania de código sem problemas pode estranhar o tema, porque aqui os erros aparecem o tempo todo. Mas eles não servem só para atrapalhar quem programa: também podem ser usados a nosso favor.

Depois de aprender a trabalhar com arquivos, APIs, automação de dados e banco de dados, é importante entender que nem sempre o programa será executado perfeitamente. Aliás, quem programa sabe que isso é uma raridade, pelo menos na primeira execução.

Durante a execução, podem surgir problemas e situações inesperadas que impedem o Python de continuar executando o código normalmente. Essas situações são chamadas de **erros**. Parece óbvio, mas não é tanto assim, ainda mais porque existem diversos tipos de erro em programação.

### O que é uma exceção

Em Python, esses erros são conhecidos como exceções.

> [!definicao] Exceção
> Situação que acontece quando o interpretador encontra uma operação que não pode ser executada da maneira solicitada.

Quando isso ocorre, o Python interrompe o fluxo normal do programa e gera uma mensagem. Ela indica o tipo de problema encontrado, da melhor forma que o Python tem de comunicá-lo.

```mermaid
flowchart LR
    A["Programa em execução"] --> B["Operação que não pode ser executada"]
    B --> C["Python gera uma exceção"]
    C --> D["Fluxo normal é interrompido"]
    D --> E["Mensagem indica o tipo de problema"]
```

### Causas comuns de exceções

Os erros podem acontecer por diversos motivos. Três situações ilustram bem isso:

| Situação | Por que acontece | O que o Python faz |
|---|---|---|
| Dividir um número por zero | Em matemática, essa operação não é definida | Gera a exceção `ZeroDivisionError` |
| Acessar um arquivo que não existe | O código tenta abrir um arquivo que não está presente no sistema | Gera um erro, pois o arquivo não é encontrado |
| Converter dados para um formato incompatível | O código tenta transformar em número, com `int` ou `float`, um texto que contém letras | Não consegue realizar a conversão e gera uma exceção |

Essas situações fazem parte do dia a dia de quem trabalha com Python. Por isso, não basta saber que os erros vão aparecer, porque eles vão. É preciso saber também como usar a nosso favor as exceções e as estruturas do Python que trabalham com elas.

### Tratamento de exceções

É aqui que entra o tema central do curso: o **tratamento de exceções** em Python.

> [!definicao] Tratamento de exceções
> Recurso que permite ao programa lidar com os erros de forma controlada, evitando que a aplicação pare de funcionar inesperadamente.

### Primeiro exemplo: divisão por zero

Para entender melhor o que são as exceções, vale começar provocando uma. No código abaixo, a variável `numero` recebe o resultado de 10 dividido por 0 e, em seguida, o programa tenta exibir esse valor:

```python
numero = 10 / 0
print(numero)
```

Ao ser executado, o código não exibe um número, e sim um erro, com a mensagem:

```text
division by zero
```

Isso acontece porque a primeira instrução pede que o Python divida o número 10 por 0, justamente a operação que não é definida em matemática.

Nessa instrução, o Python tenta dividir o número 10 por zero:

```python
numero = 10 / 0
print(numero)
```

> [!exemplo] Dez maçãs para zero pessoas
> Dividir 10 por 0 é como tentar dividir dez maçãs por zero pessoas: não existe divisão a fazer.

Na matemática, a divisão por zero não é definida. Por isso, essa operação também não pode ser realizada no Python, que não consegue continuar a execução normalmente.

Quando o interpretador encontra essa situação, ele gera uma exceção chamada `ZeroDivisionError`. Ela indica especificamente que ocorreu uma tentativa de divisão por zero.

### Como ler o traceback

Junto com a exceção, a saída mostra uma mensagem que começa com `Traceback (most recent call last)`.

> [!definicao] Traceback
> Relatório que o Python fornece quando ocorre um erro. Ele mostra onde o erro ocorreu no código e qual foi o tipo de exceção gerada.

No exemplo, o **traceback** indica, com uma setinha, que o erro ocorreu na linha em que a divisão foi realizada.

### O que acontece com o resto do programa

Como o erro ocorre antes da linha `print(numero)`, o programa é interrompido nesse momento. O comando de impressão nunca é executado, porque o Python não consegue continuar depois de encontrar a exceção.

```mermaid
flowchart LR
    A["Tenta calcular 10 / 0"] --> B["Gera ZeroDivisionError"]
    B --> C["Exibe o traceback"]
    C --> D["Programa interrompido"]
    D --> E["print(numero) nunca é executado"]
```

Esse exemplo mostra como um erro pode interromper completamente a execução do programa quando não é tratado.

Por isso, programas maiores, mais sofisticados e mais bem implementados utilizam mecanismos para capturar esses erros. Assim, é possível lidar com eles de forma mais controlada e evitar, inclusive, que esse tipo de exceção apareça para os clientes.

É comum já ter usado um site ou sistema que começou a exibir uma exceção dessas: o usuário percebe que é um bug e não sabe o que fazer. Isso passa uma má impressão.

### Tipos comuns de erro

Existem diferentes tipos de erro, e é importante reconhecer pelo menos os mais comuns, que podem aparecer durante a execução dos programas. Cada tipo indica um problema específico e ajuda o programador a entender o que precisa ser corrigido. Apesar de parecerem cruéis, os erros nos ajudam.

#### `SyntaxError`: problema de sintaxe

O **`SyntaxError`** é um dos erros mais básicos. Ele ocorre quando existe um problema na sintaxe do código, ou seja, quando o programa não segue as regras da linguagem Python.

Isso pode acontecer, por exemplo, quando:

- esquecemos os dois pontos após um `if`;
- deixamos um parêntese aberto, sem fechar;
- escrevemos uma instrução de forma incorreta.

Nesse caso, o Python nem consegue começar a executar o programa, porque o código está escrito em uma forma inválida.

#### `TypeError`: operação com tipo incorreto

O **`TypeError`** acontece quando tentamos realizar uma operação entre tipos de dados incompatíveis.

É o que ocorre ao tentar somar um número com um texto, ou ao realizar uma operação matemática com um tipo de dado que não suporta aquela operação. O Python identifica que os tipos não são compatíveis e interrompe a execução com esse erro.

#### `ValueError`: valor inválido

Já o **`ValueError`** ocorre quando o tipo de dado está correto, mas o valor fornecido não faz sentido para aquela operação.

Um exemplo clássico é a tentativa de converter um texto que contém letras.

O `ValueError` aparece, por exemplo, quando tentamos converter um texto que contém letras em um número, usando a função `int` (números inteiros) ou `float` (números com vírgula). O Python entende que deveria receber um número, mas o valor fornecido não pode ser convertido.

Outro erro conhecido é o **`ZeroDivisionError`**, que acontece quando tentamos dividir um número por zero. Como essa operação não é definida matematicamente, o Python se recusa a executá-la e avisa que aquilo não funciona.

Por fim, há o **`FileNotFoundError`**, o erro de arquivo não encontrado. O nome já é intuitivo: ele aparece quando o programa tenta acessar um arquivo que não existe no local especificado. Isso pode ocorrer quando:

- o nome do arquivo está errado;
- o arquivo não está na pasta onde o programa está sendo executado;
- o caminho informado não está correto, por exemplo, porque esquecemos que estamos dentro de alguma pasta específica.

### Por que conhecer os erros e consultar a documentação

Conhecer esses erros é muito importante, porque eles ajudam a identificar rapidamente o tipo de problema que ocorreu. E eles não são os únicos que existem: uma busca por "exceções em Python" traz uma série de conteúdos explicando os tipos.

Na documentação, a página de erros e exceções reúne as principais exceções tratadas nesta aula, com exemplos de como tratá-las. Entre os assuntos que ela cobre estão:

- erros de sintaxe;
- exceções;
- tratamento de exceções;
- levantamento de exceções;
- encadeamento de exceções.

A documentação é sempre a melhor ferramenta: ela ajuda a entender o que acontece em cada caso e como corrigir. Também existem outros sites que explicam o mesmo conteúdo de outras formas.

### Inteligência artificial exige uma boa base

Hoje, muitas pessoas usam a inteligência artificial a seu favor para resolver esse tipo de exceção. Mesmo assim, para usá-la na correção de um código, é preciso ter uma boa base. É como pegar um código pronto e mudar uma variável: para executar esse código, você precisa ter conhecimento.

Essa base serve para avaliar se aquilo que a inteligência artificial está retornando faz sentido ou não, e se a própria ferramenta que você está utilizando faz sentido ou não.

> [!atenção] A correção pode piorar o código
> Sem essa avaliação, a inteligência artificial pode facilmente piorar muito a estrutura do seu código. Em vez de uma solução rápida, que já está explicada na documentação, o resultado se torna pior.

### Exemplo de `ValueError`

Para ver o `ValueError` na prática, basta tentar converter a palavra `abc` em um número inteiro:

```python
numero = int("abc")
```

Ao executar essa linha, o Python retorna um erro. Para entender o motivo, é preciso lembrar o que a função `int` faz: ela converte um valor para um número inteiro. Normalmente, ela recebe uma string que contém apenas dígitos, como `10` ou `25`, e nesse caso o Python consegue transformar o texto em número inteiro.

Já neste exemplo, a string passada foi `abc`, um texto que contém letras e não representa um número válido. Por isso, o Python tenta realizar a conversão, mas percebe que o valor fornecido não pode ser interpretado como um número inteiro.

Nesse momento, o interpretador gera uma exceção chamada `ValueError` e retorna o relatório de erro já apresentado, o *traceback*.

```mermaid
flowchart LR
    A["int recebe uma string"] --> B{"A string contém apenas dígitos?"}
    B -->|"Sim: 10 ou 25"| C["Converte para número inteiro"]
    B -->|"Não: abc"| D["Gera a exceção ValueError"]
    D --> E["Exibe o traceback"]
```

A exceção gerada nesse caso se chama `ValueError`, diferente da que apareceu no exemplo anterior, a `ZeroDivisionError`.

> [!definicao] ValueError
> Erro que ocorre quando o tipo de dado é correto, mas o valor em si não é apropriado para a operação solicitada.

### Como ler a mensagem do `ValueError`

A mensagem de erro indica exatamente o problema encontrado. Ela começa com `invalid literal for int() with base`, o que significa que o valor `ABC` não pode ser convertido para um número inteiro de base decimal.

Assim como em outros casos, o Python mostra o **traceback**, informando em qual linha do código o problema ocorreu. Há até uma setinha apontando para essa linha.

### O que acontece com o restante do programa

Como o erro acontece na linha da conversão, o programa é interrompido justamente naquele ponto. Por isso, qualquer instrução que viria depois dela não é executada.

```mermaid
flowchart LR
    A["Conversão de ABC para inteiro"] --> B["Valor não pode ser convertido"]
    B --> C["Python gera ValueError"]
    C --> D["Traceback mostra a linha do erro"]
    D --> E["Programa é interrompido"]
    E --> F["Instruções seguintes não são executadas"]
```

### Por que validar os dados

O exemplo parece bobo, mas mostra como é importante **validar os dados** antes de certas operações. Quando o programa recebe dados de usuários ou de arquivos, como os que estavam sendo estudados, nem sempre é garantido que esses valores estejam no formato esperado.

Por isso, em aplicações mais sofisticadas, costuma-se lidar com esse tipo de situação por meio de:

- verificações;
- tratamento de exceções.

Esses recursos evitam que o programa pare de funcionar inesperadamente e que os clientes acabem postando o problema nas redes sociais.

> [!atenção] Não deixe o erro chegar ao cliente
> Um programa que para de funcionar inesperadamente expõe a falha a quem o utiliza. É por isso que se aprende primeiro a conhecer esses erros e, em seguida, a tratá-los.
