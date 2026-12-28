---
titulo: "Interfaces e classes abstratas em Python: o conceito de contrato"
tags: [python, programacao-orientada-a-objetos, heranca, conceitos, fundamentos, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 3
conceitos: [Interface, Contrato, Classe abstrata, Assinatura de métodos, Herança múltipla, Módulo abc, Diferenças entre Java e Python]
---

# Interfaces e classes abstratas em Python: o conceito de contrato

> [!resumo] Do que se trata
> A aula apresenta a interface como um contrato que define o que uma classe deve fazer, e não como fazer, usando o projeto de uma lapiseira como exemplo. Mostra que o Python não tem a palavra reservada `interface` e que os contratos são criados com classes abstratas, que não podem ser instanciadas. Compara ainda Python e Java, relacionando a existência de `interface` no Java à ausência de herança múltipla entre classes.

## Para lembrar

- **Interface é um contrato que define os métodos e suas assinaturas: diz o que a classe deve fazer, e não como fazer.**
- **O Python não tem a palavra reservada `interface`; os contratos são criados com classes abstratas.**
- **Classes abstratas não podem ser instanciadas.**
- **O Java não permite herança múltipla: estender duas classes abstratas gera erro do compilador, e por isso a linguagem oferece `interface`.**
- **O Python permite herança múltipla, então uma classe pode estender quantas classes abstratas forem necessárias para compor vários contratos.**

## O que esta nota responde

- O que é uma interface na programação e para que ela serve?
- Como criar um contrato em Python se a linguagem não tem a palavra reservada `interface`?
- Por que o Java precisa de `interface` e o Python não?

## Conceitos

**Interface** · **Contrato** · **Classe abstrata** · **Assinatura de métodos** · **Herança múltipla** · **Módulo abc** · **Diferenças entre Java e Python**

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Interface** | Um contrato que define os métodos, ou seja, o que deve ser feito, e suas respectivas assinaturas. A interface diz o que a classe deve fazer, e não como fazer. |
| **Herança múltipla** | A possibilidade de uma classe herdar de mais de uma classe. |

## Pegadinhas

- A interface define o que a classe deve fazer, não como fazer.
- O Python não tem a palavra reservada `interface`, mas o conceito pode ser aplicado com classes abstratas.
- Java não permite herança múltipla; Python permite.
- Java também tem classe abstrata; o que ele não permite é estender duas delas, o que gera erro do compilador.
- Para compor vários contratos, Java usa `interface`; Python estende várias classes abstratas.
- Classes abstratas podem ser estendidas, mas não podem ser instanciadas.

## Teste-se

> [!question]- O que é uma interface?
> É um contrato que define os métodos, ou seja, o que deve ser feito, e suas respectivas assinaturas. Ela diz o que a classe deve fazer, e não como.

> [!question]- Como se cria um contrato em Python, se não existe a palavra reservada `interface`?
> Usando classes abstratas, criadas com o módulo `abc`. Uma classe pode estender quantas forem necessárias.

> [!question]- O que não se pode fazer com uma classe abstrata?
> Ela não pode ser instanciada.

> [!question]- O que acontece em Java ao tentar estender duas classes abstratas?
> O compilador dá um erro, porque Java não permite herança múltipla. Para esses casos, a linguagem oferece a palavra reservada `interface`.

> [!question]- Por que o Python não depende de um tipo `interface`?
> Porque permite herança múltipla. Basta criar as classes abstratas e estendê-las quantas vezes for preciso.

> [!question]- No exemplo da lapiseira, o que faz parte da interface e o que não importa?
> Fazem parte o lugar para colocar o grafite e o botão que, ao ser apertado, faz o grafite descer e sair pela ponta. A forma e a cor não importam.

## Conteúdo

### Classes abstratas: objetivo e roteiro

O objetivo desta aula é aprender o conceito de **contrato** e entender como as classes abstratas permitem implementá-lo em Python. O único pré-requisito é ter conhecimentos básicos da linguagem.

O assunto se divide em duas etapas:

- **Etapa 1:** entender o que são interfaces e para que elas servem na programação.
- **Etapa 2:** criar classes abstratas com o módulo `abc` do Python para implementar o conceito de interface.

Esta aula cobre a parte conceitual. A criação das classes abstratas na prática fica para a próxima.

### O que são interfaces

Uma **interface** define um padrão: todos os que querem implementar algo seguem esse mesmo padrão para chegar ao resultado final. O ponto mais importante é que ela determina *o que* a classe deve fazer, e não *como*.

> [!definicao] Interface
> Um contrato que define os métodos, ou seja, o que deve ser feito, e suas respectivas assinaturas.
> A interface diz o que a classe deve fazer, e não como fazer.

Um objeto do dia a dia ajuda a visualizar a ideia.

> [!exemplo] A interface da lapiseira
> Imagine que você quer projetar uma lapiseira. Ela precisa ter:
> - um lugar para colocar o grafite;
> - um botão que, ao ser apertado, faz o grafite descer e sair pela ponta.
>
> A forma e a cor não importam: qualquer lapiseira deve respeitar essa interface.
> Com esse contrato, é possível ter N versões de lapiseira, e todas funcionam de um jeito padrão.

O mesmo raciocínio vale para outros exemplos do cotidiano. Sempre que definimos um padrão para fazer algo em cima de uma construção, podemos chamar esse padrão de interface.

### Python tem interface?

O Python não tem a palavra reservada `interface`, nem um tipo específico para isso, como existe o tipo `class`. O conceito, porém, pode ser aplicado: em Python, utilizamos **classes abstratas** para criar contratos.

> [!atenção] Classes abstratas não podem ser instanciadas.

#### Comparação com Java

A diferença entre as duas linguagens está ligada à **herança múltipla**, que é a possibilidade de uma classe herdar de mais de uma classe.

O Java também tem o conceito de classe abstrata, mas não permite herança múltipla. Por isso, se for preciso estender duas classes abstratas, não vai dar certo: o compilador dará um erro. Para esses casos, a linguagem oferece a palavra reservada `interface`, que serve para compor comportamento na classe.

Já o Python permite herança múltipla, ou seja, uma classe pode estender quantas classes forem necessárias. Assim, basta criar as classes abstratas e estendê-las quantas vezes for preciso, sem depender de um tipo `interface`.

| Aspecto | Java | Python |
|---|---|---|
| Tem o conceito de classe abstrata | Sim | Sim |
| Permite herança múltipla | Não | Sim |
| Tem a palavra reservada `interface` | Sim | Não |
| Estender duas classes abstratas | Erro do compilador | Permitido |
| Como compor vários contratos | Com `interface` | Estendendo várias classes abstratas |

### Recapitulando

- Interfaces funcionam como contratos: definem o que deve ser feito, e não como.
- O Python não tem a palavra reservada `interface`.
- Para construir um contrato em Python, usamos classes abstratas e estendemos quantas forem necessárias.
- Classes abstratas não podem ser instanciadas.
