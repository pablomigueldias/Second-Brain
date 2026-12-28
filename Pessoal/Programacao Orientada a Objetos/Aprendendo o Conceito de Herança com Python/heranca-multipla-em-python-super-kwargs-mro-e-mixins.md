---
titulo: "Herança múltipla em Python: super, kwargs, MRO e mixins"
tags: [python, programacao-orientada-a-objetos, conceitos, estudo, heranca]
data: 2026-12-27
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 26
conceitos: [Herança múltipla, Hierarquia de classes, Construtor da classe pai com super, kwargs em construtores, MRO (Method Resolution Order), Método __str__, Mixins]
---

# Herança múltipla em Python: super, kwargs, MRO e mixins

> [!resumo] Do que se trata
> A aula constrói uma hierarquia de animais em Python para mostrar a herança múltipla, em que o ornitorrinco é filho de Mamifero e de Ave ao mesmo tempo. Ela ensina a chamar o construtor pai com super, explica o erro de quantidade de argumentos que surge ao instanciar o ornitorrinco e o resolve com **kwargs nas classes filhas. Depois apresenta a MRO, com exemplos de __str__ em cada classe e as formas de consultá-la, e fecha com os cuidados com a herança múltipla, os mixins, seu uso no Django e como praticar herança.

## Para lembrar

- **Herança múltipla acontece quando uma classe estende mais de uma classe ao mesmo tempo, como em class Ornitorrinco(Mamifero, Ave).**
- **Para não repetir o construtor nas classes filhas, chama-se o construtor da classe pai com super().__init__().**
- **Com **kwargs, a classe filha declara só os argumentos específicos dela; os que pertencem à classe base saem da sua assinatura.**
- **MRO (Method Resolution Order) é a sequência de classes que o Python percorre para encontrar atributos e métodos; em Ornitorrinco ela é Ornitorrinco, Mamifero, Ave, Animal, object.**
- **O mro() é um método de classe: chama-se Ornitorrinco.mro(), e não a partir do objeto instanciado.**

## O que esta nota responde

- Como faço uma classe herdar de duas classes ao mesmo tempo em Python?
- Por que dá erro de argumentos ao instanciar uma classe com herança múltipla e como o **kwargs resolve isso?
- Como descubro em que ordem o Python procura os métodos quando há herança múltipla?

## Conceitos

**Herança múltipla** · **Hierarquia de classes** · **Construtor da classe pai com super** · ****kwargs em construtores** · **MRO (Method Resolution Order)** · **Método __str__** · **Mixins**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Hierarquia de animais e super | ▪▪ |
| Instanciação, atributos e erro de argumentos | ▪▪ |
| Repasse com kwargs e argumentos nomeados | ▪▪ |
| MRO e ordem de busca | ▪▪ |
| Consulta ao MRO e mixins | ▪▪ |
| Como praticar herança | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Herança múltipla** | Acontece quando uma classe estende mais de uma classe ao mesmo tempo. |
| ****kwargs** | Conceito das definições de métodos e funções no Python em que os argumentos são passados por chave-valor. Não há limite de quantidade; a regra é que cada argumento tenha uma chave e um valor atribuído na passagem de parâmetros. |
| **MRO (Method Resolution Order)** | É a ordem de resolução dos métodos: a sequência de classes que o Python percorre para encontrar os atributos e métodos de uma classe. |
| **Mixin** | Classe que define algo específico que tem que fazer, faz só aquilo e é incorporada a outras classes para adicionar comportamento a elas. |

## Pegadinhas

- mro() é método de classe, não da instância: chama-se em Ornitorrinco, e não no objeto criado a partir dela.
- Em Ornitorrinco(Mamifero, Ave), a busca não vai de Mamifero direto para Animal: passa antes por Ave, a segunda classe pai.
- Se Mamifero e Ave definem __str__, o de Ave não é apagado: ele continua lá, mas o de Mamifero é encontrado primeiro.
- Exibir o nome da classe no __str__ de Mamifero mostra Ornitorrinco, e não Mamifero, porque a instância é um ornitorrinco.
- Com **kwargs, os argumentos que ele recebe precisam ser passados de forma nomeada (chave-valor), não posicional.
- O número de patas não é argumento próprio de Mamifero nem de Ave: pertence a Animal e chega até lá dentro de kwargs.

## Teste-se

> [!question]- Qual é a MRO de Ornitorrinco(Mamifero, Ave)?
> Ornitorrinco → Mamifero → Ave → Animal → object.

> [!question]- Por que repassar **kwargs à classe base em vez de passar o número de patas explicitamente?
> Porque todo argumento novo que surgir na classe base já será passado automaticamente.

> [!question]- Se __str__ está definido só em Animal e Ave, qual o ornitorrinco usa e por quê?
> Usa o de Ave. O Python procura em Ornitorrinco, depois em Mamifero, e encontra o método em Ave antes de chegar a Animal.

> [!question]- Em que situação consultar o MRO é útil?
> Quando você executa um método e o Python não está pegando aquele que você queria. Consultando a ordem, dá para ver onde ele procura primeiro.

> [!question]- Por que o mixin é mais tranquilo de usar?
> Porque ele não está fortemente acoplado às outras classes: apenas define um método que faz uma determinada ação. Assim, incorpora comportamento sem depender tanto da ordem de resolução.

> [!question]- Qual é o custo da herança múltipla?
> Ela aumenta muito a complexidade do código. Aninhar classes e acrescentar argumentos deixa a manutenção cada vez mais difícil, por isso deve ser usada com cautela.

## Conteúdo

### Herança múltipla: a ideia

A **herança múltipla** acontece quando uma classe estende mais de uma classe ao mesmo tempo. Para entender como isso surge, vamos partir de uma hierarquia de animais, do mais geral para o mais específico.

No topo está a classe `Animal`, que reúne as características que todo animal tem:

- cor;
- peso;
- número de olhos;
- número de patas.

A lista poderia se estender com várias outras características.

### Dividindo os animais em grupos

A partir da classe geral, podemos criar grupos mais específicos: de um lado os mamíferos, do outro as aves.

No grupo dos mamíferos entram o cachorro, o gato e o leão. Cada um deles é um animal e também é um mamífero.

Do outro lado, temos o animal, a ave e o ornitorrinco. Só que o ornitorrinco também é mamífero. Por isso, ele é filho de dois grupos ao mesmo tempo.

```mermaid
flowchart TD
    A["Animal"] --> M["Mamífero"]
    A --> V["Ave"]
    M --> C["Cachorro"]
    M --> G["Gato"]
    M --> L["Leão"]
    M --> O["Ornitorrinco"]
    V --> O
```

O parentesco entre as classes fica assim:

| Classe | Filha de | Neta de |
|---|---|---|
| Cachorro | Mamífero | Animal |
| Gato | Mamífero | Animal |
| Leão | Mamífero | Animal |
| Ornitorrinco | Mamífero e Ave | Animal |

> [!exemplo] A hierarquia poderia continuar
> Seria possível criar mais subdivisões, como a de carnívoros ou a de domésticos.
> Se quiséssemos representar quais mamíferos são domésticos, o cachorro e o gato entrariam nesse grupo, enquanto o leão ficaria de fora.

### Codificando a hierarquia

Para levar o exemplo ao código, criamos um novo arquivo, o `02`, de herança múltipla, e declaramos as classes. Cada uma indica entre parênteses de quem ela estende. A classe `Ave` fica logo no início, perto de `Mamifero`, para deixar o arquivo mais organizado.

```python
class Animal:
    pass

class Mamifero(Animal):
    pass

class Ave(Animal):
    pass

class Cachorro(Mamifero):
    pass

class Gato(Mamifero):
    pass

class Leao(Mamifero):
    pass

class Ornitorrinco(Mamifero, Ave):
    pass
```

A herança múltipla aparece na última classe: `Ornitorrinco` estende de `Mamifero` e também de `Ave`.

### Definindo o que é comum a todos os animais

O próximo passo é definir o que todos os animais compartilham. Como, neste exemplo, todos têm patas, o construtor de `Animal` recebe o número de patas e o atribui a um atributo:

```python
class Animal:
    def __init__(self, numero_patas):
        self.numero_patas = numero_patas
```

Uma primeira tentativa seria levar essa mesma definição para `Mamifero` e para `Ave`, deixando o resto como está:

```python
class Mamifero(Animal):
    def __init__(self, numero_patas):
        self.numero_patas = numero_patas

class Ave(Animal):
    def __init__(self, numero_patas):
        self.numero_patas = numero_patas
```

Dessa forma, porém, estamos repetindo o construtor. O que queremos, na verdade, é chamar o construtor da classe pai.

### Chamando o construtor pai com `super`

Para chamar o construtor pai, usamos o `super`, já visto anteriormente, e passamos a ele o número de patas. Isso vale tanto para `Mamifero` quanto para `Ave`.

Para deixar o arquivo menor e facilitar os testes, retiramos as classes `Cachorro` e `Leao` e mantivemos apenas `Gato` entre os mamíferos comuns. O código fica assim:

```python
class Animal:
    def __init__(self, numero_patas):
        self.numero_patas = numero_patas

class Mamifero(Animal):
    def __init__(self, numero_patas):
        super().__init__(numero_patas)

class Ave(Animal):
    def __init__(self, numero_patas):
        super().__init__(numero_patas)

class Gato(Mamifero):
    pass

class Ornitorrinco(Mamifero, Ave):
    pass
```

Com essa estrutura pronta, já podemos começar a experimentar, criando um objeto `gato` a partir da classe `Gato`.

### Instanciando a classe `Gato`

Ao instanciar `Gato`, a classe pede o número de patas, que aqui é definido como 4. Em seguida, basta exibir o objeto:

```python
gato = Gato(numero_patas=4)
print(gato)
```

O gato é exibido corretamente. Para deixar a saída mais bonita, reaproveita-se o `__str__` feito no primeiro arquivo, agora definido na classe `Animal`. Ao executar novamente, o resultado traz o gato com o número de patas: 4.

### Acrescentando a cor do pelo em `Mamifero`

O próximo passo é informar a cor do pelo do animal. Assume-se aqui que todos os mamíferos têm pelos, por isso esse atributo fica na classe `Mamifero`.

Antes disso, é preciso corrigir uma duplicação: a definição de `self.numero_patas` estava repetida, e ela não deve ficar nem na classe `Mamifero` nem na classe de aves. Depois de removê-la das duas, vale executar o código para garantir que o número de patas continua funcionando.

Com isso resolvido, `Mamifero` passa a receber a cor do pelo, e o gato é criado com a cor preta:

```python
gato = Gato(numero_patas=4, cor_pelo="preta")
print(gato)
```

Na primeira execução, a cor do pelo não aparece, porque faltou atribuir o valor recebido ao objeto dentro de `Mamifero`:

```python
self.cor_pelo = cor_pelo
```

Agora que o atributo está na classe `Mamifero`, a saída mostra tanto o número de patas quanto a cor do pelo.

### Instanciando o ornitorrinco

Com o gato funcionando, o código dele é comentado para observar apenas o ornitorrinco, que permite ver o comportamento da herança múltipla.

A classe `Ornitorrinco` também pede o número de patas e a cor do pelo. Os valores usados são 2 patas e pelo vermelho, escolhidos só para ficarem diferentes dos do gato, sem compromisso com o número real de patas do animal:

```python
ornitorrinco = Ornitorrinco(numero_patas=2, cor_pelo="vermelho")
print(ornitorrinco)
```

O objeto é instanciado com cor do pelo vermelho e número de patas 2. Portanto, a parte de mamífero do ornitorrinco está correta.

### Acrescentando a cor do bico na classe de aves

Falta a parte de ave. Como toda ave tem bico, a classe de aves passa a receber também a cor do bico. O ornitorrinco, por sua vez, deveria poder informar essa cor, que aqui é laranja:

```python
ornitorrinco = Ornitorrinco(numero_patas=2, cor_pelo="vermelho", cor_bico="laranja")
print(ornitorrinco)
```

Dessa vez, a execução termina em erro: o Python informa que o mamífero tem três argumentos posicionais, mas foram fornecidos quatro.

### Por que o erro acontece

O que se gostaria de fazer é passar todos os argumentos de mamífero e todos os argumentos de ave, e que o Python construísse o objeto corretamente. Só que o interpretador se perde na hora de resolver esses argumentos, porque as quantidades não coincidem:

| Onde | Quantidade de argumentos |
|---|---|
| Classe de mamífero | 2 |
| Classe de aves | 2 |
| Criação do ornitorrinco | 3 |

### A solução com `kwargs`

Uma forma de fazer com que os argumentos de cada classe sejam respeitados é utilizar `kwargs`, recurso já aprendido anteriormente. A técnica começa por apagar da classe filha todos os argumentos que não são específicos dela.

A técnica consiste em apagar, das classes filhas, todos os argumentos que não são específicos delas e que pertencem à classe base. É o caso do número de patas: tanto em mamífero quanto em ave, ele não é da classe filha, e sim da classe pai, `Animal`.

### Usando `**kwargs` nas classes filhas

Apagamos o argumento do número de patas em `Mamifero` e em `Ave` e, no lugar dele, definimos `**kwargs`. Só essa troca gera um erro, porque o número de patas deixa de existir como argumento da classe filha. Na verdade, ele passa a vir **dentro** de `kwargs`, que precisa ser repassado para a classe base.

Há duas formas de fazer esse repasse:

- passar explicitamente o número de patas para a classe base;
- passar o `**kwargs` diretamente.

A segunda forma é a escolhida, porque todo argumento novo que surgir na classe base já será passado automaticamente.

```python
class Mamifero(Animal):
    def __init__(self, cor_pelo, **kwargs):
        self.cor_pelo = cor_pelo
        super().__init__(**kwargs)

class Ave(Animal):
    def __init__(self, cor_bico, **kwargs):
        self.cor_bico = cor_bico
        super().__init__(**kwargs)
```

> [!definicao] `**kwargs`
> Conceito das definições de métodos e funções no Python em que os argumentos são passados por chave-valor. Não há limite de quantidade; a regra é que cada argumento tenha uma chave e um valor atribuído na passagem de parâmetros.

Recapitulando, cada classe filha recebe os argumentos específicos dela e repassa o `kwargs` para a classe pai:

| Classe | Argumento próprio | O que faz com o restante |
|---|---|---|
| `Mamifero` | cor do pelo | repassa `kwargs` para a classe base |
| `Ave` | cor do bico | repassa `kwargs` para a classe base |
| `Animal` | número de patas | é a classe base que recebe o valor |

### O erro da passagem posicional

Ao executar novamente, aparece um erro no ornitorrinco. A mensagem aponta para o `__init__` de `Mamifero` e para a quantidade de argumentos. A causa é que os valores ainda estavam sendo passados de forma posicional.

> [!atenção] Com `**kwargs`, passe os argumentos de forma nomeada
> Quando usamos `**kwargs`, os argumentos que ele recebe precisam ser passados de forma nomeada, ou seja, em chave-valor.

A correção é nomear cada valor na criação do objeto: o primeiro é o número de patas, o segundo é a cor do pelo e o terceiro é a cor do bico.

```python
ornitorrinco = Ornitorrinco(numero_patas=2, cor_pelo="vermelho", cor_bico="laranja")
```

Agora o código funciona: o ornitorrinco tem cor do pelo vermelho, cor do bico laranja e número de patas igual a 2.

O código do gato, ao ser executado, apresenta o mesmo problema de passagem de argumentos. Por isso, a instanciação dele também passa a ser obrigatoriamente nomeada:

```python
gato = Gato(numero_patas=4, cor_pelo="preto")
```

Com isso, o gato aparece com cor do pelo preto e quatro patas, e o ornitorrinco segue funcionando.

### O custo da herança múltipla

A **herança múltipla** é um mecanismo bem poderoso, mas facilmente deixa o código complexo. Se continuássemos aninhando classes, colocando mais argumentos e crescendo esse exemplo, a manutenção do código ficaria cada vez mais difícil. É nesse ponto que se começa a escrever muita documentação dentro dos métodos.

Quando a herança múltipla cresce demais, as classes e os testes necessários para verificar se os comportamentos estão todos alinhados acabam transformando o código em um "mini monstrinho".

> [!atenção] Cuidado com a herança múltipla
> Continuar aninhando classes e acrescentando argumentos torna o código cada vez mais difícil de manter. Use esse tipo de comportamento com muito cuidado.

### MRO: a ordem de resolução dos métodos

Outro ponto importante da herança múltipla é como o Python organiza as classes envolvidas. Para isso, ele usa o conceito de **MRO**.

> [!definicao] MRO (Method Resolution Order)
> É a ordem de resolução dos métodos: a sequência de classes que o Python percorre para encontrar os atributos e métodos de uma classe.

#### Preparando o exemplo: o construtor do ornitorrinco

Antes de consultar a MRO, o exemplo ganha um inicializador explícito na classe `Ornitorrinco`. Ele pede a cor do bico, a cor do pelo e o número de patas; a ordem dos argumentos fica a gosto de quem escreve.

O `kwargs` pode ser retirado daqui, porque o que se precisa são esses argumentos, repassados à chamada de `super()`:

```python
def __init__(self, cor_bico, cor_pelo, nro_patas):
    super().__init__(cor_pelo=cor_pelo, cor_bico=cor_bico, nro_patas=nro_patas)
```

Ao instanciar a classe, tudo continua funcionando. O que se fez foi apenas definir um construtor que, por padrão, já estava definido, tanto que o código funcionava antes dele.

#### Consultando a MRO

Para ver a ordem de resolução, basta chamar `mro()` na classe:

```python
print(Ornitorrinco.mro())
```

O resultado mostra a ordem em que o Python lê as classes para encontrar os atributos e métodos do ornitorrinco:

```mermaid
flowchart LR
    A["Ornitorrinco"] --> B["Mamifero"]
    B --> C["Ave"]
    C --> D["Animal"]
    D --> E["object"]
```

A lógica dessa sequência é a seguinte:

- `Ornitorrinco`: a classe filha, onde a busca começa;
- `Mamifero`: a primeira classe pai, na ordem em que aparece na definição da classe;
- `Ave`: a segunda classe pai;
- `Animal`: a classe avó;
- `object`: por fim, a classe de onde partem todas as outras.

### O que a MRO significa na prática

Tome como exemplo o método `__str__`. O Python primeiro o procura em `Ornitorrinco`. Se não encontra, sobe e procura em `Mamifero`: se o método estiver lá, executa o do mamífero. Se não estiver, vai para a classe `Ave` e, não o encontrando ali também, sobe por fim para `Animal`.

#### Definindo `__str__` em `Ave`

Para comprovar, define-se o método na classe `Ave`, retornando um texto fixo:

```python
def __str__(self):
    return "Ave"
```

Ao executar, com os outros `print` retirados para não poluir a saída, aparece `Ave`. O Python deixou de usar a representação definida em `Animal`, porque encontrou o método antes, em `Ave`.

#### Definindo `__str__` em `Mamifero`

Em seguida, a implementação é copiada para `Mamifero`, desta vez pedindo para exibir o nome da classe. O resultado é `Ornitorrinco`, e não `Mamifero`. Isso acontece porque a instância é um ornitorrinco, e portanto o nome exibido é o da classe dessa instância.

Para não restar dúvida sobre qual método foi executado, o retorno é trocado de propósito por um texto fixo:

```python
def __str__(self):
    return "Mamifero"
```

Agora a saída é `Mamifero`. O `__str__` de `Ave` não foi apagado: ele continua lá, mas o de `Mamifero` é encontrado primeiro. A ordem da MRO está sendo respeitada.

#### Definindo `__str__` em `Ornitorrinco`

Pela mesma lógica, se o método for definido na própria classe `Ornitorrinco`, é ele que deve ser retornado, já que a busca começa pela classe filha:

```python
def __str__(self):
    return "Ornitorrinco"
```

A tabela reúne os testes e a implementação usada em cada caso:

| Onde `__str__` está definido | Implementação usada |
|---|---|
| `Animal` | a de `Animal` |
| `Animal` e `Ave` | a de `Ave` |
| `Animal`, `Ave` e `Mamifero` | a de `Mamifero` |
| `Animal`, `Ave`, `Mamifero` e `Ornitorrinco` | a de `Ornitorrinco` |

Com o `__str__` definido também em `Ornitorrinco`, o Python não precisa mais buscar o método em `Ave`, nem em `Mamifero`, nem usar a representação completa que está em `Animal`: ele tem que trazer o da própria classe. Ao executar, é exatamente isso que acontece, e o resultado é `ornitorrinco`.

### Como consultar o MRO

O **MRO** mostra a ordem de resolução que o interpretador Python utiliza para encontrar os atributos e os métodos dentro da classe. Ele é útil quando você executa um método e o Python não está pegando aquele que você queria: consultando a ordem, dá para ver onde ele procura primeiro.

Além da forma já vista, existe uma segunda maneira de consultá-lo, chamando o método `mro()` diretamente na classe:

```python
Ornitorrinco.mro()
```

O retorno é o mesmo nas duas formas, nesta ordem:

- `Ornitorrinco`
- `Mamifero`
- `Ave`
- `Animal`
- `object`

> [!atenção] O `mro()` é chamado na classe
> Ele é um método de classe, e não um método da instância. Por isso, a chamada é sempre feita em `Ornitorrinco`, e não no objeto criado a partir dela.

Esse é o conceito de herança dentro do Python, tanto a herança simples quanto a herança múltipla.

### Cuidado com a herança múltipla

A herança múltipla aumenta muito a complexidade do código. Por isso, tem que ser usada com cautela e cuidado.

Ainda assim, é um conceito bastante utilizado em programação, inclusive no Django, que será visto mais para frente no curso. A diferença é que, nesses casos, ela aparece em pequenas adesões, por meio dos mixins.

### Mixins

> [!definicao] Mixin
> Classe que define algo específico que tem que fazer, faz só aquilo e é incorporada a outras classes para adicionar comportamento a elas.

Como exemplo, podemos criar um **mixin** chamado `FalarMixin`, que implementa um único método, `falar`. A classe `Ornitorrinco` simplesmente estende esse mixin, junto com as classes que já herdava:

```python
class FalarMixin:
    def falar(self):
        return "Oi, estou falando"


class Ornitorrinco(Mamifero, Ave, FalarMixin):
    ...
```

A partir daí, o ornitorrinco passa a ter o comportamento de falar, e o método pode ser chamado no objeto:

```python
print(ornitorrinco.falar())
```

O resultado é:

```text
Oi, estou falando
```

Um detalhe do exemplo: o método `falar` usa `return`, e não `print`, porque o `print` já é feito na hora da chamada.

#### Por que o mixin é mais tranquilo de usar

O `FalarMixin` não está fortemente acoplado às outras classes. Por isso, não importa muito a ordem em que ele entra na herança, se antes ou depois de `Mamifero`. Ele apenas define um método que faz uma determinada ação.

Dessa forma, vamos incorporando comportamentos às nossas classes sem depender tanto da ordem de resolução.

#### Mixins no Django

O mixin é um conceito muito forte no Django, que tem vários deles para auxiliar na construção de aplicações web. O assunto será visto com mais calma mais para frente no curso, principalmente na parte de Django.

Por enquanto, o importante é encaixar a ideia: é o mecanismo da herança que permite implementar mixins, uma prática muito comum.

Os Mixins são uma implementação muito comum no mundo Python.

### Como praticar herança

O código incorporado (*embed*) desta aula e os demais arquivos de exemplo ficam disponíveis no repositório do curso. Herança é um assunto extremamente importante, por isso vale baixar esses arquivos, executá-los e refazer os exemplos, principalmente os de **herança múltipla**, parte que concentrou muita coisa nova.

A dificuldade inicial costuma variar conforme a experiência de quem estuda:

- **Python como primeira linguagem:** para quem não tem familiaridade com outra linguagem de programação, o assunto pode parecer muito complicado no momento em que uma classe começa a estender várias outras. No começo é assim mesmo. Quanto mais se usa e se treina a herança, mais comum ela fica, até virar "feijão com arroz".
- **Experiência com linguagens que não permitem herança múltipla:** o que pode soar estranho é o recurso `args`, usado nos exemplos para fazer a extensão dos atributos. Aqui também o caminho é treinar: fazer algumas modificações no código e ver como ele se comporta, para fixar um conceito que pode ser novo.

Se surgirem dúvidas durante os testes, o canal para tirá-las é o Discord do curso, onde a equipe responde às perguntas e acompanha os exercícios e o aprendizado.
