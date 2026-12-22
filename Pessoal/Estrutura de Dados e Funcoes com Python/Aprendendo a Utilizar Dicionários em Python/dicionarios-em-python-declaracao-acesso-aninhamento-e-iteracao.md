---
titulo: "Dicionários em Python: declaração, acesso, aninhamento e iteração"
tags: [python, estruturas-de-dados, fundamentos, conceitos, estudo]
data: 2026-12-22
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 10
conceitos: [Dicionário, Par de chave e valor, Imutabilidade da chave, Construtor dict, Acesso e atribuição por colchetes, Dicionários aninhados, Iteração com o método items, Unicidade das chaves]
---

# Dicionários em Python: declaração, acesso, aninhamento e iteração

> [!resumo] Do que se trata
> A aula apresenta o dicionário como um conjunto não ordenado de pares de chave e valor, explica o que pode ser chave e o que pode ser valor e mostra como declará-lo com {} ou com o construtor dict. Em seguida, ensina a adicionar chaves, acessar e sobrescrever valores usando colchetes e a trabalhar com dicionários aninhados em vários níveis, com o exemplo de um dicionário de contatos. Por fim, compara a iteração direta com a iteração pelo método items e reforça que as chaves não se repetem.

## Para lembrar

- **A chave de um dicionário precisa ser um objeto imutável, como string ou tupla; o valor pode ser de qualquer tipo, mutável ou imutável.**
- **{"nome": "Guilherme", "idade": 28} e dict(nome="Guilherme", idade=28) são declarações equivalentes.**
- **Para adicionar um par a um dicionário existente, coloca-se a nova chave entre colchetes e atribui-se o valor com o sinal de igual: pessoa\["telefone"] = valor.**
- **Em dicionários aninhados, o acesso é feito um nível por vez, acrescentando a chave de cada nível entre colchetes.**
- **Iterar diretamente sobre um dicionário retorna apenas as chaves; com o método items, cada passagem entrega a chave e o valor.**

## O que esta nota responde

- Como declaro um dicionário em Python e adiciono uma nova chave a ele?
- Como acesso um valor que está dentro de um dicionário aninhado?
- Qual é a diferença entre iterar direto no dicionário e usar o método items?

## Conceitos

**Dicionário** · **Par de chave e valor** · **Imutabilidade da chave** · **Construtor dict** · **Acesso e atribuição por colchetes** · **Dicionários aninhados** · **Iteração com o método items** · **Unicidade das chaves**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Conceito, declaração e adição de chaves | ▪▪ |
| Leitura, sobrescrita e dicionários aninhados | ▪▪ |
| Acesso multinível e iteração com for | ▪▪ |
| Iteração por chave e chaves únicas | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Dicionário** | Conjunto não ordenado de pares de chave e valor. |
| **Estrutura aninhada** | É uma estrutura dentro da outra. Há, portanto, mais de um nível, um abaixo do outro. |
| **Banco de dados** | Lugar onde armazenamos os dados para recuperá-los no meio do programa. |
| **Iterar sobre o dicionário** | Percorrê-lo com um `for`. |

## Pegadinhas

- A restrição de imutabilidade vale só para a chave; o valor pode ser qualquer objeto, mutável ou imutável.
- Tupla e string podem ser chave; lista não pode, porque é mutável, e o dicionário não será criado.
- No `set`, o que não se repete são os valores; no dicionário, o que não se repete é a chave.
- Com `{}` a chave é escrita como string entre aspas (`"nome": "Guilherme"`); com `dict` ela entra como parâmetro, sem aspas (`nome="Guilherme"`). As duas declarações são equivalentes.
- Chave entre colchetes sem atribuição lê o valor; com atribuição do lado direito, cria a chave ou sobrescreve o valor.
- Atribuir a uma chave que já existe não cria um segundo item: sobrescreve o valor que estava lá.

## Teste-se

> [!question]- O que pode ser chave e o que pode ser valor em um dicionário?
> A chave precisa ser um objeto imutável, como uma string ou uma tupla. O valor pode ser qualquer tipo de objeto, mutável ou imutável.

> [!question]- Quais são as duas formas de declarar um dicionário?
> Com os caracteres de chaves, `{}`, ou com o construtor `dict`. Por exemplo, `{"nome": "Guilherme", "idade": 28}` equivale a `dict(nome="Guilherme", idade=28)`.

> [!question]- O que acontece ao atribuir um valor a uma chave nova e a uma que já existe?
> Se a chave é nova, o dicionário cria essa chave. Se já existe, o valor dela é sobrescrito.

> [!question]- O que faz cada colchete em `contatos[email]["telefone"]`?
> O primeiro acessa a chave de e-mail em `contatos` e retorna o dicionário interno. O segundo acessa a chave `telefone` desse dicionário retornado.

> [!question]- Em `for chave in contatos`, o que a variável `chave` contém e como se obtém o valor?
> Ela contém somente a chave do registro. Para obter o valor, usa-se `contatos[chave]`.

> [!question]- O que o método `items` retorna, segundo a aula, e por que preferi-lo no `for`?
> Retorna uma lista de tuplas, em que o primeiro elemento é a chave e o segundo é o valor. O resultado é o mesmo da iteração direta, mas de um jeito mais declarativo e legível.

## Conteúdo

### Dicionários em Python: visão geral

O tema desta aula é o dicionário e tudo o que o envolve no Python: declarar, utilizar, acessar os valores, apagar valores, apagar o dicionário inteiro e outras operações.

Os pré-requisitos são ter o Python e o VS Code instalados.

O percurso tem duas etapas:

- **Entendimento geral do dicionário:** o conceito, para que ele serve, como se declara e como se assemelha às outras estruturas do Python.
- **Métodos da classe `dict`:** as operações que a classe oferece.

### O que é um dicionário

> [!definicao] Dicionário
> Conjunto não ordenado de pares de chave e valor.

O **dicionário** se diferencia das outras estruturas do Python porque sempre trabalha com uma "casadinha": cada chave vem acompanhada de um valor. Ele se aproxima do `set` por também exigir unicidade, mas, no dicionário, o que não se repete é a chave.

| Estrutura | Como organiza os dados |
|---|---|
| Lista | Estrutura sequencial de objetos |
| Tupla | Estrutura sequencial de objetos, como a lista |
| `set` | Conjunto de valores únicos, não repetidos |
| Dicionário | Pares de chave e valor, com chaves únicas |

### O que pode ser chave e o que pode ser valor

As duas partes do par seguem regras diferentes:

- **Chave:** precisa ser um objeto imutável. Uma string ou uma tupla, por exemplo, são objetos imutáveis e, por isso, podem ser chaves válidas.
- **Valor:** pode ser qualquer tipo de objeto, mutável ou imutável.

> [!atenção] A chave tem que ser imutável
> Se você tentar usar como chave um valor mutável, como uma lista, o dicionário não será criado. O Python obriga que a chave seja imutável.

### Como declarar um dicionário

Há duas formas de declarar um dicionário: com os caracteres de chaves, `{}`, ou com o construtor `dict`, que é a classe dos dicionários no Python.

#### Com chaves `{}`

Nesta forma, abrimos e fechamos chaves e escrevemos os pares dentro delas. No exemplo, a variável `pessoa` recebe um dicionário com dois pares:

```python
pessoa = {"nome": "Guilherme", "idade": 28}
```

No primeiro par, a chave é a string `"nome"` e o valor associado a ela é `"Guilherme"`. Portanto, para recuperar o valor `"Guilherme"`, é preciso lembrar que existe a chave `"nome"`.

O segundo par segue a mesma lógica: a chave `"idade"` está associada ao valor `28`.

#### Com o construtor `dict`

A mesma declaração pode ser feita com a classe `dict`. Em vez de usar o caractere de chaves, passamos dois parâmetros entre parênteses: `nome`, igual a `"Guilherme"`, e `idade`, igual a `28`.

```python
pessoa = dict(nome="Guilherme", idade=28)
```

As chaves são as mesmas, `nome` e `idade`, e os valores também, `"Guilherme"` e `28`. Por isso, as duas declarações são equivalentes.

### Como adicionar uma chave a um dicionário existente

Quando o dicionário já foi criado, é possível acrescentar um novo par a ele. Para isso, escrevemos o nome do dicionário, colocamos a nova chave entre colchetes e atribuímos o valor com o sinal de igual.

No exemplo, o dicionário `pessoa` recebe a chave `"telefone"`: a expressão `pessoa["telefone"]` é igualada ao número de telefone que se quer guardar.

Ao final, o dicionário passa a ter três chaves: `"nome"`, `"idade"` e `"telefone"`. Todas são valores imutáveis, como a regra exige.

### Como acessar os dados do dicionário

A sintaxe de acesso é muito uniforme dentro do Python. Assim como na adição de um novo valor, usamos o nome do dicionário e, entre colchetes, a chave.

### Acessando os valores de um dicionário

Para acessar um valor do dicionário, a lógica é a mesma usada para adicionar um novo: o nome da chave vai entre colchetes. A diferença em relação ao exemplo anterior, o do telefone, é que agora não existe a atribuição do lado direito.

Por isso, quando a chave aparece entre colchetes sem uma atribuição, significa que estamos tentando **ler** o valor dela. Com o dicionário já declarado, dá para fazer isso com as chaves `nome`, `idade` e `telefone`, e cada acesso retorna o valor correspondente:

```python
dicionario["nome"]
dicionario["idade"]
dicionario["telefone"]
```

### Sobrescrevendo valores

Também é possível acessar uma chave não para recuperar o valor, mas para sobrescrever o que está guardado nela. Nesse caso, a atribuição volta a aparecer do lado direito:

```python
dicionario["nome"] = "Maria"
dicionario["idade"] = 18
```

O telefone é substituído da mesma forma, com a atribuição de um novo valor à chave `telefone`. No dicionário final, os três valores aparecem trocados:

| Chave | Valor anterior | Valor final |
| --- | --- | --- |
| `nome` | Guilherme | Maria |
| `idade` | 28 | 18 |
| `telefone` | telefone original | novo telefone |

Portanto, seja para ler, seja para alterar um valor, a forma de acesso é sempre a mesma:

- o nome da variável que armazena o dicionário;
- a abertura e o fechamento de colchetes;
- o nome da chave entre esses colchetes.

### Dicionários aninhados

As estruturas aninhadas, que já apareceram bastante em listas e tuplas, também são possíveis com dicionários.

> [!definicao] Estrutura aninhada
> É uma estrutura dentro da outra. Há, portanto, mais de um nível, um abaixo do outro.

Podemos ter um dicionário dentro de outro porque os valores aceitam qualquer tipo de objeto, imutável ou mutável.

> [!atenção] A restrição vale só para a chave
> A única restrição do dicionário é que a chave tem que ser imutável. O valor pode ser qualquer coisa, mutável ou imutável.

#### Por que usar um dicionário aninhado

Nas listas, o aninhamento serve para ter uma matriz. No caso do dicionário, ele é um conceito bem poderoso, e a comparação com um banco de dados ajuda a entender o motivo.

Um **banco de dados**, assunto que ainda não foi estudado até aqui, é um lugar onde armazenamos os dados para recuperá-los no meio do programa. O dicionário tem uma estrutura muito parecida com essa, pois também serve para armazenar valores.

#### Exemplo: um dicionário de contatos

Considere um dicionário chamado `contatos`, em que cada chave é uma string de e-mail. Ele armazena quatro registros, cada um com um e-mail diferente. O valor de cada registro é um novo dicionário, que guarda o nome e o telefone daquele contato.

```mermaid
flowchart LR
    A["contatos"] --> B["chave: e-mail do contato"]
    B --> C["valor: novo dicionário"]
    C --> D["chave: nome"]
    C --> E["chave: telefone"]
```

#### Acessando um valor do dicionário interno

Para acessar um dado do dicionário mais interno, basta colocar a primeira chave entre colchetes e, em seguida, novamente entre colchetes, a chave desejada do dicionário interno. Se `email` for a variável que guarda o e-mail do contato, o acesso ao telefone fica assim:

```python
contatos[email]["telefone"]
```

Por partes, acontece o seguinte:

- **Primeiro colchete:** acessa a chave de e-mail em `contatos`. O valor dessa chave é um novo dicionário, e é ele que é retornado.
- **Segundo colchete:** acessa um valor desse dicionário retornado. Como já vimos, para acessar o valor de um dicionário é preciso informar o nome da chave. Aqui é passada a chave `telefone`, que é válida para ele.

Podemos aninhar quantos dicionários quisermos. Seria possível, por exemplo, acrescentar mais uma nova chave no final.

Um dicionário também pode ter, em uma nova chave, outro dicionário alinhado com ele, e o acesso continua sendo feito normalmente, pelo nome da chave.

### Acessando dicionários alinhados em vários níveis

No exemplo dos contatos, dá para adicionar ao registro uma nova chave, chamada `extra`. O valor dessa chave é outro dicionário, com apenas um elemento: a chave `a` com o valor `1`.

```python
"extra": {"a": 1}
```

Para chegar até esse valor, o acesso é feito um nível por vez. Primeiro, acessa-se `contatos` com a chave do registro desejado, aqui representada por `chave`:

```python
contatos[chave]
```

O retorno é um dicionário. Como o que interessa está dentro de `extra`, acrescenta-se essa chave:

```python
contatos[chave]["extra"]
```

O resultado é, novamente, um dicionário: aquele que foi guardado em `extra`. Para pegar o valor da chave `a`, basta colocar mais um par de colchetes com o nome dela:

```python
contatos[chave]["extra"]["a"]
```

Agora o retorno é o valor `1`.

```mermaid
flowchart LR
    A["contatos"] --> B["registro do contato"]
    B --> C["extra"]
    C --> D["a"]
    D --> E["valor 1"]
```

A lógica é a mesma, não importa quantos níveis existam: cada par de colchetes entra em mais um dicionário. Em termos de funcionalidade, o Python não restringe o acesso, e é possível ter vários dicionários alinhados.

> [!atenção] Funcionar não é o mesmo que ser legível
> A ausência de restrição diz respeito ao acesso aos valores, não à legibilidade do código.

### Iterando sobre um dicionário

Outra maneira de acessar os valores é **iterar** sobre o dicionário, ou seja, percorrê-lo com um `for`. Há duas formas de fazer isso, e ambas produzem o mesmo resultado.

#### Iterando diretamente pelo dicionário

Na primeira forma, coloca-se no `for` o nome do dicionário, e ele traz automaticamente a chave. Com ela, é possível imprimir a própria chave e também o valor, repetindo o nome do dicionário com a chave entre colchetes:

```python
for chave in contatos:
    print(chave, contatos[chave])
```

Essa forma funciona, mas não é a melhor.

#### Iterando com o método `items`

A segunda forma usa o método `items`, que será visto com mais detalhe adiante. Ele retorna uma lista de tuplas, em que o primeiro elemento é a chave e o segundo é o valor:

```python
for chave, valor in contatos.items():
    print(chave, valor)
```

O resultado é igual ao do primeiro `for`, mas obtido de um jeito bem mais declarativo, bonito e legível.

#### O que a iteração direta retorna

Ao executar somente um dos dois `for`, todos os contatos são exibidos, como esperado. Ainda assim, a primeira forma pode causar confusão, e vale entender o que acontece nela.

Ao iterar diretamente sobre o dicionário, o Python passa por ele linha a linha. Só que, a cada passagem, ele não retorna o valor daquela linha: retorna apenas a chave. Por isso, durante a iteração, a variável `chave` contém somente a chave do registro.

Ao iterar diretamente um dicionário, o valor que chega a cada volta é só a chave, ou seja, a primeira string de cada item. Para acessar o valor dessa chave, escreva o nome da variável do dicionário e, entre colchetes, a chave do momento da iteração.

O resultado é o mesmo obtido com a outra forma de percorrer o dicionário. Por isso, percorrer um dicionário também é bem simples, sem muito segredo.

Com isso, fica completa a base do dicionário:

- como criar;
- como ler;
- como acessar os dados;
- como alterar os dados.

### Chaves não se repetem

Falta um último ponto, ligado à criação de dicionários: o que acontece quando se usa uma chave que já existe.

> [!atenção] O dicionário não permite repetir chaves
> Se a chave já existe, uma nova atribuição a ela não cria um segundo item: ela sobrescreve o valor que estava lá.

O dicionário `pessoa` mostra isso na prática. Ele já tem um valor para a chave `nome`, que é `Graeme`. Ao colocar outro valor para `nome`, `Maria`, e mandar exibir o dicionário, o nome aparece trocado de `Graeme` para `Maria`. É o mesmo comportamento já visto em um exemplo da apresentação.

O que acontece na atribuição, portanto, depende de a chave já existir ou não:

| Situação da chave | O que o dicionário faz |
| --- | --- |
| A chave é nova | Cria essa chave no dicionário |
| A chave já existe | Acessa o valor dela e, se houver uma atribuição, sobrescreve esse valor |

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Python 3 → Python`
