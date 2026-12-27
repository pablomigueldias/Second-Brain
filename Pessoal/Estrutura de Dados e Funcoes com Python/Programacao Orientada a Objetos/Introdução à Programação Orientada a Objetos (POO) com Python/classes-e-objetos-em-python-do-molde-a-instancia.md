---
titulo: "Classes e objetos em Python: do molde à instância"
tags: [programacao-orientada-a-objetos, python, conceitos, fundamentos, estudo]
data: 2026-12-26
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 8
conceitos: [Classe, Objeto, Instância, Características (atributos), Comportamentos (métodos), Valor padrão de atributo, Programação orientada a objetos]
---

# Classes e objetos em Python: do molde à instância

> [!resumo] Do que se trata
> A aula explica a diferença entre classe, a estrutura abstrata que define características e comportamentos, e objeto, a instância que de fato se usa no programa. A analogia da construção de uma casa mostra que a planta e o projeto 3D descrevem a casa, mas só a casa construída pode ser habitada, e que uma única planta pode gerar várias casas. O exemplo da classe cachorro aplica a ideia com atributos, métodos e valor padrão, instanciando dois objetos e usando cada um deles.

## Para lembrar

- **A classe define as características e os comportamentos de um objeto, mas não pode ser usada diretamente: é preciso instanciar um objeto.**
- **A classe equivale à planta da casa e o objeto à casa construída: ninguém mora na planta.**
- **A partir de uma única classe é possível criar vários objetos, assim como uma única planta permite construir N casas.**
- **Na classe cachorro, latir e dormir são comportamentos, enquanto nome, cor e acordado são características.**
- **Se um atributo tem valor padrão e nada é informado na construção, o objeto assume esse padrão: o cão 2 nasce com acordado verdadeiro.**

## O que esta nota responde

- Qual é a diferença entre classe e objeto em Python?
- Por que não consigo usar uma classe diretamente e preciso instanciar um objeto?
- O que acontece com um atributo que tem valor padrão quando não passo o valor dele ao criar o objeto?

## Conceitos

**Classe** · **Objeto** · **Instância** · **Características (atributos)** · **Comportamentos (métodos)** · **Valor padrão de atributo** · **Programação orientada a objetos**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Conceito de classe, objeto e planta | ▪▪ |
| Da planta à instância: casa, cachorro | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Classe** | Define as características e os comportamentos de um objeto, porém não conseguimos usá-la diretamente. |
| **Objeto** | Pode ser usado e possui as características e os comportamentos que foram definidos na classe. |
| **Instanciar** | Criar um objeto a partir da classe. |

## Pegadinhas

- A classe não é usada diretamente; o que se usa é o objeto, a instância dela.
- A planta corresponde à classe e a casa construída corresponde ao objeto: ninguém mora na planta.
- Uma classe não gera um único objeto: de uma mesma classe podem sair várias instâncias, como N casas de uma única planta.
- Latir e dormir são comportamentos; nome, cor e acordado são características.
- Não passar o valor de `acordado` não deixa o atributo sem valor: ele assume o padrão, verdadeiro.
- `dormir` não só exibe a mensagem de que o cachorro está dormindo: também muda `acordado` para falso.

## Teste-se

> [!question]- Qual é a diferença entre classe e objeto?
> A classe define as características e os comportamentos, mas não pode ser usada diretamente. O objeto pode ser usado e possui o que foi definido na classe.

> [!question]- Na analogia da casa, por que a planta representa a classe?
> Porque ela define como a casa vai ser, mas não dá para morar nela. Só a casa construída a partir dela pode ser usada, como o objeto.

> [!question]- Quantos objetos podem ser criados a partir de uma classe?
> Vários. Assim como uma única planta permite construir N casas, uma classe casa pode gerar casas com cores de parede e números de quartos diferentes.

> [!question]- Quais são os comportamentos e as características da classe cachorro?
> Os comportamentos são latir e dormir. As características são nome, cor e acordado.

> [!question]- Por que o cão 2 começa acordado se esse valor não foi passado?
> Porque o atributo `acordado` tem verdadeiro como valor padrão.

> [!question]- O que acontece quando se chama o `dormir` do cão 2?
> É exibida a mensagem de que o cachorro está dormindo e o atributo `acordado` muda para falso. Ao consultá-lo de novo, vê-se que o cão 2 está dormindo.

## Conteúdo

### Classes e objetos em Python

Esta aula continua o estudo de **POO** em Python e trata de classes e objetos. O objetivo é sair dela dominando:

- o que é uma classe e o que é um objeto;
- como declarar uma classe;
- como instanciar um objeto;
- quando utilizar a classe.

O único pré-requisito é ter conhecimento básico de Python.

O caminho tem duas partes. Primeiro vem a discussão do conceito: o que são classes e objetos e quando utilizá-los. Depois, com esse conhecimento consolidado, vem a escrita do primeiro programa.

### O que são classes e o que são objetos

Uma **classe** serve para definir as características e os comportamentos de um objeto. Ela é algo abstrato: nela ficam descritos as características e os métodos que os objetos terão, mas não conseguimos usá-la diretamente.

Já o **objeto** é aquilo que podemos usar. Ele possui as características e os comportamentos que foram definidos na classe. Por isso, o que utilizamos é a instância: o objeto já está definido por uma classe, e é a instância dele que conseguimos utilizar.

> [!definicao] Classe e objeto
> **Classe:** define as características e os comportamentos de um objeto, porém não conseguimos usá-la diretamente.
> **Objeto:** pode ser usado e possui as características e os comportamentos que foram definidos na classe.

Para quem nunca viu nada de orientação a objetos, é natural que essa definição ainda pareça confusa. Um exemplo do mundo real deixa a ideia simples.

### Um exemplo do mundo real: a construção de uma casa

Imagine o processo de construção de uma casa. Antes de erguer tijolo por tijolo, a primeira coisa a fazer é projetá-la.

Sair construindo sem projeto traz riscos:

- o banheiro pode não ficar onde você queria;
- a casa pode sair com o número de quartos totalmente errado;
- a janela pode ficar em uma posição ruim, onde pega sol o dia inteiro, e à noite, na hora de dormir, o quarto está muito quente.

#### A planta do engenheiro

Para evitar esse tipo de problema, geralmente chamamos o engenheiro e projetamos a planta da casa. Nela estão definidos, entre outros pontos:

- a quantidade de cômodos e como a casa vai ser;
- se vai ter hall de entrada ou não;
- se o pé-direito vai ser alto ou não;
- se a garagem é para um ou dois carros;
- se vai ter gramado no fundo;
- se vai ter uma área de lazer embutida.

#### O projeto 3D do arquiteto

Da mesma forma, podemos chamar o arquiteto, que pode fazer um projeto 3D da casa já decorada. Ele pega a planta, olha os cômodos e os decora, para termos uma ideia de como a casa vai ficar quando estiver construída.

#### Por que não dá para morar no projeto

Até aqui, conseguimos olhar a planta e o projeto de decoração e ter uma sensação de como a casa vai ser. Porém, não conseguimos morar na planta.

> [!exemplo] Ninguém mora na planta da casa
> A planta permite saber como a casa vai ser, mas não há como instalar uma porta nela e abrir essa porta. O teto não existe, e não existe um local físico para caminhar dentro da casa e morar.
>
> O mesmo vale para o projeto do arquiteto: ainda que o 3D permita visualizar a parede na cor escolhida, essa parede também não existe.

O mesmo vale para o sofá que o arquiteto colocou na sala do projeto: nós não somos capazes de sentar nele.

### Da planta à casa construída

No mundo real, a casa só passa a existir na execução. Com a planta e o projeto arquitetônico prontos, contratamos pedreiros ou uma equipe de construção, que aloca os pedreiros e gerencia o trabalho para nós. Eles constroem a casa e, depois de algum tempo, uns 4 ou 5 meses, por exemplo, ela fica pronta. Aí, de fato, conseguimos morar nela.

```mermaid
flowchart LR
    A["Planta e projeto arquitetônico prontos"] --> B["Contratar pedreiros ou equipe de construção"]
    B --> C["Construir a casa"]
    C --> D["Casa pronta"]
    D --> E["Morar na casa"]
```

Esse é um exemplo excelente para traçar um paralelo entre a programação e a orientação a objetos. É simples amarrar o conceito de um programa à **programação orientada a objetos**, porque a forma como mapeamos as coisas em objetos é muito próxima do mundo real.

### Uma classe, várias casas

Poderíamos fazer um software de construção de casas. Nele, haveria uma classe casa, com uma estrutura que mapeia todos os comportamentos da casa e também características como:

- o número de quartos;
- o número de vagas de garagem;
- a cor das paredes.

Depois de definir a classe, nós a instanciamos, ou seja, criamos um objeto a partir dela. E podemos instanciar várias casas: uma com a parede amarela, outra com cinco quartos, outra com três quartos, e por aí vai.

> [!exemplo] Uma planta, N casas
> Isso também existe no mundo real: a partir de uma única planta, é possível construir N casas. É exatamente essa a ideia da programação orientada a objetos.

### A classe cachorro

Outro exemplo é a classe cachorro, que define comportamentos e características.

> [!definicao] Classe
> É a estrutura que define comportamentos (no exemplo, latir e dormir) e características (nome, cor e se o cachorro está acordado ou não).

| Elemento | Tipo | O que representa |
|---|---|---|
| `latir` | Comportamento | Quando mandamos o cachorro latir, ele late |
| `dormir` | Comportamento | Quando mandamos o cachorro dormir, ele dorme |
| `nome` | Característica | O nome do cachorro |
| `cor` | Característica | A cor do cachorro |
| `acordado` | Característica | Atributo booleano que diz se ele está acordado ou dormindo |

O atributo `acordado` tem um valor padrão: verdadeiro. Ou seja, por padrão, o cachorro está acordado.

Já o comportamento `dormir` faz duas coisas: exibe a mensagem de que o cachorro está dormindo e muda o atributo `acordado` para falso.

### Do molde ao objeto

E o **objeto**? Não podemos utilizar a classe diretamente: é preciso instanciar um objeto para poder utilizá-lo.

No exemplo, são instanciados dois objetos da classe cachorro. Para construir cada um, passamos o nome, a cor e se ele está acordado ou não:

| Objeto | Nome | Cor | `acordado` |
|---|---|---|---|
| Cão 1 | Informado na construção | Amarelo | Falso, informado na construção |
| Cão 2 | Aladim | Branco e preto | Verdadeiro, pelo valor padrão |

No cão 2, o valor de `acordado` não foi passado. Como o padrão é verdadeiro, isso significa que ele está acordado.

Com os objetos criados, já podemos usá-los:

- chamar o `latir` do cão 1;
- exibir se o cão 2 está acordado;
- chamar o `dormir` do cão 2;
- consultar de novo o atributo `acordado`, para ver se ele continua acordado. Como `dormir` muda esse atributo para falso, o cão 2 agora está dormindo.

Tudo isso fica muito abstrato quando visto só em um documento. Por isso, o próximo passo é um desafio prático, para ser feito a quatro mãos.
