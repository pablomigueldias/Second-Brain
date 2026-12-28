---
titulo: "Classes em Python na prática: __init__, self, métodos e __str__"
tags: [python, programacao-orientada-a-objetos, fundamentos, conceitos, caso-pratico, estudo]
data: 2026-12-27
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 31
conceitos: [Classe e palavra reservada class, Construtor __init__, Referência explícita self, Instância de uma classe, Atributos e métodos, Representação em texto com __str__, __dict__ com list comprehension e join, Referência explícita versus implícita (this)]
---

# Classes em Python na prática: __init__, self, métodos e __str__

> [!resumo] Do que se trata
> A aula resolve o desafio da bicicletaria do João criando a classe Bicicleta em Python, com atributos definidos no construtor __init__, instâncias e os métodos buzinar, parar e correr. Em seguida mostra como acessar atributos dentro e fora dos métodos e como representar o objeto como texto com __str__, da forma manual até a automatizada com __class__.__name__, __dict__, list comprehension e join. Por fim, explica os erros comuns ao esquecer o self e compara a referência explícita do Python com a implícita (this) de linguagens como Java e JavaScript.

## Para lembrar

- **O self é uma referência explícita para a instância do objeto; o nome é só uma convenção, e o argumento poderia se chamar this, por exemplo.**
- **O construtor __init__ recebe as características como parâmetros e as atribui ao objeto com self.atributo = valor.**
- **b2.buzinar() equivale a Bicicleta.buzinar(b2): o Python pega a referência do objeto e a passa para o método.**
- **Um __str__ que usa self.__class__.__name__ e self.__dict__.items() com join obtém os valores dinamicamente e não precisa ser alterado quando a classe ganha ou perde atributos.**
- **Esquecer o self na definição de um método não gera erro na definição: o problema só aparece no uso.**

## O que esta nota responde

- Como criar uma classe em Python com atributos e métodos?
- O que é o self e o que acontece se eu esquecer de declará-lo em um método?
- Como fazer um __str__ que mostra todos os atributos do objeto automaticamente?

## Conceitos

**Classe e palavra reservada class** · **Construtor __init__** · **Referência explícita self** · **Instância de uma classe** · **Atributos e métodos** · **Representação em texto com __str__** · **__dict__ com list comprehension e join** · **Referência explícita versus implícita (this)**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Classe Bicicleta, construtor e self | ▪▪ |
| Instância, métodos e acesso a atributos | ▪▪ |
| self explícito, get_cor e __str__ | ▪▪ |
| __str__ manual e automatizado | ▪▪ |
| Erros comuns ao esquecer o self | ▪▪ |
| Referência explícita versus implícita | ▪▪ |
| Encerramento e prática do desafio | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **self** | É uma referência explícita para o objeto. Representa a instância do objeto que foi passada. |
| **__init__ (construtor)** | Método construtor, que recebe os valores desejados para inicializar as características da classe. |
| **Atributos da classe** | São as características definidas com self no método construtor, como a cor, o modelo, o ano e o valor da bicicleta. |
| **Método** | É uma função que está dentro de uma classe. |
| **__str__** | Método que define a representação textual do objeto, mais legível para o usuário. Deve retornar um valor textual, e qualquer string é aceita. |
| **__class__** | Atributo da instância que informa qual é a classe dela. |
| **__name__** | Atributo da classe que traz o nome dela. |
| **__dict__** | Retorna um dicionário com a representação dos atributos do objeto. |

## Pegadinhas

- O nome self não é obrigatório, é só convenção; o que o método precisa é de um primeiro argumento para receber a instância.
- b2.buzinar() e Bicicleta.buzinar(b2) são equivalentes; já Bicicleta.buzinar(), sem instância, dá erro por faltar o argumento self.
- Método com o mesmo nome de um atributo (cor e cor) entra em conflito, e a chamada gera TypeError; com outro nome, como get_cor, funciona.
- Em trocar_marcha(nro_marcha) sem self, b2.trocar_marcha() não dá erro: nro_marcha recebe a instância do objeto, não o número da marcha.
- Declarar correr() sem self não dá erro na definição; o erro só aparece ao chamar b2.correr().
- self.__dict__ retorna um dicionário; para iterar sobre chave e valor é preciso usar .items().

## Teste-se

> [!question]- O que diferencia a declaração de um método da de uma função?
> A forma de declarar é idêntica, mas o método precisa receber um primeiro argumento que, por convenção, se chama self.

> [!question]- Por que Bicicleta.buzinar() dá erro e como resolver?
> A chamada parte da classe, então falta o argumento posicional self e o método não sabe com qual objeto trabalhar. Basta passar a instância: Bicicleta.buzinar(b2).

> [!question]- Como obter o nome da classe a partir da instância, sem escrevê-lo à mão?
> Com self.__class__.__name__. O __class__ informa a classe da instância e o __name__ traz o nome dessa classe.

> [!question]- Qual a vantagem do __str__ automatizado quando surge um atributo novo, como aro?
> Não é preciso alterar o método, porque os atributos e valores vêm de self.__dict__.items(). Na forma manual, seria preciso incluir o atributo à mão.

> [!question]- O que b2.trocar_marcha() exibe se o método for def trocar_marcha(nro_marcha) com print(nro_marcha)?
> Exibe a representação da bicicleta, com seus valores, e não um número. O primeiro argumento recebe a instância do objeto.

> [!question]- Qual a vantagem e a desvantagem da referência explícita?
> Fica claro o que pertence à instância do objeto, mesmo dentro de closures. Em troca, o contrato do método traz um argumento que aparentemente não seria utilizado.

## Conteúdo

### O desafio da bicicletaria

O ponto de partida é um enunciado com um personagem fictício, o João.

> [!exemplo] A bicicletaria do João
> João tem uma bicicletaria e gostaria de registrar as vendas de suas bicicletas. Crie um programa onde o João informe **cor, modelo, ano e valor** da bicicleta vendida. A bicicleta pode **buzinar, parar e correr**. Adicione esses comportamentos.

O próprio enunciado já permite definir quais são as características da bicicleta e quais são os seus comportamentos:

| Características | Comportamentos |
| --- | --- |
| cor | buzinar |
| modelo | parar |
| ano | correr |
| valor | |

Com isso identificado, o programa pode ser escrito no VS Code, em um novo arquivo Python (`.py`) para o desafio 01, o da bicicletaria.

### Declarando a classe

A primeira coisa a fazer para criar uma classe é utilizar a palavra reservada `class`. Só ela, porém, não completa a declaração: é preciso também dar um nome à classe. Como esta vai representar uma bicicleta, ela se chama `Bicicleta`.

Depois do nome vêm os dois pontos e, por enquanto, um bloco vazio:

```python
class Bicicleta:
    pass
```

Isso já é suficiente para ter uma classe em Python. É uma classe vazia, sem nada definido dentro dela, formada apenas por:

- a palavra reservada `class`;
- o nome da classe;
- os dois pontos;
- o bloco, que aqui está vazio.

### Adicionando as características

A bicicleta tem cor, modelo, ano e valor. A primeira ideia seria escrever esses nomes diretamente dentro da classe:

```python
class Bicicleta:
    cor
    modelo
    ano
    valor
```

Isso não funciona. O editor já avisa que não dá para utilizar `cor`, porque o nome não foi definido, e, ao rodar o programa, o resultado é um erro com essa mesma indicação: `cor` não é definido.

### O construtor `__init__`

Para que a bicicleta receba suas características, usa-se o `__init__`, que é o que chamamos de **construtor**. Ele terá uma aula específica; por enquanto, basta utilizá-lo e ver que funciona, sem a preocupação de entender todos os detalhes.

Ele é escrito como se fosse um método: usa a palavra reservada `def`, seguida do nome `__init__` e dos parâmetros. Em um primeiro momento, o bloco também fica vazio:

```python
class Bicicleta:
    def __init__(self, cor, modelo, ano, valor):
        pass
```

> [!atenção] São dois underlines de cada lado
> O nome é formado por underline, underline, `init`, underline, underline: `__init__`.

Agora que o construtor recebe as características, cada uma delas é atribuída ao objeto: `self.cor` recebe `cor`, `self.modelo` recebe `modelo`, `self.ano` recebe `ano` e `self.valor` recebe `valor`.

```python
class Bicicleta:
    def __init__(self, cor, modelo, ano, valor):
        self.cor = cor
        self.modelo = modelo
        self.ano = ano
        self.valor = valor
```

### O que é o `self`

Uma dúvida natural é o que significa esse `self`, que aparece como o primeiro argumento.

> [!definicao] self
> É uma referência explícita para o objeto. Ao escrever `self`, queremos dizer que essa é a instância do objeto que foi passado.

Já em algumas linguagens de programação, essa referência é implícita. Nelas, geralmente se usa a palavra `this`, escrevendo `this`, ponto e o nome do atributo.

Também é importante saber que o nome `self` não é obrigatório: o argumento poderia se chamar `this`, por exemplo. Porém, nomeá-lo como `self` é uma convenção e uma boa prática de programação em Python.

O `self` representa a instância do objeto.

### Instanciando a classe

Com a classe `Bicicleta` pronta, o próximo passo é criar uma **instância** dela. Para isso, usa-se uma variável que recebe a chamada da classe com os valores pedidos: cor, modelo, ano e valor.

No exemplo, a bicicleta é vermelha, o modelo é Caloi (que na verdade é a marca, mas serve para o exemplo), o ano é 2022 e o valor é R$ 600. A variável poderia se chamar `caloi`, mas o nome `b1` deixa o código mais fácil:

```python
b1 = Bicicleta("vermelha", "caloi", 2022, 600)
```

Com essa linha, já existe uma instância de bicicleta.

### Recapitulando a criação da classe

- Para criar a classe, usa-se a palavra-chave `class` seguida do nome da classe.
- Para inicializar as características da classe, define-se um **método construtor**, que recebe os valores desejados.
- No caso da bicicleta, as características são cor, modelo, ano e valor.
- Para usar a classe, cria-se uma instância, como `b1`.

> [!definicao] Atributos da classe
> São as características definidas com `self` no método construtor, como a cor, o modelo, o ano e o valor da bicicleta.

Ao executar o código neste ponto, ele roda sem nenhum erro. Metade do desafio está cumprida: falta dar à bicicleta três comportamentos, que são buzinar, parar e correr.

### Métodos: os comportamentos da classe

Os comportamentos de uma classe são definidos por **métodos**, que são muito parecidos com funções.

> [!definicao] Método
> É uma função que está dentro de uma classe.

A forma de declarar um método é idêntica à de uma função, e tudo o que foi aprendido sobre funções também vale para os métodos. A diferença é que o método precisa receber um primeiro argumento que, por convenção, se chama `self`.

Para definir um método:

- escreva a palavra reservada `def`;
- dê um nome ao método;
- abra e feche parênteses;
- dentro deles, coloque obrigatoriamente pelo menos um argumento, o `self`, que é a referência explícita para o objeto.

O método `buzinar` exibe uma mensagem com o som da buzina da bicicleta, e o método `parar` informa que ela está parando e, em seguida, que está parada:

```python
def buzinar(self):
    print("Plim, plim")

def parar(self):
    print("Parando a bicicleta")
    print("Bicicleta parada")
```

O último método, `correr`, é declarado da mesma forma, também com o `self` como primeiro argumento. Com ele, os três comportamentos da classe estão completos.

### Chamando os métodos

Depois de definidos, os métodos podem ser chamados a partir da instância:

```python
b1.buzinar()
b1.correr()
b1.parar()
```

Ao executar, os comportamentos acontecem na ordem das chamadas: a bicicleta buzina, corre e, por fim, para, exibindo as mensagens de que está parando e de que está parada.

Essa implementação já resolve o problema do desafio.

### Acessando os atributos

Além de chamar métodos, também é possível acessar os atributos do objeto. Para exibi-los, usa-se o nome da instância, um ponto e o nome do atributo:

```python
print(b1.cor)
print(b1.modelo)
print(b1.ano)
print(b1.valor)
```

O resultado mostra os valores informados na criação da instância:

```text
vermelha
caloi
2022
600
```

Dessa forma, com o objeto seguido do nome do atributo, conseguimos acessar os atributos da bicicleta: cor, modelo, ano e valor.

### O `self` é explícito

O **`self`** é a referência ao próprio objeto. Quando chamamos um método a partir de `b1`, é a referência `b1` que está sendo passada para ele, ou seja, o próprio objeto.

Para ver o que o Python faz por trás disso, criamos uma segunda instância da classe `Bicicleta`, chamada `b2`: uma bicicleta Monark verde, também com ano e valor. Com o objeto instanciado corretamente, tentamos chamar o método direto pela classe, sem informar nenhum objeto:

```python
Bicicleta.buzinar()
```

O resultado é um erro: o Python avisa que `buzinar` precisa de um argumento posicional obrigatório, o `self`. Como a chamada partiu da classe, e não de uma instância, o método não sabe com qual objeto deve trabalhar.

Para resolver, basta passar a instância como argumento:

```python
Bicicleta.buzinar(b2)
```

Agora funciona normalmente, porque as duas chamadas abaixo são equivalentes:

```python
b2.buzinar()
Bicicleta.buzinar(b2)
```

Quando escrevemos `b2.buzinar()`, o Python internamente pega a referência do objeto e a passa para o método. Em Python, essa referência aparece de forma explícita na definição do método; já em algumas linguagens, ela é implícita.

### Acessando atributos dentro dos métodos

Como o método recebe a referência do objeto, conseguimos acessar os atributos dentro dele por meio do `self`. Um exemplo é criar um método que retorna a cor da bicicleta.

A primeira tentativa é chamar esse método de `cor`:

```python
def cor(self):
    return self.cor
```

Ao chamar o método e tentar exibir a cor retornada, ocorre um `TypeError`, informando que o objeto não pode ser chamado. O problema é que o nome do método ficou igual ao nome do atributo.

> [!atenção] Não dê ao método o mesmo nome de um atributo
> Se a classe tem o atributo `cor` e também um método `cor`, os nomes entram em conflito e a chamada do método gera um `TypeError`.

A solução é usar outro nome para o método, como `get_cor`:

```python
def get_cor(self):
    return self.cor
```

```python
print(b2.get_cor())
```

Agora o resultado é o esperado: `verde`.

Essa, porém, não é uma prática muito comum em Python. Os atributos são acessíveis publicamente, por isso, quando queremos o valor de um deles, geralmente o acessamos de forma direta:

```python
b2.cor
```

O acesso a atributos e métodos de classe ainda terá uma aula própria. Por enquanto, seguimos com o acesso direto.

### Representando o objeto como texto com `__str__`

Muitas vezes queremos exibir uma instância para conferir quais valores estão dentro do objeto e se ele foi instanciado corretamente. Mas, se pedirmos ao Python para exibir o objeto diretamente, o resultado não é nada intuitivo: dá para saber que se trata da classe `Bicicleta`, mas não quais valores ela guarda.

Para oferecer ao usuário uma representação mais legível, definimos na classe o método `__str__`, escrito com dois underlines antes e dois depois de `str`.

> [!definicao] `__str__`
> Método que define a representação textual do objeto, mais legível para o usuário. Ele deve retornar um valor textual, e qualquer string é aceita.

Nesse texto podemos colocar, por exemplo, o nome da classe.

O método `__str__` pode retornar qualquer valor textual, e há duas formas de montar esse texto com o nome da classe e os valores dos atributos: uma manual e outra mais automatizada.

### Forma manual: escrever cada atributo

Na forma manual, o nome da classe e cada um dos atributos são escritos diretamente no retorno do método:

```python
def __str__(self):
    return f"Bicicleta: {self.cor}, {self.modelo}, {self.ano}, {self.valor}"
```

Ao executar o programa, a exibição do objeto já fica mais legível: aparece o nome `Bicicleta`, seguido da cor verde, do modelo Monark, do ano 2000 e do valor 189.

Dá para deixar o resultado ainda melhor identificando cada valor com o nome do seu atributo:

```python
def __str__(self):
    return f"Bicicleta: cor={self.cor}, modelo={self.modelo}, ano={self.ano}, valor={self.valor}"
```

### Forma automatizada: obter o nome da classe

A outra forma chega ao mesmo resultado sem escrever tudo à mão. Para construí-la, criamos um novo `__str__` e deixamos o anterior comentado, para evitar confusão.

O primeiro passo é obter o nome da classe. O Python disponibiliza alguns atributos para isso:

```python
def __str__(self):
    return f"{self.__class__.__name__}"
```

O acesso acontece em sequência. O `self` é a instância do objeto, que no exemplo é o `b2`. Essa instância tem o atributo **`__class__`**, que informa qual é a classe dela. Uma vez que temos a classe, usamos o atributo **`__name__`**, que traz o nome dessa classe.

```mermaid
flowchart LR
    A["self (instância b2)"] --> B["__class__ (a classe)"]
    B --> C["__name__ (o nome da classe)"]
    C --> D["Bicicleta"]
```

Ao executar, o resultado é `Bicicleta`. A vantagem é que, se o nome da classe mudar, não é preciso voltar ao método e escrevê-lo de novo: o valor não fica *hardcoded*.

### Percorrer os atributos com `__dict__` e list comprehension

Falta exibir, depois dos dois-pontos, os atributos e seus valores. Para isso, podemos usar o conceito de list comprehension, montando uma string com a chave e o valor de cada atributo.

As chaves e os valores vêm de **`self.__dict__`**, que retorna um dicionário com a representação dos atributos do objeto:

```python
def __str__(self):
    return f"{self.__class__.__name__}: {[f'{chave}={valor}' for chave, valor in self.__dict__.items()]}"
```

> [!atenção] Não esqueça o `items()`
> O `__dict__` retorna um dicionário. Para iterar sobre ele nessa estrutura de chave e valor, é preciso usar o `.items()`.

Ao executar, os atributos já aparecem, mas o resultado ainda não é exatamente igual ao da forma manual, porque o que está sendo concatenado ao texto é uma lista.

### Juntar a lista com `join`

Como o resultado da list comprehension é uma lista, podemos utilizar o `join` para concatenar todos os seus itens com a string que quisermos entre eles. Aqui, essa string é a vírgula seguida de espaço:

```python
def __str__(self):
    return f"{self.__class__.__name__}: {', '.join([f'{chave}={valor}' for chave, valor in self.__dict__.items()])}"
```

Agora a exibição fica como queríamos, e os valores são obtidos dinamicamente.

### O benefício quando a classe muda

Com a forma automatizada, não é preciso se preocupar com o `__str__` quando a classe crescer ou diminuir.

> [!exemplo] Um novo atributo: o aro da bicicleta
> Suponha que a classe passe a ter o atributo `aro`, com valor padrão 18.
>
> Na solução manual, seria preciso voltar ao `__str__` e colocar o novo atributo à mão. Na solução automatizada, isso não é necessário, porque a própria instância dá acesso à sua classe, ao nome dela e aos seus atributos.

| Situação | Forma manual | Forma automatizada |
|---|---|---|
| Nome da classe | Escrito no texto | Obtido com `self.__class__.__name__` |
| Atributos e valores | Escritos um a um | Obtidos com `self.__dict__.items()` |
| Mudança no nome da classe | Exige reescrever o nome no método | Não exige alteração no método |
| Novo atributo, como `aro` | Exige incluí-lo à mão | Não exige alteração no método |

### Representação automática da classe

A instância dá acesso à própria classe, ao nome dela e ao dicionário de dados que ela tem. Com esses atributos, a representação passa a funcionar automaticamente: ao executar o código, um atributo novo, como o aro, já aparece, sem que seja preciso colocá-lo na mão.

Por isso, esse código é muito útil sempre que você quiser fazer as representações das suas classes.

O aro serviu só para a demonstração. Como ele não foi pedido no exercício, sai do código para não causar confusão.

### Erro comum: esquecer o `self` em um método com parâmetro

Python é uma das poucas linguagens que usa, dentro da classe, uma referência explícita para a instância do objeto. Por isso, é muito comum que quem está começando declare métodos sem o `self`.

Imagine que a bicicleta também possa trocar de marcha. O método recebe como parâmetro o número da marcha e exibe uma mensagem:

```python
def trocar_marcha(nro_marcha):
    print("Marcha trocada")
```

O `self` não foi declarado. Mesmo assim, ao executar o arquivo, nenhum problema aparece, o que ajuda a esconder o erro.

O primeiro sinal surge ao tentar usar o método a partir do objeto `b2`: o próprio VS Code já não lista o número da marcha como parâmetro. Ele entende que o primeiro argumento é o `self`, ou seja, a instância do objeto, que é passada pelo próprio `b2`. Não é isso que queremos.

#### O nome `self` é só uma convenção

O **`self`** é o primeiro argumento do método e representa a instância do objeto. O nome é puramente uma convenção: o Python não se importa com ele, e o interpretador não obriga ninguém a usá-lo. O importante é que o método tenha um argumento para receber a instância.

Por isso, a chamada abaixo funciona e exibe a mensagem de marcha trocada, já que `nro_marcha` é interpretado como a instância do objeto:

```python
b2.trocar_marcha()
```

> [!exemplo] A prova: exibir o "número da marcha"
> Para confirmar, basta pedir que o método exiba o parâmetro:
>
> ```python
> def trocar_marcha(nro_marcha):
>     print(nro_marcha)
> ```
>
> No lugar de um número, aparece a representação da bicicleta: a cor verde, o modelo Monark e os demais valores do objeto. O primeiro argumento não é o que esperávamos, e sim a instância do objeto.

### Erro parecido: deixar vazio um método sem parâmetros

Outro erro muito comum é bem parecido, com uma diferença sutil. Ele acontece ao definir um método que não recebe nenhum parâmetro, como `correr`, e deixar os parênteses vazios:

```python
def correr():
```

Esse é um vício de quem já programa em outras linguagens. Nelas, para acessar algo que é da classe, basta usar o `this`, sem declará-lo como argumento do método.

O comportamento depende de o método ser chamado ou não:

- sem chamar `correr`, o código executa e o Python não reclama;
- ao chamar `correr`, o Python dá um erro, informando que há um argumento posicional que não foi fornecido corretamente na definição do método: o `self`.

```python
b2.correr()
```

### Comparação entre os dois erros

| Situação | Método com parâmetro, sem `self` | Método vazio, sem `self` |
|---|---|---|
| Exemplo | `trocar_marcha(nro_marcha)` | `correr()` |
| Ao executar sem chamar o método | Nenhum problema aparece | Nenhum problema aparece |
| Ao chamar pelo objeto, sem argumentos | Funciona, mas o parâmetro recebe a instância | Dá erro por causa do argumento posicional |

> [!atenção] Declare sempre o `self`
> Nos dois casos, o Python não reclama na definição do método: o problema só aparece no uso. Esses são os detalhes em que os alunos mais costumam ter dificuldade.

O `self` explícito é um dos detalhes que mais confundem os alunos quando o assunto é orientação a objetos, classes e objetos em Python. Essa característica não é única do Python: outras linguagens também exigem que a referência seja passada explicitamente. Porém, as mais comuns e famosas, como Java e JavaScript, têm **referência implícita** para a instância do objeto dentro da classe.

### Por que o Python usa a referência explícita

Daí surge a pergunta: qual é a vantagem da **referência explícita**? Por que Guido, o criador do Python, projetou a linguagem para trabalhar desse jeito?

Um dos principais benefícios aparece quando trabalhamos com *closures* dentro de um método. Em Python, dá para definir função dentro de função. Como método é igual a função, também dá para definir método dentro de método.

### Exemplo: um método interno para trocar a marcha

Imagine que o método de trocar marcha tenha um método interno, que recebe o número da marcha. A troca só acontece se esse número for maior que `self.marcha`, a marcha atual do objeto. Caso contrário, aparece uma mensagem dizendo que não foi possível trocar.

Para isso funcionar, há dois cuidados:

- o método externo precisa receber o `self`;
- o atributo `marcha` precisa ser definido no objeto, pois ainda não existia na classe.

```python
def trocar_marcha(self, nro_marcha):
    def _trocar_marcha(nro_marcha):
        if nro_marcha > self.marcha:
            print("Trocando de marcha...")
        else:
            print("Não foi possível trocar de marcha.")

    _trocar_marcha(nro_marcha)
```

Essa implementação serve só para simular o comportamento. Como não foi pedida no exercício, ela é apagada do código ao final, junto com os comentários.

O código fica limpo: tudo que está dentro do método e começa com `self.` é claramente um atributo da instância do objeto.

### Como seria com o `this`

Com o `this`, não seria possível fazer dessa forma, porque ele pega o escopo mais local. Dentro do método interno, o `this` se referiria ao escopo desse próprio método, e não ao do objeto externo.

> [!exemplo] O contorno necessário com `this`
> Para usar a referência externa dentro do método interno, seria preciso guardá-la antes em uma variável, no método externo, algo como `self = this`. Só então o método interno poderia usar `self` para chegar à instância do objeto.

Já com a referência explícita do Python, a leitura é muito mais fácil: tudo que está com `self` pertence à instância do objeto, e não a algo que está dentro das *closures*.

### Vantagens e desvantagens de cada abordagem

As linguagens que optam pela referência implícita também têm seu ganho: a leitura do contrato do método é mais fácil e mais simples de entender.

A grande desvantagem do contrato explícito é encontrar nele um argumento que, aparentemente, não seria utilizado. Além disso, quem está aprendendo a linguagem precisa mudar a forma de pensar e entender que o interpretador ou o compilador da linguagem passa a referência do objeto em questão, a instância, para executar aquele método.

| Abordagem | Vantagem | Desvantagem |
|---|---|---|
| Referência explícita (`self`, em Python) | Fica claro o que pertence à instância do objeto, mesmo dentro de *closures* | O contrato do método traz um argumento que aparentemente não seria utilizado, e isso exige uma mudança de pensamento de quem está aprendendo |
| Referência implícita (`this`, em Java e JavaScript) | O contrato do método é mais fácil de ler e entender | O `this` pega o escopo mais local, e o método interno precisa de um contorno para acessar a referência externa |

Com a implementação extra e os comentários removidos, o programa é executado mais uma vez para confirmar o resultado: tudo continua funcionando.

### O que o desafio construiu

O resultado final é a nossa representação de uma bicicleta em código. Com ela, o vendedor consegue armazenar a venda das suas bicicletas.

O código que registraria, de fato, a venda da bicicleta não precisa ser feito. O desafio era apenas **modelar a classe e o objeto**, para que esses conceitos fiquem mais claros na cabeça.

### Como continuar praticando

O código da aula está disponível no repositório do curso, na branch do material. É super importante não ficar só na leitura e trabalhar com ele na prática:

- acesse o repositório e entre na branch do material;
- baixe o código;
- execute-o na sua máquina;
- faça as modificações necessárias e brinque com ele.

Esse processo de investigação com certeza vai trazer dúvidas e questionamentos. Quando eles surgirem, a comunidade está no Discord para ajudar: basta mandar a pergunta por lá.

Com isso se encerra a aula sobre classes e objetos.

---

## Revisão da transcrição

> [!quote]- 1 frase(s) descartadas como ruído de vídeo (inscrição, saudação, despedida)
> - Até a próxima.
