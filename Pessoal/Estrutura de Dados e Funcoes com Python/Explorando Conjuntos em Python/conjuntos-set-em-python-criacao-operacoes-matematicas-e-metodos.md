---
titulo: "Conjuntos (set) em Python: criação, operações matemáticas e métodos"
tags: [python, estruturas-de-dados, matematica, fundamentos, conceitos, estudo]
data: 2026-12-22
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 14
conceitos: [Conjunto (set), Elementos únicos, Objeto iterável, União e intersecção, Diferença e diferença simétrica, Subconjunto e superconjunto, Conjuntos disjuntos, Métodos de adição e remoção em set]
---

# Conjuntos (set) em Python: criação, operações matemáticas e métodos

> [!resumo] Do que se trata
> A aula apresenta o set como uma coleção de elementos únicos e mostra como criá-lo com o construtor set() a partir de listas, strings e tuplas ou diretamente com chaves, além de como acessar e percorrer seus dados. Em seguida, relaciona o set aos conjuntos da matemática, com união, intersecção, diferença, diferença simétrica, subconjunto, superconjunto e conjuntos disjuntos. Por fim, cobre os métodos add, clear, copy, discard, pop e remove, o uso de len e in e as situações em que vale usar set.

## Para lembrar

- **Um set é uma coleção de objetos sem elementos duplicados: set(\[1, 2, 3, 1, 3, 4]) resulta em um conjunto com 1, 2, 3 e 4.**
- **O set não garante a ordem dos elementos, então nunca confie na ordem que ele devolve, nem espere receber números ordenados.**
- **A união (union) junta todos os elementos de dois conjuntos, enquanto a intersecção (intersection) devolve só os que estão em ambos: {1, 2, 3} e {2, 3, 4} têm intersecção {2, 3}.**
- **B é superconjunto de A quando todos os elementos de A também estão em B, o que se verifica com issuperset.**
- **O método discard descarta o valor se ele existir e não gera erro se ele não existir; já o pop remove um valor a cada chamada, sem receber argumento.**

## O que esta nota responde

- Como eu elimino os valores duplicados de uma lista em Python?
- Como faço união, intersecção e diferença entre dois conjuntos em Python?
- Qual método uso para tirar um valor de um set sem dar erro se ele não existir?

## Conceitos

**Conjunto (set)** · **Elementos únicos** · **Objeto iterável** · **União e intersecção** · **Diferença e diferença simétrica** · **Subconjunto e superconjunto** · **Conjuntos disjuntos** · **Métodos de adição e remoção em set**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Conceito e criação de conjuntos | ▪▪ |
| Chaves, acesso e iteração no set | ▪▪ |
| Operações matemáticas e subconjunto | ▪▪ |
| Superconjunto, disjuntos e métodos de alteração | ▪▪ |
| pop, remove, len, in e prática | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Conjunto (set)** | Uma coleção de objetos com elementos únicos, ou seja, sem elementos duplicados. |
| **União** | Junta todos os elementos de dois conjuntos em um só. |
| **Intersecção** | A parte em que os dois conjuntos são iguais, ou seja, os elementos que estão dentro de um e também dentro do outro. |
| **Diferença** | Tudo o que existe no seu conjunto e não está no outro. |
| **Diferença simétrica** | Reúne todos os elementos que não estão na intersecção, isto é, os que ficam fora da região em que os conjuntos se tocam. |
| **Subconjunto** | Um conjunto A é subconjunto de B quando todos os elementos de A estão em B, ou seja, pertencem a B. |
| **Superconjunto (superset)** | O contrário do subset: pergunta se um conjunto contém todos os elementos do outro. |
| **Conjuntos disjuntos** | Conjuntos que não se tocam: não há interseção entre eles, ou seja, nenhum elemento de um está presente no outro. |

## Pegadinhas

- O set não garante a ordem: nem a ordem de escrita na criação nem a ordem numérica servem de referência para a ordem em que os elementos aparecem.
- O set não aceita indexação, mas pode ser percorrido com for; para acessar por índice, é preciso convertê-lo antes em lista.
- A diferença depende do conjunto de partida: com A = {1, 2, 3} e B = {2, 3, 4}, A.difference(B) dá {1} e B.difference(A) dá {4}.
- Diferença traz só o que existe no conjunto de partida; diferença simétrica traz o que está fora da intersecção, dos dois lados.
- issubset pergunta se o conjunto está contido no outro; issuperset pergunta se ele contém todos os elementos do outro.
- isdisjoint devolve True quando NÃO há elemento em comum; basta um elemento compartilhado para dar False.

## Teste-se

> [!question]- Como eliminar os valores duplicados de uma lista usando set?
> Basta passar a lista como argumento ao construtor: set(\[1, 2, 3, 1, 3, 4]) resulta em um conjunto com 1, 2, 3 e 4.

> [!question]- O que acontece ao tentar acessar linguagens\[0] em um set, e como resolver?
> Dá erro, porque o objeto do tipo set não é subscritível. A solução é converter o set em lista com list() e só então usar o índice.

> [!question]- Com A = {1, 2, 3} e B = {2, 3, 4}, quais são a intersecção e a diferença simétrica?
> A intersecção é {2, 3}, os elementos que estão nos dois conjuntos. A diferença simétrica é {1, 4}, os que não estão na intersecção.

> [!question]- Se A = {1, 2, 3} e B = {4, 1, 2, 5, 6, 3}, qual deles é o superset?
> B é o superset de A, porque contém todos os elementos de A. Por isso, conjunto_b.issuperset(conjunto_a) devolve True, e o inverso devolve False.

> [!question]- Qual é a diferença entre discard e remove?
> Os dois removem o elemento informado quando ele existe. Se ele não existe, o discard não dá erro e o programa continua, enquanto o remove gera um KeyError.

> [!question]- Como percorrer um set sabendo também o índice de cada elemento?
> Usando a função enumerate dentro do for: for indice, linguagem in enumerate(linguagens).

## Conteúdo

### Conjuntos (`set`)

Chegamos à metade do módulo, e o assunto agora são os conjuntos: o que são e como usar a estrutura de dados `set`. Os pré-requisitos são os já conhecidos: Python e VS Code.

O `set` é menos usado que uma lista ou uma tupla. Mesmo assim, conhecê-lo é um grande diferencial para o programador, porque ele é muito útil. Em linguagens que não implementam conjuntos, fazer o tipo de operação mostrado aqui é um pouco custoso e bem chato.

### O que é um conjunto

> [!definicao] Conjunto (`set`)
> Uma coleção de objetos com elementos únicos, ou seja, sem elementos duplicados.

Para entender o que são **elementos únicos**, imagine uma lista de inteiros com os números 1, 1, 2, 3, 4, 5, 5. Para que ela tivesse apenas números únicos, seria preciso eliminar todas as duplicações. O 1 e o 5, que aparecem duas vezes, ficariam uma vez só, e o resultado seria 1, 2, 3, 4, 5.

É exatamente isso que o `set` faz: ele elimina os itens duplicados de um objeto iterável.

### Eliminando duplicados de uma lista

Considere uma lista com os valores 1, 2, 3, 1, 3, 4, na qual o 1 e o 3 estão duplicados. Para eliminar as repetições, basta usar o construtor do `set` e passar a lista como argumento:

```python
set([1, 2, 3, 1, 3, 4])
```

O resultado é um conjunto com os valores 1, 2, 3 e 4, já sem a duplicidade.

Isso é muito útil no dia a dia: em algum momento do desenvolvimento de um programa, você muito provavelmente vai querer eliminar duplicados, e com o `set` isso fica muito fácil.

### Criando conjuntos a partir de outros iteráveis

O construtor do `set` espera um **iterável**. Por isso, ele não se limita a listas: também aceita strings e tuplas.

#### A partir de uma string

A string é um objeto iterável, então pode ser passada diretamente ao construtor:

```python
set("abacaxi")
```

Na palavra "abacaxi", a letra que se repete é o `a`. No conjunto, ela aparece uma única vez, e o resultado contém as letras `b`, `a`, `c`, `x` e `i`.

> [!atenção] O `set` não garante a ordem
> Ao executar o mesmo código no seu computador, os elementos não necessariamente virão na mesma ordem em que apareceram no computador do professor. Por isso, nunca confie na ordem que o `set` devolve. Passar uma lista de números esperando recebê-la ordenada, por exemplo, é um erro: isso nem sempre vai ser verdade.

#### A partir de uma tupla

A tupla também é um objeto iterável. No exemplo da aula, uma tupla de carros em que o `palio` se repete é passada ao construtor. O resultado é um `set` em que o `palio` aparece uma vez só.

### Duas formas de declarar um conjunto

Um conjunto pode ser construído de duas maneiras:

- com a palavra `set` seguida de abre e fecha parênteses, como nos exemplos anteriores;
- com chaves, colocando os elementos diretamente dentro delas.

Para ver a segunda forma, declaramos um conjunto com os valores Python, Java e Python:

```python
{"python", "java", "python"}
```

### Declarando um conjunto com chaves

Além da função `set()`, um conjunto pode ser declarado diretamente com chaves. No exemplo, o conjunto `linguagens` recebe os valores Python, Java e Python, com um deles repetido de propósito:

```python
linguagens = {"Python", "Java", "Python"}
print(linguagens)
```

Ao executar o código, o `set` já remove o valor duplicado: "Python" aparece uma única vez. Além disso, "Java" foi exibido primeiro, embora "Python" tenha sido escrito antes na declaração.

> [!atenção] Não confie na ordem de um set
> A ordem em que os valores são escritos na criação do `set` não serve de referência para a ordem em que eles aparecem depois.

No dia a dia, é difícil usar a sintaxe de chaves dessa forma. Quem cria a coleção à mão já conhece os valores e dificilmente deixaria um deles se repetir. Por isso, embora essa forma seja possível, quase sempre você vai passar para o construtor `set()` o iterável que recuperou.

### Acessando os dados de um set

Conjuntos em Python **não suportam indexação**. Isso significa que não dá para pedir o valor do índice `0`, o valor do índice `-1` e assim por diante.

Surge então uma dúvida natural: se os itens duplicados já foram removidos, como consumir esses valores? Quando você precisa desse tipo de operação, o caminho é converter o `set` para uma lista. Depois da conversão, o acesso por índice funciona normalmente:

```python
linguagens = {"Python", "Java", "Python"}
linguagens = list(linguagens)
print(linguagens[0])
```

Já a tentativa de acessar o índice antes da conversão gera um erro:

```python
linguagens = {"Python", "Java", "Python"}
print(linguagens[0])
```

A mensagem informa que o objeto do tipo `set` não é subscritível, ou seja, que não é possível acessar os seus valores por índice. Portanto, sempre que precisar acessar os valores de um `set` pelo índice, transforme-o antes em uma lista.

### Percorrendo um set

Embora não aceite indexação, um `set` pode ser percorrido: basta iterar sobre ele dentro de um `for`. A sintaxe é a mesma já vista para listas e tuplas:

```python
for linguagem in linguagens:
    print(linguagem)
```

Quando você quer saber também o índice do elemento que está sendo percorrido, usa a função `enumerate`. O uso é bem parecido com o que se faz em listas e tuplas:

```python
for indice, linguagem in enumerate(linguagens):
    print(indice, linguagem)
```

### Set e os conjuntos da matemática

A remoção de duplicados é um recurso muito útil, mas o `set` oferece vários outros. O próprio nome "conjuntos" lembra os conjuntos matemáticos, e o `set` é exatamente isso: com ele, você consegue fazer todas as operações de conjuntos.

As operações da matemática com conjuntos também valem para o `set` do Python: união, intersecção, diferença, diferença simétrica e verificação de subconjunto.

### União

A **união** junta todos os elementos de dois conjuntos em um só. No Python, ela é feita com o método `union`.

Considere o conjunto A, com os números 1 e 2, e o conjunto B, com os números 3 e 4. Para colocar todos os elementos juntos:

```python
conjunto_a = {1, 2}
conjunto_b = {3, 4}
conjunto_a.union(conjunto_b)
```

O resultado é `{1, 2, 3, 4}`.

### Intersecção

A **intersecção** é a parte em que os dois conjuntos são iguais, ou seja, os elementos que estão dentro de um e também dentro do outro. No desenho dos conjuntos, é a região em que A e B se tocam.

Agora o conjunto A tem 1, 2 e 3, e o conjunto B tem 2, 3 e 4. A parte igual entre eles é formada por 2 e 3. Para obtê-la, chama-se `intersection` no conjunto A e passa-se o conjunto B entre parênteses:

```python
conjunto_a = {1, 2, 3}
conjunto_b = {2, 3, 4}
conjunto_a.intersection(conjunto_b)
```

O retorno é `{2, 3}`.

### Diferença

A **diferença** é tudo o que existe no seu conjunto e não está no outro. No desenho, a diferença de A para B é a parte de A sem a região da intersecção: sobra o que existe somente em A.

Com os mesmos conjuntos do exemplo anterior, o método é o `difference`:

```python
conjunto_a.difference(conjunto_b)
```

O conjunto A tem 1, 2 e 3, e o B tem 2, 3 e 4. Como o 1 não está em B, o retorno é `{1}`.

Também é possível fazer ao contrário, partindo do conjunto B:

```python
conjunto_b.difference(conjunto_a)
```

Agora o elemento de B que não existe em A é o 4, por isso o retorno é `{4}`. Nos dois casos, a operação devolve só o que existe no conjunto de partida e não está no outro.

### Diferença simétrica

A **diferença simétrica** reúne todos os elementos que não estão na intersecção, isto é, os que ficam fora da região em que os conjuntos se tocam.

Nos conjuntos do exemplo, esses elementos são o 1 e o 4. Eles já apareceram antes, em duas etapas: o 1 veio da diferença de A com B, e o 4, da diferença de B com A. O `set` tem um método próprio para a diferença simétrica, que facilita o trabalho ao retornar 1 e 4 de uma vez só.

As quatro operações, lado a lado:

| Operação | O que retorna | Conjunto A | Conjunto B | Resultado |
|---|---|---|---|---|
| União | Todos os elementos juntos | 1, 2 | 3, 4 | 1, 2, 3, 4 |
| Intersecção | O que está nos dois conjuntos | 1, 2, 3 | 2, 3, 4 | 2, 3 |
| Diferença de A com B | O que existe somente em A | 1, 2, 3 | 2, 3, 4 | 1 |
| Diferença de B com A | O que existe somente em B | 1, 2, 3 | 2, 3, 4 | 4 |
| Diferença simétrica | O que não está na intersecção | 1, 2, 3 | 2, 3, 4 | 1, 4 |

### Subconjunto

O método `issubset` trata da relação de **subconjunto** entre dois conjuntos.

> [!definicao] Subconjunto
> Um conjunto A é subconjunto de B quando todos os elementos de A estão em B, ou seja, quando todos os elementos de A pertencem a B.

No exemplo, o conjunto A tem 1, 2 e 3, e o conjunto B tem 5, 4, 6, 1, 2 e 3:

```python
conjunto_a = {1, 2, 3}
conjunto_b = {5, 4, 6, 1, 2, 3}
conjunto_a.issubset(conjunto_b)
```

Todos os elementos de A realmente estão em B, portanto A é subconjunto de B. Já o contrário não vale: nem todos os elementos de B pertencem a A, pois 4, 5 e 6 não estão lá.

Já os elementos de B não estão todos em A: o conjunto B tem 4, 5 e 6, que não aparecem em A, formado apenas por 1, 2 e 3.

### Superconjunto: `issuperset`

O **superset** (superconjunto) é o contrário do subset: em vez de perguntar se um conjunto está contido em outro, pergunta se um conjunto contém todos os elementos do outro.

Considere os mesmos conjuntos do exemplo anterior:

- A tem os elementos 1, 2 e 3;
- B tem os elementos 4, 1, 2, 5, 6 e 3.

Para saber qual deles é o superset, basta fazer a pergunta nos dois sentidos:

- **Todos os elementos de B estão em A?** Não, porque B tem 4, 1, 2, 5, 6 e 3, enquanto A só tem 1, 2 e 3.
- **Todos os elementos de A estão em B?** Sim, porque 1, 2 e 3 também aparecem em B.

Como a segunda resposta é verdadeira, B é um superset de A: o conjunto B contempla todos os elementos do conjunto A.

```python
conjunto_a = {1, 2, 3}
conjunto_b = {4, 1, 2, 5, 6, 3}

conjunto_a.issuperset(conjunto_b)  # False
conjunto_b.issuperset(conjunto_a)  # True
```

### Conjuntos disjuntos: `isdisjoint`

O método `isdisjoint` serve para verificar se dois conjuntos são disjuntos, ou seja, se não têm nenhum elemento em comum.

> [!definicao] Conjuntos disjuntos
> Conjuntos que não se tocam: não há interseção entre eles, ou seja, nenhum elemento de um está presente no outro.

No exemplo, o conjunto A tem os elementos 1, 2, 3, 4 e 5, e o conjunto B tem os elementos 6, 7, 8 e 9. Nenhum valor de um aparece dentro do outro, por isso `isdisjoint` devolve `True`.

Já o terceiro conjunto, C, tem os valores 1 e 0. Como o número 1 também está em A, existe uma interseção entre os dois, e o resultado é `False`.

```python
conjunto_a = {1, 2, 3, 4, 5}
conjunto_b = {6, 7, 8, 9}
conjunto_c = {1, 0}

conjunto_a.isdisjoint(conjunto_b)  # True
conjunto_a.isdisjoint(conjunto_c)  # False
```

### Adicionando elementos: `add`

O método `add` serve para incluir um elemento no set. Ele recebe o elemento como argumento e o adiciona **se ele ainda não existir** no conjunto. Se o elemento já existir, é ignorado.

Partindo de um conjunto com 1 e 23, o comportamento é este:

| Chamada | O elemento já existia? | Conteúdo do conjunto |
|---|---|---|
| `add(25)` | Não | 1, 23, 25 |
| `add(42)` | Não | 1, 23, 25, 42 |
| `add(25)` | Sim, é ignorado | 1, 23, 25, 42 |

```python
conjunto = {1, 23}

conjunto.add(25)  # {1, 23, 25}
conjunto.add(42)  # {1, 23, 25, 42}
conjunto.add(25)  # {1, 23, 25, 42}
```

Na última chamada, o 25 não aparece duas vezes: como ele já estava no conjunto, nada muda.

### Limpando e copiando: `clear` e `copy`

Esses dois métodos são bem intuitivos e não têm pegadinha:

- `clear` pega o set e o limpa, removendo todos os seus elementos;
- `copy` pega o set e gera uma cópia dele, de forma idêntica ao que acontece com as listas.

### Descartando um valor: `discard`

O método `discard` serve para descartar um valor do set.

No exemplo, o set é criado com valores duplicados, que são eliminados logo na criação. Em seguida, pede-se o descarte do valor 1, e o conjunto passa a ficar sem ele. Depois, pede-se o descarte do valor 45, que não existe no set.

```python
conjunto.discard(1)   # o valor existe: é descartado
conjunto.discard(45)  # o valor não existe: nenhum erro
```

> [!atenção] `discard` não dá erro com valor inexistente
> Se o valor passado existe, ele é descartado. Se não existe, o método também funciona normalmente, sem gerar nenhum erro.

### Removendo valores em sequência: `pop`

O método `pop` tem o comportamento já conhecido: ele vai tirando os valores do conjunto, um a cada chamada, e não é preciso passar argumento.

No exemplo, a primeira chamada remove o 0 e a segunda remove o 1.

```python
conjunto.pop()  # remove o 0
conjunto.pop()  # remove o 1
```

Ao executar o `pop` duas vezes no conjunto, os valores removidos são o 0 e o 1, sem que seja preciso passar nenhum argumento. Se continuarmos acrescentando chamadas, a remoção segue em sequência: os próximos valores a sair são o 2, o 3 e o 4.

```python
numeros.pop()  # 0
numeros.pop()  # 1
numeros.pop()  # 2
numeros.pop()  # 3
numeros.pop()  # 4
```

Portanto, neste caso, o `pop` não tira o último valor: ele sempre tira o valor da frente.

### Removendo um valor específico com `remove`

O **`remove`** retira do conjunto o elemento que passamos como argumento. Nisso ele é bem parecido com o `discard`: nos dois, informamos o valor que queremos remover.

Quando o elemento existe, a execução acontece sem problemas. Ao contrário do `pop`, porém, o `remove` não retorna o valor removido: ele retorna `None`.

A diferença em relação ao `discard` aparece quando o elemento não existe. O número 45, por exemplo, não está no conjunto, e tentar removê-lo gera um `KeyError`:

```python
numeros.remove(45)  # KeyError
```

Já o `discard`, chamado com um elemento que não existe, não dá erro: o programa simplesmente continua.

| Situação | `discard` | `remove` |
|---|---|---|
| O elemento existe | Remove o elemento | Remove o elemento |
| O elemento não existe | Não dá erro e o programa continua | Dá um `KeyError` |

> [!atenção] `discard` ou `remove`: qual escolher?
> Escolha o que faz mais sentido para o seu caso. Nem sempre não dar erro é uma coisa boa, e nem sempre dar erro é uma coisa boa também. Depende do que você precisa do método naquela situação.

### Descobrindo o tamanho do conjunto com `len`

O **`len`** serve para obter o tamanho do conjunto. No exemplo, o resultado é 10, porque alguns dos elementos informados estão duplicados.

```python
len(numeros)  # 10
```

### Verificando se um elemento está no conjunto com `in`

Para verificar se um elemento, um objeto, está dentro do conjunto, podemos utilizar o operador **`in`**.

Como os números do exemplo vão de 0 a 9, o 1 está no conjunto, mas o 10 não está:

```python
1 in numeros   # True
10 in numeros  # False
```

### Quando usar `set` e como praticar

O `set` não é uma estrutura difícil nem complexa. Ela tem uma base forte nos conjuntos matemáticos e, por padrão, implementa todas as operações com conjuntos, o que facilita bastante o dia a dia.

Por isso, se houver no seu código um problema que possa ser resolvido com conjuntos matemáticos, a estrutura de dados `set` do Python vai ser uma mão na roda.

Para fixar o conteúdo, a tarefa é:

- baixar o código da aula;
- fazer algumas alterações nele;
- entender como esse objeto se comporta.

Se ficar alguma dúvida, ela pode ser enviada no Discord do curso, onde haverá alguém para ajudar a responder e destravar o aprendizado.

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Python 3 → Python`
