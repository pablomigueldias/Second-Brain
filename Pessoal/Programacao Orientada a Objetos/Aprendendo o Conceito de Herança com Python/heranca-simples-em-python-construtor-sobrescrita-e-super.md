---
titulo: "Herança simples em Python: construtor, sobrescrita e super()"
tags: [programacao-orientada-a-objetos, python, conceitos, fundamentos, estudo]
data: 2026-12-27
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 16
conceitos: [Herança simples, Classe base e classe filha, Herança do construtor, Métodos específicos da classe filha, Sobrescrita de métodos, super(), Método __str__]
---

# Herança simples em Python: construtor, sobrescrita e super()

> [!resumo] Do que se trata
> A aula ensina herança simples em Python com uma classe base Veiculo e três classes filhas, Motocicleta, Carro e Caminhao, que herdam atributos, métodos e também o construtor. Em seguida mostra como criar métodos específicos em uma classe filha e como um construtor próprio no Caminhao, sem chamar o da classe pai, causa um problema ao imprimir o objeto. Por fim, explica a sobrescrita de métodos, o uso de super() para reaproveitar a implementação da classe pai e a melhoria da representação dos objetos com __str__.

## Para lembrar

- **Na herança simples (ou herança única), as classes filhas derivam de uma classe base, com a sintaxe class Motocicleta(Veiculo).**
- **A classe filha herda tudo da classe pai, inclusive o construtor: mesmo vazia, exige os argumentos posicionais definidos no __init__ do pai.**
- **Um método definido na classe filha pertence ao escopo dela: esta_carregado existe em Caminhao, mas chamá-lo em Carro gera erro.**
- **super().__init__(cor, placa, numero_rodas) executa o construtor da classe pai, e a filha só precisa definir o que é dela, como self.carregado.**
- **Em Python, a chamada ao super() pode ficar em qualquer lugar do método.**

## O que esta nota responde

- Por que uma classe filha vazia exige argumentos na hora de criar o objeto?
- Como adiciono um atributo só na classe filha sem perder os atributos da classe pai?
- Um método criado em uma classe filha fica disponível nas outras classes filhas?

## Conceitos

**Herança simples** · **Classe base e classe filha** · **Herança do construtor** · **Métodos específicos da classe filha** · **Sobrescrita de métodos** · **super()** · **Método __str__**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Herança simples e classes filhas | ▪▪ |
| Métodos específicos e construtor próprio | ▪▪ |
| Sobrescrita, super() e representação dos objetos | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Herança simples** | Também chamada de herança única, é o primeiro tipo de herança a discutir e ver em código; no exemplo, as classes filhas Motocicleta, Carro e Caminhao derivam de uma classe base, Veiculo. |
| **Comportamentos** | Os métodos que todos têm em comum. |
| **Sobrescrita** | Troca, na classe filha, da implementação de um método que veio da classe pai. |
| **super** | Chama a implementação da classe pai. |

## Pegadinhas

- Classe filha vazia não significa construtor sem argumentos: ela herda o construtor do pai e a obrigação de passar os argumentos posicionais dele.
- O método definido em Caminhao pertence ao escopo de Caminhao, não ao de Veiculo; por isso, chamar esta_carregado em um Carro gera erro.
- Definir __init__ na classe filha não soma ao construtor do pai: sobrescreve. Sem chamar o do pai, o caminhão fica sem o atributo cor.
- Copiar cor, placa e numero_rodas para os parâmetros do construtor do caminhão não cria esses atributos; é preciso passá-los para super().__init__(cor, placa, numero_rodas).
- Em Python, a chamada ao super() não precisa ser a primeira instrução do método: pode vir antes ou depois das outras.

## Teste-se

> [!question]- Por que Motocicleta() sem argumentos dá erro, se a classe está vazia?
> Porque a classe filha herda tudo o que existe na classe pai, inclusive o construtor. Como ele tem argumentos posicionais, é obrigatório passar cor, placa e número de rodas.

> [!question]- O que acontece ao chamar esta_carregado em um objeto Carro?
> Ocorre um erro informando que o carro não tem esse método. Ele foi definido em Caminhao e pertence ao escopo dessa classe.

> [!question]- Por que print(caminhao) gerou AttributeError quando __str__ retornava self.cor?
> Porque o construtor da classe pai foi sobrescrito em Caminhao. Assim, o objeto não recebeu o atributo cor.

> [!question]- Como o construtor de Caminhao reaproveita o de Veiculo?
> Chamando super().__init__(cor, placa, numero_rodas). Depois, a classe filha define apenas self.carregado = carregado.

> [!question]- Em que posição do método pode ficar a chamada ao super()?
> Em qualquer lugar, antes ou depois das outras instruções. Quem programa define o momento de invocar o método da classe pai.

> [!question]- O que a classe filha pode fazer além de criar novos métodos e características?
> Pode sobrescrever, ou seja, trocar pela sua própria implementação um método que já existia na classe pai.

## Conteúdo

### Herança simples

A **herança simples**, também chamada de **herança única**, é o primeiro tipo de herança a discutir e ver em código. O exemplo parte de uma classe base, `Veiculo`, e de três classes filhas que derivam dela: `Motocicleta`, `Carro` e `Caminhao`.

```mermaid
flowchart LR
    M["Motocicleta"] -->|"deriva de"| V["Veículo (classe base)"]
    C["Carro"] -->|"deriva de"| V
    K["Caminhão"] -->|"deriva de"| V
```

### Mapeando as classes

O exemplo fica em um arquivo próprio, chamado "herança simples". O primeiro passo é mapear a classe `Veiculo`, por enquanto sem definir nada dentro dela.

Em seguida vem a classe `Motocicleta`, que é filha de `Veiculo`, ou seja, derivada dela. As classes `Carro` e `Caminhao` são bem parecidas com `Motocicleta`: basta repetir o código e trocar o nome.

```python
class Veiculo:
    pass


class Motocicleta(Veiculo):
    pass


class Carro(Veiculo):
    pass


class Caminhao(Veiculo):
    pass
```

Com isso, a relação de herança do diagrama já está representada no código.

### Definindo o que é comum na classe base

A herança começa a ficar interessante quando a classe `Veiculo` recebe aquilo que é comum a todos os veículos. A pergunta que orienta essa etapa é: o que motocicleta, carro e caminhão têm em comum?

As **características** em comum são:

- a cor;
- a placa;
- o número de rodas.

Definidas as características, faltam os **comportamentos**, isto é, os métodos que todos têm em comum. Neste exemplo, o comportamento é ligar o motor.

```python
class Veiculo:
    def __init__(self, cor, placa, numero_rodas):
        self.cor = cor
        self.placa = placa
        self.numero_rodas = numero_rodas

    def ligar_motor(self):
        print("Ligando o motor")
```

As classes filhas continuam vazias, pois tudo isso foi escrito apenas na classe pai.

### A classe filha herda também o construtor

Ao criar uma moto a partir de `Motocicleta`, o autocomplete do editor já mostra quais atributos precisam ser informados. Se o código for executado sem esses valores, ocorre um erro:

```python
moto = Motocicleta()
```

A mensagem avisa que é preciso passar três argumentos: a cor, a placa e o número de rodas.

Isso pode parecer estranho, já que a classe `Motocicleta` está vazia. A explicação é que a classe filha herda tudo o que existe na classe pai, inclusive o construtor.

> [!atenção] As obrigações também são herdadas
> A classe filha é uma herdeira: ao herdar o construtor, ela herda também as obrigações dele. Quando o construtor tem argumentos posicionais, como neste caso, é obrigatório passar valor para eles.

### Criando a moto e usando o método herdado

Para criar o objeto corretamente, basta passar os três valores: a moto é da cor preta, tem a placa `ABC1234` e possui duas rodas.

```python
moto = Motocicleta("preta", "ABC1234", 2)
print(moto)
```

Agora o objeto é criado e exibido sem erro.

Também é possível chamar o método `ligar_motor` a partir da moto:

```python
moto.ligar_motor()
```

O método é executado normalmente e indica que o motor está ligando, mesmo sem ter sido escrito em `Motocicleta`: ele foi herdado de `Veiculo`.

### Instanciando as outras classes filhas

Com a moto funcionando, o `print` do objeto pode ser retirado. O passo seguinte é instanciar também um carro e um caminhão, a partir das classes `Carro` e `Caminhao`. O carro, neste exemplo, será da cor branca.

O carro do exemplo, `meu_carro`, é branco, tem a placa `XDE0098` e quatro rodas. O caminhão é roxo, tem a placa `GFD8712` e oito rodas. Depois de instanciar os dois, basta chamar o método de ligar o motor em cada um:

```python
carro = Carro("branco", "XDE0098", 4)
carro.ligar_motor()

caminhao = Caminhao("roxo", "GFD8712", 8)
caminhao.ligar_motor()
```

Ao executar o código, a mensagem "Ligando o motor" aparece três vezes: uma para a moto, uma para o carro e uma para o caminhão. Tudo funciona sem que nada tenha sido definido dentro das classes filhas, porque o comportamento vem da herança.

### Métodos específicos da classe filha

A herança não impede a criação de coisas específicas em cada classe. O caminhão, por exemplo, pode ter um método só dele, `esta_carregado`, que exibe uma mensagem:

```python
class Caminhao(Veiculo):
    def esta_carregado(self):
        print("Não estou carregado")
```

Ao chamar o método no objeto, a mensagem é exibida normalmente:

```python
caminhao.esta_carregado()
```

Surge então uma dúvida: o método definido no caminhão influencia o carro? O teste é fazer a mesma chamada no carro:

```python
carro.esta_carregado()
```

O resultado é um erro, informando que o carro não tem o método `esta_carregado`. É assim que se declaram coisas específicas para uma classe, mesmo quando ela estende uma classe base.

> [!atenção] O escopo é o da classe em que o método foi definido
> O que é definido na classe filha pertence ao escopo dela, e não ao escopo do veículo. Por isso, o método criado em `Caminhao` não existe em `Carro`.

### Um construtor próprio para o caminhão

O método `esta_carregado` ainda é muito rudimentar, pois exibe sempre a mesma mensagem, sem verificar se o caminhão está de fato carregado. Para fazer essa verificação, é preciso definir um construtor para o caminhão, que receba o valor `carregado` e o guarde em um atributo. O método passa então a consultar `self.carregado`: se for verdadeiro, responde "Sim"; se não, responde "Não".

```python
class Caminhao(Veiculo):
    def __init__(self, carregado):
        self.carregado = carregado

    def esta_carregado(self):
        print(f"{'Sim' if self.carregado else 'Não'} estou carregado")
```

Para facilitar a visualização, o teste fica só com o caminhão. Ao executar, aparece um problema: a mensagem diz que são esperados dois argumentos posicionais, mas quatro estão sendo fornecidos.

Isso acontece porque o caminhão agora tem outro construtor, diferente do construtor do veículo. O do veículo recebe três argumentos (cor, placa e número de rodas), enquanto o do caminhão recebe apenas um (`carregado`).

### Copiando os argumentos do veículo

Uma primeira tentativa de solução é copiar os três argumentos do veículo para o construtor do caminhão:

```python
class Caminhao(Veiculo):
    def __init__(self, cor, placa, numero_rodas, carregado):
        self.carregado = carregado
```

Ao executar, surge outro erro: falta um argumento posicional obrigatório, `carregado`. De fato, agora é preciso informar, na criação do objeto, se o caminhão está carregado ou não:

```python
caminhao = Caminhao("roxo", "GFD8712", 8, False)
caminhao.esta_carregado()
```

O resultado depende do valor passado:

- com `False`, a mensagem informa que o caminhão não está carregado;
- com `True`, a mensagem informa que ele está carregado.

Aparentemente, tudo deu certo.

### O teste que revela o problema

Uma pequena mudança mostra que a solução ainda não está correta. Ela consiste em definir o método `__str__`, retornando, por enquanto, apenas a cor:

```python
def __str__(self):
    return self.cor
```

Em seguida, basta pedir a impressão do caminhão:

```python
print(caminhao)
```

Desta vez, a execução termina em um `AttributeError` referente ao objeto caminhão.

O objeto caminhão gera um `AttributeError`: ele não tem o atributo `cor`. À primeira vista isso parece estranho, porque `Veiculo` é o pai de `Caminhao` e tem a cor. O atributo não foi recebido porque o construtor da classe pai foi **sobrescrito** na classe filha.

### Sobrescrita de métodos

Na herança, o Python permite trocar a implementação dos métodos: o método existe na classe pai, mas a classe filha pode substituí-lo pela sua própria implementação.

Por isso, além de criar novos métodos ou novas características, como foi feito com `carregado`, a classe filha também é capaz de simplesmente trocar uma implementação que já existia.

> [!definicao] Sobrescrita
> Troca, na classe filha, da implementação de um método que veio da classe pai. Quando fazemos isso, dizemos que estamos sobrescrevendo uma implementação.

### Reaproveitando a classe pai com `super()`

Nem sempre queremos jogar fora o comportamento original. No caso do caminhão, a ideia é continuar utilizando o que existe em `Veiculo`, para que tudo funcione. Para isso existe o **`super`**, que chama a implementação da classe pai.

Para usá-lo, abra e feche parênteses depois de `super` e, em seguida, chame o método que deseja invocar na classe pai. Ao chamar o `__init__` dessa forma, os parâmetros pedidos são cor, placa e número de rodas, justamente os do construtor da classe `Veiculo`.

Basta então passar esses três valores para o construtor do pai e, depois, definir na classe filha apenas o `carregado`:

```python
super().__init__(cor, placa, numero_rodas)
self.carregado = carregado
```

Ao executar o código, tudo volta a funcionar, e o caminhão, que é roxo, é exibido.

#### A posição da chamada

Em Python, a chamada ao `super()` pode ficar em qualquer lugar do método: antes ou depois das outras instruções. É você quem define a ordem, ou seja, o momento em que quer invocar um método da classe pai.

> [!atenção] Guarde esta ideia
> Ao estender uma classe, você herda o comportamento e as características dela. Mas, a qualquer momento, o Python permite que você sobrescreva, isto é, troque esse comportamento e essas características.

### Melhorando a representação dos objetos

Além da herança vista até aqui, existe também a herança múltipla. Antes de chegar a ela, vale deixar a exibição dos objetos mais bonita.

O `__str__` escrito até então retornava apenas a cor. Ele é trocado por uma representação já usada em outras aulas, que exibe todos os atributos do objeto. Ao executar novamente, o resultado fica bem mais legível.

Com isso pronto, o código de teste volta a usar todas as classes: as chamadas de ligar o motor são retiradas por enquanto, e são exibidos a moto, o carro e o caminhão. Ao executar, todos eles já têm a nova representação.
