---
titulo: "Operadores de Identidade em Python: is e is not"
tags: [python, operadores, fundamentos, variaveis, conceitos]
data: 2026-12-21
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 4
conceitos: [Operadores de identidade, Operador is, Operador is not, Posição de memória de objetos, Valor booleano, Complementaridade entre operadores, Atribuição de variável a outra variável]
---

# Operadores de Identidade em Python: is e is not

> [!resumo] Do que se trata
> A aula apresenta os operadores de identidade do Python, que verificam se dois objetos ocupam a mesma posição de memória, e não se seus valores são maiores, menores ou iguais. São mostrados os dois operadores, is e is not, e como um é complementar ao outro. Exemplos com strings e inteiros, inclusive no VS Code, mostram os resultados booleanos se invertendo quando as variáveis passam a apontar para o mesmo objeto.

## Para lembrar

- **Operadores de identidade comparam se os objetos testados ocupam a mesma posição da memória, não se os valores são maiores, menores ou diferentes.**
- **`is` retorna True quando A e B ocupam a mesma região de memória; `is not` é a negação e retorna False nesse caso.**
- **`is` e `is not` são complementares: para o mesmo par de objetos, quando um dá True o outro dá False.**
- **Uma variável que recebe outra (`nome_curso = curso`) ocupa a mesma região de memória, então `curso is nome_curso` dá True.**
- **O operador de identidade funciona também com inteiros: com `saldo = 1000` e `limite = 1000`, `saldo is limite` dá True; com 1000 e 500, dá False.**

## O que esta nota responde

- Qual a diferença entre is e is not em Python?
- Como saber se duas variáveis em Python apontam para o mesmo lugar na memória?
- Por que is dá True quando atribuo uma variável a outra ou uso o mesmo valor inteiro?

## Conceitos

**Operadores de identidade** · **Operador is** · **Operador is not** · **Posição de memória de objetos** · **Valor booleano** · **Complementaridade entre operadores** · **Atribuição de variável a outra variável**

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Operadores de identidade** | Operadores utilizados para comparar se os objetos testados ocupam a mesma posição da memória. |

## Pegadinhas

- Operadores de identidade não verificam se um valor é maior, menor, igual ou diferente do outro; verificam se os dois objetos estão no mesmo lugar da memória.
- Para o mesmo par de objetos, `is` e `is not` dão resultados opostos: quando `is` dá True, `is not` dá False, e vice-versa.
- Quando os objetos estão na mesma região de memória, `is` dá True, mas `is not` dá False, porque a negação não se confirma.
- O operador `is` não funciona só com strings; também funciona com valores inteiros, como em `saldo is limite`.

## Teste-se

> [!question]- O que os operadores de identidade comparam?
> Se os objetos testados ocupam a mesma posição da memória.

> [!question]- Quais são os dois operadores de identidade do Python?
> `is`, que verifica se o objeto é o mesmo, e `is not`, que verifica se ele não é o mesmo.

> [!question]- Com `curso = "Curso de Python"` e `nome_curso = curso`, quanto dá `curso is not nome_curso`?
> False, porque as duas variáveis utilizam a mesma região de memória e a negação não se confirma.

> [!question]- Com `saldo = 1000` e `limite = 500`, quanto dão `saldo is limite` e `saldo is not limite`?
> `saldo is limite` dá False e `saldo is not limite` dá True, porque as variáveis não ocupam a mesma região de memória.

> [!question]- O que muda quando `saldo` e `limite` passam a valer 1000?
> A condição se inverte: `saldo is limite` passa a dar True e `saldo is not limite` passa a dar False, porque as duas apontam para o mesmo objeto na memória.

> [!question]- Por que se diz que `is` e `is not` são complementares?
> Porque, para o mesmo par de objetos, quando um dá True o outro dá False.

## Conteúdo

## Operadores de identidade

O objetivo desta aula é conhecer os **operadores de identidade** e como utilizá-los. Os pré-requisitos são ter o Python e o VS Code instalados. O percurso tem uma única etapa: conhecer os operadores.

### O que são os operadores de identidade

> [!definicao] Operadores de identidade
> Operadores utilizados para comparar se os objetos testados ocupam a mesma posição da memória.

Eles respondem a uma pergunta específica: o objeto A ocupa a mesma região de memória que o objeto B? O que interessa aqui não é saber se um valor é maior, menor, igual ou diferente do outro, mas se os dois estão no mesmo lugar da memória.

O Python oferece dois operadores para essa verificação:

| Operador | Pergunta que responde | Resultado quando os objetos estão na mesma região de memória |
|---|---|---|
| `is` | O objeto A ocupa a mesma região de memória que o objeto B? | `True` |
| `is not` | O objeto A **não** ocupa a mesma região de memória que o objeto B? (negação) | `False` |

Por isso, um operador é complementar ao outro: para o mesmo par de objetos, quando `is` dá `True`, `is not` dá `False`, e vice-versa.

### Exemplo com textos e números

No primeiro exemplo são definidas quatro variáveis:

- `curso`, com o valor `"Curso de Python"`;
- `nome_curso`, que recebe a variável `curso` e, portanto, também tem o valor `"Curso de Python"`;
- `saldo` e `limite`, que recebem o valor `200`.

```python
curso = "Curso de Python"
nome_curso = curso
saldo = 200
limite = 200

curso is nome_curso
curso is not nome_curso
saldo is limite
```

Os resultados são:

- `curso is nome_curso` dá `True`, porque as duas variáveis estão na mesma região de memória;
- `curso is not nome_curso` dá `False`, justamente porque ambas utilizam a mesma região de memória e a negação não se confirma;
- `saldo is limite` dá `True`. Esse teste com valores inteiros mostra que o operador não funciona só com strings.

### Exemplo no VS Code

No VS Code, no arquivo de operadores de identidade criado previamente, são declaradas duas variáveis com valores diferentes:

```python
saldo = 1000
limite = 500

saldo is limite
saldo is not limite
```

- `saldo is limite` dá `False`, porque as duas variáveis não ocupam a mesma região de memória;
- `saldo is not limite` dá `True`, porque realmente elas não ocupam a mesma região de memória.

Em seguida, as duas variáveis passam a ter exatamente o mesmo valor, apontando para o mesmo objeto, `1000`:

```python
saldo = 1000
limite = 1000

saldo is limite
saldo is not limite
```

Com isso, a condição booleana se inverte: `saldo is limite` passa a dar `True` e `saldo is not limite` passa a dar `False`. As variáveis estão na mesma região de memória, por isso a negação não se confirma. Esse resultado mostra mais uma vez que um operador é complementar ao outro.

### Quando usar

O operador é simples. Ele é útil quando você quer saber se um objeto ocupa ou não a mesma região de memória que outro. Na prática, ele é usado em duas formas de verificação: se o objeto **é** o mesmo (`is`) e se ele **não é** o mesmo (`is not`).

### Para praticar

O arquivo da aula está no repositório indicado no link da aula. Baixe-o, execute-o localmente, modifique-o e crie um exemplo seu, testando outros casos que quiser investigar. As dúvidas podem ser levadas ao Discord.

## Relacionado

- [[operadores-de-atribuicao-em-python-atribuicao-simples-e-combinada-com-operadores]]
- [[operadores-aritmeticos-e-precedencia-de-operadores-em-python]]
- [[operadores-logicos-em-python]]
- [[operadores-de-comparacao-em-python]]
