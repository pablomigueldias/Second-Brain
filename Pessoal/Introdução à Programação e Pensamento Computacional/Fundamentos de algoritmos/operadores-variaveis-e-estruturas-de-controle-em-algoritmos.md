---
titulo: "Operadores, Variáveis e Estruturas de Controle em Algoritmos"
tags: [algoritmos, variaveis, operadores, fundamentos, pensamento-computacional, engenharia-de-software]
data: 2026-08-19
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 7
conceitos: [Operadores, Variáveis, Constantes, Instruções, Ordem de Prioridade dos Operadores, Entrada de Dados, Processamento de Dados, Saída de Dados]
---

# Operadores, Variáveis e Estruturas de Controle em Algoritmos

> [!resumo] Do que se trata
> A aula aborda as instruções primitivas, detalhando como os operadores (unários e binários) são usados para realizar cálculos matemáticos e definindo a ordem de prioridade desses operadores. Em seguida, explica o ciclo completo de um algoritmo, cobrindo a entrada, o processamento e a saída de dados, e finaliza com a estruturação de variáveis e o uso de estruturas condicionais.

## Para lembrar

- **As instruções determinam as ações que iremos executar em cima dos nossos dados, geralmente cálculos matemáticos, utilizando operadores.**
- **Os operadores podem ser tanto binários quanto unários.**
- **Um algoritmo possui variáveis, constantes, instruções e dados de entrada e de saída, formando uma estrutura sequencial.**
- **As estruturas condicionais permitem verificar se um evento ocorreu ou não, alterando o fluxo de execução do algoritmo.**

## O que esta nota responde

- O que são instruções e como elas são usadas para manipular dados em um algoritmo?
- Como funciona a ordem de prioridade dos operadores em um cálculo matemático?
- Quais são os componentes essenciais que formam a estrutura completa de um algoritmo?

## Conceitos

**Operadores** · **Variáveis** · **Constantes** · **Instruções** · **Ordem de Prioridade dos Operadores** · **Entrada de Dados** · **Processamento de Dados** · **Saída de Dados**

## Conteúdo

### Instruções primitivas

As **instruções primitivas** determinam as ações que executamos sobre os dados, geralmente cálculos matemáticos.

Para realizar esses cálculos, combinamos dois elementos:

- os **operadores**, que indicam a operação a ser feita;
- as **variáveis** e as **constantes**, que são a informação usada como entrada (`input`) do cálculo.

#### Definição de instrução

> [!definicao] Instrução
> Executa um determinado tipo de ação para manipular o dado. As instruções são um vocabulário, uma linguagem de palavras-chave de uma determinada programação, que tem por finalidade comandar um computador que irá tratar os dados.

Em outras palavras, são as instruções que determinam as ações que vão processar e tratar os dados.

### Operadores

Os operadores realizam os cálculos dentro das instruções. Eles podem ser **unários** ou **binários**: a exponenciação, por exemplo, é binária porque precisa de dois números.

| Operador | Tipo | O que faz |
|---|---|---|
| **Manutenção de sinal** | Unário | Mantém o sinal que acompanha o número: se é negativo, continua negativo; se é positivo, continua positivo. |
| **Inversão de sinal** | Unário | Um sinal de menos na frente do número, seja ele positivo ou negativo, inverte o seu sinal. |
| **Exponenciação** | Binário | Eleva um número a outro; por isso precisa de dois números. |

#### Ordem de prioridade dos operadores

A **ordem de prioridade** define qual operação vem antes das outras em um cálculo, e por isso é crucial.

| Prioridade | Operações |
|---|---|
| 2 | Exponenciação |
| 3 | Multiplicação de um inteiro ou real; divisão de um real |
| 4 | Adição; subtração; divisão de um inteiro (divisão por inteiro) |

Assim, a exponenciação vem em segundo lugar na ordem de prioridade e, em seguida, vem a divisão.

> [!atenção] Operações no mesmo nível
> - A divisão e a multiplicação têm o mesmo nível de prioridade (na tabela, a divisão de um real e a multiplicação ficam no nível 3).
> - A adição, a subtração e a divisão por inteiro também compartilham o mesmo nível, o nível 4.

#### Operadores em uso

> [!exemplo] Área de um parque
> A área é dada por:
>
> $\pi \times raio^2$
>
> Nessa expressão, temos:
> - a constante $\pi$;
> - a variável `raio`, elevada ao quadrado;
> - a variável `área`, que é igual ao resultado da expressão.

### Sintaxe e linguagens

A **sintaxe** é a notação particular com que cada linguagem expressa um conceito. O mesmo objeto pode, portanto, ser escrito de formas diferentes em linguagens distintas.

> [!exemplo] O objeto "janela"
> Vamos supor que exista, dentro da linguagem de programação, o objeto "janela". O conceito é um só, mas a palavra muda:
>
> | Idioma | Como se diz |
> |---|---|
> | Português | "janela" |
> | Inglês | `window` |
> | Espanhol | `ventana` |

Na programação acontece o mesmo: as funções primitivas possuem uma sintaxe particular em cada linguagem. Essa notação também está relacionada aos operadores.

### Entrada, processamento e saída de dados

Entrada, processamento e saída são outros conceitos ligados às instruções primitivas: descrevem o caminho dos dados dentro de um algoritmo.

1. **Entrada:** os dados são importados de algum lugar, como um arquivo ou um diretório.
2. **Processamento:** os dados são levados a um ambiente computacional, onde são processados.
3. **Saída:** os dados são impressos de alguma forma, seja em tela ou em outro dispositivo de saída.

```mermaid
flowchart LR
    A["Entrada"] --> B["Processamento"]
    B --> C["Saída"]
```

#### Exemplo: média escolar

O cálculo de uma média escolar mostra essas etapas em um programa completo.

> [!atenção] Estrutura não é sintaxe
> O exemplo usa apenas uma estruturação. A estruturação do algoritmo independe de sintaxe e independe da técnica de representação de algoritmos.

```text
início
nota1 = 5
nota2 = 8
resultado = 0
resultado = (nota1 + nota2) / 2
escreva resultado
fim
```

O cálculo usa os valores de `nota1` e `nota2` definidos no começo do programa. A instrução seguinte escreve o resultado, e o programa termina.

**Saída:** `6.5`

#### Por que o resultado começa em zero?

O valor zero significa que estamos inicializando a variável.

> [!definicao] Inicialização de variável
> É a atribuição de um valor inicial à variável. É como dizer ao computador: "Naquele espacinho de memória que você vai alocar para essa variável específica, atribua o valor zero."

### Componentes da estrutura algorítmica

O exemplo da média reúne os componentes de um algoritmo:

- as variáveis;
- as constantes;
- as instruções;
- os dados de entrada e de saída.

Organizados dessa forma, eles compõem uma estrutura sequencial.

> [!definicao] Estrutura sequencial
> Estrutura em que há uma ordenação: as ações são realizadas cada uma no seu tempo.

### Estruturas condicionais

E se quisermos verificar se o aluno foi aprovado ou não, como fazemos isso?

Nesse caso, entramos na parte de **estruturas condicionais** e operadores.

## Relacionado

- [[fundamentos-de-algoritmos-variaveis-tipos-de-dados-e-estruturas-de-controle]]
- [[fundamentos-e-pilares-do-pensamento-computacional]]
- [[Diagrama de Atividade]]
- [[fundamentos-de-algoritmos-conceito-estruturacao-e-formas-de-representacao]]
