---
titulo: "Properties em Python: getter, setter, deleter e propriedades computadas"
tags: [python, programacao-orientada-a-objetos, encapsulamento, conceitos, estudo]
data: 2026-12-27
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 22
conceitos: [Property (atributo gerenciado), Decorador `@property`, Setter, Deleter, Variável privada com underline, Atributo somente leitura (read-only), Propriedade computada, API pública da classe]
---

# Properties em Python: getter, setter, deleter e propriedades computadas

> [!resumo] Do que se trata
> A aula mostra como criar atributos gerenciados em classes Python com o decorador `@property`, controlando a leitura, a atribuição e a deleção de um valor guardado em uma variável privada. Com a classe `Foo`, explica por que uma propriedade sem setter é somente leitura, como o setter pode somar o valor novo ao atual e para que serve o deleter. Com a classe `Pessoa`, apresenta as propriedades computadas, calculando a idade a partir do ano de nascimento, e compara as propriedades com métodos como `getNome` e `getIdade`, incluindo quando a propriedade não faz sentido.

## Para lembrar

- **Properties são atributos gerenciados que permitem mudar a implementação interna de uma classe sem alterar a sua API pública.**
- **Uma propriedade definida só com `@property`, sem setter, é read-only: pode ser lida, mas não modificada.**
- **O setter usa o mesmo nome da propriedade e recebe `self` (a instância) e `value` (o valor passado depois do sinal de igual).**
- **O `del` em uma propriedade executa o que o deleter definir: na classe `Foo`, ele coloca -1 em `_x` em vez de excluir a variável.**
- **É mais barato calcular a idade a partir do ano de nascimento quando ela for necessária do que guardá-la no banco como um atributo a mais.**

## O que esta nota responde

- Como eu crio uma propriedade com getter, setter e deleter em Python?
- Por que não consigo modificar uma propriedade que só tem `@property`?
- Quando vale a pena calcular um valor com property em vez de guardar em um atributo, como a idade de uma pessoa?

## Conceitos

**Property (atributo gerenciado)** · **Decorador `@property`** · **Setter** · **Deleter** · **Variável privada com underline** · **Atributo somente leitura (read-only)** · **Propriedade computada** · **API pública da classe**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Conceito de property e classe Foo | ▪▪ |
| Método versus property, leitura e setter | ▪▪ |
| Setter que soma e deleter | ▪▪ |
| Propriedade computada: idade em Pessoa | ▪▪ |
| Quando usar propriedade, get ou atributo | ▪▪ |
| Atributos públicos e fim do encapsulamento | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Property (propriedade)** | Recurso do Python para criar atributos gerenciados em suas classes, também conhecidos como propriedades, atributos computados ou variáveis computadas. |
| **Propriedade** | É um atributo gerenciado: um método transformado em propriedade, que executa um código para formar o valor, mas é acessado com a sintaxe de atributo. |
| **Propriedade computada** | Propriedade cujo valor é calculado, juntando as variáveis que o objeto já possui, em vez de ser guardado em um atributo próprio. |
| **Decorador** | Basicamente, é uma função que executa antes da sua função e a envolve. |
| **Atributo read-only** | Atributo que pode ser lido, mas não modificado. |
| **Setter** | O responsável pela modificação da propriedade; recebe a instância (self) e o valor passado depois do sinal de igual (value). |
| **Deleter** | O método que diz o que acontece quando a propriedade é deletada. Recebe apenas a instância do objeto. |

## Pegadinhas

- Sem `@property`, `print(foo.x)` exibe a referência para o método, e não o valor guardado; com `@property`, exibe o valor.
- `_x` é a variável privada que guarda o valor de fato; `x`, sem underline, é a propriedade computada pela qual o valor é acessado de fora.
- No setter, retornar `self._x + value` não altera nada; é preciso guardar a soma com `self._x = self._x + value`.
- No exemplo da classe `Foo`, `foo.x = 10` não substitui o valor antigo: soma ao que já estava guardado, e 10 vira 20.
- No exemplo da classe `Foo`, `del foo.x` não exclui a variável `_x`: o deleter coloca `-1` nela.
- `@property` sozinho só permite ler: atribuir sem setter dá erro, e deletar sem deleter também dá erro.

## Teste-se

> [!question]- Quando usar atributos gerenciados?
> Quando for preciso modificar a implementação interna de uma classe sem alterar a sua API pública.

> [!question]- O que acontece ao fazer `foo.x = 10` se a propriedade `x` não tem setter?
> Ocorre um erro: não é possível definir o atributo `x`. A propriedade funciona como um atributo read-only.

> [!question]- Por que o setter com `return self._x + value` não funciona?
> Porque ele calcula e retorna a soma, mas não a guarda em lugar nenhum. É o próprio `self._x` que precisa receber o resultado.

> [!question]- Na classe `Foo` com setter que soma e deleter que atribui -1, o que é exibido após `Foo(10)`, `foo.x = 10` e `del foo.x`?
> São exibidos 10, depois 20 e, por fim, -1.

> [!question]- Por que calcular a idade em vez de armazená-la?
> Porque guardá-la deixaria no banco um atributo a mais, de forma desnecessária, já que ele só é usado em pontos específicos. É mais barato calcular a idade a partir do ano de nascimento quando se vai trabalhar com o objeto.

> [!question]- Quando preferir um atributo comum a uma propriedade?
> Quando não há nenhuma regra de negócio amarrada ao atributo e o valor pode ser alterado diretamente, como o `nome` na classe `Pessoa`.

## Conteúdo

### Properties em Python

As **properties** permitem criar, dentro das classes, atributos cujo valor é computado, em vez de simplesmente armazenado. Elas correspondem à etapa 3 do conteúdo.

> [!definicao] Property (propriedade)
> Recurso do Python para criar **atributos gerenciados** em suas classes, também conhecidos como propriedades, atributos computados ou variáveis computadas.

Use atributos gerenciados quando precisar modificar a implementação interna de uma classe sem alterar a sua API pública.

> [!exemplo] De primeiro nome para nome completo
> Uma classe tem uma variável que armazena o valor `nome`. Agora, esse `nome` precisa trazer o nome completo (*full name*), e não só o primeiro nome.
>
> Com uma propriedade, o primeiro nome é juntado automaticamente com o último. A API de acesso não precisa mudar, porque o front-end continua recebendo o atributo `nome`. O que muda é só o valor.

### O decorador `@property`

Em Python, a propriedade é criada com `property`, usado como **decorador** de uma função. Basicamente, o decorador é uma função que executa antes da sua função e a envolve. Os decoradores serão vistos com mais detalhe adiante.

A sintaxe é um arroba seguido do nome do decorador, como em `@property`. Só com isso, o atributo `x` já fica disponível na classe.

Além da leitura, também é possível definir o que acontece em outras duas operações sobre o atributo gerenciado:

- o processo de **atribuição** de um valor;
- o processo de **deleção** do atributo.

### Exemplo: a propriedade `x`

A classe `Foo` reúne os três comportamentos, leitura, atribuição e deleção:

```python
class Foo:
    def __init__(self, x):
        self._x = x

    @property
    def x(self):
        return self._x or 0

    @x.setter
    def x(self, value):
        _x = self._x or 0
        _value = value or 0
        self._x = _x + _value

    @x.deleter
    def x(self):
        self._x = -1
```

O construtor define `_x`, com underline: é a variável privada, que guarda o valor de fato. Já o `x`, sem underline, não é um atributo criado no construtor. Ele foi definido à parte, como propriedade computada, e é por ele que o valor é acessado de fora, com `foo.x`.

#### Leitura

Ao ler `foo.x`, a propriedade verifica se existe um valor em `_x`. Se existir, retorna esse valor; se não existir, retorna `0`.

#### Atribuição

A atribuição não substitui o valor antigo: ela **soma** o valor novo ao que já estava guardado. O processo é este:

- pega o valor de `_x`, se existir; se não, usa `0`;
- pega o valor que se quer atribuir à propriedade; se ele for `None`, também usa `0`;
- soma os dois e guarda o resultado na variável privada `_x`.

Por isso, no próximo acesso a `foo.x`, o valor lido já é o resultado da soma.

#### Deleção

O `del` é bem simples: em vez de excluir a variável `_x`, ele coloca o valor `-1` nela.

### Usando a propriedade

O código abaixo instancia um objeto do tipo `Foo` com o valor 10 e passa pelas três operações:

```python
foo = Foo(10)
print(foo.x)
foo.x = 10
print(foo.x)
del foo.x
print(foo.x)
```

| Operação | O que acontece com `_x` | Valor exibido por `print(foo.x)` |
|---|---|---|
| `foo = Foo(10)` | recebe o valor inicial 10 | `10` |
| `foo.x = 10` | soma o valor atual ao enviado: 10 + 10 | `20` |
| `del foo.x` | recebe o valor -1, sem ser excluída | `-1` |

O segundo `print` mostra `20` porque 10 era o valor de `_x` e o valor enviado também era 10. A soma foi guardada na atribuição e aparece na leitura seguinte.

Para ver na prática como usar as propriedades, montamos um exemplo em um segundo arquivo, dedicado só a esse assunto.

### A classe de partida

O exemplo usa uma classe chamada `Foo`, com um construtor que define uma variável privada, `_x`. O construtor recebe um valor, também chamado de `x`. Se nenhum valor for passado, ele pode ser `None`.

```python
class Foo:
    def __init__(self, x=None):
        self._x = x
```

### Por que um método comum não basta

O próximo passo é definir algo chamado `x`, que retorna `self._x`. Surge então uma dúvida: o exemplo usa um `property` logo acima da definição, mas não seria suficiente escrever apenas o método?

```python
class Foo:
    def __init__(self, x=None):
        self._x = x

    def x(self):
        return self._x


foo = Foo(10)
print(foo.x)
```

Não é suficiente. Aqui, `x` é um método e, por isso, `print(foo.x)` exibe a referência para esse método, e não o valor guardado.

### O que o `property` faz

O `property` resolve exatamente esse problema: ele pega um método e o transforma em uma **propriedade**.

```python
class Foo:
    def __init__(self, x=None):
        self._x = x

    @property
    def x(self):
        return self._x


foo = Foo(10)
print(foo.x)
```

Agora o código funciona e retorna `10`.

> [!definicao] Propriedade
> É um atributo gerenciado: um método transformado em propriedade, que executa um código para formar o valor, mas é acessado com a sintaxe de atributo.

Essa é a principal diferença: não queremos um método. Queremos que um código seja executado para formar o valor, sem perder a sintaxe de atributo no acesso.

É por isso que dizemos que esse valor é **computado**: pode haver uma ação para montá-lo. Ele não é um valor bruto, como um inteiro, uma string ou um dicionário, e pode inclusive retornar um outro objeto.

> [!exemplo] O que pode acontecer dentro de uma propriedade
> Dentro do método, é possível:
> - fazer uma conexão com um banco de dados e recuperar o valor;
> - acessar uma API externa, recuperar o valor, fazer alguma comparação e só depois retorná-lo.

### Propriedade sem setter: atributo somente leitura

Continuando o código, vamos tentar alterar o valor de `x` para `10` e exibi-lo novamente:

```python
foo.x = 10
print(foo.x)
```

Ao executar, ocorre um erro: não é possível definir o atributo `x`. Podemos dizer, portanto, que essa é uma forma de ter um atributo **read-only**, ou seja, que pode ser lido, mas não modificado.

### Permitindo a modificação com o setter

Para que seja possível modificar `x`, é preciso definir o **setter** dessa propriedade, que é o responsável pela modificação. Ele pode usar o mesmo nome da propriedade, `x`, e recebe também um parâmetro, `value`. A assinatura fica `def x(self, value)`.

O setter recebe, portanto, dois valores. Na atribuição `foo.x = 10`, eles são:

| Parâmetro | O que é | No exemplo |
|---|---|---|
| Primeiro (`self`) | O objeto, isto é, a instância | `foo` |
| Segundo (`value`) | O valor passado depois do sinal de igual | `10` |

### O setter que soma ao valor atual

O que se quer com este setter é somar o valor atual, guardado em `self._x`, ao novo valor recebido em `value`. A primeira tentativa é retornar essa soma:

```python
@x.setter
def x(self, value):
    return self._x + value
```

Ao executar, porém, o resultado continua sendo 10: a soma não teve efeito. O setter calculou o valor e o retornou, mas não o guardou em lugar nenhum.

Essa não é a sintaxe correta, porque a propriedade não é usada como um método, e sim como se fosse um **atributo**. Quem usa o setter simplesmente atribui um valor a `x`. Por isso, para funcionar, é o próprio `self._x` que precisa receber a soma:

```python
@x.setter
def x(self, value):
    self._x = self._x + value
```

Agora, ao executar, o valor exibido é 20.

### O erro comum de quem começa com propriedades

Confundir propriedade com método é natural para quem está iniciando em Python, porque a sintaxe de definição é igualzinha à de um método. A confusão costuma aparecer de duas formas:

- no setter, tentar somar os dois valores e retornar o resultado, pensando que isso já altera o atributo;
- na classe, esquecer a anotação da propriedade e usá-la só como método.

> [!atenção] O que cada operação exige
> - Para **retornar** o valor, é obrigatório ter o `@property` anotado.
> - Para **alterar** o valor, ou seja, fazer uma atribuição à propriedade, é preciso definir o setter para ela.

### Deletando uma propriedade

O último exemplo é usar `del` na propriedade, depois de exibir o valor dela:

```python
print(foo.x)
del foo.x
```

O valor 20 é exibido corretamente, mas em seguida ocorre um erro muito parecido com o da atribuição sem setter: não é possível deletar o atributo `x`. O motivo é equivalente. Antes faltava definir o setter; agora falta definir o **deleter**, o método que diz o que acontece quando a propriedade é deletada. Ele recebe apenas a instância do objeto.

Se a intenção fosse simplesmente deletar, bastaria repetir o comando dentro do deleter, agora sobre `self._x`:

```python
@x.deleter
def x(self):
    del self._x
```

Não é isso que se quer aqui, no entanto. O objetivo do exemplo é atribuir `-1`:

```python
@x.deleter
def x(self):
    self._x = -1
```

Agora, ao acessar novamente `foo.x` depois do `del`, o valor exibido é `-1`.

### Para que usar o deleter

O deleter é importante em casos específicos, quando não se quer tirar o atributo da memória. Fazer `del self._x` poderia desencadear um comportamento ruim no código.

> [!exemplo] Zerar em vez de excluir
> Quando alguém excluir o `x`, o deleter pode deixar o atributo no lugar e apenas colocar nele o valor zero:
>
> ```python
> @x.deleter
> def x(self):
>     self._x = 0
> ```
>
> Assim o código continua funcionando: `x` passa a valer zero, e depois ainda é possível somar mais 10 a ele e seguir normalmente.

O valor recomeçou do 0 porque tinha sido excluído, e só depois recebeu o 10. Para deixar essa sequência mais clara, vale colocar um `print` inicial: ele mostra que o valor era 10 no começo e que, em seguida, foram somados mais 10. É dessa forma que trabalhamos com a propriedade.

### Propriedades computadas: o exemplo da classe `Pessoa`

O terceiro exemplo mostra um uso muito comum das propriedades: calcular um valor a partir de dados que o objeto já tem.

A classe `Pessoa` recebe duas informações: o nome e o ano de nascimento. A partir delas, a primeira propriedade a definir é a de leitura do nome, que apenas retorna o valor guardado.

Também seria possível definir uma `property` para ler o ano de nascimento, e isso até faz sentido. Mais interessante, porém, é criar uma propriedade que informe quantos anos a pessoa tem: `idade`. É para esse tipo de situação que a `property` brilha.

> [!definicao] Propriedade computada
> Propriedade cujo valor é calculado, juntando as variáveis que o objeto já possui, em vez de ser guardado em um atributo próprio.

### Por que não criar um atributo `idade`

A classe já armazena o ano de nascimento. Por isso, não é preciso definir um atributo público `idade` e cuidar dele separadamente: basta pegar o ano atual e subtrair o ano de nascimento.

O exemplo guarda só o ano de nascimento para facilitar, mas o atributo armazenado poderia ser a data de nascimento completa. A ideia seria a mesma: a partir do dado armazenado, descobrir a idade da pessoa.

Também para não deixar o código mais complexo, o ano atual fica em uma variável, supondo que ela seria atualizada automaticamente para 2023 no ano seguinte.

```python
class Pessoa:
    def __init__(self, nome, ano_nascimento):
        self._nome = nome
        self._ano_nascimento = ano_nascimento

    @property
    def nome(self):
        return self._nome

    @property
    def idade(self):
        _ano_atual = 2022
        return _ano_atual - self._ano_nascimento
```

### Usando a classe

Para verificar o funcionamento, instanciamos `Pessoa` informando o nome e o ano de nascimento. Depois, exibimos o nome e a idade, separados por uma tabulação:

```python
print(f"Nome: {pessoa.nome} \tIdade: {pessoa.idade}")
```

A `idade` é acessada da mesma forma que o `nome`, embora não tenha sido informada na criação do objeto: ela é calculada pela propriedade. Com o exemplo fechado, basta salvar o arquivo e executar.

### Onde isso aparece em aplicações maiores

Mais para frente, conforme as aplicações crescem, fica mais claro o papel do encapsulamento. Dados como o nome ficam encapsulados no modelo, e é isso mesmo que se quer: encapsular, passar o objeto para frente e salvá-lo no banco de dados, sem ficar chamando `pessoa.nome` a todo momento.

Geralmente, o caminho de volta é uma consulta: uma classe funciona como invólucro e traz os dados do banco. Nela, já é possível:

- trazer os dados no formato em que serão exibidos;
- fazer algumas pré-validações.

Nesse cenário, o uso mais comum das propriedades computadas é justamente o do exemplo: há um atributo armazenado, como a data de nascimento, e dele se obtém outra informação, como a idade.

Ao executar o exemplo, que exibe `pessoa.nome` e `pessoa.idade`, aparece primeiro um erro: em um ponto do código o atributo foi escrito como `name`, quando o correto é `nome`. Corrigido o nome e executado de novo, o resultado é:

```text
Nome: Guilherme    Idade: 28
```

### Por que calcular a idade em vez de armazená-la

Esse cenário é muito comum. O ano de nascimento é importante para a regra de negócio e precisa ser salvo, mas em algum momento também é preciso retornar a idade do usuário.

Se a idade fosse um atributo, ao salvar o objeto ficaria guardado no banco um atributo a mais, de forma desnecessária, já que ele só é utilizado em pontos específicos. Por isso, é muito mais barato calcular a idade no momento em que se vai trabalhar com o objeto de pessoa.

### E os métodos `getNome` e `getIdade`?

Quem vem de outras linguagens pode se perguntar se não daria para criar métodos `get` para fazer o mesmo:

```python
def getNome(self):
    return self.nome

def getIdade(self):
    return 2022 - self.ano_nascimento
```

Para testar, basta duplicar a linha que exibe os dados e trocar as propriedades pelas chamadas `getNome()` e `getIdade()`. Ao executar, funciona, e o resultado é o mesmo.

Porém, esse código não tem muita cara de Python na orientação a objetos. Geralmente ele aparece quando a pessoa está migrando para Python e já está muito habituada com Java ou C++, por exemplo, em que esse estilo é muito comum.

### O jeito Python: propriedades

No Python, o comum é utilizar o conceito de **propriedades**. Elas não são uma palavra-chave (*keyword*) de encapsulamento: são um conceito que permite ter propriedades computadas e fazer retornos.

Elas também funcionam muito bem para retornar um atributo diretamente, sem nenhuma outra operação em conjunto: você consegue acessar o valor da variável do mesmo jeito.

### Quando a propriedade não faz sentido

No caso do `nome`, a propriedade apenas pega o valor e o retorna. Ela não protege o atributo de nada, e por isso não tem sentido ali.

Também não foi criado um *setter* para o `nome`. Proteger, aqui, quer dizer ter uma lógica especial para o atributo: se ela existisse, haveria um *setter*, e nele estaria escrita a lógica para modificar o nome.

Como esse cenário não existe, é muito mais simples, e muito mais "Python", como se costuma dizer, deixar o `nome` como um atributo comum e acessá-lo diretamente:

```python
pessoa.nome
```

Com os métodos `get` e a propriedade de `nome` apagados, o código continua funcionando ao ser executado.

A escolha depende do que o atributo precisa:

| Situação | O que usar | Exemplo da aula |
|---|---|---|
| O valor é calculado a partir de outro dado | Propriedade | `idade`, calculada pelo ano de nascimento |
| Não há nenhuma regra de negócio, e o valor pode ser alterado diretamente | Atributo comum | `nome` |

> [!atenção] Não crie `property` e `get` sem necessidade
> O Python não tem *keyword* para encapsular: são convenções. Se o `nome` não tem nenhuma regra de negócio e não há problema em alterá-lo diretamente, não crie um monte de `property` nem métodos como `getNome` e `getIdade`. A ideia do Python é ser o mais direto possível.

Em Python, a ideia é ser o mais direto possível, e por isso os atributos são públicos. Se não há nenhuma lógica amarrada a um atributo, faz muito mais sentido simplesmente deixá-lo **público** e apenas criá-lo dentro da classe.

Com essa etapa, fica finalizado o conceito de encapsulamento.
