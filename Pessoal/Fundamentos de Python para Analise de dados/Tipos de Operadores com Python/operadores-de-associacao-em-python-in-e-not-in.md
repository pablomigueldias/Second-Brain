---
titulo: "Operadores de Associação em Python: in e not in"
tags: [python, operadores, fundamentos, estruturas-de-dados, conceitos]
data: 2026-12-21
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 7
conceitos: [Operadores de associação, Operador in, Operador not in, Sequência, String como sequência de caracteres, Lista, Valor booleano, Case-sensitive]
---

# Operadores de Associação em Python: in e not in

> [!resumo] Do que se trata
> A aula apresenta os operadores de associação em Python, que verificam se um objeto está presente em uma sequência, como uma lista ou uma string, e devolvem True ou False. Na prática no VS Code, testa `in` e `not in` com uma lista de frutas e com a string `curso`, mostrando que a verificação é case-sensitive e que trocar uma única letra entre maiúscula e minúscula muda o resultado. Por fim, mostra um uso comum do `in` para checar se um item está em uma lista recuperada do banco de dados e sugere praticar com o repositório da aula.

## Para lembrar

- **Operadores de associação verificam se um objeto está presente em uma sequência; o Python tem dois: `in` (está?) e `not in` (não está?), e ambos retornam True ou False.**
- **A estrutura da expressão é sempre: objeto procurado, depois o operador, depois a sequência, como em `"maçã" not in frutas`.**
- **A verificação é case-sensitive: `"Laranja" in frutas` retorna False mesmo que `laranja` exista na lista, porque o Python procura exatamente o mesmo valor.**
- **String também é sequência (de caracteres), então `in` funciona com ela: com `curso = "curso de Python"`, `"Python" in curso` retorna True, mas `"python"` com p minúsculo retorna False.**
- **Um uso comum do `in` é checar se um item está em uma lista de produtos recuperada do banco de dados, o que resolve bem em operações menores.**

## O que esta nota responde

- Como verifico em Python se um item está ou não está em uma lista?
- O operador in diferencia maiúsculas de minúsculas?
- Dá para usar in e not in para procurar uma palavra dentro de uma string?

## Conceitos

**Operadores de associação** · **Operador in** · **Operador not in** · **Sequência** · **String como sequência de caracteres** · **Lista** · **Valor booleano** · **Case-sensitive**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Operadores in, not in e listas | ▪▪ |
| in com strings e uso prático | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Operadores de associação** | Operadores usados para verificar se um objeto está presente em uma sequência. |

## Pegadinhas

- Os operadores de associação são case-sensitive: "Laranja" com L maiúsculo não é o mesmo que "laranja" com L minúsculo, e a busca retorna False.
- "limão" not in frutas retorna False quando limão está na lista: not in pergunta se o objeto NÃO está na sequência.
- in e not in não servem só para listas: a string também é uma sequência (de caracteres), e eles funcionam com ela da mesma forma.
- Em "curso de Python", procurar "python" com p minúsculo retorna False, mesmo tendo o mesmo sentido.

## Teste-se

> [!question]- O que são operadores de associação?
> Operadores usados para verificar se um objeto está presente em uma sequência.

> [!question]- Quais são os dois operadores de associação do Python?
> in, que verifica se o objeto está na sequência, e not in, que verifica se o objeto não está na sequência.

> [!question]- Que tipo de valor esses operadores devolvem?
> Um valor booleano: True ou False.

> [!question]- Qual é a ordem dos elementos numa expressão de associação?
> Primeiro o objeto procurado, depois o operador e, por fim, a sequência.

> [!question]- Por que "Laranja" in frutas retorna False se "laranja" está na lista?
> Porque os operadores de associação são case-sensitive e procuram exatamente o mesmo valor; L maiúsculo e l minúsculo são diferentes.

> [!question]- Os operadores in e not in funcionam com strings?
> Sim, porque a string é uma sequência de caracteres. "Python" in "curso de Python" retorna True.

## Conteúdo

## Operadores de associação em Python

Esta aula apresenta os **operadores de associação** e mostra como usá-los. Para acompanhar os exemplos, é preciso ter o Python e o VS Code instalados.

### O que são os operadores de associação

> [!definicao] Operadores de associação
> Operadores usados para verificar se um objeto está presente em uma sequência.

Uma sequência pode ser de vários tipos. Uma **string**, como já foi visto, é uma sequência de caracteres. Uma lista também é uma sequência. Nos exemplos da aula aparecem três sequências:

- `curso`, uma string;
- `frutas`, uma lista de strings, com `laranja`, `uva` e `limão`;
- `saques`, uma lista de números inteiros.

### `in` e `not in`

O Python tem dois operadores de associação. Eles respondem a perguntas opostas:

| Operador | Pergunta que responde |
|---|---|
| `in` | O objeto **está** na sequência? |
| `not in` | O objeto **não está** na sequência? |

Os dois devolvem um valor booleano: `True` (verdadeiro) ou `False` (falso).

Nos três exemplos abaixo, a estrutura é sempre a mesma. Primeiro vem o objeto procurado, depois o operador e, por fim, a sequência:

```python
"Python" in curso
"maçã" not in frutas
200 in saques
```

- `"Python" in curso` verifica se a string `Python` está presente na string `curso`. O resultado é `True`.
- `"maçã" not in frutas` verifica se `maçã` **não** está na lista de frutas. A expressão é verdadeira, porque a lista contém apenas `laranja`, `uva` e `limão`.
- `200 in saques` verifica se houve um saque de 200 na lista de saques.

### Praticando no VS Code

O exemplo prático fica em um arquivo chamado `operadores de associação`. Nele é declarada a lista `frutas`, que contém, entre outros itens, `limão` e `uva`.

#### Verificando presença com `in`

O primeiro teste usa `in` para verificar se `laranja` está na lista:

```python
"laranja" in frutas
```

Depois de salvar e executar o arquivo, o resultado é `False`, porque `laranja` ainda não está na lista. Quando `laranja` é adicionada à lista e o arquivo é executado de novo, o resultado passa a ser `True`.

#### Maiúsculas e minúsculas fazem diferença

Os operadores de associação diferenciam maiúsculas de minúsculas, ou seja, são **case-sensitive**. Por isso, qualquer letra em maiúsculo ou em minúsculo muda o resultado da comparação. Se a busca for feita por `Laranja`, com L maiúsculo, o resultado é `False`, mesmo que `laranja` exista na lista:

```python
"Laranja" in frutas
```

> [!atenção] Na verificação de associação, o Python procura exatamente o mesmo valor. `Laranja`, com L maiúsculo, e `laranja`, com L minúsculo, não são a mesma coisa.

#### Verificando ausência com `not in`

Depois de remover `laranja` da lista, o teste passa a usar `not in`. A pergunta agora é se `limão` **não** está presente na lista de frutas:

```python
"limão" not in frutas
```

O resultado é `False`, porque `limão` está na lista.

Os dois operadores também podem trocar de lugar. Com `not in` para `laranja` e `in` para `limão`, as duas expressões retornam `True`. Isso acontece porque `laranja` de fato não está na lista, e `limão` de fato está:

```python
"laranja" not in frutas
"limão" in frutas
```

### `in` com strings

O primeiro exemplo usou uma sequência do tipo lista. Como a string também é uma sequência, só que de caracteres, os operadores `in` e `not in` funcionam com ela da mesma forma.

Para testar, crie uma variável `curso` com o texto `"curso de Python"` e verifique se a palavra `"Python"` está contida nela:

```python
curso = "curso de Python"
"Python" in curso
```

Ao executar, o resultado é `True`, porque o trecho `"Python"` aparece dentro da string `curso`.

#### Maiúsculas e minúsculas fazem diferença

Se você trocar um único caractere, escrevendo "python" com `p` minúsculo em um dos lados e mantendo `P` maiúsculo no outro, a verificação passa a retornar `False`. As duas palavras têm o mesmo sentido, mas não são o mesmo texto, porque uma tem o `P` maiúsculo e a outra, minúsculo.

### Onde o `in` é útil na prática

O `in` é um operador bem simples, mas muito utilizado. O exemplo abaixo mostra uma situação comum.

> [!exemplo] Verificando um item em uma lista vinda do banco de dados
> Você está em uma aplicação ligada a um banco de dados e recupera dele uma lista de produtos. Para saber se um determinado item está nessa lista, você pode usar o `in`.

Em sistemas maiores entram questões de boas práticas de consulta e de construção de sistemas que precisam escalar. Já em operações menores, em que você só precisa saber se algo está em um retorno, `in` e `not in` resolvem e já ajudam bastante.

### Para praticar

O link do repositório da aula foi disponibilizado na apresentação. A sugestão é:

- baixar o arquivo;
- alterar o código e criar seus próprios exemplos;
- montar algumas lógicas e testar bastante os operadores, para entendê-los bem e fixar o conteúdo.

Se surgirem dúvidas, leve-as para a comunidade.

## Relacionado

- [[operadores-de-identidade-em-python-is-e-is-not]]
- [[operadores-aritmeticos-e-precedencia-de-operadores-em-python]]
- [[operadores-de-atribuicao-em-python-atribuicao-simples-e-combinada-com-operadores]]
- [[operadores-logicos-em-python]]

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Python 3 → Python`
