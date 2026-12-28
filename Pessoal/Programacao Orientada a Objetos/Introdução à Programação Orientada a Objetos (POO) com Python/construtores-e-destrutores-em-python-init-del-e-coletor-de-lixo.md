---
titulo: "Construtores e destrutores em Python: __init__, __del__ e coletor de lixo"
tags: [python, programacao-orientada-a-objetos, conceitos, fundamentos, estudo]
data: 2026-12-27
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 12
conceitos: [Método construtor (`__init__`), Método destrutor (`__del__`), Métodos especiais (dunder), Construtor versus inicializador, Atributos de classe e estado do objeto, Coletor de lixo e gerenciamento de memória, Ciclo de vida do objeto e variáveis locais, Palavra reservada `del`]
---

# Construtores e destrutores em Python: __init__, __del__ e coletor de lixo

> [!resumo] Do que se trata
> A aula apresenta o construtor `__init__`, que inicializa o estado do objeto, e o destrutor `__del__`, executado quando a instância é destruída, usando a classe `Cachorro` como exemplo. Explica como o coletor de lixo do Python libera a memória de objetos que não são mais necessários e por que isso torna os destrutores menos necessários do que em C++. Mostra também a ordem de execução dos dois métodos, o que acontece com objetos criados dentro de um método, como forçar a remoção com `del` e quando usar o destrutor.

## Para lembrar

- **O `__init__` é sempre executado quando uma nova instância é criada e serve para inicializar o estado do objeto.**
- **O termo 'inicializador' é mais correto que 'construtor' para o `__init__`, porque ele não aloca memória, apenas inicializa o objeto.**
- **O coletor de lixo do Python libera automaticamente a memória de objetos que não são mais necessários, por isso destrutores são menos necessários do que em C++.**
- **Quando um método termina, suas variáveis locais são destruídas, e o `__del__` dos objetos criados dentro dele é executado.**
- **Sem `del`, a instância só é removida no final do programa; com `del objeto`, ela é removida naquele ponto e o programa continua.**

## O que esta nota responde

- Qual é a diferença entre `__init__` e `__del__` e quando cada um é executado?
- Por que o Python precisa menos de destrutores do que o C++?
- Como faço para forçar a destruição de um objeto antes do fim do programa?

## Conceitos

**Método construtor (`__init__`)** · **Método destrutor (`__del__`)** · **Métodos especiais (dunder)** · **Construtor versus inicializador** · **Atributos de classe e estado do objeto** · **Coletor de lixo e gerenciamento de memória** · **Ciclo de vida do objeto e variáveis locais** · **Palavra reservada `del`**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Construtor, destrutor e coletor de lixo | ▪▪ |
| Execução de __init__ e __del__ | ▪▪ |
| Forçar e quando usar o destrutor | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Método construtor (__init__)** | Método sempre executado quando uma nova instância da classe é criada. Nele, inicializamos o estado do objeto. |
| **Método destrutor (__del__)** | Método sempre executado quando uma instância (objeto) é destruída. |
| **Métodos especiais** | Métodos cujos nomes têm dois underlines antes e dois depois, como o __init__. |
| **Atributos** | As variáveis que aparecem dentro da classe; são as características da classe. |
| **Coletor de lixo (garbage collector)** | É o que permite ao Python liberar a memória de objetos que não são mais necessários. |
| **Contador de referências** | Parte do mecanismo interno de gerência de memória do Python que serve para saber se um objeto ainda está sendo utilizado e, portanto, se pode ser removido da memória. |
| **Variáveis locais** | Variáveis que existem apenas dentro do método e morrem quando ele termina de executar. |
| **del** | Palavra reservada que recebe a referência de qualquer objeto que se queira excluir e faz a remoção naquele momento. |

## Pegadinhas

- O __init__ é chamado de construtor, mas "inicializador" é mais correto: ele não aloca memória, apenas inicializa o objeto.
- Modificar a construção em si do objeto não é feito no __init__, e sim em outro método, não tratado na aula.
- __del__ não é o mesmo que del: __del__ é o método destrutor definido na classe; del é a palavra reservada que remove o objeto em um ponto escolhido do código.
- Sem del, a instância do exemplo só é removida no final do programa, depois de todas as mensagens; com del, é removida no ponto em que ele aparece, e o programa continua.
- Objeto criado dentro de um método não espera o fim do programa: a variável local morre quando o método termina, e o __del__ é executado ali.
- Destrutores não são tão necessários em Python quanto em C++, porque o Python tem um coletor de lixo que gerencia a memória automaticamente.

## Teste-se

> [!question]- Quando o __init__ e o __del__ são executados?
> O __init__ é executado sempre no início, na instanciação do objeto. O __del__ é executado no final, quando o objeto vai ser destruído.

> [!question]- Por que "inicializador" é um termo mais correto que "construtor" para o __init__?
> Porque dentro dele não fazemos alocação de memória: apenas inicializamos o objeto.

> [!question]- Para que serve o contador de referências do Python?
> Serve para saber se um objeto ainda está sendo utilizado e, portanto, se ele pode ser removido da memória.

> [!question]- Por que o __del__ é executado quando termina o método que criou o objeto?
> Porque as variáveis locais existem apenas dentro do método e morrem quando ele termina. Como são destruídas, o __del__ é executado.

> [!question]- Como remover um objeto antes do fim do programa?
> Com a palavra reservada del, seguida da referência do objeto. A remoção acontece naquele ponto, e o programa continua com o restante do código.

> [!question]- Por que o uso do destrutor é raro em Python?
> Porque o próprio Python já corta a referência aos objetos que não estão mais em uso, e o garbage collector faz a remoção automaticamente. O destrutor fica para situações bem específicas.

## Conteúdo

### Construtores e destrutores

Construtores e destrutores são dois métodos que definimos dentro das classes. O **construtor** é executado quando um objeto é criada a partir da classe, e o **destrutor**, quando esse objeto é destruído. Em Python, eles correspondem aos métodos `__init__` e `__del__`.

O objetivo aqui é entender o conceito de cada um, como defini-los e quando utilizá-los nas nossas classes.

### O método construtor: `__init__`

> [!definicao] Método construtor
> Método sempre executado quando uma nova instância da classe é criada. Nele, inicializamos o estado do objeto.

Para declarar o construtor, criamos na classe um método com o nome `__init__`: dois underlines, a palavra `init` e mais dois underlines. Ele também é chamado de "dunder init".

Usamos o construtor sempre que queremos inicializar valores, ou seja, montar o estado inicial do objeto.

#### Métodos especiais

Nomes com dois underlines antes e dois depois aparecem bastante em Python. Eles são chamados de **métodos especiais**, e o `__init__` é um dos que você vai encontrar com mais frequência, justamente por ser o construtor.

> [!atenção] Cuidado ao definir métodos especiais
> Só defina esses métodos e escreva comportamento dentro deles quando souber exatamente o que está fazendo.

#### Construtor ou inicializador?

O `__init__` também é muito chamado de **método inicializador**, termo até mais correto do que "construtor". Isso porque, dentro dele, não fazemos alocação de memória: apenas inicializamos o objeto.

O Python até permite interferir na construção em si e modificá-la, mas isso é feito em outro método, que não é tratado nesta aula. O nome "construtor" foi mantido por ser usado também em outras linguagens, o que aproxima o conteúdo de quem já conhece programação.

#### Exemplo: a classe `Cachorro`

A classe `Cachorro` recebe três valores no construtor: `nome`, `cor` e `acordado`.

```python
class Cachorro:
    def __init__(self, nome, cor, acordado):
        self.nome = nome
        self.cor = cor
        self.acordado = acordado
```

Recapitulando: as variáveis que aparecem dentro da classe são chamadas de **atributos**, e os atributos são as características da classe. Neste exemplo, são `nome`, `cor` e `acordado`.

### O método destrutor: `__del__`

> [!definicao] Método destrutor
> Método sempre executado quando uma instância (objeto) é destruída.

Para declarar o destrutor, criamos na classe um método com o nome `__del__`.

Os destrutores não são tão necessários em Python quanto em C++, porque o Python tem um coletor de lixo que cuida do gerenciamento de memória automaticamente.

### O coletor de lixo

O **coletor de lixo** é o que permite ao Python liberar a memória de objetos que não são mais necessários.

Quando criamos um programa, estamos alocando memória, isto é, usando espaço do computador. Imagine que declaramos uma classe, instanciamos um objeto e o utilizamos. Depois de terminar, não precisamos mais dele, e o computador pode desalocar essa memória.

```mermaid
flowchart LR
    A["Declarar a classe"] --> B["Instanciar o objeto"]
    B --> C["Usar o objeto"]
    C --> D["Objeto não é mais necessário"]
    D --> E["Memória desalocada"]
```

Desalocar a memória traz vantagens:

- sobra mais espaço, e o programa é executado sem problemas;
- o programa economiza memória do computador;
- quando há pouca memória disponível, desalocar o objeto abre espaço para continuar a operação.

Para isso, o Python tem um mecanismo interno de gerência de memória, com um **contador de referências**, que serve para saber se um objeto ainda está sendo utilizado.

O contador de referências do Python permite saber se um objeto ainda está sendo utilizado ou não e, portanto, se ele pode ser removido da memória.

### O método `__del__`: o destrutor

O **`__del__`** (lê-se "dunder del": dois underlines, `del`, dois underlines) é um método que implementamos dentro da nossa classe para definir um comportamento no momento em que o objeto for destruído.

Quando o objeto não está mais sendo utilizado, o *garbage collector*, o coletor de lixo do Python, pode ser executado e removê-lo. Às vezes, porém, queremos tomar alguma ação antes que isso aconteça, e o `__del__` nos dá essa oportunidade.

A forma dele é muito parecida com a do construtor: definimos um método com esse nome e, dentro dele, colocamos a operação desejada. No caso mais simples, apenas uma mensagem:

```python
def __del__(self):
    print("Destruindo a instância")
```

### O `__init__` é executado primeiro

Para ver isso na prática, criamos em um novo arquivo a classe `Cachorro`. O primeiro método é o `__init__`, que recebe os argumentos e inicializa o objeto, guardando valores como `nome` e `acordado`.

O `__init__` sempre é executado quando uma instância é criada, por isso é a primeira coisa a rodar. A classe também pode ter outros métodos, como o `falar`:

```python
class Cachorro:
    def __init__(self, nome, acordado):
        print("Inicializando a classe")
        self.nome = nome
        self.acordado = acordado

    def falar(self):
        print("auau")
```

Ao criar um cachorro e chamar `falar()`, a mensagem "Inicializando a classe" aparece antes de tudo, porque o construtor é sempre executado primeiro.

### O `__del__` é executado na destruição

Agora acrescentamos o `__del__` à classe `Cachorro`, também só com uma mensagem:

```python
    def __del__(self):
        print("Removendo a instância da classe")
```

Executando o programa de novo, com a criação do cachorro e a chamada de `falar()`, o resultado segue esta ordem:

```mermaid
flowchart LR
    A["Cria o objeto"] --> B["__init__: inicializando a classe"]
    B --> C["falar(): auau"]
    C --> D["__del__: removendo a instância da classe"]
```

O programa fez o que tinha que fazer e, depois disso, o objeto foi removido. O `__del__` sempre é executado na destruição do objeto.

### Objetos criados dentro de um método

O mesmo acontece quando o objeto é criado dentro de um método. Aqui, `criar_cachorro` cria um cachorro e exibe o nome dele:

```python
def criar_cachorro():
    cachorro = Cachorro("nome do cachorro", True)
    print(cachorro.nome)

criar_cachorro()
```

Para ver o resultado, não basta definir o método: é preciso chamá-lo. Na execução, a classe é inicializada, o nome é exibido e a instância é removida.

Isso ocorre porque, quando um método termina de executar, as variáveis locais, que existem apenas dentro dele, também morrem. Como elas são destruídas, essa é mais uma situação propícia para o `__del__` ser executado.

### Recapitulando: `__init__` e `__del__`

Os dois métodos são opostos e marcam o início e o fim da vida do objeto:

| Método | Papel | Quando é executado |
|---|---|---|
| `__init__` | Construtor | Sempre no início, no processo de instanciação do objeto |
| `__del__` | Destrutor, o oposto do construtor | No final, quando o objeto vai ser destruído |

### É possível forçar a execução do `__del__`?

Conhecido esse ciclo, surge a pergunta: tem como forçar o `__del__` a executar? Tem.

Para demonstrar, partimos de um programa que continua depois do uso do objeto, exibindo outras mensagens. A chamada de `criar_cachorro()` sai do código, e a de `falar()` permanece.

### Forçando a execução do destrutor com `del`

É possível forçar o destrutor a executar antes do fim do programa. Para entender a diferença, vale observar primeiro o comportamento padrão: mesmo com várias mensagens de "Olá Mundo" escritas depois do uso do objeto, o Python só o remove no final, quando o programa termina.

Para remover o objeto antes, em um ponto escolhido do código, utiliza-se a palavra reservada **`del`**. Ela recebe a referência de qualquer objeto que se queira excluir e faz a remoção naquele momento:

```python
print("Olá Mundo")
del objeto
print("Olá Mundo")
```

Ao executar o programa com o `del`, a ordem dos acontecimentos muda: o programa faz as chamadas ao objeto, exibe um "Olá Mundo", remove a instância da classe e só depois continua com o restante do código.

| Situação | Quando a instância é removida |
|---|---|
| Sem `del` | Só no final, depois de todas as mensagens |
| Com `del` | No ponto em que o `del` aparece; depois o programa continua |

É assim que se cria e se manipula o construtor e o destrutor das classes e dos objetos em Python.

### Quando usar o destrutor

O uso do destrutor é mais raro e aparece só em situações bem específicas. Isso acontece porque o próprio Python já se encarrega de cortar a referência aos objetos que não estão mais sendo utilizados.

A partir daí entra em ação o **garbage collector**, o coletor de lixo, que faz a remoção e essa otimização automaticamente.

> [!atenção] O destrutor é exceção, não regra
> Como o Python já remove os objetos que não estão mais em uso, o destrutor só costuma ser utilizado em situações bem específicas.

### Para praticar

O código da aula fica disponível no repositório do curso. A sugestão de prática é:

- baixar o código e reproduzir o exemplo na própria máquina;
- fazer alterações e experimentar mudanças no construtor e no destrutor;
- postar no Discord do curso as dúvidas que surgirem.
