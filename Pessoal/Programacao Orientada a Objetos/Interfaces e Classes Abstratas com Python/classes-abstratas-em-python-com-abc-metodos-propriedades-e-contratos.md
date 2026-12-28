---
titulo: "Classes abstratas em Python com ABC: métodos, propriedades e contratos"
tags: [python, programacao-orientada-a-objetos, heranca, polimorfismo, conceitos, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 10
conceitos: [Classe abstrata, Módulo ABC (Abstract Base Class), Método abstrato, Decorador @abstractmethod, Contrato (interface) em Python, Propriedade abstrata, Herança simples × classe abstrata, Polimorfismo]
---

# Classes abstratas em Python com ABC: métodos, propriedades e contratos

> [!resumo] Do que se trata
> A aula mostra como criar classes abstratas em Python com o módulo ABC, já que a linguagem não oferece esse recurso por padrão. Com o exemplo do controle remoto, compara a herança comum, que não obriga a classe filha a implementar nada, com o contrato definido por métodos abstratos, aplicado aos controles de TV e de ar-condicionado. Também explica por que esse contrato dá mais segurança ao polimorfismo e como exigir propriedades abstratas, como `marca`, nas classes filhas.

## Para lembrar

- **Python não tem palavra-chave para classes abstratas: é preciso importar a classe ABC do módulo abc e estendê-la na classe base.**
- **Estender ABC não basta: só os métodos decorados com @abstractmethod são abstratos e obrigam as classes filhas a implementá-los.**
- **Uma classe que tem método abstrato se torna abstrata e não pode ser instanciada diretamente; a filha que não implementa todos os métodos abstratos gera erro ao ser instanciada.**
- **Na herança simples, se a filha não sobrescreve um método, o polimorfismo executa a implementação do pai sem avisar; a classe abstrata evita isso ao definir só o contrato.**
- **Uma propriedade abstrata também precisa ser implementada em cada classe filha, decorada com @property, embora a mensagem de erro se refira a ela como método.**

## O que esta nota responde

- Como faço para obrigar uma classe filha a implementar um método em Python?
- Qual é a diferença entre usar herança simples e usar uma classe abstrata?
- Como crio uma propriedade abstrata e o que acontece se a classe filha não a implementar?

## Conceitos

**Classe abstrata** · **Módulo ABC (Abstract Base Class)** · **Método abstrato** · **Decorador @abstractmethod** · **Contrato (interface) em Python** · **Propriedade abstrata** · **Herança simples × classe abstrata** · **Polimorfismo**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Módulo ABC e necessidade de contrato | ▪▪ |
| Métodos abstratos, contrato e herança simples | ▪▪ |
| Contrato completo e propriedades abstratas | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **ABC (Abstract Base Class)** | Módulo do Python que traz o recurso para a criação de classes abstratas. |
| **Método abstrato** | Método que não precisa ter um corpo e que as classes filhas, ao estenderem a classe que o declara, são obrigadas a implementar. É decorado com @abstractmethod. |
| **Contrato** | No exemplo da aula, é formado pelos métodos ligar e desligar, que não recebem nenhum argumento. É ele que força as classes filhas a implementar os dois métodos. |

## Pegadinhas

- O Python não tem palavra-chave nem recurso na linguagem em si para classes abstratas; isso vem do módulo ABC.
- Estender ABC não basta para obrigar a implementação: é preciso também decorar os métodos com @abstractmethod. Sem o decorador, é um método normal.
- Na herança simples, a filha que não implementa o método funciona com a implementação do pai; com método abstrato, dá erro ao instanciar a classe.
- Em Python, é mais preciso falar em contrato do que em interface em si; o contrato é implementado com classe abstrata.
- A mensagem de erro se refere a marca como método, mas o que falta implementar é uma propriedade.
- Implementar desligar não faz com que ele seja executado: ainda é preciso chamar o método.

## Teste-se

> [!question]- Por que o módulo ABC é necessário em Python?
> Porque, por padrão, o Python não fornece classes abstratas: não há palavra-chave nem outro recurso para isso na linguagem em si. O módulo ajuda a defini-las.

> [!question]- O que acontece com uma classe que tem um método abstrato?
> Ela própria se torna abstrata e não pode mais ser instanciada diretamente.

> [!question]- O que ocorre ao instanciar ControleTV sem implementar ligar e desligar, se eles são abstratos?
> Ocorre um erro: não é possível instanciar a classe, porque ela tem dois métodos abstratos não implementados.

> [!question]- Por que a classe abstrata torna o polimorfismo mais seguro?
> Porque garante que as classes filhas implementem os métodos abstratos. Na simples extensão, o desenvolvedor pode não ter visto o método, e será executada a implementação do pai.

> [!question]- Como a aula declara a propriedade abstrata marca?
> Com os decoradores @property e @abstractproperty sobre marca, sem implementação. Assim, todas as classes filhas ficam obrigadas a implementar a própria marca.

> [!question]- Como a classe filha implementa a propriedade marca?
> Define marca decorada com @property e retorna o valor desejado, como "Philips" para a TV e "LG" para o ar-condicionado.

## Conteúdo

### Classes abstratas em Python com o módulo ABC

O módulo **ABC** é o recurso do Python para criar classes abstratas. A sigla significa *Abstract Base Class*.

Ele é necessário porque, por padrão, o Python não fornece classes abstratas: não há palavra-chave (*keyword*) nem outro recurso para isso na linguagem em si. Por isso, o Python vem com esse módulo, que nos ajuda a defini-las.

> [!definicao] ABC (Abstract Base Class)
> Módulo do Python que traz o recurso para a criação de classes abstratas.

### Como o ABC funciona

O ABC funciona em duas etapas:

- decora métodos da classe base como abstratos;
- em seguida, registra classes concretas como implementações da base abstrata.

Um **método abstrato** é um método decorado com `@abstractmethod`. Sem essa decoração, ele é simplesmente um método normal.

### O exemplo do controle remoto

Para ver isso no código, criamos o arquivo `classe_abstrata.py` na pasta de número 9, a de classes abstratas, e retomamos o exemplo do controle remoto.

A ideia é ter duas classes:

- `ControleRemoto`: a classe base, que faz o papel da nossa interface, com dois métodos padrão, `ligar` e `desligar`;
- `ControleTV`: a classe que estende `ControleRemoto`, já que um controle de TV é um controle remoto.

O que queremos é que toda classe que implementar `ControleRemoto` tenha esses dois métodos.

### Primeira tentativa: herança comum

Começamos sem o módulo ABC, apenas com a herança. Os métodos da classe base ficam vazios, e `ControleTV` só estende `ControleRemoto`, sem implementar nada:

```python
class ControleRemoto:
    def ligar(self):
        pass

    def desligar(self):
        pass


class ControleTV(ControleRemoto):
    pass


controle = ControleTV()
controle.ligar()
controle.desligar()
```

O código funciona sem erro. Nada é exibido, porque os métodos não fazem absolutamente nada.

Esse resultado, porém, está longe do que queríamos. Ao estender `ControleRemoto`, a classe `ControleTV` deveria ser obrigada a implementar `ligar` e `desligar`, e isso não aconteceu.

### O contrato em Python

Para criar essa obrigação, precisamos do conceito de **contrato**. É mais preciso falar em contrato do que em interface em si: em Python, o contrato é implementado com classe abstrata.

Como a linguagem não tem isso por padrão, só é possível fazer uma classe abstrata com métodos abstratos utilizando o módulo ABC.

### Importando o módulo ABC

Para utilizar o módulo ABC, é preciso escrever uma linha de importação na primeira linha do arquivo de código. Ela indica o módulo de onde o recurso está sendo importado.

Módulos e importações ainda não foram estudados e serão vistos mais para frente. Por agora, basta utilizar a importação.

Essa linha importa, do módulo `abc`, a classe `ABC`. Com ela disponível, a classe `ControleRemoto`, que vai ser a interface, passa a ser declarada como uma extensão de `ABC`.

Só isso, porém, não é suficiente: ainda falta dizer que os dois métodos da classe, `ligar` e `desligar`, são métodos abstratos.

### Métodos abstratos

> [!definicao] Método abstrato
> Método que não precisa ter um corpo e que as classes filhas, ao estenderem a classe que o declara, são obrigadas a implementar.

O **método abstrato** traz ainda outra característica importante: quando uma classe tem um método abstrato, ela própria se torna abstrata e não pode mais ser instanciada diretamente.

Para tornar os métodos abstratos, usa-se `abstractmethod` em cada um deles:

```python
class ControleRemoto(ABC):
    @abstractmethod
    def ligar(self):
        pass

    @abstractmethod
    def desligar(self):
        pass
```

### O erro ao não implementar os métodos

O controle de TV estende essa classe abstrata. Se o código for executado agora, sem que a classe filha implemente os métodos, ocorre um erro: não é possível instanciar a classe `ControleTV`, porque ela tem dois métodos abstratos, `desligar` e `ligar`.

Por isso, é obrigatório implementar os dois. A classe define `ligar` com a sua própria implementação e faz o mesmo com `desligar`, seguindo a mesma lógica:

```python
class ControleTV(ControleRemoto):
    def ligar(self):
        print("Ligando a TV...")
        print("Ligada!")

    def desligar(self):
        print("Desligando a TV...")
        print("Desligada!")
```

Ao executar novamente, o código funciona: a TV é ligada e depois desligada. Dessa forma, o controle de TV implementa a interface e o erro não acontece mais.

### Um novo recurso: o controle de ar-condicionado

Para criar um novo recurso, como o controle de ar-condicionado, também se estende o controle remoto. Com isso, a nova classe fica igualmente obrigada a definir os dois métodos, `ligar` e `desligar`, agora com as mensagens do ar-condicionado.

> [!exemplo] O que acontece se faltar um método
> Para testar a obrigação, retira-se o método `desligar` da classe do ar-condicionado e tenta-se instanciá-la logo abaixo do uso da TV.
>
> Na execução, a parte da TV funciona normalmente: ligando a TV, ligada, desligando a TV, desligada. Em seguida, ocorre um erro: o ar-condicionado não contém o `desligar`, que é um método abstrato.

### Herança simples × classe abstrata

Na herança simples, existe a opção de apenas herdar o método do pai: mesmo que ele não tenha sido implementado na classe filha, o código funciona. Já com contratos e classes abstratas, quando um método é declarado abstrato, a classe filha é obrigada a implementá-lo.

| Aspecto | Herança simples | Classe abstrata |
|---|---|---|
| Método na classe filha | Pode ser só herdado do pai | Deve ser implementado, se for abstrato |
| Se a filha não implementar | Funciona, usando a implementação do pai | Dá erro ao instanciar a classe |
| Garantia para o código | Não há certeza de que a filha tem a implementação correta | Todas as filhas têm de implementar os métodos abstratos |

Isso dá ao código uma padronização: há a certeza de que todas as classes que implementam uma classe abstrata terão, obrigatoriamente, de implementar os métodos abstratos.

### Mais segurança para o polimorfismo

Essa certeza torna o polimorfismo muito mais seguro. Quando se faz apenas a extensão de uma classe, não há garantia de que o método estará implementado da maneira correta na classe filha. O desenvolvedor pode simplesmente ter herdado a classe sem nem ter visto que aquele método existe na classe pai. Nesse caso, quando o método for chamado usando polimorfismo, será executada a implementação do pai.

Com a classe abstrata, isso não acontece, porque é possível definir só os contratos.

> [!definicao] Contrato
> Neste caso, o contrato é formado pelos métodos `ligar`, que não recebe nenhum argumento, e `desligar`, que também não recebe nenhum argumento.

É esse contrato que força as classes filhas a implementar os dois métodos.

O contrato definido na classe abstrata força as classes filhas a lidar com esse comportamento: elas são **obrigadas a implementar** os métodos `ligar` e `desligar`.

### Completando o contrato no ar-condicionado

Para cumprir o contrato, o controle do ar-condicionado também precisa definir o método `desligar`. Com ele implementado, o código volta a funcionar.

Implementar o método, porém, não faz com que ele seja executado: ainda é preciso chamar `desligar` para o ar-condicionado, assim como já era feito para a TV. Com as chamadas completas, o resultado mostra, em sequência:

- ligando o ar-condicionado;
- desligando o ar-condicionado;
- ligando a TV;
- desligando a TV.

Esse exemplo mostra como criar classes abstratas e métodos abstratos em Python, fazendo com que eles sejam implementados nas classes filhas.

### Propriedades abstratas

Além dos métodos, uma classe abstrata em Python também pode obrigar as classes filhas a implementar **propriedades**.

No exemplo, a classe abstrata do controle remoto ganha a propriedade `marca`, declarada sem implementação. Para indicar que se trata de uma propriedade abstrata, usa-se o decorador `abstractproperty` e, além dele, o decorador `property`:

```python
@property
@abstractproperty
def marca(self):
    pass
```

Com isso, todas as classes filhas de controle remoto passam a ter a obrigação de implementar a própria `marca`.

#### O erro quando a propriedade não é implementada

Ao executar o código sem alterar as classes filhas, o controle de TV quebra: o Python informa que não consegue instanciá-lo porque falta implementar `marca`.

> [!atenção] A mensagem fala em método, mas é uma propriedade
> O erro se refere a `marca` como um método, mas, na verdade, o que falta implementar é uma propriedade.

#### Implementando a propriedade nas classes filhas

A correção é definir `marca` em cada classe filha, retornando o valor desejado. Como se trata de uma propriedade, ela precisa ser decorada com `@property`.

No controle de TV, a marca retornada é LG:

```python
@property
def marca(self):
    return "LG"
```

O mesmo é feito no controle do ar-condicionado, que também é LG. Ao executar novamente, tudo funciona normalmente.

#### Acessando a propriedade

Depois de implementada, a propriedade pode ser acessada e exibida com `print`:

```python
print(controle.marca)
```

Para diferenciar os dois resultados, a marca do controle de TV é trocada para Philips, enquanto a do ar-condicionado continua LG:

```python
@property
def marca(self):
    return "Philips"
```

Na execução, cada controle exibe a própria marca: a TV mostra Philips e o ar-condicionado mostra LG.

### Recapitulando

Com isso se encerra o assunto de classes abstratas e do módulo `abc`. Os pontos vistos foram:

- como criar classes abstratas com Python;
- como funciona a instanciação envolvendo essas classes abstratas;
- o problema que ocorre quando os métodos abstratos não são implementados;
- os decoradores `abstractmethod` e `abstractproperty`, usados para declarar métodos e propriedades abstratas.
