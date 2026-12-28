---
titulo: "Encapsulamento em Python: recursos públicos e privados por convenção"
tags: [python, programacao-orientada-a-objetos, encapsulamento, conceitos, fundamentos, caso-pratico]
data: 2026-12-27
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 13
conceitos: [Encapsulamento, Nível de acesso, Atributo público, Atributo privado, Métodos públicos e privados, Convenção do underline, Acesso protegido (protected), Acesso ao atributo privado por método público]
---

# Encapsulamento em Python: recursos públicos e privados por convenção

> [!resumo] Do que se trata
> A aula ensina como definir o nível de acesso a atributos e métodos de uma classe, comparando as palavras reservadas de Java e C++ com a convenção de nomes do Python, em que o underline inicial indica um recurso privado. Com a classe `Conta`, mostra na prática que o interpretador permite alterar `_saldo` diretamente, mas que o correto é usar métodos públicos como `depositar`, `sacar` e `mostrar_saldo`. Também apresenta o número da agência como exemplo de atributo público e conclui que o encapsulamento em Python depende de os programadores respeitarem a convenção.

## Para lembrar

- **Em Python, um nome iniciado por underline (`_nome`) indica recurso privado; o nome sem underline (`nome`) indica recurso público.**
- **Em Java e C++ palavras reservadas definem o nível de acesso, e `protected` é o intermediário que permite o acesso pelas classes filhas.**
- **O interpretador Python não bloqueia a leitura nem a alteração de um atributo privado fora da classe: cabe ao programador respeitar o acordo.**
- **Alterar `_saldo` diretamente funciona, mas dribla o encapsulamento; o correto é chamar um método público, como `conta.depositar(100)`.**
- **Um método para mostrar o saldo dá lugar a verificações extras, como conferir se quem solicita tem acesso para ver aquela conta.**

## O que esta nota responde

- Como eu indico que um atributo ou método é privado em Python?
- O que acontece se eu acessar ou alterar um atributo com underline fora da classe?
- Qual é a forma correta de ler ou alterar o saldo de uma conta se o atributo `_saldo` é privado?

## Conceitos

**Encapsulamento** · **Nível de acesso** · **Atributo público** · **Atributo privado** · **Métodos públicos e privados** · **Convenção do underline** · **Acesso protegido (protected)** · **Acesso ao atributo privado por método público**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Público e privado: conceito e convenção | ▪▪ |
| Convenção do underline e classe Conta | ▪▪ |
| Acesso correto por métodos e convenção | ▪▪ |
| Próxima aula: propriedades dos objetos | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Público** | Pode ser acessado de fora da classe, tanto para ler quanto para alterar. |
| **Privado** | Só pode ser acessado pela classe, isto é, pelos métodos que estão dentro dela. Não deveria ser lido nem alterado diretamente, acessando o atributo em si. |
| **Protegido (protected)** | Em linguagens como Java e C++, comporta-se de forma intermediária entre o público e o privado: permite que as variáveis sejam acessadas pelas classes filhas. |
| **Convenção** | É um acordo entre os programadores, a forma de avisar a um colega que o atributo não é para ser alterado fora da classe. |
| **Recurso privado em Python** | Todos os recursos são públicos, a menos que o nome inicie com um underline (_). Mesmo nesse caso, o recurso continua sendo público na prática: apenas está convencionado que ele é privado. |
| **Método público** | Pode ser chamado externamente, escrevendo o objeto, o ponto e o nome do método. |
| **Método privado** | Não deveria ser chamado fora da classe, ou seja, não se deve fazer uso dele a partir do objeto. |

## Pegadinhas

- O underline em Python não bloqueia o acesso: é só convenção, e o interpretador deixa ler e alterar _saldo fora da classe.
- Funcionar não significa estar certo: conta._saldo += 100 roda e altera o saldo, mas dribla o encapsulamento; o correto é conta.depositar(100).
- Em Java e C++ quem garante a proteção é o compilador; em Python é o programador, seguindo a convenção.
- Protegido não é o mesmo que privado: o protected permite o acesso pelas classes filhas.
- Python não tem palavras reservadas para o nível de acesso, como Java e C++; quem indica se o recurso é público ou privado é o próprio nome.
- Atributo privado não significa valor impossível de consultar: o saldo pode ser visto de fora pelo método público mostrar_saldo, e não por conta._saldo.

## Teste-se

> [!question]- Como se indica em Python que um atributo ou método é privado?
> Começando o nome com um underline, como em _nome ou _depositar. Sem o underline, o recurso é público.

> [!question]- O que acontece ao executar print(conta._saldo) fora da classe?
> O código funciona e mostra o valor, pois o interpretador não controla o acesso. Ainda assim, é errado, porque contraria a convenção.

> [!question]- Quem garante a proteção de um recurso privado em Java e C++, e quem garante em Python?
> Em Java e C++, o compilador, e a IDE já aponta o erro. Em Python, o programador, ao seguir a convenção.

> [!question]- Qual é o jeito correto de consultar o saldo de fora da classe Conta?
> Chamar um método público que retorne o valor, como conta.mostrar_saldo(), em vez de acessar _saldo diretamente.

> [!question]- Que vantagem há em usar um método para mostrar o saldo?
> O método dá um lugar para outras verificações. Por exemplo, conferir se quem pede a exibição tem acesso para ver o saldo daquela conta.

> [!question]- Por que numero_agencia pode ser acessado diretamente e _saldo não deve?
> Porque numero_agencia é um atributo público, sem underline. Já _saldo é privado e só deve ser acessado no escopo da própria classe.

## Conteúdo

### Recursos públicos e privados

Este assunto dá continuidade ao encapsulamento: trata de como definir o **nível de acesso** aos atributos e métodos de uma classe, ou seja, de onde eles podem ser acessados.

### Como outras linguagens definem o acesso

Em linguagens tipadas, como Java e C++, existem **palavras reservadas** que ditam o nível de acesso aos atributos e métodos da classe. Com elas, define-se se uma variável pode ser acessada de maneira pública ou privada.

Essas linguagens têm ainda o conceito de **protegido** (`protected`), que se comporta de forma intermediária entre o público e o privado: ele permite que as variáveis sejam acessadas pelas classes filhas.

### Como o Python trata o acesso

O Python não tem essas palavras reservadas. Nele não declaramos os tipos, porque a linguagem é dinamicamente tipada, e o nível de acesso é tratado por **convenção**: o próprio nome do recurso indica se ele é público ou privado.

A convenção é um acordo entre os programadores. É a forma de avisar a um colega: "este atributo não é para ser alterado fora da classe, porque não faz sentido; quero restringir o acesso a ele justamente a esta classe".

A regra de nomes é a seguinte:

- **atributo privado**: o nome começa com um underline, como em `_nome`;
- **atributo público**: escreve-se simplesmente o nome, como em `nome`.

### O que é público e o que é privado

> [!definicao] Público e privado
> **Público**: pode ser acessado de fora da classe, tanto para ler quanto para alterar.
> **Privado**: só pode ser acessado pela classe, isto é, pelos métodos que estão dentro dela. Não deveria ser lido nem alterado diretamente, acessando o atributo em si.

#### Atributos públicos

Considere uma classe pessoa com os atributos nome e data de nascimento. Ao instanciar um objeto dessa classe, é possível usar `objeto.nome` para ler o valor. Também é possível fazer uma atribuição a `objeto.nome` e alterar o nome no meio do programa. As duas operações funcionam.

#### Atributos privados

> [!exemplo] A classe pessoa com atributos privados
> No mesmo exemplo, a classe pessoa teria os atributos `_nome` e `_data_nascimento`.
> Depois de instanciar um objeto do tipo pessoa, o programador que está codificando vê o que existe dentro dele e encontra esses dois atributos, ambos começando com underline.
> Se acessar `_nome`, ele consegue ler o valor da variável e ver o resultado na tela. Com uma atribuição, também consegue alterar esse valor.

O acesso funciona, portanto, mas contraria a convenção, segundo a qual o programador não deve fazer isso.

> [!atenção] O interpretador não impede o acesso
> Em Python, o underline é apenas uma convenção. O interpretador não bloqueia a leitura nem a alteração de um atributo privado fora da classe: cabe ao programador respeitar o acordo.

### O mesmo conceito aplicado aos métodos

Com métodos, a ideia não é ler um valor, e sim usar o método. Ainda assim, o conceito é o mesmo:

- **método público**: pode ser chamado externamente, escrevendo o objeto, o ponto e o nome do método;
- **método privado**: não deveria ser chamado fora da classe, ou seja, não se deve fazer uso dele dessa forma, a partir do objeto.

### Comparação entre público e privado

| Aspecto | Público | Privado |
|---|---|---|
| Nome em Python | Só o nome, como `nome` | Começa com underline, como `_nome` |
| De onde deve ser acessado | Também de fora da classe | Só de dentro da classe |
| Atributo | Pode ser lido e alterado externamente | Não deveria ser lido nem alterado diretamente |
| Método | Pode ser chamado externamente | Não deveria ser chamado fora da classe |

Em linguagens como Java e C++, o próprio compilador garante essa proteção, e a IDE já aponta um erro quando se tenta acessar algo privado fora da classe.

### Público e privado em Python: uma convenção

Python é dinamicamente tipado e, nele, tudo é público. Por isso, a proteção é feita por **convenção**: fica a cargo do programador não utilizar o que foi marcado como privado.

> [!definicao] Recurso privado em Python
> Todos os recursos são públicos, a menos que o nome inicie com um underline (`_`). Mesmo nesse caso, o recurso continua sendo público na prática: apenas está convencionado que ele é privado.

Ou seja, o interpretador Python não garante a proteção do recurso. Mas, como a convenção é amplamente adotada na comunidade, uma variável ou um método com nome iniciado por underline traz um recado claro:

- se for uma variável, não devemos manipular o seu valor diretamente;
- se for um método, não devemos invocá-lo fora do escopo da classe.

| Aspecto | Java e C++ | Python |
|---|---|---|
| Quem garante a proteção | O compilador | O programador, seguindo a convenção |
| Acesso a um recurso privado fora da classe | A IDE já aponta erro | Funciona, mas não deveria ser feito |

### Exemplo: a classe `Conta`

A classe `Conta` é a representação, em código Python, do diagrama de classe. Ela tem:

- o inicializador (construtor), que define o atributo `_saldo` e atribui a ele o valor de `saldo` recebido. O atributo é privado, porque começa com underline;
- o método `depositar`, público;
- o método `sacar`, também público.

Para tornar o método `depositar` privado, bastaria colocar um underline no início do nome (`_depositar`). Assim, ficaria convencionado que ele não poderia ser chamado externamente.

### Criando a classe na prática

Dentro da pasta `encapsulamento`, cria-se um arquivo também chamado `encapsulamento`, com a estrutura inicial da classe. Por enquanto, os métodos ficam sem implementação:

```python
class Conta:
    def __init__(self, saldo):
        self._saldo = saldo

    def depositar(self, valor):
        pass

    def sacar(self, valor):
        pass
```

Ao executar, o código é interpretado com sucesso, mas nenhum resultado aparece, porque até aqui a classe só foi definida.

O próximo passo é instanciar a classe, criando uma conta que começa com 100 reais de saldo:

```python
conta = Conta(100)
```

Executando novamente, tudo continua funcionando.

### O que acontece ao acessar o atributo privado

Para exibir o valor do saldo, seria possível acessar `_saldo` diretamente:

```python
print(conta._saldo)
```

Esse código funciona, pois não há nenhum tipo de proteção: o interpretador não controla o acesso. Ainda assim, acessar a variável dessa forma é errado. Ao definir o saldo com underline, o programador disse explicitamente que esse acesso não deveria ser feito.

Pior ainda é alterar o valor por fora da classe:

```python
conta._saldo += 100
print(conta._saldo)
```

Isso também funciona: é como fazer um depósito de 100 reais, e a conta passa a ter 200 reais.

> [!atenção] Funcionar não significa estar certo
> O Python permite manipular `_saldo` diretamente, mas quem faz isso está driblando o encapsulamento.

### A forma correta: usar o método público

Em vez de alterar o atributo diretamente, o adequado é chamar o método `depositar` e passar o valor do depósito:

```python
conta.depositar(100)
```

Para que essa chamada tenha efeito sobre o saldo, falta implementar o método `depositar`, o que pode ser feito de uma maneira bem simples.

No método `depositar`, o saldo recebe ele mesmo mais o valor depositado. Já no método de saque, o saldo recebe ele mesmo menos o valor.

```python
def depositar(self, valor):
    self._saldo += valor

def sacar(self, valor):
    self._saldo -= valor
```

A implementação aqui é propositalmente simples: vamos supor que o código desses métodos garante todas as regras de depósito e de saque. O que importa é a forma de acesso, e esta é a maneira correta: por ser uma variável privada, o saldo só deve ser acessado no escopo da própria classe.

### Um atributo público: o número da agência

Nem tudo na classe precisa ser privado. O número da agência, por exemplo, pode ser público. Para isso, ele entra no construtor, antes do saldo, e é guardado em um atributo sem underline:

```python
def __init__(self, numero_agencia, saldo):
    self.numero_agencia = numero_agencia
    self._saldo = saldo
```

Ao criar a conta, passamos o número da agência, neste caso a agência 001. Depois, podemos exibi-lo diretamente de fora da classe:

```python
print(conta.numero_agencia)
```

Esse acesso é perfeitamente possível e funciona, porque o atributo é público. Já o acesso direto ao saldo, que é privado, a gente não faz.

### Como acessar um atributo privado do jeito correto

E quando é preciso consultar uma variável privada? O jeito correto é ter um método para isso. Se queremos ver o saldo, criamos na classe um método `mostrar_saldo`, que retorna esse valor:

```python
def mostrar_saldo(self):
    return self._saldo
```

Agora podemos mostrar a agência pelo atributo público e pedir o saldo à conta invocando o método:

```python
print(conta.numero_agencia)
print(conta.mostrar_saldo())
```

Tudo continua funcionando, e o saldo é exibido corretamente.

> [!exemplo] Por que usar um método só para mostrar o saldo?
> Imagine que, para mostrar o saldo, o sistema também tenha que verificar mais coisas.
> Ele precisa conferir, por exemplo, se a pessoa que está solicitando a exibição tem acesso para ver o saldo da conta bancária em questão, identificada pela agência e, possivelmente, também pelo número da conta.
> Com o método, essa verificação tem um lugar para ficar.

### Encapsulamento em Python é uma convenção

Com pouco código, é possível trazer o **encapsulamento** para o Python, porque ele é um conceito da orientação a objetos.

O interpretador não faz essa validação explicitamente. Ainda assim, se os programadores da equipe respeitarem a convenção de usar underline nos atributos privados, você consegue representar o conceito e ter a mesma proteção de dados no seu sistema.

Em outras linguagens, isso é diferente:

| | Python | Outras linguagens |
|---|---|---|
| **Quem garante o acesso privado** | A convenção do underline, seguida pela equipe | O próprio processo de compilação |
| **Acesso a variável ou método privado fora do escopo da classe** | O interpretador não impede | A compilação acusa o problema e o código nem chega a funcionar |

> [!atenção] Mais liberdade, mais responsabilidade
> O Python dá liberdade, e com ela vem mais responsabilidade: é preciso seguir a convenção e impor o seu uso no time.

### O que foi visto na aula

- O que são, em mais detalhes, os atributos públicos e os atributos privados.
- Como utilizá-los na linguagem Python.
- Por que o Python não garante essa proteção no interpretador, ao contrário de outras linguagens, que a verificam na compilação.

A próxima aula trata da etapa 3: propriedades dentro dos objetos.

A etapa 3, assunto da próxima aula, trata das **propriedades** dentro dos objetos em Python.
