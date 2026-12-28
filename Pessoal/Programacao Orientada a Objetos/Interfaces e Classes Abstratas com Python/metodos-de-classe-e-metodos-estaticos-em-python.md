---
titulo: "Métodos de classe e métodos estáticos em Python"
tags: [python, programacao-orientada-a-objetos, conceitos, fundamentos, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 9
conceitos: [Método de classe, Método estático, Método de instância, Método de fábrica, Função utilitária, Parâmetros cls e self, Estado da classe, Decoradores @classmethod e @staticmethod]
---

# Métodos de classe e métodos estáticos em Python

> [!resumo] Do que se trata
> A aula explica o que são métodos de classe e métodos estáticos em Python, como cada um se relaciona com o estado da classe e em que diferem dos métodos de instância. Na prática, usa a classe `Pessoa` para mostrar por que um método de fábrica escrito como método comum acaba gerando duas instâncias e como `@classmethod` com `cls` resolve o problema, permitindo a chamada direta pela classe. Por fim, cria com `@staticmethod` uma função utilitária que valida a maioridade e resume quando usar cada tipo de método.

## Para lembrar

- **O método de classe recebe como primeiro argumento a própria classe, chamado por convenção de `cls`, enquanto o método de instância recebe o objeto, chamado de `self`.**
- **O método estático não recebe referência para a classe nem para o objeto, por isso não pode acessar nem modificar o estado da classe.**
- **Método de classe é geralmente usado para criar métodos de fábrica, que retornam instâncias da classe; método estático, para criar funções utilitárias.**
- **Um método de fábrica escrito como método comum obriga a instanciar a classe só para chamá-lo, gerando duas instâncias em vez de uma.**
- **Métodos de classe e estáticos são chamados direto pelo nome da classe, sem instanciar, como em `Pessoa.e_maior_de_idade(18)`.**

## O que esta nota responde

- Qual é a diferença entre método de classe e método estático em Python?
- Quando devo usar @classmethod e quando devo usar @staticmethod?
- Por que criar um método de fábrica com cls em vez de usar um método comum com self?

## Conceitos

**Método de classe** · **Método estático** · **Método de instância** · **Método de fábrica** · **Função utilitária** · **Parâmetros cls e self** · **Estado da classe** · **Decoradores @classmethod e @staticmethod**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Conceitos, diferenças e usos dos métodos | ▪▪ |
| Do construtor ao método de fábrica | ▪▪ |
| Uso de cls, @staticmethod e escolha | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Método de classe** | Método ligado à classe, e não ao objeto. Ele tem acesso ao estado da classe, pois recebe um parâmetro que aponta para a classe, e não para a instância do objeto. |
| **Método estático** | Método que não recebe um primeiro argumento explícito. Também é vinculado à classe, e não ao objeto, mas não pode acessar nem modificar o estado da classe. Está presente em uma classe porque faz sentido que esteja ali. |
| **self** | Nome dado, por convenção, ao primeiro argumento dos métodos, que aponta para a instância da classe, ou seja, para o objeto. |
| **cls** | Nome dado, por convenção, ao primeiro argumento do método de classe; é a referência para a classe. |
| **Métodos de fábrica** | Métodos que retornam instâncias daquela classe. |
| **@classmethod** | Decorador que transforma um método em método de classe. |
| **@staticmethod** | Decorador que anota, ou seja, decora a função que será estática. |

## Pegadinhas

- self aponta para a instância (o objeto); cls aponta para a classe
- Método de classe e método estático são ambos vinculados à classe, não ao objeto; só o método de classe pode acessar ou modificar o estado da classe
- Método estático pode receber vários argumentos, mas eles são apenas valores: nenhum é referência para a classe ou para o objeto
- Método de fábrica é o uso mais comum do método de classe; função utilitária é o uso mais comum do método estático
- Fábrica escrita como método comum cria duas instâncias de Pessoa, embora só a segunda chegue à variável p2; com @classmethod, não é preciso instanciar para chamar o método
- Dar valores padrão (None) ao construtor faz a chamada Pessoa() funcionar, mas não resolve o problema da instância criada à toa

## Teste-se

> [!question]- Por que o método estático não pode acessar nem modificar o estado da classe?
> Porque não recebe o primeiro parâmetro que aponta para a classe. Sem essa referência, não tem como fazer o acesso ou a modificação.

> [!question]- Por que Pessoa().criar_de_data_nascimento(...) falha com o construtor original?
> Porque o construtor obriga a passar nome e idade. E a idade não deveria ser informada, já que a intenção é calculá-la de forma dinâmica.

> [!question]- Qual é o problema de criar a fábrica como método comum, mesmo com valores padrão no construtor?
> São criadas duas instâncias de Pessoa: uma só para acessar o método e outra dentro dele. Apenas a segunda chega à variável p2.

> [!question]- O que aparece ao executar print(cls) dentro do método de classe de Pessoa?
> Aparece a classe Pessoa. Por isso, dentro do método, basta chamar cls no lugar do nome da classe.

> [!question]- Como se chama um método de classe ou um método estático?
> Diretamente pelo nome da classe, seguido de ponto e do nome do método, sem precisar instanciar. Exemplo: Pessoa.e_maior_de_idade(18).

> [!question]- Como decidir entre método de classe e método estático?
> Use método de classe quando é preciso ter acesso ao contexto da classe. Use método estático quando não é preciso ter contexto nem da classe, nem da instância do objeto.

## Conteúdo

### Métodos de classe e métodos estáticos

Esta aula apresenta os **métodos de classe** e os **métodos estáticos** em Python: o que são, quais são as diferenças entre eles e, mais importante, quando utilizar cada um. O único pré-requisito é o conhecimento básico em Python.

### O que é um método de classe

> [!definicao] Método de classe
> Método ligado à classe, e não ao objeto. Ele tem acesso ao estado da classe, pois recebe um parâmetro que aponta para a classe, e não para a instância do objeto.

Para entender esse parâmetro, vale lembrar como os métodos foram declarados até agora. Eles recebem um primeiro argumento que, por convenção, se chama `self` e aponta para a instância da classe, ou seja, para o objeto.

O **método de classe** segue a mesma ideia: também recebe um primeiro argumento. A diferença é que esse argumento, em vez de apontar para a instância, aponta diretamente para a classe. Por isso, em vez de `self`, a convenção é chamá-lo de `cls`.

### O que é um método estático

> [!definicao] Método estático
> Método que não recebe um primeiro argumento explícito. Também é vinculado à classe, e não ao objeto, mas não pode acessar nem modificar o estado da classe. Ele está presente em uma classe porque faz sentido que esteja ali.

Ao contrário do método de instância e do método de classe, o **método estático** não recebe um argumento que sirva de referência explícita. Ele pode não receber nenhum argumento ou receber vários, mas esses argumentos são apenas valores: nenhum deles é uma referência para a classe ou para o objeto em si.

### Diferenças entre os dois

| Aspecto | Método de classe | Método estático |
|---|---|---|
| Primeiro parâmetro | Recebe um primeiro parâmetro que aponta para a classe (`cls`) | Não recebe esse parâmetro |
| Estado da classe | Pode acessar ou modificar | Não pode acessar nem modificar |
| Uso mais comum | Criar métodos de fábrica | Criar funções utilitárias |

A segunda diferença é consequência da primeira: o método estático não pode acessar nem modificar o estado da classe porque não tem a referência necessária para fazer esse acesso ou essa modificação.

### Quando utilizar cada um

Geralmente, o método de classe é utilizado para criar **métodos de fábrica**, que são métodos que retornam instâncias daquela classe. Já o método estático costuma ser utilizado para criar **funções utilitárias**.

> [!exemplo] Os dois métodos na classe `Pessoa`
> **Método de fábrica (método de classe):** em uma classe `Pessoa`, o retorno do método de fábrica é uma nova instância da classe, ou seja, um objeto do tipo `Pessoa`.
>
> **Função utilitária (método estático):** dentro da mesma classe, pode-se criar uma função que valida se a pessoa é maior de idade. Ela recebe a idade a ser validada e verifica se essa idade corresponde ou não à maioridade.

### Na prática: a classe `Pessoa`

Para ver esses conceitos em código, o ponto de partida é a própria classe `Pessoa`, com dois atributos: `nome` e `idade`. Como de costume, eles são definidos por meio de um construtor:

```python
class Pessoa:
    def __init__(self, nome, idade):
        self.nome = nome
        self.idade = idade
```

### O ponto de partida: criar o objeto pelo construtor

Na classe `Pessoa`, o construtor recebe os dois atributos que queremos guardar, `nome` e `idade`:

```python
class Pessoa:
    def __init__(self, nome, idade):
        self.nome = nome
        self.idade = idade
```

Para usar a classe, criamos uma variável, passando o nome e a idade, e exibimos cada atributo:

```python
p = Pessoa(nome, idade)
print(p.nome)
print(p.idade)
```

Essa é a forma com que estamos acostumados, e ela funciona.

### Por que querer um método de fábrica

O construtor oferece uma única versão de criação: a que recebe nome e idade. Mas podemos querer outras versões, como criar o objeto a partir de uma data de nascimento, com a idade já calculada. É para isso que serve o **método de fábrica**.

### Primeira tentativa: um método comum

A primeira ideia é escrever um método que recebe ano, mês, dia e nome, calcula a idade subtraindo o ano de nascimento e retorna uma nova `Pessoa`:

```python
def criar_de_data_nascimento(self, ano, mes, dia, nome):
    idade = ...  # cálculo que subtrai o ano de nascimento
    return Pessoa(nome, idade)
```

Para chamá-lo, seria preciso instanciar `Pessoa` e, a partir dela, acessar o método, passando o ano, o mês, o dia e o nome da pessoa que queremos criar:

```python
p2 = Pessoa().criar_de_data_nascimento(ano, mes, dia, nome)
```

Só que, dessa forma, o código não funciona: o construtor obriga a passar nome e idade. E não queremos informar a idade, porque a intenção é que ela seja calculada de forma dinâmica.

#### Contornando com valores padrão

Uma saída é dar valores padrão aos parâmetros do construtor:

```python
def __init__(self, nome=None, idade=None):
    self.nome = nome
    self.idade = idade
```

Agora a chamada funciona. Ao exibir apenas a variável `p2`, o que aparece é o objeto `Pessoa`. Para ver os dados, é preciso exibir os atributos:

```python
print(p2.nome)
print(p2.idade)
```

#### O problema: duas instâncias em vez de uma

A solução funciona, mas tem um pequeno problema: ela cria duas instâncias de `Pessoa`, embora apenas uma chegue à variável `p2`.

```mermaid
flowchart LR
    A["Pessoa() cria a 1ª instância"] --> B["O método é acessado nessa instância"]
    B --> C["O método cria a 2ª instância"]
    C --> D["p2 recebe só a 2ª instância"]
```

Ou seja, primeiro criamos um objeto, depois acessamos o método desse objeto e, dentro dele, criamos um novo objeto.

### A solução: transformar em método de classe

Quando queremos esse comportamento de fábrica, precisamos transformar o método em um **método de classe**. Para isso, usamos o decorador `@classmethod`.

> [!definicao] `@classmethod`
> Decorador que transforma um método em método de classe.

> [!atenção] `cls` no lugar de `self`
> Em um método de classe, a convenção não é utilizar `self`, e sim `cls`.

Para entender o que é o `cls`, que se refere à classe, vamos trocar a implementação por enquanto e apenas exibir o valor dessa variável:

```python
@classmethod
def criar_de_data_nascimento(cls, ano, mes, dia, nome):
    print(cls)
```

A forma de chamar também muda. Como agora se trata de um método de classe, não é mais necessário instanciar: apagamos a instanciação e chamamos o método diretamente pelo nome da classe.

```python
Pessoa.criar_de_data_nascimento(ano, mes, dia, nome)
```

### Chamando o método de classe pela própria classe

Como se trata de um método de classe, a instanciação deixa de ser necessária: chama-se diretamente o nome da classe, seguido de ponto e do nome do método de classe.

Para ver o que o Python entrega ao método nessa chamada, a implementação foi trocada por um `print` do valor recebido em `cls`, e a exibição do resultado ficou comentada, já que o objetivo era apenas invocar o método. Ao executar, o `print` de dentro do método mostra a classe `Pessoa`.

Isso explica por que não é preciso repetir o nome `Pessoa` dentro do método: **`cls`** já é a referência para a classe. Basta chamar `cls` no lugar do nome dela.

Feito esse ajuste, a exibição da idade volta a funcionar, agora da maneira correta. No exemplo anterior, era preciso criar uma instância à toa só para chegar ao método; agora, a chamada é feita direto na classe.

### Método estático

A declaração de um **método estático** é muito parecida com a de um método de classe: também se usa um decorador, que neste caso é o `@staticmethod`. Ele anota, ou seja, decora a função que será estática.

O exemplo é um método que verifica se alguém é maior de idade. Ele recebe a idade a ser verificada e aplica a regra: para ser maior de idade, a pessoa precisa ter mais de 17 anos, ou seja, no mínimo 18. Por isso, a condição é idade maior ou igual a 18:

```python
@staticmethod
def e_maior_de_idade(idade):
    return idade >= 18
```

> [!atenção] O sinal de maior ou igual no editor
> No editor usado na aula, os caracteres aparecem juntos porque a ligação de fontes está habilitada, e a fonte faz essa união automaticamente. O que se escreve é `>=`, o sinal de maior ou igual.

#### Como utilizar

A forma de utilizar o método estático também é muito parecida com a do método de classe: chama-se a classe e, em seguida, o método, passando a idade como argumento.

```python
print(Pessoa.e_maior_de_idade(18))
print(Pessoa.e_maior_de_idade(28))
```

Nesses dois casos, a pessoa é maior de idade. Trocando um dos valores para que só o primeiro atenda à condição, a execução confirma a regra: o primeiro é maior de idade e o segundo não é.

### Quando usar cada um

Esse é um exemplo real de como os métodos de classe e os métodos estáticos são utilizados no dia a dia. A decisão entre eles é simples e depende do contexto de que o método precisa:

- **Método de classe**: quando é preciso ter acesso ao contexto da classe.
- **Método estático**: quando não é preciso ter contexto nem da classe, nem da instância do objeto.

```mermaid
flowchart LR
    A["De qual contexto o método precisa?"] --> B["Contexto da classe"]
    A --> C["Nem da classe, nem da instância"]
    B --> D["Método de classe"]
    C --> E["Método estático"]
```

Com isso, fecha-se o assunto sobre os tipos de métodos, tanto de classe quanto estáticos. O código desenvolvido está disponível no GitHub da aula: basta acessar, baixar o arquivo e experimentar localmente.
