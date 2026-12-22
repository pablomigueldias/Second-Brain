---
titulo: "Tuplas em Python: criação, acesso, fatiamento, imutabilidade e métodos"
tags: [python, estruturas-de-dados, fundamentos, conceitos, estudo]
data: 2026-12-22
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 8
conceitos: [Tupla, Mutabilidade e imutabilidade, Construtor tuple, Vírgula final e precedência de operadores, Índices negativos, Tuplas aninhadas, Fatiamento, Métodos count e index]
---

# Tuplas em Python: criação, acesso, fatiamento, imutabilidade e métodos

> [!resumo] Do que se trata
> A aula apresenta a tupla como estrutura imutável do Python, compara-a com a lista e mostra como criá-la com parênteses ou com o construtor tuple, incluindo o motivo da vírgula no final. Em seguida, trata do acesso aos elementos por índices positivos e negativos, das tuplas aninhadas como matrizes, do fatiamento e do TypeError gerado ao tentar alterar um valor. Por fim, mostra a iteração com for, os recursos de consulta count, index e len, e dá orientações para praticar com o código do repositório.

## Para lembrar

- **A tupla é imutável: depois de criada, mantém os mesmos valores até o fim da execução do programa, enquanto a lista permite sobrescrever o valor de um índice.**
- **Tupla de um único elemento precisa de vírgula no final, senão o Python confunde os parênteses com precedência de operadores.**
- **Tuplas aninhadas formam uma matriz em que as tuplas internas são as linhas e seus elementos são as colunas; são indicadas quando os valores não devem ser alterados.**
- **Tentar trocar um valor, como em tupi\[0] = 2, gera TypeError, porque a tupla não suporta atribuição de itens.**
- **Em tuplas, count conta quantas vezes um elemento aparece, index informa a posição de um objeto e len retorna a quantidade total de elementos.**

## O que esta nota responde

- Qual é a diferença entre tupla e lista em Python e quando devo usar cada uma?
- Por que preciso colocar uma vírgula no final de uma tupla com um único elemento?
- O que acontece se eu tentar alterar um valor de uma tupla e quais métodos posso usar nela?

## Conceitos

**Tupla** · **Mutabilidade e imutabilidade** · **Construtor tuple** · **Vírgula final e precedência de operadores** · **Índices negativos** · **Tuplas aninhadas** · **Fatiamento** · **Métodos count e index**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Tuplas: imutabilidade, criação e vírgula final | ▪▪ |
| Acesso, aninhamento, fatiamento, erro e iteração | ▪▪ |
| Enumerate, métodos da tupla e prática | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Tupla** | Estrutura de dados do Python muito parecida com a lista, porém imutável e bem mais restrita. |
| **Mutável** | Aquilo que pode ser alterado após a criação. |
| **Imutável** | Aquilo que não pode ser alterado depois de criado. |
| **Tuplas aninhadas** | Tuplas armazenadas dentro de tuplas, o que é possível porque a própria tupla é um objeto. |
| **start, stop, step** | Os três valores do fatiamento: o início, o final e o passo. |
| **count** | Conta quantas vezes um elemento aparece na tupla. |
| **index** | Descobre em qual posição da tupla determinado objeto está. |
| **len** | Obtém o tamanho total, ou seja, quantos elementos a tupla tem. |

## Pegadinhas

- A lista é mutável; a tupla é imutável.
- Passar outro valor para um índice existente sobrescreve o antigo na lista; na tupla, gera TypeError.
- Parênteses não servem só para declarar tupla: também definem precedência de operações. Por isso, a tupla de um único elemento precisa da vírgula no final.
- A vírgula final evita erro na tupla de um único elemento; nas tuplas com mais elementos, é só boa prática.
- Uma lista passada ao construtor tuple vira tupla, e os valores deixam de ser modificáveis.
- count conta quantas vezes um elemento aparece; len informa quantos elementos a tupla tem no total.

## Teste-se

> [!question]- Qual é a principal diferença entre tupla e lista?
> A tupla é imutável e não pode ser alterada depois de criada. A lista é mutável e aceita alterações após a criação.

> [!question]- Quais são as duas formas de criar uma tupla?
> Colocar os valores separados por vírgulas dentro de parênteses ou utilizar a classe tuple, que funciona como construtor.

> [!question]- Por que colocar vírgula no final de uma tupla de um único elemento?
> Porque os parênteses também definem precedência de operações. Com a vírgula, o Python sabe que se trata da declaração de uma tupla.

> [!question]- O que acontece ao executar tupi\[0] = 2 em uma tupla?
> O Python retorna um TypeError, informando que a tupla não suporta a atribuição de itens.

> [!question]- Quando preferir uma matriz de tuplas a uma matriz de listas?
> Quando a matriz é imutável e se quer a garantia de que os valores não vão ser alterados.

> [!question]- Por que a tupla tem muito menos métodos que a lista?
> Porque ela é imutável, então os métodos que removem ou atualizam valores ficam de fora. Sobram recursos de consulta: count, index e len.

## Conteúdo

### Tuplas: a "irmã" da lista

A **tupla** é uma estrutura de dados do Python muito parecida com a lista, a ponto de se brincar que as duas são irmãs. O estudo dela passa pelo funcionamento básico, pela criação e pelo acesso aos dados, pelos métodos disponíveis e pelas situações em que a utilizamos.

Quando se está conhecendo a linguagem, é natural confundir as duas e ficar na dúvida: uso tupla ou uso lista? Apesar da semelhança, elas não são a mesma coisa: a tupla é bem mais restrita.

### A diferença principal: mutável × imutável

A principal diferença entre tupla e lista é sutil, mas muito importante de entender: a tupla é uma estrutura **imutável**, enquanto a lista é uma estrutura **mutável**.

> [!definicao] Mutável e imutável
> Mutável é aquilo que pode ser alterado após a criação.
> Imutável é aquilo que não pode ser alterado depois de criado.

| Aspecto | Lista | Tupla |
|---|---|---|
| Tipo de estrutura | Mutável | Imutável |
| Alterar valores após a criação | Possível | Não é possível |
| Passar outro valor para o mesmo índice | O valor antigo é sobrescrito pelo novo | Não é permitido |

Em uma lista, portanto, conseguimos passar outro valor para um mesmo índice, e o valor que estava ali é trocado.

Já a tupla, uma vez criada, permanece com aqueles valores até o final da execução do programa. Por exemplo, se criamos uma tupla cujo índice `0` é igual a `10`, esse índice terá que ser igual a `10` até o fim do programa.

### Como criar uma tupla

Há duas formas de criar uma tupla:

- colocar os valores separados por vírgulas dentro de parênteses;
- utilizar a classe `tuple`, que funciona como construtor.

#### Com parênteses

No primeiro exemplo, criamos uma tupla de frutas com laranja, pera e uva:

```python
frutas = ("laranja", "pera", "uva",)
```

Repare na vírgula depois do último elemento. Ela tem um motivo, explicado mais adiante.

#### Com o construtor `tuple`

Também podemos chamar o construtor e passar a ele a string `python`:

```python
tuple("python")
```

A ideia é a mesma vista na lista: o valor passado é um iterável, e a tupla é formada a partir dele.

O construtor também aceita uma lista. Nesse caso, os valores da lista são convertidos para uma tupla e, por isso, deixam de ser modificáveis.

### Por que colocar uma vírgula no final

Na linguagem Python, os parênteses também são utilizados para definir a **precedência de operações**. Como visto no comando `if`, quando queremos dar mais precedência a uma parte de uma operação matemática, colocamos essa parte entre parênteses.

Como a tupla também é declarada com parênteses, o interpretador pode ficar sem saber se aquilo é uma tupla ou uma precedência de operadores. Para evitar isso, é uma boa prática colocar uma vírgula no final.

> [!atenção] Cuidado com a tupla de um único elemento
> O Python só se perde quando declaramos uma tupla de um único elemento. Com a vírgula no final, ele sabe que não se trata de precedência de operadores, e sim da declaração de uma tupla.

Nas tuplas com mais elementos, como a de frutas, esse erro não acontece. Ainda assim, a última vírgula aparece nos exemplos por boa prática, e é por isso que você sempre a verá nas declarações de tuplas com parênteses.

### Acesso direto aos valores

O acesso direto aos valores de uma tupla é igual ao de uma lista: não muda nada.

### Acesso direto aos elementos

O acesso direto aos valores de uma tupla é igual ao de uma lista: utilizam-se os colchetes com o índice do elemento desejado. A tupla também é indexada a partir de zero, na sequência 0, 1, 2, 3.

No exemplo da aula, o índice `0` traz a maçã e o índice `2` traz a uva.

### Índices negativos

Os índices negativos também funcionam como nas listas. Isso acontece porque a tupla é uma estrutura do tipo **sequência**, e as sequências em Python aceitam as mesmas formas de acesso:

- acesso direto, pelo índice;
- acesso direto com índice negativo;
- fatiamento (*slice*).

Com o índice `-1`, o Python pega o último elemento. Já com o índice `-3`, ele conta de trás para frente (-1, -2, -3) e retorna o elemento em que parou.

### Tuplas aninhadas

Tuplas podem armazenar outros tipos de objetos. Como a própria tupla é um objeto, é possível armazenar tuplas dentro de tuplas: esse é o conceito de **tuplas aninhadas**.

O exemplo é o mesmo da aula de listas: uma tupla composta de outras três tuplas. O resultado é uma estrutura bidimensional, em que:

- as tuplas internas representam as linhas;
- os elementos de cada tupla interna representam as colunas.

Nesse caso, há três linhas e três colunas, ou seja, uma matriz 3x3.

#### Por que usar tupla se existe matriz de lista?

A tupla é usada quando se quer ter a garantia de que o valor não vai ser alterado, porque o que está sendo armazenado é imutável. Por isso, se a matriz é imutável, é interessante utilizar tupla em vez de lista.

### Fatiamento

O fatiamento segue a mesma lógica das listas. Ele recebe três valores, que podem ser lembrados como "os três S's":

- **start**: o início;
- **stop**: o final;
- **step**: o passo.

O exemplo usa uma tupla com as letras de "python", fatiada de várias formas:

| Fatiamento | O que faz |
| --- | --- |
| `[2:]` | começa no índice 2 e vai até o final |
| `[0:2]` | começa no índice 0 e vai até o índice 2 |
| `[1:3]` | começa no índice 1 e vai até o índice 3 |
| `[0:3:2]` | começa no índice 0 e vai até o índice 3, de dois em dois elementos |
| Espelhamento | faz o espelhamento da tupla |
| Reverse | inverte a tupla |

### O erro ao tentar alterar uma tupla

A diferença entre a tupla e a lista aparece, na prática, quando se tenta alterar um valor. No interpretador Python, cria-se uma tupla com os valores 1 e 3 e, em seguida, tenta-se trocar o valor do índice 0 por 2:

```python
tupi = (1, 3)
tupi
tupi[0] = 2
```

A exibição de `tupi` mostra os valores 1 e 3, mas a tentativa de alteração não é permitida.

> [!atenção] Tupla não aceita atribuição de itens
> O Python retorna um `TypeError`, informando que a tupla não suporta a atribuição de itens. Essa é a diferença, na prática, entre a tupla e a lista. As exceções ainda serão estudadas mais adiante.

### Iteração

Para iterar sobre uma tupla, o processo também é o mesmo da lista: utiliza-se o `for`, passando a tupla, e percorre-se elemento por elemento.

Também é possível usar o `enumerate` na iteração.

Também é possível usar o `enumerate` com a tupla, para quando você precisa do índice de cada elemento além do valor. O uso é o mesmo da lista: basta passar a tupla `carros` para o `enumerate` dentro do `for`.

```python
enumerate(carros)
```

### Métodos da tupla

A principal diferença em relação à lista aparece nos métodos. Como a **tupla** é um objeto imutável, ela tem muito menos métodos: todos os que servem para remover ou atualizar valores ficam de fora, porque essas operações não podem ser feitas nela.

O que sobra são recursos de consulta:

| Recurso | Para que serve |
| --- | --- |
| `count` | Contar quantas vezes um elemento aparece na tupla |
| `index` | Descobrir em qual posição da tupla determinado objeto está |
| `len` | Obter o tamanho total, ou seja, quantos elementos a tupla tem |

O `count` é bem útil no dia a dia. Já o `index` resolve a situação em que você conhece o objeto, mas quer saber qual posição ele ocupa. O `len`, por sua vez, olha para a tupla inteira e informa a quantidade de elementos.

E é só isso. A lista tem muitos métodos a mais justamente porque boa parte deles existe para atualizar os seus valores, algo que a tupla não permite.

### Como praticar

A dica é a mesma das outras aulas: colocar a mão no código.

- Acesse o repositório e baixe o código.
- Se já baixou, troque para a branch da aula.
- Abra o arquivo, execute e faça algumas brincadeiras com os exemplos.
- Crie um exemplo seu e olhe outros códigos.

A tupla é bem mais simples que a lista, e fica ainda mais simples porque a lista já foi estudada antes.

> [!exemplo] A casa do conhecimento
> Cada estrutura aprendida é um tijolinho novo que vai montando a nossa casa de conhecimento. Por isso, a cada passo dado, fica naturalmente mais fácil entender as novas estruturas.

Se surgirem dúvidas sobre tupla, envie no Discord do curso. Quem também está estudando Python pode responder por lá e, se a dúvida ficar sem resposta, o próprio professor responde.
