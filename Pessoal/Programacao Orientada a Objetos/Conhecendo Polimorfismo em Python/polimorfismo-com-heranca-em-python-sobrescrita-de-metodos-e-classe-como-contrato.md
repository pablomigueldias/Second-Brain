---
titulo: "Polimorfismo com herança em Python: sobrescrita de métodos e classe como contrato"
tags: [polimorfismo, heranca, programacao-orientada-a-objetos, python, conceitos, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 9
conceitos: [Polimorfismo, Herança, Sobrescrita de método, Classe base e classes filhas, Função que recebe um objeto como parâmetro, Implementação padrão na classe pai, Classe como contrato]
---

# Polimorfismo com herança em Python: sobrescrita de métodos e classe como contrato

> [!resumo] Do que se trata
> A aula retoma a herança para mostrar que a classe filha pode sobrescrever métodos do pai, com os exemplos de animais que se locomovem de formas diferentes e de pássaro, pardal e avestruz. Em seguida, implementa em Python a função `plano_de_voo`, que chama o método `voar` de qualquer objeto recebido, e separa onde está a herança e onde está o polimorfismo, inclusive no caso extremo do avião como filho de pássaro. Por fim, define polimorfismo, explica como a herança o possibilita, qual problema ele evita e a ideia da classe como contrato.

## Para lembrar

- **A classe filha herda os métodos do pai, mas pode sobrescrevê-los quando a implementação herdada não se encaixa nela.**
- **Polimorfismo é a capacidade de um objeto se comportar de várias formas diferentes, porém chamando o mesmo nome, que é o nome do método.**
- **Uma função polimórfica como `plano_de_voo(objeto)` só exige que o objeto recebido tenha o método `voar`, sem se importar com a classe específica dele.**
- **A herança possibilita o polimorfismo porque garante que todo objeto do tipo pássaro tem a definição do método `voar`.**
- **Sem o polimorfismo, seria necessário criar um método de plano de voo para cada tipo de objeto.**

## O que esta nota responde

- O que é polimorfismo e como ele funciona com herança em Python?
- Qual é a diferença entre sobrescrever um método na herança e usar polimorfismo?
- Por que a função plano_de_voo funciona com pardal, avestruz e até avião sem saber qual é a classe do objeto?

## Conceitos

**Polimorfismo** · **Herança** · **Sobrescrita de método** · **Classe base e classes filhas** · **Função que recebe um objeto como parâmetro** · **Implementação padrão na classe pai** · **Classe como contrato**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Herança, sobrescrita e ideia de polimorfismo | ▪▪ |
| Código do plano de voo | ▪▪ |
| Vantagens do polimorfismo e contrato | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Polimorfismo com herança** | Ter o mesmo método com comportamentos diferentes, conforme a classe que o implementa. |
| **Polimorfismo** | Capacidade de um objeto se comportar de várias formas diferentes, porém chamando o mesmo nome, que é o nome do método. |
| **Contrato** | Conjunto de métodos definidos por uma classe. Ao estender essa classe, temos a certeza de que aqueles métodos e atributos estarão disponíveis. |

## Pegadinhas

- Classes filhas que reescrevem o voar são apenas herança com sobrescrita de método; o polimorfismo aparece na função plano_de_voo, que chama o voar do objeto recebido.
- No polimorfismo, o que muda não é o nome chamado, é o comportamento: a chamada é sempre voar, e a classe do objeto recebido define o resultado.
- Herdar um método não obriga a manter a implementação do pai: a classe filha pode reescrevê-lo à sua maneira.
- O avestruz tem o método voar, mesmo sem voar: ter o método não significa ter o mesmo comportamento do pai.
- O voar do Avestruz exibe a mensagem, mas não a retorna: sem return, seu retorno é None.
- Pardal com super().voar() exibe "Voando...", a mensagem do pai; só com implementação própria passa a exibir "Pardal pode voar".

## Teste-se

> [!question]- O que a função plano_de_voo exige do objeto recebido?
> Apenas que ele tenha o método voar. Não interessa se é um pardal, um avestruz ou um avião.

> [!question]- Como a herança garante que o plano de voo funcione?
> Todo objeto que chega ao plano de voo é filho de Passaro. Por isso, com certeza tem um método voar.

> [!question]- Por que a classe Avestruz sobrescreve o método voar?
> Porque o avestruz não voa, então o comportamento herdado de Passaro não serve para ele. O método passa a exibir a mensagem de que avestruz não pode voar.

> [!question]- Como o Pardal reaproveita a implementação de voar do pai?
> Chamando super().voar() dentro do seu próprio método voar. Assim, exibe a mensagem "Voando...", definida em Passaro.

> [!question]- Que problema surgiria sem o polimorfismo?
> Seria necessário criar um plano de voo para cada tipo de objeto. Se surgissem mais 10 objetos, o código teria que ser alterado a cada novo caso.

> [!question]- Por que a classe como contrato sustenta o polimorfismo?
> Porque os métodos e atributos do contrato sempre existem nas classes filhas. Assim, podemos usá-los sem verificar o tipo específico de cada objeto.

## Conteúdo

### Polimorfismo com herança

**Polimorfismo com herança** é ter o mesmo método com comportamentos diferentes, conforme a classe que o implementa.

Na herança, a classe filha herda os métodos da classe pai. No entanto, é possível modificar, na classe filha, um método herdado da classe pai. Isso é particularmente útil quando o método herdado não se encaixa perfeitamente na classe filha.

### Retomando a herança: herdar não obriga a repetir

Imagine uma classe `Animal` com dois atributos e dois métodos. Se criarmos uma classe filha, por exemplo `Cachorro`, então o cachorro é um animal e, por isso, herda os dois atributos e também os dois métodos.

A classe filha, porém, não é obrigada a respeitar a implementação do pai. Ela pode reescrever o método herdado à sua maneira.

> [!exemplo] Cada animal se locomove do seu jeito
> Suponha que o método existente na classe `Animal` seja `andar`.
> - O cachorro é um animal e anda de uma forma.
> - O pato também é um animal, mas anda de outra forma.
> - A cobra também é um animal, só que, na verdade, ela rasteja.
>
> Podemos considerar que tudo isso cabe dentro do método `andar`, que seria basicamente "se locomover". Aliás, o método poderia até mudar de nome para "se locomover", o que deixaria a ideia mais fácil de entender.

Como cada animal se locomove de uma maneira diferente, as classes filhas podem sobrescrever o método do pai. É o conceito de **sobrescrita de método**, já visto em herança, e é esse recurso que vai ajudar agora no polimorfismo.

### Exemplo: pássaro, pardal e avestruz

Considere uma classe pássaro com o método `voar`, que representa o comportamento de voar. A ideia inicial é que todo pássaro voa. Mas será que voa mesmo?

Duas classes filhas de pássaro mostram que não:

- **Pardal:** implementa o método `voar` e exibe a mensagem de que o pardal voa, o que corresponde à realidade.
- **Avestruz:** também é filha de pássaro, mas o avestruz não voa. No máximo, dá um salto e uma planadinha no ar, o que não pode ser considerado um voo igual ao do pardal. Por isso, na classe avestruz, o método `voar` exibe a mensagem de que o avestruz não voa.

Até aqui, temos apenas herança com sobrescrita de método.

### Onde entra o polimorfismo

O pulo do gato está em uma função que recebe um objeto como parâmetro e simplesmente chama um método dele pelo nome. No exemplo, essa função é o plano de voo, e o método chamado é o `voar`.

O parâmetro foi chamado de `passaro`, mas poderia ter qualquer nome. O que se espera é que o objeto recebido defina o método `voar`. Se ele é um avestruz ou um pardal, não interessa para o plano de voo: basta que seja um objeto que tenha o método `voar`.

O resultado, portanto, depende do objeto que é passado:

| Objeto passado ao plano de voo | Mensagem exibida |
|---|---|
| Pardal | Pardal voa |
| Avestruz | Avestruz não voa |

```mermaid
flowchart LR
    A["Pardal"] --> C["Plano de voo"]
    B["Avestruz"] --> C
    C --> D["Chama o método voar do objeto recebido"]
    D -->|"se for pardal"| E["Pardal voa"]
    D -->|"se for avestruz"| F["Avestruz não voa"]
```

A chamada dentro do plano de voo é sempre a mesma; o que muda é o comportamento, definido pela classe do objeto recebido.

Na prática, o exemplo do pássaro fica em um arquivo chamado `polimorfismo`, dentro da pasta da aula.

### A classe base e as classes filhas

O ponto de partida é a classe `Passaro`, que define o método `voar` com uma implementação qualquer: exibir a mensagem "Voando...".

A classe `Pardal` é filha de `Passaro` e também define o `voar`. Como o pardal voa normalmente, ela não precisa de nada diferente: basta chamar a implementação do pai com o `super`.

Já a classe `Avestruz`, também filha de `Passaro`, precisa de outro comportamento: informar que avestruz não pode voar. Aqui o método apenas exibe a mensagem. Ele não usa `return`, porque esse `voar` não retorna nada, ou seja, seu retorno é `None`.

```python
class Passaro:
    def voar(self):
        print("Voando...")


class Pardal(Passaro):
    def voar(self):
        super().voar()


class Avestruz(Passaro):
    def voar(self):
        print("Avestruz não pode voar.")
```

### A função `plano_de_voo`

A função `plano_de_voo` recebe um objeto e chama o método `voar` dele. O parâmetro se chama `objeto`, e não "pássaro", para não confundir com a classe. A única exigência é que esse objeto tenha o método `voar`.

```python
def plano_de_voo(objeto):
    objeto.voar()
```

Depois, basta instanciar os objetos, `p1` como pardal e `p2` como avestruz, e passar cada um para a função:

```python
p1 = Pardal()
p2 = Avestruz()

plano_de_voo(p1)
plano_de_voo(p2)
```

A mesma chamada produz resultados diferentes, conforme o objeto recebido:

| Objeto | Mensagem exibida | De onde vem |
|---|---|---|
| `p1` (pardal) | Voando... | Implementação padrão, que está na classe `Passaro` |
| `p2` (avestruz) | Avestruz não pode voar. | Implementação da própria classe `Avestruz` |

### Onde está a herança e onde está o polimorfismo

A relação entre as classes é de herança, mas o conceito de polimorfismo aparece na função `plano_de_voo`. Ela recebe um objeto e só se importa com uma coisa: que ele tenha o `voar` implementado.

Essa garantia vem da herança. Todo objeto que chega ao plano de voo é filho de `Passaro`; se é filho de `Passaro`, ele sabe voar, isto é, tem um método `voar`.

### Um caso extremo: o avião como filho de pássaro

O avião também voa. O correto seria pensar em uma classe própria, como `Aeronave`, com métodos como decolar e voar. Mas, para não criar essa classe agora, é possível estender o comportamento de voar para dentro do avião, fazendo dele um filho de `Passaro`:

```python
class Aviao(Passaro):
    def voar(self):
        print("Avião está decolando...")
```

> [!atenção] Este exemplo não é um bom modelo de código
> Fazer o avião herdar de pássaro é uma "loucura", algo que não tem nada a ver, usado aqui só para demonstrar a ideia. Mais adiante, a aula apresenta um conceito para deixar esse código correto.

Para o código ficar mais simples e claro, a instância pode ser passada diretamente para a função, sem guardá-la antes em uma variável:

```python
plano_de_voo(Pardal())
plano_de_voo(Avestruz())
plano_de_voo(Aviao())
```

Ao executar, tudo funciona, inclusive o avião: como ele é filho de `Passaro`, a função consegue chamar o seu `voar`.

### O que é polimorfismo, afinal

O exemplo todo se resume a uma ideia: o nome chamado é sempre o mesmo, mas o comportamento muda. Esse nome é o do método, no caso o `voar`, que se comporta de forma diferente em cada objeto.

> [!definicao] Polimorfismo
> **Polimorfismo** é a capacidade de um objeto se comportar de várias formas diferentes, porém chamando o mesmo nome, que é o nome do método.

O método `voar` tem o mesmo nome em todos os objetos, mas se comporta de um jeito para o avestruz e de outro para o avião.

O mesmo vale para o pardal. Até aqui ele usava a implementação do pai, que é a de pássaro. Quando não queremos mais esse comportamento herdado, basta colocar em `Pardal` uma implementação própria de `voar`, com a mensagem "Pardal pode voar". A partir daí, a mesma chamada passa a exibir a mensagem específica do pardal.

O polimorfismo é um conceito simples, mas composto: para construir o exemplo do pássaro, precisamos antes da herança.

> [!atenção] Exemplo ruim do uso de herança
> Fazer o avião ser filho de pássaro só para ganhar o método `voar` é um exemplo ruim do uso de herança. Ele foi feito aqui apenas para fins didáticos, para mostrar que todo filho de pássaro pode ser passado para o plano de voo e funciona.

### Como a herança possibilita o polimorfismo

A herança nos dá a possibilidade de ter **polimorfismo** nos métodos e funções do código. Isso acontece porque passamos um objeto de um tipo determinado, que no nosso exemplo foi o tipo pássaro, e sabemos que todos os pássaros têm a definição do método `voar`.

Uma vez que o método existe, não é preciso se preocupar se o objeto é especificamente um avestruz, um avião ou um pardal. Simplesmente chamamos `voar`, e cada objeto responde à sua maneira.

```mermaid
flowchart LR
    A["Plano de voo"] --> B["Chama voar em um pássaro"]
    B --> C["Pardal: comportamento próprio"]
    B --> D["Avestruz: comportamento próprio"]
    B --> E["Avião: comportamento próprio"]
```

### O problema que o polimorfismo evita

Sem o polimorfismo, seria necessário criar um método de plano de voo para cada tipo de objeto:

- plano de voo do pardal;
- plano de voo do avião;
- plano de voo do avestruz.

Isso seria muito ruim, porque, se surgissem mais 10 objetos, teríamos que alterar o código a cada novo caso. Com o polimorfismo, um único plano de voo atende a todos.

### A classe como contrato

O polimorfismo nos auxilia porque permite definir uma classe com os seus métodos e contar com eles em todas as classes que a estendem.

> [!definicao] Contrato
> Conjunto de métodos definidos por uma classe. Ao estender essa classe, temos a certeza de que aqueles métodos e atributos estarão disponíveis.

É essa certeza que sustenta o polimorfismo: como os métodos e atributos do contrato sempre existem nas classes filhas, podemos simplesmente usá-los, sem verificar qual é o tipo específico de cada objeto.
