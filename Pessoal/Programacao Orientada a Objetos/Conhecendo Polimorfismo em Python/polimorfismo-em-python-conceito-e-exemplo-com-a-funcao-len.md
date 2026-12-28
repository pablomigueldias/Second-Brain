---
titulo: "Polimorfismo em Python: conceito e exemplo com a função len"
tags: [python, programacao-orientada-a-objetos, polimorfismo, heranca, conceitos, fundamentos]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 3
conceitos: [Polimorfismo, Classes polimórficas, Assinatura de função, Comportamento conforme o tipo do objeto, Função len, Herança, Orientação a objetos]
---

# Polimorfismo em Python: conceito e exemplo com a função len

> [!resumo] Do que se trata
> A aula apresenta o polimorfismo na orientação a objetos, partindo do significado da palavra ("ter muitas formas") até a definição usada na programação: o mesmo nome de função com assinaturas diferentes, usado para tipos diferentes. O conceito é ilustrado com a função len do Python, que conta caracteres quando recebe uma string e elementos quando recebe uma lista. A aula também situa o percurso de estudo, em que a etapa seguinte é implementar o polimorfismo por meio da herança para criar classes polimórficas.

## Para lembrar

- **Polimorfismo significa "ter muitas formas": poli = muitos, morfismo = formas.**
- **Na programação, polimorfismo é o mesmo nome de função, com assinaturas diferentes, sendo usado para tipos diferentes.**
- **Uma função polimórfica mantém um único nome e muda de comportamento conforme o tipo que recebe, como número ou string.**
- **A função len é um exemplo de polimorfismo nativo do Python: em uma string conta os caracteres, em uma lista conta os elementos.**
- **A herança se encaixa no conceito mais amplo de polimorfismo e é uma forma de implementá-lo em Python.**

## O que esta nota responde

- O que é polimorfismo na programação?
- Por que a função len é um exemplo de polimorfismo em Python?
- Qual é a relação entre herança e polimorfismo?

## Conceitos

**Polimorfismo** · **Classes polimórficas** · **Assinatura de função** · **Comportamento conforme o tipo do objeto** · **Função len** · **Herança** · **Orientação a objetos**

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Polimorfismo (sentido da palavra)** | Significa "ter muitas formas": poli quer dizer "muitos" e morfismo se refere a "formas". |
| **Polimorfismo (na programação)** | O mesmo nome de função, mas com assinaturas diferentes, sendo usado para tipos diferentes. |
| **Função len** | Mede a quantidade de itens de um objeto Python; o que ela conta depende do tipo do objeto recebido. |

## Pegadinhas

- Em len, o nome da função é o mesmo, mas o que se conta muda com o tipo: na string são os caracteres; na lista são os elementos.
- Polimorfismo não é ter vários nomes para comportamentos diferentes; é um único nome que se comporta de acordo com o tipo que recebe.
- Polimorfismo não é sinônimo de herança: a herança se encaixa no conceito mais amplo de polimorfismo e é uma forma de implementá-lo.

## Teste-se

> [!question]- O que significa a palavra polimorfismo?
> Significa "ter muitas formas". Poli quer dizer "muitos" e morfismo se refere a "formas".

> [!question]- Como se define polimorfismo na programação?
> É o mesmo nome de função, mas com assinaturas diferentes, sendo usado para tipos diferentes.

> [!question]- Por que a função len é um exemplo de polimorfismo?
> Porque aceita diversos tipos de objetos com o mesmo nome e se comporta de uma maneira para cada um.

> [!question]- O que len conta em uma string e em uma lista?
> Na string, conta o número de caracteres. Na lista, conta a quantidade de elementos.

> [!question]- Com qual conceito já estudado o polimorfismo será implementado em seguida?
> Com a herança, que se encaixa no conceito mais amplo de polimorfismo.

## Conteúdo

### Objetivo e percurso

O objetivo deste assunto é aprender a criar **classes polimórficas** com Python. Para acompanhar, é preciso já dominar o conhecimento básico da linguagem, ou seja, todos os fundamentos.

O percurso tem duas etapas:

- **Etapa 1:** entender o que é o polimorfismo e conhecer o conceito dentro da orientação a objetos.
- **Etapa 2:** verificar como implementar o polimorfismo com o conceito de herança, já estudado antes, vendo como a herança se encaixa no conceito mais amplo de polimorfismo e como aplicar isso em Python.

### O que é polimorfismo

A palavra **polimorfismo** significa "ter muitas formas". Ela se divide em duas partes: *poli*, que quer dizer "muitos", e *morfismo*, que se refere a "formas". Algo polimórfico, portanto, é algo que tem muitas formas.

Esse é o primeiro conceito. Na programação, ele ganha um sentido mais específico:

> [!definicao] Polimorfismo (na programação)
> O mesmo nome de função, mas com assinaturas diferentes, sendo usado para tipos diferentes.

Na prática, isso significa ter algo definido por um único nome, que se comporta de acordo com o que recebe. Quando recebe um número, ele se comporta de uma forma. Quando recebe um dado do tipo string, ele também funciona, mas se comporta de outra forma.

É essa a capacidade que caracteriza o polimorfismo: trabalhar com o mesmo nome, sendo a mesma coisa, mas com comportamentos diferentes.

### Um exemplo que você já usou: a função `len`

À primeira vista, a ideia pode parecer estranha, como algo nunca visto. No entanto, ela já apareceu nos fundamentos de Python, com a função `len`.

A função `len` mede a quantidade de itens de um objeto Python. O que ela conta depende do tipo do objeto recebido:

| Objeto passado para `len` | O que a função conta |
|---|---|
| String | O número de caracteres dentro da string |
| Lista | A quantidade de elementos dentro da lista |

O `len` é, portanto, um exemplo de polimorfismo dentro da própria linguagem. É possível passar para ele diversos tipos de objetos, e para cada um ele se comporta de uma maneira.

Ao receber um objeto do tipo string, ele sabe fazer a contagem. Ao receber um objeto do tipo lista, com vários objetos dentro, ele também sabe. Nos dois casos, o retorno é a quantidade de elementos.

```mermaid
flowchart LR
    A["String"] --> C["len"]
    B["Lista"] --> C
    C --> D["Número de caracteres"]
    C --> E["Número de elementos"]
```

### Onde estamos e o que vem a seguir

O primeiro passo está dado: entender o que é polimorfismo e reconhecer que ele já fazia parte do trabalho com Python, mesmo quando era usado sem que se soubesse o nome.

O próximo passo é aprender a aplicar o polimorfismo com herança dentro do Python.

---

## Revisão da transcrição

> [!quote]- 1 frase(s) descartadas como ruído de vídeo (inscrição, saudação, despedida)
> - Valeu, e até a próxima aula.
