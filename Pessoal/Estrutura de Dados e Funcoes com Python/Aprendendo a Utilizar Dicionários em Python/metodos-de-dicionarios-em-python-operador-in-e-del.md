---
titulo: "Métodos de dicionários em Python, operador in e del"
tags: [python, estruturas-de-dados, operadores, fundamentos, estudo]
data: 2026-12-22
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 13
conceitos: [Métodos da classe dict, Acesso seguro a chaves com get, Exceção KeyError, Cópia de dicionários com copy, "Remoção de itens com pop, popitem e del", Adição condicional com setdefault, Atualização de dicionários com update, Verificação de chaves com in]
---

# Métodos de dicionários em Python, operador in e del

> [!resumo] Do que se trata
> A aula apresenta os métodos da classe dict para limpar, copiar, criar chaves e acessar valores: clear, copy, fromkeys, get, items, keys e values. Mostra também como remover itens com pop e popitem, adicionar um valor só quando a chave não existe com setdefault e atualizar um dicionário com outro usando update. Por fim, ensina a verificar se uma chave existe com o operador in, inclusive em dicionários internos, a remover valores ou o dicionário inteiro com del e a praticar o conteúdo.

## Para lembrar

- **Acessar com colchetes uma chave que não existe lança KeyError e para o programa; o get é a forma segura de buscar a chave.**
- **dict.fromkeys(\["nome", "telefone"]) cria as chaves com valor None, a menos que se informe um valor padrão.**
- **pop("chave") remove a chave e retorna o valor dela; se a chave não existir, gera erro, a não ser que um valor padrão seja passado como segundo argumento.**
- **update troca o valor das chaves que já existem no dicionário original e acrescenta as que não existem.**
- **O operador in aplicado diretamente ao dicionário verifica se a chave existe e retorna True ou False; para um dicionário interno, acessa-se primeiro a chave externa.**

## O que esta nota responde

- Como acessar uma chave de um dicionário em Python sem o programa parar se ela não existir?
- Qual é a diferença entre usar o pop com e sem valor padrão?
- O que acontece com as chaves que já existem quando uso o update em um dicionário?

## Conceitos

**Métodos da classe dict** · **Acesso seguro a chaves com get** · **Exceção KeyError** · **Cópia de dicionários com copy** · **Remoção de itens com pop, popitem e del** · **Adição condicional com setdefault** · **Atualização de dicionários com update** · **Verificação de chaves com in**

## Mapa da aula

| Assunto | Prova |
|---|---|
| clear, copy, fromkeys e acesso direto | ▪▪ |
| get, items, keys, pop e popitem | ▪▪ |
| popitem, setdefault, update e values | ▪▪ |
| Iterar valores, in e del | ▪▪ |
| Resultado do del e como praticar | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **clear** | Apaga todos os valores de um dicionário. |
| **copy** | Tira uma cópia do dicionário; a cópia passa a ser outro dicionário. |
| **fromkeys** | Cria várias chaves de uma vez só, sem valor vinculado (None) ou com um valor padrão. |
| **get** | Serve para buscar uma chave quando não se tem certeza de que ela existe no dicionário; o segundo argumento é um valor default, devolvido caso a chave não seja encontrada. |
| **items** | Retorna uma lista de tuplas, muito útil com o comando for para iterar sobre os valores do dicionário. |
| **keys** | Retorna somente as chaves do dicionário. |
| **pop** | Remove uma chave do dicionário e retorna o valor que estava associado a ela. |
| **popitem** | Vai retirando os itens do dicionário na sequência, sem que se informe a chave. |
| **setdefault** | Coloca um valor no dicionário apenas quando a chave ainda não está lá; se ela já existe, retorna o valor existente e não o altera. |
| **update** | Atualiza um dicionário com outro dicionário, passado por parâmetro. |

## Pegadinhas

- Acessar chave inexistente com colchetes lança KeyError e para o programa; get com valor default devolve esse default.
- O default do get só vale quando a chave não existe; se ela existe, volta o valor do dicionário.
- pop sem valor padrão gera erro se a chave não existe; com valor padrão, retorna esse valor sem erro.
- pop recebe a chave e aceita valor padrão; popitem não recebe nem chave nem default e gera KeyError se o dicionário estiver vazio.
- Se a chave já existe, setdefault não altera o valor; update troca o valor antigo pelo novo.
- update não mescla o dicionário interno: troca o valor inteiro da chave, e por isso guilherme@gmail.com perde o telefone e fica só com nome.

## Teste-se

> [!question]- O que acontece ao acessar com colchetes uma chave que não existe?
> O Python lança um KeyError e o programa para.

> [!question]- O que dicionario.get("chave", {}) retorna?
> O valor da chave, se ela existir. Se não existir, retorna o dicionário vazio.

> [!question]- Qual a diferença entre pop e popitem?
> O pop remove a chave informada e retorna o valor dela, aceitando um valor padrão. O popitem não recebe chave nem default e vai retirando os itens na sequência.

> [!question]- contato = {"nome": "Guilherme"}. O que muda após contato.setdefault("nome", "Giovana")?
> Nada. Como a chave nome já existe, o valor continua Guilherme.

> [!question]- O que o update faz com chaves que já existem e com as que não existem?
> Nas que já existem, troca o valor antigo pelo novo. As que não existem são adicionadas com o seu valor.

> [!question]- Qual a diferença entre del contato\["chap@gmail.com"] e del contatos?
> O primeiro remove só aquela chave com o seu valor. O segundo apaga o dicionário inteiro.

## Conteúdo

### Métodos da classe `dict`

Os dicionários têm métodos próprios para limpar, copiar, criar chaves e acessar valores.

### `clear`: limpar o dicionário

O método `clear` apaga todos os valores de um dicionário. Ele serve para quando se quer limpar o dicionário.

Para usá-lo, basta escrever a variável do dicionário já declarado, seguida de `.clear()`:

```python
contatos.clear()
```

### `copy`: copiar sem alterar o original

O método `copy` tira uma cópia do dicionário. Ele é idêntico aos outros `copy` já vistos, tanto na lista quanto nas outras estruturas.

```python
copia = contatos.copy()
```

Aqui, `contatos` é um dicionário na memória. Quando a cópia é criada e armazenada em `copia`, ela passa a ser **outro dicionário**.

> [!exemplo] Alterando só a cópia
> Inicialmente, `contatos` tem uma chave, e o valor dessa chave é um dicionário com dois atributos: nome e telefone.
>
> Depois de criar a cópia, altera-se nela o valor relacionado a essa chave. O novo valor é um dicionário que só tem a chave `nome`, e o conteúdo já não é "Guilherme", e sim "Gui".
>
> Ao exibir os dois, acessando a mesma chave:
> - `contatos` retorna o nome Guilherme e o telefone, tudo como estava;
> - `copia` retorna o dicionário novo, só com o nome "Gui".
>
> A chave é a mesma, porém o dicionário vinculado a ela como valor é diferente.

Por isso, o `copy` é indicado quando você tem um dicionário e quer manipulá-lo, mas não quer alterar os dados do original.

### `fromkeys`: criar várias chaves de uma vez

O método `fromkeys` cria chaves para você. Ele é útil quando se quer adicionar novas chaves de uma vez só em um dicionário, e atende a duas situações:

| Situação | O que você informa | Valor das chaves |
|---|---|---|
| Criar as chaves sem vincular nenhum valor | A lista de chaves | `None` |
| Criar as chaves com um valor padrão | A lista de chaves e o valor padrão | O valor padrão informado |

Na primeira situação, você passa uma lista com as chaves que quer adicionar, e o método as cria com o valor `None`:

```python
dict.fromkeys(["nome", "telefone"])
```

Na segunda, você cria um conjunto de chaves e já coloca um valor padrão nelas. No exemplo da aula, as chaves `nome` e `telefone` são criadas com valor vazio.

O dicionário usado pode ser existente ou não:

- se ele não existir, usa-se a forma do exemplo, `dict.fromkeys(...)`;
- se já existir, usa-se o nome do seu dicionário no lugar de `dict`.

### `get`: outra forma de acessar valores

O método `get` é uma segunda forma de acessar valores dentro do dicionário. Para entender sua utilidade, vale observar primeiro o problema da forma padrão.

A forma padrão é acessar diretamente pelo nome da chave, entre colchetes:

```python
contatos["chave"]
```

O problema aparece quando o nome informado não existe no dicionário: nesse caso, o Python lança uma **exceção**, assunto que será visto mais adiante na trilha.

> [!atenção] Acessar uma chave inexistente para o programa
> Se a chave não existir no dicionário, o acesso direto lança uma exceção, e isso faz com que o programa pare.

A aula demonstra isso com um erro proposital, em um dicionário que tem `nome` e `telefone`:

- com a linha do acesso direto à chave inexistente ativa, o programa para e lança um `KeyError`, dizendo que não encontrou a chave;
- com essa linha comentada, o código todo é executado normalmente.

O problema é justamente esse erro: ele acontece quando o programa tenta acessar uma chave que não existe no dicionário, e interrompe a execução.

### Buscar uma chave com segurança: `get`

O método **`get`** serve para buscar uma chave quando não se tem certeza de que ela existe no dicionário. É um método muito útil e bastante utilizado.

Entre parênteses, ele recebe:

- **primeiro argumento:** a chave que se está buscando;
- **segundo argumento:** um valor default, devolvido caso a chave não seja encontrada.

O segundo argumento é uma funcionalidade adicional do `get`. Com ele, você escolhe o que será retornado na ausência da chave. Pode ser, por exemplo, um dicionário vazio:

```python
dicionario.get("chave", {})
```

Essa instrução equivale a dizer: "tente buscar a chave para mim; se não encontrar, retorne um dicionário vazio".

O valor default só entra em cena quando a chave não existe. Se ela existe, o `get` respeita o que está no dicionário e retorna o valor dela, não o dicionário vazio. Essa é a diferença entre os dois exemplos da aula: a chamada é a mesma, mas em um deles a chave existe.

```mermaid
flowchart LR
    A["get(chave, default)"] --> B{"A chave existe?"}
    B -->|"Sim"| C["Retorna o valor da chave"]
    B -->|"Não"| D["Retorna o valor default"]
```

### Percorrer chaves e valores: `items`

O método `items`, já visto antes, retorna uma lista de tuplas. Ele é muito útil com o comando `for`, quando se quer iterar sobre os valores do dicionário.

### Obter só as chaves: `keys`

Já o método **`keys`** retorna somente as chaves do dicionário. Ele é útil quando você quer saber todas as chaves que o dicionário tem.

Para ver isso na prática, cria-se um novo dicionário com três chaves e imprime-se o resultado de `keys`:

```python
novo_dicionario = {"a": 100, 1: "teste", "b": "Python"}
print(novo_dicionario.keys())
```

O retorno é um iterável, semelhante a uma lista, apenas com as chaves: `"a"`, `1` e `"b"`. Os valores `100`, `"teste"` e `"Python"` não aparecem.

### Remover uma chave: `pop`

O método **`pop`** remove uma chave do dicionário e retorna o valor que estava associado a ela. Você informa a chave e, se ela for encontrada, recebe de volta o valor removido:

```python
dicionario.pop("chave")
```

Se a chave não existir e nenhum valor padrão tiver sido informado, o `pop` gera um erro, porque não encontrou o que remover.

Para mudar esse comportamento, basta passar um valor padrão como segundo argumento, assim como no `get`:

```python
dicionario.pop("chave", "valor padrão")
```

Nesse caso, o `pop` tenta remover a chave e, como não a encontra, retorna o valor informado no segundo argumento, sem erro.

| Situação | `pop` sem valor padrão | `pop` com valor padrão |
|---|---|---|
| A chave existe | Remove e retorna o valor da chave | Remove e retorna o valor da chave |
| A chave não existe | Gera um erro | Retorna o valor padrão |

Por isso, o `pop` com valor padrão é indicado em duas situações:

- quando você quer remover uma chave, mas não tem certeza se ela ainda está no dicionário;
- quando você simplesmente quer remover, sem precisar tratar um eventual erro.

### Remover itens em sequência: `popitem`

O método **`popitem`** é bem parecido com o `pop`. A diferença, basicamente, é que não se informa qual é a chave: ele vai retirando os itens do dicionário na sequência.

O `popitem` não recebe a chave nem um argumento default: ele vai retirando os itens na sequência. Por isso, se o dicionário estiver vazio ou não tiver mais chaves, ele gera um `KeyError`.

### `setdefault`: adicionar um valor só se a chave não existir

O **`setdefault`** é um método muito utilizado no dia a dia. Ele serve para colocar um valor no dicionário apenas quando a chave ainda não está lá:

- se a chave **não existe** no dicionário, ele a adiciona com o valor informado;
- se a chave **já existe**, ele retorna o valor que está no dicionário e não o altera.

```mermaid
flowchart LR
    A["setdefault(chave, valor)"] --> B{"A chave existe?"}
    B -->|"Sim"| C["Retorna o valor existente, sem alterar"]
    B -->|"Não"| D["Adiciona a chave com o valor informado"]
```

#### Quando a chave já existe

No exemplo, o dicionário `contato` tem a chave `nome` com o valor `Guilherme`. Em seguida, o `setdefault` é chamado com a chave `nome` e o valor `Giovana`:

```python
contato = {"nome": "Guilherme"}
contato.setdefault("nome", "Giovana")
print(contato)
```

Como a chave `nome` já existe, ela não é criada de novo nem tem o valor trocado para `Giovana`. Ao executar, o dicionário continua com `Guilherme`.

#### Quando a chave não existe

Já a chave `idade` não existe nesse dicionário. O esperado, portanto, é que o método a adicione com o valor `28`:

```python
contato.setdefault("idade", 28)
print(contato)
```

Ao executar, `idade` aparece no final do dicionário com o valor `28`.

#### Por que ele é útil

Imagine uma parte do código em que você precisa adicionar um valor, mas somente caso ele ainda não exista. Sem o `setdefault`, seria preciso percorrer as chaves do dicionário e fazer um `if` para ver se ela está lá ou não.

Existe um jeito mais elegante de verificar se uma chave está no dicionário, que será visto adiante. Mas, para nem precisar fazer essa verificação, usa-se diretamente o `setdefault`, uma maneira muito mais elegante de colocar um valor no dicionário caso ele não exista.

### `update`: atualizar um dicionário com outro

O **`update`**, como o próprio nome sugere, atualiza um dicionário com outro dicionário, passado por parâmetro. O resultado depende de as chaves do novo dicionário já existirem ou não no original.

No exemplo, o dicionário `contatos` tem a chave `guilherme@gmail.com`, cujo valor é outro dicionário, com `nome` e `telefone`.

**Chave que já existe.** O novo dicionário passado ao `update` tem a mesma chave, `guilherme@gmail.com`, mas com um valor diferente: em vez de `nome` e `telefone`, ele tem só `nome`. Como a chave já existe, o `update` atualiza o valor dela. Assim, o dicionário interno que tinha duas chaves é trocado pelo que tem uma chave só.

**Chave que não existe.** Se o novo dicionário traz chaves que não existem no original, o `update` as acrescenta a ele. No exemplo, o novo dicionário traz a chave `giovanna@gmail.com`. Depois da atualização, `contatos` passa a ter `guilherme@gmail.com` e `giovanna@gmail.com`.

| Situação da chave | O que o `update` faz | Resultado no exemplo |
|---|---|---|
| Já existe no original | Troca o valor antigo pelo novo | `guilherme@gmail.com` passa a ter só `nome` |
| Não existe no original | Adiciona a chave e o seu valor | `giovanna@gmail.com` passa a fazer parte de `contatos` |

### `values`: obter só os valores

Para entender o `values`, vale relembrar o `keys`, que retorna todas as chaves do dicionário. No exemplo, são elas:

- `guilherme@gmail.com`
- `giovanna@gmail.com`
- `chapp@gmail.com`
- `melanie@gmail.com`

O **`values`**, ao contrário do `keys`, não retorna as chaves, mas todos os valores amarrados a elas. Nesse caso, ele retornaria todos os dicionários associados a essas chaves.

```python
contatos.keys()
contatos.values()
```

Ele é muito útil quando você não precisa saber a chave e quer simplesmente iterar sobre todos os valores.

Esse método, portanto, serve para iterar sobre todos os valores que o dicionário guarda em suas chaves.

### Verificando se uma chave existe com `in`

O operador **`in`** verifica se um valor está em uma sequência. No caso dos dicionários, ele é a forma elegante de saber se determinado valor é uma chave.

#### Como seria sem o `in` no dicionário

Para entender por que ele é elegante, vale imaginar a verificação sem ele. O caminho seria mais ou menos este:

- chamar `contato.keys()`, para obter a lista de chaves;
- procurar a chave desejada dentro dessa lista.

O próprio `in` também funciona com listas, como já vimos. Além dele, as listas têm alguns métodos, que ainda serão estudados, capazes de ajudar nessa busca:

- **`count`**: conta o número de referências de uma determinada chave. Bastaria um `if` sobre o resultado: se há referência, a chave existe e o programa segue. É provavelmente a opção mais fácil das duas.
- **`index`**: tenta encontrar o valor na lista. O resultado seria guardado em uma variável, para depois verificar se a chave foi encontrada.

Daria para fazer dessa forma, mas é bastante código para uma verificação simples. Por isso, em Python, usa-se o operador `in` diretamente no dicionário.

#### Usando o `in` no dicionário

Os dois primeiros exemplos procuram uma chave no dicionário `contato`:

```python
"guilherme@gmail.com" in contato
"mega@gmail.com" in contato
```

Os dois seguintes procuram no dicionário interno. A diferença é que primeiro se acessa a chave `guilherme@gmail.com` e, depois, a verificação é feita no dicionário amarrado a ela:

```python
"idade" in contato["guilherme@gmail.com"]
"telefone" in contato["guilherme@gmail.com"]
```

| Chave procurada | Onde se procura | A chave existe? | Resultado |
|---|---|---|---|
| `guilherme@gmail.com` | dicionário `contato` | Sim | `True` |
| `mega@gmail.com` | dicionário `contato` | Não | `False` |
| `idade` | dicionário interno de `guilherme@gmail.com` | Não | `False` |
| `telefone` | dicionário interno de `guilherme@gmail.com` | Sim | `True` |

Com isso, verificar a existência de uma chave em um dicionário fica bem simples.

### Removendo valores com `del`

O **`del`** é outra forma de tirar um valor do dicionário, além dos métodos de remoção já vistos. Seu uso é simples: basta passar para ele o objeto que se quer remover.

```python
del contato["guilherme@gmail.com"]["telefone"]
del contato["chap@gmail.com"]
```

Cada instrução remove algo em um nível diferente:

- a primeira remove apenas o `telefone`, que está no dicionário interno de `guilherme@gmail.com`;
- a segunda remove a chave `chap@gmail.com` inteira, ou seja, a dupla completa de chave e valor.

> [!exemplo] Conferindo o resultado
> O dicionário começou com quatro chaves e deve terminar com três, porque `chap@gmail.com` foi removida.
> Já `guilherme@gmail.com` continua no dicionário, mas não deve mais ter o `telefone` dentro dele.

Depois das duas remoções, o contato `guilherme@gmail.com` não deve mais ter, dentro do seu dicionário, a chave de telefone. Ao imprimir o resultado, é isso que aparece: a chave `guilherme@gmail.com` continua existindo, mas o dicionário dela só tem o nome. Todos os outros dicionários continuam com telefone, com exceção do de Guilherme.

É dessa forma que se exclui utilizando o `del`: ele serve tanto para remover uma chave de um dicionário interno quanto para remover uma chave inteira do dicionário principal.

### Apagando o dicionário inteiro

A título de curiosidade, o `del` também pode ser aplicado diretamente ao dicionário, sem indicar nenhuma chave:

```python
del contatos
```

> [!atenção] `del contatos` apaga tudo
> Nesse caso, não é uma chave que é removida: o dicionário inteiro é apagado.

### Como praticar o conteúdo da aula

O dicionário é uma estrutura de dados muito rica, com bastante conteúdo. Por isso, vale estudar com o código em mãos:

- acesse o repositório e baixe o código;
- releia os slides, pausando a aula quando precisar;
- brinque com os exemplos, fazendo alterações neles;
- anote as dúvidas que surgirem e leve-as ao Discord, onde é possível receber ajuda.

A recomendação de brincar com os exemplos existe justamente para isto: é alterando o código que as dúvidas surgem.

---

## Revisão da transcrição

> [!quote]- 1 frase(s) descartadas como ruído de vídeo (inscrição, saudação, despedida)
> - Valeu e até a próxima.
