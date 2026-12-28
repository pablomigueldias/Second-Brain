---
titulo: "Paradigmas de programação e introdução à POO: classes e objetos"
tags: [python, paradigmas-de-programacao, programacao-orientada-a-objetos, conceitos, fundamentos, estudo]
data: 2026-12-26
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 6
conceitos: [Paradigma de programação, Programação orientada a objetos (POO), Classe, Objeto, Abstração de objetos do mundo real, Características comuns de uma classe, Diferença entre paradigma e linguagem]
---

# Paradigmas de programação e introdução à POO: classes e objetos

> [!resumo] Do que se trata
> A aula apresenta o objetivo do módulo de programação orientada a objetos com Python e os conhecimentos da linguagem necessários para acompanhá-lo. Explica o que é um paradigma de programação com a analogia do copo e da garrafa, lista os principais paradigmas e define a POO como a abstração de problemas em objetos do mundo real. Com o exemplo dos produtos de um supermercado, mostra como a classe declara características comuns e aponta classes e objetos como os dois conceitos a dominar.

## Para lembrar

- **Paradigma de programação é um estilo de programação, ou seja, a forma de estruturar o código e solucionar um problema, e não uma linguagem como Python, Java ou C.**
- **Paradigmas diferentes podem resolver o mesmo problema; o que muda são os recursos utilizados, como beber água com um copo ou com uma garrafa.**
- **Imperativo procedural, funcional, orientado a eventos e orientado a objetos são exemplos de paradigmas de programação.**
- **POO estrutura o código abstraindo problemas em objetos do mundo real, o que o torna mais fácil de entender, mais modular e extensível.**
- **A classe especifica as características comuns a todos os itens: todo produto tem preço, nome, fabricante, data de validade e data de fabricação.**

## O que esta nota responde

- O que é um paradigma de programação e por que ele não é a mesma coisa que uma linguagem?
- O que é programação orientada a objetos e por que ela é tão utilizada?
- Como uma classe representa os produtos de um supermercado em um sistema?

## Conceitos

**Paradigma de programação** · **Programação orientada a objetos (POO)** · **Classe** · **Objeto** · **Abstração de objetos do mundo real** · **Características comuns de uma classe** · **Diferença entre paradigma e linguagem**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Paradigmas de programação e definição de POO | ▪▪ |
| Classes, características comuns e conceitos-chave | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Paradigma de programação** | É um estilo de programação: a forma como você soluciona um problema, como estrutura o seu código para resolvê-lo e quais recursos utiliza para isso. |
| **Programação orientada a objetos (POO)** | Paradigma de programação que estrutura o código abstraindo problemas em objetos do mundo real, facilitando o entendimento do código e tornando-o mais modular e extensível. |

## Pegadinhas

- Paradigma de programação não é uma linguagem (como Python, Java, C ou C#), é uma forma de solucionar problemas
- Paradigmas diferentes podem resolver o mesmo problema; o que muda é o recurso utilizado, como o copo e a garrafa para beber mais água
- A classe Produto não descreve um item específico, como a bolacha ou o sal; ela especifica as características comuns a qualquer produto

## Teste-se

> [!question]- O que é um paradigma de programação?
> É um estilo de programação: a forma como você soluciona um problema, como estrutura o código para resolvê-lo e quais recursos utiliza para isso.

> [!question]- Quais paradigmas de programação a aula cita?
> Imperativo procedural, funcional, orientado a eventos e orientado a objetos.

> [!question]- O que a analogia do copo e da garrafa mostra?
> Que paradigmas diferentes podem resolver o mesmo problema. O que muda é o recurso utilizado para chegar à solução.

> [!question]- Por que a POO ganhou tanta notoriedade?
> Pela capacidade de aproximar um problema computacional, e a forma de resolvê-lo, dos objetos do mundo real, tornando a solução mais tangível.

> [!question]- Quais são os dois conceitos-chave da POO?
> Classes e objetos. Entendendo os dois, é possível fazer qualquer programa orientado a objetos.

> [!question]- No exemplo do supermercado, que características vão na especificação da classe?
> Preço, nome, fabricante, data de validade e data de fabricação. São características comuns, que valem para qualquer produto.

## Conteúdo

### Objetivo do módulo e pré-requisitos

Este módulo ensina a utilizar a **programação orientada a objetos** com Python. O objetivo desta primeira aula é entender a programação orientada a objetos em um escopo mais geral e amplo, confrontando-a com o que foi aprendido até agora, para ver como esse novo conhecimento se encaixa.

Para seguir no módulo, é importante estar confortável com a linguagem Python, ou seja, dominar o conhecimento fundamental:

- declarar variáveis;
- exibir um texto na tela;
- ler a entrada do usuário pelo teclado;
- converter valores;
- fazer um comando de repetição;
- fazer um comando de verificação.

Essa familiaridade permite focar exatamente no paradigma orientado a objetos, sem gastar tempo com conteúdos já detalhados em outros módulos.

### O que é um paradigma de programação

Para entender o que é POO, é preciso entender primeiro o que é um paradigma de programação.

> [!definicao] Paradigma de programação
> É um estilo de programação: a forma como você soluciona um problema, como estrutura o seu código para resolvê-lo e quais recursos utiliza para isso.

Um **paradigma de programação** não é uma linguagem. Quando se fala em paradigma, não se está falando especificamente de Python, Java, C ou C#, e sim de uma forma de solucionar problemas.

Uma analogia com o mundo real ajuda a visualizar a ideia.

> [!exemplo] A analogia do copo e da garrafa
> O problema é beber mais água. Há duas soluções para ele:
>
> - **Solução 1:** usar um copo para beber água.
> - **Solução 2:** usar uma garrafa para beber água.
>
> As duas resolvem o problema, pois em ambas a pessoa acaba bebendo mais água. O que muda é o recurso utilizado: em uma, o copo; na outra, a garrafa.
>
> Da mesma forma, o paradigma 1 resolve o problema com o copo, e o paradigma 2 resolve o mesmo problema com a garrafa.

```mermaid
flowchart LR
    A["Problema: beber mais água"] --> B["Paradigma 1: usar um copo"]
    A --> C["Paradigma 2: usar uma garrafa"]
    B --> D["Problema resolvido"]
    C --> D
```

### Quais são os paradigmas

Existem vários paradigmas de programação. Alguns deles são:

- imperativo procedural;
- funcional;
- orientado a eventos;
- orientado a objetos, que é o foco deste módulo.

### Programação orientada a objetos

> [!definicao] Programação orientada a objetos (POO)
> Paradigma de programação que estrutura o código abstraindo problemas em objetos do mundo real, facilitando o entendimento do código e tornando-o mais modular e extensível.

Os dois conceitos-chave para aprender POO são **classes** e **objetos**.

O paradigma orientado a objetos é, sem dúvida, um dos mais utilizados hoje em dia. Ele ganhou muita notoriedade pela capacidade de aproximar um problema computacional, e a forma de resolvê-lo, dos objetos do mundo real, tornando a solução mais tangível.

Imagine, por exemplo, um programa de computador para gravar os produtos que foram vendidos em um supermercado. Com a orientação a objetos, é possível criar classes e objetos que mapeiam esses produtos.

Com a orientação a objetos, as classes e os objetos que mapeiam os produtos do supermercado dentro do sistema vão se parecer muito com o que eles são na vida real.

### A classe descreve as características do produto

Em uma **classe**, é possível declarar as características de um produto. Sabemos, por exemplo, que todo produto tem:

- um preço;
- um nome;
- um fabricante;
- uma data de validade;
- uma data de fabricação.

Tudo isso vai na especificação da classe. Observe que essas são características comuns, ou seja, valem para qualquer produto.

> [!exemplo] Os produtos do supermercado
> Uma bolacha é um produto. Uma farinha, um açúcar e um sal também são, e a lista de produtos possíveis é enorme.
> Apesar de serem itens diferentes, todos eles têm uma data de validade, uma data de fabricação, um preço e um fabricante.

Por isso é tão fácil trazer esse conceito do mundo real para a programação orientada a objetos: o que os produtos têm em comum na vida real é justamente o que a classe especifica.

### O que é preciso dominar

O principal foco para aprender de verdade programação orientada a objetos é entender dois grandes conceitos:

- o conceito de **classes**;
- o conceito de **objetos**.

Entendendo esses dois conceitos, é possível fazer qualquer programa orientado a objetos.

Esta aula é mais conceitual e não tem código prático. Os exemplos em código aparecem nas próximas aulas, e o link do repositório está disponível no material. Se alguma explicação ou conceito não tiver ficado claro, a dúvida pode ser enviada no grupo do Discord, onde a equipe responde às perguntas.

---

## Revisão da transcrição

> [!quote]- 1 frase(s) descartadas como ruído de vídeo (inscrição, saudação, despedida)
> - Sejam bem-vindos ao nosso módulo de programação orientada a objetos.
