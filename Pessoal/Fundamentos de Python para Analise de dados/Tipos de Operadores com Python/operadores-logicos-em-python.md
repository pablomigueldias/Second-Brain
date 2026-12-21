---
titulo: "Operadores Lógicos em Python"
tags: [python, operadores, fundamentos, logica-proposicional, conectivos, estudo]
data: 2026-12-21
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 18
conceitos: [Operadores lógicos, Operador and, Operador or, Operador not, Valor booleano de sequências vazias, Precedência e parênteses, Expressão lógica composta, Legibilidade de código]
---

# Operadores Lógicos em Python

> [!resumo] Do que se trata
> A aula apresenta os operadores lógicos do Python (`and`, `or` e `not`) e mostra como eles se combinam com operadores de comparação para formar expressões lógicas maiores. Explica as regras de avaliação de cada operador, a negação de valores booleanos e de sequências como listas e strings, e o uso de parênteses para controlar a precedência. Por fim, aplica tudo num cenário de sistema bancário com saque, limite e conta especial, reescrevendo a expressão composta em variáveis para ganhar legibilidade.

## Para lembrar

- **Com `and`, a expressão só é verdadeira se todas as partes forem verdadeiras; basta uma parte falsa para tudo virar `False`.**
- **Com `or`, basta uma condição verdadeira para o resultado ser `True`; ele só é falso quando todas as condições são falsas.**
- **O `not` inverte o valor booleano: lista vazia e string vazia são falsas, então `not` delas dá `True`; string preenchida é verdadeira, então `not` dá `False`.**
- **Operadores lógicos são usados junto com operadores de comparação e não há limite técnico para encadeá-los, mas não é boa prática criar uma linha lógica muito grande.**
- **Quebrar uma expressão composta em variáveis (como no exemplo de saque com saldo, limite e conta especial) produz o mesmo resultado e deixa o código muito mais legível.**

## O que esta nota responde

- Qual a diferença entre `and` e `or` em Python na hora de avaliar uma expressão?
- Por que `not` aplicado a uma lista vazia ou string vazia retorna `True`?
- Como deixar mais legível uma expressão lógica grande, como a regra de saque de um sistema bancário?

## Conceitos

**Operadores lógicos** · **Operador and** · **Operador or** · **Operador not** · **Valor booleano de sequências vazias** · **Precedência e parênteses** · **Expressão lógica composta** · **Legibilidade de código**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Conceito e operadores and e or | ▪▪ |
| Or, not, sequências vazias e precedência | ▪▪ |
| Expressão bancária e tabela and/or | ▪▪ |
| Expressões em variáveis e legibilidade | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Operadores lógicos** | Operadores usados em conjunto com os operadores de comparação para montar uma expressão lógica. |
| **Negação (not)** | Operador que inverte um valor booleano: o inverso de True é False, e o inverso de False é True. |
| **Regra do and** | No and, para o resultado ser True, tudo tem que ser True. |
| **Regra do or** | No or, para o resultado ser True, basta que um dos valores seja True. |
| **Precedência** | A ordem em que as partes da expressão são resolvidas, delimitada pelos parênteses. |
| **Lista e string (sequências)** | A lista é uma sequência de objetos, e a string é uma sequência de caracteres. |

## Pegadinhas

- and: basta uma condição falsa para dar False; or: só dá False se todas as condições forem falsas.
- or não exige que todas as partes sejam verdadeiras; basta uma verdadeira para dar True.
- not 1000 > 1500 resulta em True, não em False: o Python resolve primeiro a comparação (False) e depois aplica o not.
- Lista vazia e string vazia são falsas, então o not delas dá True; string preenchida é verdadeira, então o not dela dá False.
- Trocar um and por um or pode mudar o resultado booleano da expressão.
- Conta especial não tem limite de saque, mas não ganha limite extra: o valor do saque ainda precisa estar na conta.

## Teste-se

> [!question]- Com saldo = 1000, saque = 200 e limite = 100, quanto vale saldo >= saque and saque \<= limite?
> False. A primeira parte é verdadeira, mas 200 não é menor ou igual a 100, e no and basta uma parte falsa para tudo ser falso.

> [!question]- Quando uma expressão com or resulta em False?
> Somente quando todas as condições são falsas.

> [!question]- Qual o resultado de not aplicado a uma lista vazia, e por quê?
> True. Em Python, uma sequência vazia é considerada falsa, e o not inverte esse falso em verdadeiro.

> [!question]- Qual o resultado de not aplicado a uma string preenchida?
> False, porque uma string com algum valor é considerada verdadeira.

> [!question]- Qual a função dos parênteses em expressões lógicas?
> Delimitar a precedência, ou seja, a ordem em que as partes da expressão são resolvidas, como nos operadores aritméticos.

> [!question]- Que prática a aula recomenda para expressões com vários blocos de comparação?
> Quebrar a expressão e atribuir cada parte a uma variável bem nomeada, como conta normal com saldo suficiente e conta especial com saldo suficiente, para ganhar legibilidade.

## Conteúdo

## Operadores lógicos

O objetivo desta aula é aprender o que são os operadores lógicos e como usá-los na linguagem Python. Para acompanhar, é preciso ter o Python e o VS Code instalados. O percurso tem uma única etapa: conhecer os operadores.

### O que são operadores lógicos

> [!definicao] Operadores lógicos
> Operadores usados em conjunto com os operadores de comparação para montar uma expressão lógica.

Quando usamos um **operador de comparação**, o resultado é um booleano. Por isso, podemos combinar vários operadores de comparação por meio de **operadores lógicos**. A estrutura de uma expressão desse tipo é:

- uma comparação;
- um operador lógico;
- outra comparação;
- e essa sequência pode se repetir várias vezes.

Vale relembrar como funciona o operador de comparação: ele compara dois valores e verifica se são iguais, se são diferentes, se um é maior, maior ou igual, menor, ou menor ou igual ao outro. Com os operadores lógicos, é possível encadear essas comparações e montar uma expressão maior. Nela, verificamos uma parte A, que é uma condição, depois uma parte B, e assim por diante.

### Exemplo com operadores de comparação

Para os exemplos, definimos três variáveis: `saldo`, `saque` e `limite`. Em seguida, fazemos duas comparações simples:

```python
saldo = 1000
saque = 200
limite = 100
saldo >= saque   # True
saque <= limite  # False
```

A primeira comparação, `saldo >= saque`, retorna `True`. A segunda, `saque <= limite`, retorna `False`. Até aqui não há novidade: são apenas operadores de comparação.

### O operador E (`and`)

O operador lógico entra agora. Partindo das mesmas comparações, montamos uma expressão maior com o operador E, que em Python se escreve `and`. A pergunta é: o saldo é maior ou igual ao saque **e** o saque é menor ou igual ao limite?

```python
saldo >= saque and saque <= limite  # False
```

Para que uma expressão com E seja verdadeira, todas as suas partes precisam ser verdadeiras. No exemplo há só duas partes. Se houvesse três, as três teriam de ser verdadeiras para que o resultado fosse verdadeiro. Basta uma parte falsa para que a expressão inteira seja falsa.

> [!exemplo] Por que o resultado é `False`
> O saldo, 1000, é maior ou igual ao saque? Sim, porque 1000 é maior que 200. Essa parte é verdadeira.
> O saque, 200, é menor ou igual ao limite? Não, porque 200 é maior que 100. Essa parte é falsa.
> Como uma das partes é falsa, a expressão com `and` resulta em `False`.

### O operador OU

Já o operador OU funciona ao contrário do E: ele não exige que todas as partes sejam verdadeiras. Para que uma expressão com OU retorne verdadeiro, basta que pelo menos uma condição seja avaliada como verdadeira. As demais podem ser falsas sem problema.

### Comparação entre E e OU

A tabela reúne as combinações apresentadas na aula:

| Operador | Primeira parte | Segunda parte | Resultado |
|---|---|---|---|
| E (`and`) | verdadeiro | verdadeiro | verdadeiro |
| E (`and`) | verdadeiro | falso | falso |
| OU | verdadeiro | verdadeiro | verdadeiro |
| OU | verdadeiro | falso | verdadeiro |
| OU | falso | verdadeiro | verdadeiro |

Com o E, um único falso já torna a expressão falsa. Com o OU, um único verdadeiro já torna a expressão verdadeira.

Para que uma expressão com `or` seja falsa, todas as condições precisam ter retornado falso.

### `and` × `or`

O `or` funciona ao contrário do `and`. No `and`, tudo precisa ser verdadeiro para o resultado ser verdadeiro, e basta uma condição falsa para dar falso. No `or`, basta uma condição verdadeira para dar verdadeiro, e só dá falso se todas forem falsas.

| Operador | Resulta em verdadeiro quando… | Resulta em falso quando… |
|---|---|---|
| `and` | todas as condições são verdadeiras | pelo menos uma condição é falsa |
| `or` | pelo menos uma condição é verdadeira | todas as condições são falsas |

Por isso, nos exemplos vistos, uma das expressões resultou em verdadeiro e a outra em falso.

### O operador de negação `not`

Completando os operadores lógicos, temos o **operador de negação**, o `not`. A forma mais fácil de entendê-lo é pensar nele como o inverso do valor que vem depois dele.

> [!definicao] Negação (`not`)
> Operador que inverte um valor booleano: o inverso de `True` é `False`, e o inverso de `False` é `True`.

Considere a comparação abaixo:

```python
not 1000 > 1500
```

O Python resolve primeiro a comparação. Como 1000 não é maior que 1500, `1000 > 1500` resulta em `False`. Em seguida aplica o `not`, que está no começo da expressão. A negação de `False` é `True`, e por isso a expressão inteira resulta em `True`.

### Negação de sequências: listas e strings

O `not` também pode ser aplicado diretamente a valores, e não só a comparações. Isso funciona porque, em Python, todo valor tem um valor booleano.

No exemplo dos contatos de emergência, há uma lista vazia. Uma lista vazia tem valor booleano falso, e por isso a negação dela resulta em `True`. O `not` inverte o falso em verdadeiro.

Com strings acontece a mesma coisa:

- uma string preenchida, ou seja, com algum valor, é considerada verdadeira. Por isso o `not` aplicado a ela resulta em `False`;
- uma string vazia é considerada falsa. Por isso o `not` aplicado a ela resulta em `True`.

| Valor | Valor booleano | Resultado do `not` |
|---|---|---|
| `1000 > 1500` | `False` | `True` |
| lista vazia | `False` | `True` |
| string com valor | `True` | `False` |
| string vazia | `False` | `True` |

Em resumo, uma expressão de comparação tem um valor booleano. Em Python também é possível negar sequências. A lista é uma sequência de objetos, e a string é uma sequência de caracteres.

> [!atenção] Em Python, uma sequência vazia é considerada falsa. Uma lista sem elementos é falsa, e uma string vazia também é falsa.

### Parênteses e precedência

Nos operadores lógicos, os parênteses têm a mesma função que têm nos operadores aritméticos: delimitar a **precedência**, ou seja, a ordem em que as partes da expressão são resolvidas. Aqui se trata da precedência das comparações.

Sem parênteses, a resolução segue a mesma ordem da conta matemática, da esquerda para a direita. O Python resolve uma operação, compara o resultado com a seguinte e depois combina com as próximas até chegar ao resultado final.

Em uma expressão grande, porém, é difícil enxergar a olho nu o que será executado primeiro. Esse cuidado importa porque, se você trocar um `and` por um `or`, o resultado booleano da expressão pode mudar.

`and` entre esses dois termos, ou que há uma grande expressão de cada lado de um `or`, que verifica se existe verdade em apenas um dos lados. Por isso, vale reescrever a mesma lógica de forma bem mais legível.

### Reescrevendo a expressão para ficar legível

A versão reorganizada separa as duas situações em que o saque é permitido e as une com `or`:

```python
saldo >= saque and saque <= limite or conta_especial and saldo >= saque
```

Lida em voz alta, ela diz: "saldo maior ou igual ao saque **e** saque menor ou igual ao limite, **ou** conta especial **e** saldo maior ou igual ao saque".

> [!exemplo] O cenário do sistema bancário
> Estamos criando um sistema bancário em que a pessoa vai fazer um saque. Na configuração comum, o sistema não deve permitir que ela saque:
> - um valor que não tenha na conta bancária;
> - um valor maior que o seu limite diário de saque.
>
> Já na conta especial não existe limite de saque, e a pessoa pode sacar o valor que pediu. Há, porém, uma regra: mesmo na conta especial, o banco não oferece nenhum limite extra ao usuário. O valor informado para o saque precisa estar na conta bancária, senão o saque não pode ser autorizado.

A expressão original é válida e faz o que queremos, mas é muito ruim de ler. A expressão reescrita faz o mesmo e é muito mais simples de entender. Para analisá-la, o exemplo é levado para um arquivo no VS Code, criado como nos exemplos anteriores.

### Os operadores lógicos na prática

Antes da expressão composta, vale montar uma pequena tabela com os casos mais simples dos operadores lógicos `and` e `or`. As expressões testadas são:

```python
True and True
True and False
False and False
True or True
True or False
False or False
```

Ao executar o arquivo, os resultados são estes:

| Expressão | Resultado | Por quê |
|---|---|---|
| `True and True` | `True` | os dois lados são verdadeiros |
| `True and False` | `False` | um dos lados é falso |
| `False and False` | `False` | os dois lados são falsos |
| `True or True` | `True` | há pelo menos um lado verdadeiro |
| `True or False` | `True` | há um lado verdadeiro |
| `False or False` | `False` | nenhum lado é verdadeiro |

Desses testes sai a regra que resume os dois operadores:

> [!definicao] Regra do `and` e do `or`
> No **`and`**, para o resultado ser `True`, tudo tem que ser `True`.
> No **`or`**, para o resultado ser `True`, basta que um dos valores seja `True`.

Se você continuar acrescentando valores, o resultado não muda, a não ser que mude o valor decisivo. Numa sequência de `and` só com `True`, basta colocar um `False` para o resultado passar a ser `False`, que é o caso da linha `True and False`. Ao contrário, numa sequência de `or` só com `False`, basta colocar um `True` para o resultado passar a ser `True`. Nos dois operadores, a lógica vale exatamente do mesmo jeito.

### A expressão composta

Com os casos simples entendidos, o próximo passo é analisar a expressão completa do sistema bancário.

### Exibindo e reaproveitando a expressão

A expressão montada no exemplo seguinte é exibida com `print`. Logo abaixo, a mesma expressão é colocada em outra variável, a **expressão 2**, que também é exibida. Ao executar o código, as duas retornam exatamente o mesmo valor: verdadeiro (`True`).

É dessa forma que se utilizam os operadores lógicos na prática.

### Operadores lógicos combinados com operadores de comparação

O operador lógico tem de ser usado em conjunto com o operador de comparação. Não existe limite para essa combinação: você pode encadear várias etapas de comparadores lógicos e de comparação juntos.

> [!atenção] Mesmo sem limite técnico, não é uma boa prática criar uma linha lógica muito grande. Mantenha as expressões o mais enxutas possível e divida melhor as comparações.

### Quebrando a expressão em variáveis

Quando uma condição reúne vários blocos de comparação, uma boa saída é a que foi usada no exemplo anterior: quebrar a expressão e atribuir cada parte a uma variável.

No exemplo da conta bancária, a expressão completa tem duas partes:

- a primeira verifica se é uma conta normal com saldo suficiente;
- a segunda verifica se é uma conta especial com saldo suficiente.

Com isso, cria-se a **expressão 3**, definida como *conta normal com saldo suficiente* **ou** *conta especial com saldo suficiente*, e o valor dela é exibido com `print`.

Ao executar o código, as três expressões dão o mesmo resultado.

### Por que isso importa: legibilidade

Separar a expressão em variáveis torna o código cada vez mais legível. Para quem lê, entender que um trecho representa a condição de uma conta normal, em que a pessoa precisa ter saldo, limite e assim por diante, é muito mais fácil quando esse trecho está em uma variável bem nomeada, que depois é usada dentro do código.

### Para praticar

O link do repositório da aula está disponível, como de costume. A sugestão é:

- baixar o código;
- executá-lo localmente;
- fazer alterações na sua máquina, testando as condições;
- pensar em novas condições para o tema da conta bancária.

Se surgirem dúvidas, publique-as no Discord da comunidade, onde o conhecimento é compartilhado e as dúvidas podem ser resolvidas.

## Relacionado

- [[operadores-de-comparacao-em-python]]
- [[operadores-logicos-e-comparacao-de-dados-em-r]]
- [[estruturas-condicionais-e-operadores-logicos-em-algoritmos]]
- [[estruturas-de-controle-e-operadores-em-scilab]]

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Python 3 → Python`
