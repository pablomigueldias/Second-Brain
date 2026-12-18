---
titulo: "Funções em Programação: Conceito, Modularização e Reutilização de Código"
tags: [algoritmos, variaveis, conceitos, fundamentos, pensamento-computacional, estruturas-de-dados]
data: 2026-08-20
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 7
conceitos: [Função, Modularização, Subprograma, Subalgoritmo, Subrotina, Assinatura da Função, Parâmetros]
---

# Funções em Programação: Conceito, Modularização e Reutilização de Código

> [!resumo] Do que se trata
> A aula aborda o conceito de funções, explicando que elas são blocos de instruções que realizam tarefas específicas e são sinônimas de subprograma, subalgoritmo ou subrotina. É detalhada a importância da modularização, que torna o código mais legível, conciso e permite a reutilização de código. Por fim, o fluxo de execução e a assinatura da função são explicados, mostrando como o código é modularizado para ganho de manutenção.

## Para lembrar

- **Funções são blocos de instruções que realizam tarefas específicas e são identificadas por nome e parâmetros.**
- **A modularização do código torna-o mais claro, conciso e permite a reutilização de código, evitando a necessidade de copiar e colar trechos de código.**
- **A assinatura de uma função é determinada pelo nome da função e pelos parâmetros que ela possui.**
- **As variáveis utilizadas dentro de uma função são desalocadas da memória no momento em que a função retorna o resultado para o programa principal.**
- **O fluxo de execução de uma função envolve: 1) envio de dados, 2) processamento, e 3) retorno do resultado esperado.**

## O que esta nota responde

- O que são funções em programação e por que usá-las?
- Qual é o ganho prático de modularizar um algoritmo usando funções?
- Como funciona o fluxo de execução e a assinatura de uma função?

## Conceitos

**Função** · **Modularização** · **Subprograma** · **Subalgoritmo** · **Subrotina** · **Assinatura da Função** · **Parâmetros**

## Conteúdo

### O que são funções

Uma **função** é um trecho de código separado em um espaço próprio, que pode ser reutilizado sempre que o programa precisar dele.

A ideia vem da matemática, na qual a computação é muito baseada. Os matemáticos deram uma grande contribuição à área: o próprio pai da computação, Alan Turing, era matemático. Daí as muitas analogias entre os dois campos.

#### A origem matemática

De forma geral, uma função conecta um elemento de um conjunto A a um elemento de um conjunto B. Ou seja, a partir do argumento que recebe, ela retorna um valor associado a ele.

```mermaid
flowchart LR
    A["Elemento de A (argumento)"] --> F["Função"]
    F --> B["Elemento de B (valor retornado)"]
```

#### Sinônimos

As funções também são conhecidas por outros nomes:

- Subprograma
- Subalgoritmo
- Subrotina
- Método
- Bloco

O termo "método" é muito ligado à Programação Orientada a Objeto, mas todos são sinônimos e trazem a mesma ideia: a de função. Da mesma forma, quando se fala da **técnica modular** em lógica, o conceito associado é o de função.

### Definição formal

A definição formal diz o que uma função é dentro do código e qual é o seu papel.

> [!definicao] Função (ou subrotina)
> Bloco de instruções que realiza uma tarefa específica. É um trecho de código com objetivo específico, identificado por nome e parâmetros, que pode ser chamado dentro do código principal.

Essa definição vem da **decomposição de algoritmos**: modular o algoritmo para torná-lo mais legível e permitir o reaproveitamento de código.

### Por que modularizar?

**Modularizar** é dividir o código em funções, para que ele fique mais claro e reutilizável.

Uma dúvida comum é: "Não é mais fácil fazer tudo junto, deixar tudo no mesmo local?" Para quem está iniciando, modularizar pode ser um pouco complicado, mas com o tempo se pega o jeito.

Os benefícios são vários:

- o código fica mais claro e mais conciso;
- fica mais limpo e mais legível;
- permite a reutilização de código.

> [!exemplo] A mesma operação em vários pontos
> Imagine uma mesma operação utilizada em pontos diferentes do programa. Em vez de copiar e colar o trecho de código, você utiliza uma função.
>
> O trecho fica em um único lugar. Se for preciso alterá-lo, a mudança é feita em um ponto só, e não em N pontos distintos do programa principal.

| Situação | Copiar e colar | Usar uma função |
|---|---|---|
| Onde fica o trecho | Repetido em cada ponto de uso | Em um único lugar |
| Como alterar | Em N pontos distintos | Em um ponto só |

### Componentes e assinatura

Os componentes são as partes que formam uma função e permitem identificá-la e usá-la.

| Componente | O que é |
|---|---|
| **Definição** | O objetivo que a função possui |
| **Nome da função** | O identificador usado para invocá-la |
| **Parâmetros** | As variáveis que ela vai utilizar |

Dois desses componentes, o nome e os parâmetros, formam a assinatura.

> [!definicao] Assinatura da função
> É determinada pelo nome da função e pelos parâmetros que ela possui.

> [!atenção] As variáveis só existem dentro da função
> Essas variáveis são utilizadas apenas dentro da função. Elas são destruídas no momento em que a função retorna o resultado para o programa principal, ou seja, são desalocadas da memória.

### Fluxo de execução

O fluxo de execução mostra o caminho dos dados, do envio à função até o retorno do resultado:

1. Os dados são enviados para a função.
2. A função executa o processamento.
3. A função retorna o resultado esperado pela operação proposta.

```mermaid
flowchart LR
    A["Dados enviados"] --> B["Função executa o processamento"]
    B --> C["Resultado retornado"]
```

A função efetivamente altera o estado do programa.

### Exemplo prático: média escolar

Este exemplo mostra a sintaxe de uma função e o ganho que ela traz ao algoritmo: nesse caso, a reutilização de código.

A função `média_escolar` funciona assim:

1. Inicializa a variável de resultado com zero.
2. Calcula o resultado: nota 1 mais nota 2, dividido por 2.
3. Retorna o resultado.

Em pseudocódigo:

```text
função média_escolar(nota1, nota2)
    resultado = 0
    resultado = (nota1 + nota2) / 2
    retorne resultado
```

Em vez de escrever esse cálculo três vezes, basta chamar a função para os alunos distintos.

> [!exemplo] E se o cálculo da média mudar?
> Sem a função, seria preciso mudar o código em três locais diferentes. Com ela, a modificação é feita apenas dentro da função.
>
> O ganho é muito grande, tanto em manutenção quanto em escrita de código.

### O conceito em uma frase

Criar uma função é pegar um trecho de código que será utilizado algumas vezes e colocá-lo em um espaço específico, modulando o código para poder reutilizá-lo dentro do programa. É só isso, e os ganhos atrelados são diversos.

## Relacionado

- [[visao-geral-da-carreira-em-ti-da-rede-a-ciencia-de-dados-e-programacao]]
- [[conceitos-fundamentais-de-logica-e-logica-de-programacao]]
- [[fundamentos-de-algoritmos-variaveis-tipos-de-dados-e-estruturas-de-controle]]
- [[fundamentos-e-pilares-do-pensamento-computacional]]
