---
titulo: "Herança em POO: conceito, benefícios, transitividade e sintaxe em Python"
tags: [programacao-orientada-a-objetos, python, conceitos, fundamentos, estudo]
data: 2026-12-27
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 7
conceitos: [Herança, Classe pai (classe base), Classe filha, Extensão de classes, Reutilização de código, Transitividade da herança, Hierarquia de classes, Sintaxe de herança em Python]
---

# Herança em POO: conceito, benefícios, transitividade e sintaxe em Python

> [!resumo] Do que se trata
> A aula explica a herança em Programação Orientada a Objetos como a capacidade de uma classe filha receber características e comportamentos de uma classe pai, usando a analogia do testamento. Apresenta três benefícios (representar relacionamentos do mundo real, reutilizar código e ter natureza transitiva) e mostra como a transitividade funciona com as classes A, B, C e D. Também alerta para os problemas de manutenção em hierarquias longas e mostra a sintaxe básica para estender uma classe em Python.

## Para lembrar

- **Herança é a capacidade de uma classe filha derivar ou herdar características e comportamentos da classe pai, também chamada de classe base.**
- **Com herança, a alteração de um método comum é feita em um ponto central, em vez de ser replicada em cada classe que o utiliza.**
- **A herança é transitiva: se B herda de A, todas as subclasses de B também herdam automaticamente de A.**
- **Hierarquias longas mascaram o comportamento e dificultam a manutenção: uma mudança na classe A impacta diretamente B, C e D.**
- **Em Python, a classe a ser estendida vai entre parênteses na declaração: class B(A): torna B filha de A.**

## O que esta nota responde

- O que é herança em Programação Orientada a Objetos e quais são os benefícios dela?
- Se a classe C herda de B e B herda de A, o que a classe C recebe?
- Como eu declaro em Python uma classe que herda de outra, e por que devo evitar hierarquias longas?

## Conceitos

**Herança** · **Classe pai (classe base)** · **Classe filha** · **Extensão de classes** · **Reutilização de código** · **Transitividade da herança** · **Hierarquia de classes** · **Sintaxe de herança em Python**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Conceito e benefícios da herança | ▪▪ |
| Transitividade, hierarquias longas e sintaxe | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Herança** | Em Programação Orientada a Objetos, é a capacidade de uma classe filha derivar ou herdar as características e os comportamentos da classe pai, também chamada de classe base. |
| **Natureza transitiva da herança** | Se a classe B herda da classe A, todas as subclasses de B também herdarão automaticamente da classe A. |
| **Estender uma classe** | Declarar uma nova classe, abrir e fechar parênteses e colocar, entre eles, a classe que se quer estender. |

## Pegadinhas

- Classe pai e classe base não são conceitos diferentes: os dois termos são utilizados para a mesma coisa.
- É a classe filha que estende a classe pai, não o contrário: em class B(A), B é a filha e A, entre parênteses, é a classe pai.
- Se C é filha de B e B é filha de A, C não herda só de B: ela reúne tudo o que A tem, tudo o que B tem e o que é definido na própria C.
- A reutilização de código é um grande benefício da herança, mas, usada de maneira errada, também pode se tornar um ponto negativo.
- Alterar em um ponto central é vantagem da herança, mas em hierarquias longas a mudança na classe A impacta B, C e D, e fica difícil saber exatamente o que ela vai refletir no restante do código.

## Teste-se

> [!question]- O que é herança em Programação Orientada a Objetos?
> É a capacidade de uma classe filha derivar ou herdar as características e os comportamentos da classe pai, também chamada de classe base.

> [!question]- Quais são os três principais benefícios da herança?
> Representa bem os relacionamentos do mundo real, fornece reutilização de código e tem natureza transitiva.

> [!question]- Que problema surge ao replicar código em vez de usar herança?
> Quando o código muda, é necessário percorrer todos os pontos onde ele foi colocado e alterá-lo em cada um. Com a herança, a alteração é feita em um ponto central.

> [!question]- Se B estende A e C estende B, o que a classe C reúne?
> Tudo o que a classe A tem, tudo o que a classe B tem e as coisas específicas definidas na própria classe C.

> [!question]- Por que hierarquias longas de herança são um problema?
> O comportamento fica mascarado, difícil de encontrar e de manter. Além disso, uma alteração na classe do topo impacta diretamente todas as que derivam dela.

> [!question]- Como se declara em Python que a classe B é filha da classe A?
> Escreve-se class B(A):, colocando entre parênteses a classe que se quer estender.

## Conteúdo

### Herança em Programação Orientada a Objetos

O objetivo desta aula é entender como funciona a herança em Programação Orientada a Objetos e, depois, aprender a aplicar esse conceito na linguagem Python. O único pré-requisito continua sendo o conhecimento básico em Python.

O conteúdo segue esta ordem:

- o conceito de herança em Programação Orientada a Objetos;
- herança simples e herança múltipla, e o que significa cada um desses conceitos;
- por fim, a aplicação da herança na linguagem Python.

### O que é herança

No mundo real, a herança é um benefício que você recebe quando alguém deixa bens via testamento, ou alguns compromissos para você cumprir em vida.

> [!exemplo] A analogia do testamento
> Imagine que você teve um filho e possui os seus patrimônios. Você cria um testamento dizendo que, quando vier a falecer, quer deixar para ele, seu único herdeiro, a casa de praia, todo o dinheiro que tem no banco e os demais bens.
> Quando você falecer, todos os seus recursos estarão ali para o seu filho.

Na programação, a ideia é a mesma: queremos dar os comportamentos e as características de uma classe para outra. Esse é o recurso da **herança**.

Para isso, definimos uma classe pai e uma classe filha. Dizemos, então, que a classe filha **estende** a classe pai.

> [!definicao] Herança
> Em Programação Orientada a Objetos, herança é a capacidade de uma classe filha derivar ou herdar as características e os comportamentos da classe pai, também chamada de classe base.

Os dois termos, **classe pai** e **classe base**, são utilizados para a mesma coisa.

```mermaid
flowchart LR
    A["Classe pai (ou classe base)"] -->|"características e comportamentos"| B["Classe filha"]
```

### Benefícios da herança

Os benefícios da herança dentro da programação se concentram em três pontos principais.

#### Representa bem os relacionamentos do mundo real

É o que mostra o exemplo do testamento. Uma classe consegue herdar todos os comportamentos e características deixados pelo pai, da mesma forma que acontece na vida real.

#### Fornece reutilização de código

Com a herança, não precisamos escrever o mesmo código repetidamente. Além disso, ela permite adicionar mais recursos a uma classe sem modificá-la.

Para entender esse ganho, imagine um comportamento de mais alto nível: um método cuja funcionalidade é a mesma para todas as classes que derivarem da classe em que ele foi definido. Sem o recurso da herança, seria preciso replicar esse código em cada uma dessas classes.

O problema da replicação aparece quando o código muda. Se for preciso atualizar aquela função, aquele método ou aquele atributo, é necessário percorrer todos os pontos do código onde ele foi colocado e alterá-lo em cada um.

Já com a herança, a alteração é feita em um ponto central, e as coisas automaticamente passam a funcionar.

> [!atenção] Um ponto muito positivo que pode se tornar negativo
> A reutilização de código é um grande benefício da herança, mas, se for usada de maneira errada, também pode se tornar um ponto negativo.

#### Tem natureza transitiva

O último ponto de destaque é a natureza transitiva da herança.

O último ponto é a **natureza transitiva** da herança: se a classe B herda da classe A, todas as subclasses de B também herdarão automaticamente da classe A.

### Como a transitividade funciona

Imagine duas classes, A e B, em que a classe B estende a classe A, ou seja, B é filha de A.

Se criamos uma nova classe C, filha da classe B, ela passa a ser neta da classe A. Por isso, a classe C reúne:

- tudo o que a classe A tem;
- tudo o que a classe B tem;
- as coisas específicas dela, definidas na própria classe C.

O mesmo comportamento continua se criarmos a classe D: ela será filha da classe C, neta da classe B e bisneta da classe A, e assim por diante.

```mermaid
flowchart LR
    A["Classe A"] -->|"é mãe de"| B["Classe B"]
    B -->|"é mãe de"| C["Classe C"]
    C -->|"é mãe de"| D["Classe D"]
```

### O cuidado com hierarquias longas

O próprio exemplo das classes A, B, C e D mostra como a estrutura vai ficando complexa: surgem várias camadas, e a hierarquia de classes cresce demais.

Ter muitas classes alinhadas em herança é sempre um problema, porque o comportamento começa a ficar um pouco mascarado. Com isso, fica difícil encontrá-lo e, principalmente, dar manutenção no código.

Uma alteração feita na classe A, por exemplo, impacta diretamente as classes B, C e D. Para quem está alterando a classe A, é muito difícil saber exatamente o que essa mudança vai refletir no restante do código.

> [!atenção] Use herança com moderação
> Tenha muito cuidado ao utilizar esses conceitos: aplique-os sempre com moderação e responsabilidade.

### Sintaxe básica da herança

Dizer que uma classe está **estendendo** outra significa simplesmente declarar uma nova classe, abrir e fechar parênteses e colocar, entre eles, a classe que se quer estender.

No exemplo em que a classe B é filha da classe A, a sintaxe fica assim:

```python
class A:
    pass

class B(A):
    pass
```
