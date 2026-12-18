---
titulo: "Conceitos Fundamentais de Lógica e Lógica de Programação"
tags: [fundamentos, conceitos, pensamento-computacional, raciocinio-logico, estudo]
data: 2026-08-19
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 7
conceitos: [problema, lógica formal, lógica na computação, lógica de programação, algoritmo, pensamento computacional, raciocínio lógico]
---

# Conceitos Fundamentais de Lógica e Lógica de Programação

> [!resumo] Do que se trata
> Apresenta a definição de problema como um desvio de percurso que impede de atingir um objetivo e a lógica como instrumento para solucionar essa questão. Explora as origens filosóficas da lógica através de dedução, indução, hipótese e inferência para organizar o pensamento e determinar o que é verdadeiro. Demonstra a aplicação da lógica na computação e na programação como a organização estruturada e assertiva de instruções em algoritmos para que computadores executem tarefas.

## Para lembrar

- **Um problema é caracterizado como uma questão ou desvio de percurso que impede atingir um objetivo com eficiência e eficácia, possuindo múltiplas soluções possíveis.**
- **Formalmente na filosofia, a lógica trata de operações intelectuais como dedução, indução, hipótese e inferência para determinar a veracidade das coisas em um contexto.**
- **Na computação, a lógica consiste na organização e no planejamento de soluções assertivas em um algoritmo para viabilizar a implantação de um programa.**
- **Diferente dos seres humanos, que usam a lógica de forma intuitiva, os computadores dependem de instruções detalhadas e sequenciais para executar qualquer ação.**
- **Aprender a programar computadores desenvolve o raciocínio lógico e o pensamento computacional para estruturar o pensamento de forma mais objetiva.**

## O que esta nota responde

- Qual é a definição formal e prática de lógica e de problema?
- Como a lógica se aplica no contexto da computação e construção de algoritmos?
- Por que a lógica de programação exige instruções detalhadas ao contrário do raciocínio intuitivo humano?

## Conceitos

**problema** · **lógica formal** · **lógica na computação** · **lógica de programação** · **algoritmo** · **pensamento computacional** · **raciocínio lógico**

## Conteúdo

A **lógica** aplicada à programação é um processo de pensamento ligado a três ideias que andam de mãos dadas: o pensamento computacional, os algoritmos e a resolução de problemas. Esta nota apresenta esse conceito e mostra como ele se aplica ao desenvolvimento. As próprias definições deixam clara a grande relação entre essas ideias.

A aula se divide em duas partes:

1. O que é lógica?
2. Técnicas de lógica de programação.

### O que é um problema?

A lógica surge da necessidade de resolver algum problema. Por isso, o primeiro passo é entender o que é um problema.

> [!definicao] Problema
> Um **problema** é uma questão, uma proposta duvidosa, um objeto de discussão que pode ter inúmeras soluções.

De modo mais formal, o problema é uma questão que foge de uma determinada regra. Ou melhor: é um **desvio de percurso** que impede de atingir um objetivo com eficiência e eficácia.

### O que é lógica?

#### Definição geral

A lógica se define em relação ao problema: um é o obstáculo, a outra é o que ajuda a superá-lo.

| Conceito | Papel |
| --- | --- |
| **Problema** | É o desvio de percurso que impede de atingir o objetivo |
| **Lógica** | É o que nos auxilia a resolver esse problema |

```mermaid
flowchart LR
    A["Problema: desvio de percurso"] --> B["Lógica: auxilia a resolver"]
    B --> C["Objetivo atingido"]
```

#### Definição formal

A definição formal de lógica parte da filosofia, que trata das formas de pensamento em geral:

- dedução;
- indução;
- hipótese;
- inferência;
- operações intelectuais que visam à determinação do que é verdadeiro ou não.

> [!definicao] Lógica
> Forma de pensamento estruturada que nos auxilia a determinar o que é verdadeiro ou não dentro de um contexto e, com isso, a resolver problemas.

A lógica é, portanto, uma **organização coesa de raciocínio**. Com ela, conseguimos ordenar uma sequência que:

- segue convenções;
- permite desencadear acontecimentos.

Ela fornece uma ordenação, um sentido: o que é verdadeiro em um determinado contexto ou para uma determinada situação.

### Lógica na computação

Na computação, a lógica serve para organizar as instruções que tornam um programa possível.

> [!definicao] Lógica na computação
> Organização e planejamento das soluções assertivas em um algoritmo, a fim de viabilizar a implantação de um programa.

Essa definição é a anterior aplicada a um alvo específico. A lógica continua sendo uma ordenação coesa, uma forma de raciocínio que segue convenções, desencadeia acontecimentos e tem o fim de resolver um problema. Aqui, o objetivo é um programa e a sua execução.

A lógica fornece, então, a organização mais assertiva das instruções em relação ao algoritmo, o que viabiliza o programa.

```mermaid
flowchart LR
    A["Problema"] --> B["Lógica: organização e planejamento"]
    B --> C["Algoritmo: instruções"]
    C --> D["Programa em execução"]
```

#### A lógica no cotidiano

Essa definição também se aplica ao dia a dia. Seguimos uma sequência de instruções baseadas em ações, e essas ações estão relacionadas a uma ação maior. Essa ação principal é o alvo, o objetivo que se quer alcançar.

> [!exemplo] O café da manhã
> Pense em acordar e tomar o seu cafezinho:
>
> - **Objetivo:** tomar o café.
> - **Algoritmo:** uma instrução passo a passo para fazer o café e depois tomá-lo.
> - **Lógica:** a organização e o planejamento das instruções, de maneira assertiva, para que você consiga produzir o café.
> - **Execução do programa:** com o café feito, o programa é executado.

### Lógica de programação

A **lógica de programação** é o uso da lógica para dar ao computador as instruções detalhadas de que ele precisa para executar uma tarefa.

Ela é necessária porque pessoas e computadores lidam com a lógica de formas diferentes:

| Pessoas | Computadores |
| --- | --- |
| Utilizam a lógica de maneira intuitiva | Não utilizam a lógica de maneira intuitiva |
| Podem prever comportamentos | Precisam de instruções detalhadas para executar os mesmos passos que nós |

> [!atenção] Falta de costume
> Como usamos a lógica de forma intuitiva, muitas vezes nos falta o costume de detalhar as instruções. O computador, porém, precisa desse detalhamento.

#### Programar ensina a pensar

Uma frase de Steve Jobs resume o valor desse aprendizado:

> "Everybody in this country should learn how to program a computer."
>
> "Todos nesse país deveriam aprender a falar a programação de computador, programar no computador, porque isso ensina como pensar."

Programar ensina a pensar porque exige o pensamento computacional e o raciocínio lógico, ao qual a lógica está atrelada. Assim, aprendemos a pensar de uma maneira mais objetiva.

Em síntese, a lógica é usada para resolver problemas, executar ações e chegar a um determinado objetivo. Sim, todos deveríamos aprender a programar um computador.

Com o conceito de lógica estabelecido, o próximo passo é a segunda parte da aula: as técnicas de lógica de programação.

## Relacionado

- [[visao-geral-da-carreira-em-ti-da-rede-a-ciencia-de-dados-e-programacao]]
- [[raciocinio-logico-inducao-deducao-e-abducao]]
- [[fundamentos-e-pilares-do-pensamento-computacional]]
- [[aplicacao-do-pensamento-computacional-jogo-de-adivinhacao-e-algoritmo-de-busca-b]]
