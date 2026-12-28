---
titulo: "Boas práticas no tratamento de exceções: prevenção de erros, mensagens claras e manutenção do código"
tags: [python, tratamento-de-excecoes, depuracao, fundamentos, conceitos, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 4
conceitos: [Prevenção de erros, Validação de entrada do usuário, Tratamento de exceções com try/except, Mensagens de erro claras, ZeroDivisionError, Manutenção do código, Depuração]
---

# Boas práticas no tratamento de exceções: prevenção de erros, mensagens claras e manutenção do código

> [!resumo] Do que se trata
> A aula mostra como prevenir erros verificando os dados antes de executar uma operação arriscada, com o exemplo de validar se o texto recebido por input representa um número. Também compara mensagens de erro claras, como 'Digite apenas números', com mensagens técnicas do Python, como ZeroDivisionError, que um usuário leigo não entende. Por fim, explica como o tratamento de exceções deixa o programa mais seguro, facilita a manutenção e a depuração e torna o código mais confiável e fácil de evoluir.

## Para lembrar

- **Sempre que possível, prevenir o erro verificando os dados antes é melhor do que executar a operação arriscada e só depois capturar a exceção com try/except.**
- **Toda entrada recebida por input é tratada como texto, por isso é preciso verificar se ela representa um número antes de converter.**
- **Uma mensagem como 'Digite apenas números' permite que o usuário leigo corrija a entrada, enquanto ZeroDivisionError só é entendida por programadores.**
- **Um programa com bom tratamento de exceções prevê dados inválidos, arquivos inexistentes e operações que podem falhar, em vez de parar abruptamente.**
- **Registrar informações de erro ou exibir mensagens que ajudem a identificar a causa reduz o tempo gasto na depuração.**

## O que esta nota responde

- Qual é a diferença entre prevenir um erro e tratar com try/except?
- Como verificar se o que o usuário digitou no input é mesmo um número antes de converter?
- Por que o tratamento de exceções e as mensagens claras facilitam a manutenção e a depuração do código?

## Conceitos

**Prevenção de erros** · **Validação de entrada do usuário** · **Tratamento de exceções com try/except** · **Mensagens de erro claras** · **ZeroDivisionError** · **Manutenção do código** · **Depuração**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Prevenção, mensagens claras e manutenção | ▪▪ |
| Depuração e benefícios de tratar exceções | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Prevenção de erros** | Verificar previamente se os dados estão corretos, em vez de deixar o programa executar uma operação arriscada e só depois capturar a exceção. |
| **Manutenção do código** | Facilidade de entender, corrigir e melhorar um programa ao longo do tempo. |

## Pegadinhas

- Prevenção não é o mesmo que tratamento com try/except: a prevenção verifica os dados antes e impede a operação inválida; o try/except executa a operação arriscada e depois captura a exceção.
- O que input devolve é texto, não número, mesmo quando o usuário digita 5; por isso é preciso verificar o texto antes de converter.
- ZeroDivisionError é mensagem técnica, voltada para programadores; "Digite apenas números" é mensagem clara, que também o usuário leigo entende.
- O tratamento de exceções não serve apenas para evitar que o programa falhe: ele também torna o código mais confiável, mais fácil de evoluir e mais fácil de manter.

## Teste-se

> [!question]- Qual é a diferença entre prevenir um erro e tratá-lo com try/except?
> Na prevenção, o programa verifica os dados antes e impede a operação inválida. Com try/except, ele executa a operação arriscada e depois captura a exceção.

> [!question]- Por que é preciso verificar o valor recebido por input antes de convertê-lo?
> Porque toda entrada recebida por input é tratada como texto. Antes de converter, é preciso saber se esse texto realmente representa um número.

> [!question]- Como fazer a verificação do número digitado no exemplo da aula?
> Com um método que verifique os dígitos do texto, junto com uma estrutura condicional simples, com else, para tratar as inconsistências.

> [!question]- Por que "Digite apenas números" é melhor para o usuário do que uma mensagem como ZeroDivisionError?
> Porque as mensagens padrão do Python são, em muitos casos, técnicas e voltadas para programadores. A mensagem clara permite que o usuário leigo compreenda o problema e corrija a entrada.

> [!question]- Quais situações inesperadas um bom tratamento de exceções passa a prever?
> Dados inválidos, arquivos inexistentes e operações que podem falhar. Assim, o programa lida com elas de forma controlada, em vez de parar abruptamente.

> [!question]- Como o tratamento de exceções facilita a depuração?
> O programa pode registrar as informações de erro ou apresentar mensagens que ajudam a identificar a causa. Isso reduz o tempo gasto procurando a origem do problema.

## Conteúdo

### Prevenção de erros

A **prevenção de erros** consiste em evitar que o erro aconteça, em vez de apenas reagir a ele. Depois de aprender a tratar exceções com `try`/`except`, é importante lembrar que, sempre que possível, essa é a melhor estratégia.

> [!definicao] Prevenção de erros
> Verificar previamente se os dados estão corretos, em vez de deixar o programa executar uma operação arriscada e só depois capturar a exceção.

Dessa forma, conseguimos impedir que uma operação inválida seja realizada e, por exemplo, que várias operações inválidas acabem registradas no banco de dados.

| Estratégia | Como funciona |
|---|---|
| Tratamento com `try`/`except` | O programa executa a operação arriscada e depois captura a exceção |
| Prevenção | O programa verifica os dados antes e impede a operação inválida |

#### Exemplo: validar um número digitado

O programa começa solicitando um valor ao usuário com a função `input`. O que for digitado fica armazenado na variável `numero`:

```python
numero = input("Digite o número: ")
```

Toda entrada recebida por `input` é tratada como texto. Por isso, antes de converter o valor, precisamos verificar se esse texto realmente representa um número.

```mermaid
flowchart LR
    A["Usuário digita um valor"] --> B["input devolve um texto"]
    B --> C{"O texto representa um número?"}
    C -->|"Sim"| D["Converte e usa o valor"]
    C -->|"Não"| E["Mostra: valor inválido"]
```

Testando o programa com duas entradas diferentes, temos:

| Entrada | Resultado |
|---|---|
| `5` | Retorna `5` |
| `ABC` | Valor inválido |

Para fazer essa verificação, basta usar um método que verifique os dígitos do texto, junto com uma estrutura condicional simples, com `else`, para tratar as inconsistências. É uma volta aos primórdios da programação: uma estrutura básica já ajuda a identificar esse tipo de problema.

### Mensagens de erro claras

Além da verificação, outro ponto importante é a simplicidade de trabalhar com **mensagens claras de erro**. Às vezes, uma simples mensagem já ajuda tanto o usuário quanto o programador que está implementando o sistema.

No mesmo exemplo, se o usuário digitar `ABC`, o programa pode responder:

```text
Digite apenas números
```

A mensagem deixa claro o que está acontecendo, e o usuário consegue corrigir a entrada.

Já as mensagens padrão exibidas pelo Python são, em muitos casos, mais técnicas e voltadas para programadores. É o caso do `ZeroDivisionError`, visto anteriormente:

| Mensagem | Quem entende |
|---|---|
| `ZeroDivisionError` | Programadores; um usuário leigo não entende |
| `Digite apenas números` | Também o usuário leigo, que já começa a compreender o problema |

> [!atenção] Lembre-se de quem usa o sistema
> O sistema é utilizado por pessoas muitas vezes leigas. Uma mensagem clara já ajuda muito.

### Manutenção do código

Depois de tratar erros, validar dados e mostrar mensagens claras, chegamos à **manutenção do código**, que se refere à facilidade de entender, corrigir e melhorar um programa ao longo do tempo.

#### Um programa mais seguro

Quando o programa possui um bom tratamento de exceções, ele se torna mais seguro. Isso acontece porque o código passa a prever situações inesperadas, como:

- dados inválidos;
- arquivos inexistentes;
- operações que podem falhar.

Assim, em vez de permitir que o programa pare abruptamente, o tratamento de exceções permite lidar com essas situações de forma mais controlada.

#### Um código mais fácil de manter

Outro benefício é que o código se torna mais fácil de manter. Programas reais costumam crescer com o tempo e, muitas vezes, são modificados por diferentes desenvolvedores.

Por isso, quando o código possui um tratamento adequado de erros e mensagens claras, tudo fica mais fácil não só para o usuário que está utilizando o programa, mas também para o programador que vier a editar esse código.

Um bom tratamento de exceções também facilita o processo de **depuração**. Quando ocorre um problema, o programa pode registrar as informações de erro ou apresentar mensagens que ajudam a identificar a causa.

Isso reduz o tempo gasto tentando encontrar a origem do problema, seja por tentativa e erro, seja jogando o código na IA em busca de uma solução.

### Por que tratar exceções é uma boa prática

Por esses motivos, o tratamento adequado de exceções é uma ótima prática de programação. Ele não apenas evita que o programa falhe, mas também torna o código:

- mais confiável;
- mais fácil de evoluir;
- mais fácil de manter ao longo do tempo.

Com isso, encerra-se o curso de tratamento de exceções, que passou por diferentes conceitos e diferentes problemas.
