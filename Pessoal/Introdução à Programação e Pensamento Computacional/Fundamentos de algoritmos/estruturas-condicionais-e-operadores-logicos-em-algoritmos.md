---
titulo: "Estruturas Condicionais e Operadores Lógicos em Algoritmos"
tags: [operadores, algoritmos, pensamento-computacional, raciocinio-logico, conectivos, variaveis, logica-proposicional]
data: 2026-08-20
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 8
conceitos: [Estrutura Condicional, Condicional Simples, Condicional Composta, Condicional Encadeada, Operadores Relacionais, Operador Lógico E (AND), Operador Lógico OU (OR), Operador Lógico NÃO (NOT)]
---

# Estruturas Condicionais e Operadores Lógicos em Algoritmos

> [!resumo] Do que se trata
> A aula aborda a implementação de estruturas condicionais em algoritmos, detalhando os tipos simples, compostos e encadeados. Em seguida, são introduzidos os operadores lógicos (AND, OR, NOT), que são fundamentais para a álgebra booleana e para a construção de verificações complexas em programação.

## Para lembrar

- **Estrutura Condicional: É um conceito que expressa uma condição ou uma suposição, contendo ou implicando em uma hipótese que, se satisfeita, executa uma determinada instrução.**
- **Estrutura Composta: Possui uma verificação em relação à exceção, permitindo que, se a condição não for satisfeita, seja executada uma série de instruções alternativa (o 'SENÃO' ou 'ELSE').**
- **Estrutura Encadeada: É uma sucessão de condicionais, seguindo o padrão 'SE... SENÃO SE...' para verificar múltiplas condições em ordem.**
- **Operador Lógico E (AND): Retorna 'Verdadeiro' somente quando todas as entradas conectadas são satisfeitas; caso contrário, retorna 'Falso'.**
- **Operador Lógico OU (OR): Retorna 'Verdadeiro' se pelo menos uma das condições conectadas for verdadeira; só retorna 'Falso' se todas forem falsas.**

## O que esta nota responde

- Como eu verifico se um aluno foi reprovado ou aprovado em um algoritmo?
- Qual a diferença entre uma estrutura condicional simples, composta e encadeada?
- Quando devo usar os operadores lógicos AND, OR e NOT em um algoritmo?

## Conceitos

**Estrutura Condicional** · **Condicional Simples** · **Condicional Composta** · **Condicional Encadeada** · **Operadores Relacionais** · **Operador Lógico E (AND)** · **Operador Lógico OU (OR)** · **Operador Lógico NÃO (NOT)**

## Conteúdo

Voltando ao exemplo anterior: para verificar se o aluno foi reprovado ou não, precisamos introduzir um novo conceito, a **estrutura condicional**.

### O que é uma estrutura condicional

A estrutura condicional serve para executar uma instrução somente quando determinada condição é satisfeita.

> [!definicao] Condicional
> Expressa uma condição ou uma suposição: contém ou implica uma suposição ou uma hipótese. Dado o estado de uma pessoa ou de uma coisa, existe uma condição para que algo aconteça.

A ideia central tem dois lados:

- **Condição satisfeita:** a operação é executada.
- **Condição não satisfeita** (a afirmação é uma inverdade): acarreta em uma exceção.

```mermaid
flowchart LR
    A["Condição"] --> B{"Foi satisfeita?"}
    B -->|"Sim"| C["Executa a operação"]
    B -->|"Não"| D["Exceção"]
```

#### Tipos de estrutura condicional

Existem diferentes estruturas condicionais, conforme o que acontece quando a condição é ou não satisfeita:

| Estrutura | Como funciona |
|---|---|
| **Estrutura Simples** | Apenas verifica se a condição foi satisfeita. |
| **Estrutura Composta** | Possui uma verificação em relação à exceção: se a condição não for satisfeita, é jogada uma exceção. |
| **Estrutura Encadeada** | É um `se... senão` dentro de outro, ou seja, uma sucessão de estruturas condicionais. |

Antes de ver cada uma em detalhe, precisamos saber como escrever as condições. É para isso que servem os operadores relacionais.

### Operadores Relacionais

Os **operadores relacionais** nos ajudam a definir as condições dentro de um algoritmo.

| Operador | Significado |
|:---:|---|
| `=` | Igual |
| `!=` | Diferente |
| `>` | Maior que |
| `<` | Menor que |
| `>=` | Maior ou igual |
| `<=` | Menor ou igual |

Todos são utilizados nas diferentes estruturas condicionais, para que elas possam verificar uma determinada afirmação. Se a afirmação for satisfeita, ou seja, se a condição for verdadeira, a ação é executada.

### Exemplos de Estruturas Condicionais

Com os operadores em mãos, podemos ver cada tipo de estrutura em funcionamento.

#### Condicional Simples

A **condicional simples** executa uma instrução apenas se a condição for verdadeira.

Em uma forma próxima do pseudocódigo:

```
SE condição_verdadeira, ENTÃO instrução_para_condição_verdadeira
FIM SE
```

> [!exemplo] Imprimir `X` se for maior que 10
> `X` recebe o somatório de `A` e `B`. Se `X` for maior que 10, seguimos pelo "sim", imprimimos `X` e saímos.

O fluxograma relacionado a esse algoritmo é:

```mermaid
flowchart LR
    A["A e B"] --> B["X recebe A + B"]
    B --> C{"X > 10?"}
    C -->|"Sim"| D["Imprime X"]
    D --> E["Fim"]
    C -->|"Não"| E
```

#### Condicional Composta

A **condicional composta** define também o que fazer quando a condição não é satisfeita. Para isso, usa um `SENÃO` (ou `ELSE`), onde jogamos uma exceção.

A estrutura se lê assim:

1. `SE` a condição acontece, `ENTÃO` é executada uma série de instruções.
2. `SENÃO`, é executada outra série de instruções, para a condição falsa.
3. Só então termina a estrutura condicional.

> [!exemplo] `X` é maior ou igual a 10?
> `X` recebe `A` mais `B`. Em seguida, verificamos se `X` é maior ou igual a 10:
> - **Sim:** faço `X` mais...
> - **Caso contrário:** `X` menos 7.

Vemos aqui a ideia da composta, que acaba sendo uma exceção dentro da outra.

#### Condicional Encadeada

A **condicional encadeada** é um `SE... SENÃO SE...` sucessivo, que serve para verificar uma condição após a outra.

Vale comparar com a média escolar: ela está próxima da estrutura `SE... SENÃO` e, portanto, é uma condicional composta. Já a encadeada continua a sucessão de condicionais:

1. Se a `condição 1` for verdadeira, executa as instruções para essa condição.
2. Se não, verifica a `condição 2` e, se ela for verdadeira, executa as suas instruções.
3. Caso contrário, executa as instruções para quando a `condição 1` e a `condição 2` são falsas.

```mermaid
flowchart LR
    A{"Condição 1?"} -->|"Sim"| B["Instruções da condição 1"]
    A -->|"Não"| C{"Condição 2?"}
    C -->|"Sim"| D["Instruções da condição 2"]
    C -->|"Não"| E["Instruções para condições 1 e 2 falsas"]
```

> [!exemplo] Somatório de `A` e `B`
> Lemos `A` e `B`, fazemos o somatório e verificamos:
> - Se `X` for menor ou igual a 10, `X` é igual a `X` menos 7.
> - Caso contrário, `X` é igual a `X` mais 5.

### Operadores Lógicos

Os **operadores lógicos** são usados quando você precisa de uma resposta simplificada, como verdadeiro ou falso. Por meio deles, a estrutura condicional acaba sendo substituída por um encadeamento de condições.

> [!definicao] Álgebra booleana
> Envolve os operadores `AND`, `OR` e `NOT`, que são bem intuitivos e fáceis de entender.

Cada operador pode ser associado a uma ideia de conjuntos:

| Operador | Nome | Ideia em conjuntos |
|:---:|:---:|---|
| `AND` | E | Interseção |
| `OR` | OU | União |
| `NOT` | NÃO | `A - B`: o que está em `A` e não pertence a `B` |

#### Operador Lógico E (`AND`)

O operador lógico **`E`** verifica as entradas que devem ser satisfeitas. Ele retorna:

- `Falso` se for um ou outro.
- `Verdadeiro` quando os dois são satisfeitos.

*(Nota: A parte de inserção é se gramática e conversação, então escreva provado se não se provar.)*

#### Operador Lógico OU (`OR`)

O operador lógico **`OU`** precisa que apenas uma condição seja verdadeira:

- Se uma condição ou a outra é verdadeira, o resultado é `Verdadeiro`.
- Se ambas forem falsas, o resultado é `Falso`.

É interessante notar a associação com os conjuntos: o `OR` é a união, enquanto o `AND` é a interseção.

> [!exemplo] Plantas regadas
> Se choveu **ou** a grama está molhada, então escreva "plantas regadas". Caso contrário, regar...
>
> A partir da união desses dois conjuntos, já temos um cenário que pode ser analisado.

#### Operador Lógico NÃO (`NOT`)

O operador lógico **`NÃO`** é um operador de negação: o resultado da operação é a inversão do resultado lógico.

| Condição | Resultado com `NOT` |
|:---:|:---:|
| Verdadeira | Falsa |
| Falsa | Verdadeira |

> [!exemplo] Negação com conjuntos
> A negação também pode ser utilizada na forma `A - B`: tudo que não está em `B`, ou seja, tudo que está em `A` e não pertence a `B`.

É essa a ideia do operador lógico de negação.

## Relacionado

- [[operadores-variaveis-e-estruturas-de-controle-em-algoritmos]]
- [[logica-proposicional-3-conectivos-parte-2]]
- [[10 - AutoML e Tuning de Modelos]]
- [[tecnicas-de-logica-de-programacao-linear-estruturada-e-modular]]
