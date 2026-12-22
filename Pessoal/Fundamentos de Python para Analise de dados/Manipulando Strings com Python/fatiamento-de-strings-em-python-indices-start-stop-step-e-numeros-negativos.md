---
titulo: "Fatiamento de Strings em Python: índices, start, stop, step e números negativos"
tags: [python, fundamentos, linguagens-de-programacao, conceitos, estudo]
data: 2026-12-22
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 6
conceitos: [Fatiamento de strings, Substring, Índice 0-based, Start e stop, Step (passo), Cópia de string, Espelhamento de string, Índices negativos]
---

# Fatiamento de Strings em Python: índices, start, stop, step e números negativos

> [!resumo] Do que se trata
> A aula ensina a técnica de fatiamento de strings em Python, que retorna substrings a partir do início, do fim e do passo, começando pelo acesso a um caractere pelo índice. Mostra como omitir o start ou o stop, informar ambos, definir o step, copiar a string inteira com [:] e espelhá-la com [::-1]. Por fim, reúne os exemplos em um arquivo com print e explica o acesso aos caracteres a partir do final com números negativos.

## Para lembrar

- **O fatiamento usa a forma \[start:stop:step] e retorna uma substring, ou seja, uma parte da string original.**
- **O caractere na posição do stop não é incluído: nome\[:9] retorna só até o índice 8.**
- **Com o start vazio, o Python pega desde o início; com o stop vazio, vai até o final, sem precisar conhecer o tamanho da string.**
- **nome\[:] retorna uma cópia da string inteira, e nome\[::-1] retorna uma cópia invertida (espelhamento).**
- **Índices negativos acessam a string a partir do final: -1 é a última letra e -2 é a penúltima.**

## O que esta nota responde

- Como pego só um pedaço de uma string em Python?
- Como inverto uma string em Python usando fatiamento?
- Como acesso a última letra de uma string sem saber o tamanho dela?

## Conceitos

**Fatiamento de strings** · **Substring** · **Índice 0-based** · **Start e stop** · **Step (passo)** · **Cópia de string** · **Espelhamento de string** · **Índices negativos**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Fatiamento com start, stop e step | ▪▪ |
| Prática e acesso com números negativos | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Fatiamento de strings** | Técnica utilizada para retornar substrings (partes da string original), informando o início (start), o fim (stop) e o passo (step): \[start:stop:step]. |
| **Substrings** | Partes da string original. |
| **Contagem 0-based** | Contagem do índice que começa em 0. |
| **stop** | Segundo argumento, que indica onde o fatiamento tem que parar. |
| **step** | É o passo. Pode ser qualquer número inteiro, inclusive negativo. |

## Pegadinhas

- O caractere na posição do stop não entra no resultado: nome\[:9] retorna até o índice 8, não até o 9.
- O primeiro caractere está no índice 0, não no 1, porque a contagem é 0-based.
- nome\[:9] vai do início até o índice 8; nome\[10:] vai do índice 10 até o final da string.
- nome\[:] retorna uma cópia da string inteira; nome\[::-1] retorna uma cópia invertida.
- Pelo início, o primeiro caractere é o índice 0; pelo final, a última letra é -1, e -2 já é a penúltima.
- nome\[10:16] retorna "Arthur"; com passo 2, nome\[10:16:2] retorna só "Atu".

## Teste-se

> [!question]- Quais são os três valores informados no fatiamento e em que ordem?
> Início, fim e passo, na forma \[start:stop:step].

> [!question]- Por que nome\[:9] retorna "Guilherme" sem incluir o índice 9?
> Porque o índice de parada não é incluído. O fatiamento vai até 9 menos 1, ou seja, até o índice 8.

> [!question]- O que acontece quando o start ou o stop fica vazio?
> Com o start vazio, o Python pega desde o início. Com o stop vazio, pega até o final da string, sem que você precise conhecer o tamanho dela.

> [!question]- Por que nome\[10:16:2] resulta em "Atu"?
> O intervalo de 10 a 16 corresponde a "Arthur", e o passo 2 pega as letras de 2 em 2: A, t e u. Depois do u, o trecho acaba.

> [!question]- Como espelhar uma string com fatiamento?
> Basta não informar start nem stop e passar o step como -1: nome\[::-1]. O Python cria uma cópia invertida da string.

> [!question]- Como acessar a última e a penúltima letra de uma string?
> Com números negativos: -1 retorna a última letra e -2 retorna a penúltima. No exemplo da aula, são "o" e "h".

## Conteúdo

### Fatiamento de strings

O **fatiamento de strings** é uma técnica utilizada para retornar **substrings**, ou seja, partes da string original. Para isso, informamos o início, o fim e o passo.

> [!definicao] Fatiamento de strings
> Técnica utilizada para retornar substrings (partes da string original), informando o início (`start`), o fim (`stop`) e o passo (`step`): `[start:stop:step]`.

Todos os exemplos a seguir usam a mesma variável, com um nome completo:

```python
nome = "Guilherme Arthur de Carvalho"
```

### Acessando um caractere pelo índice

Para acessar a string, utilizamos o **índice**. A contagem é *0-based*, isto é, começa em 0. Por isso, para pegar o primeiro caractere, usamos o índice `0`, onde está o `G`:

```python
nome[0]  # "G"
```

### Omitindo o início

Se o `start` ficar vazio e colocarmos apenas os dois-pontos e um número, o Python considera a string desde o início, ou seja, desde a posição 0.

O segundo argumento, o `stop`, indica onde o fatiamento tem que parar:

```python
nome[:9]  # "Guilherme"
```

Contando os caracteres a partir de 0, chegamos ao índice 9, mas ele não entra no resultado. O fatiamento vai até 9 menos 1, ou seja, retorna até o índice 8.

> [!atenção] O índice de parada não é incluído
> O caractere na posição do `stop` fica de fora. Em `nome[:9]`, o último caractere retornado é o do índice 8.

### Omitindo o fim

Também podemos fazer o contrário: passar o início e deixar vazio o que vem depois dos dois-pontos. Nesse caso, o fatiamento vai do índice informado até o final da string:

```python
nome[10:]  # "Arthur de Carvalho"
```

O índice 9 é o espaço em branco e o 10 é o `A`. Por isso, o resultado começa em `Arthur`.

A vantagem desse esquema é que não precisamos informar tudo:

- com o `start` vazio, o Python pega desde o início;
- com o `stop` vazio, o Python pega até o final da string.

O principal ponto é que você não precisa conhecer o tamanho máximo da string, pois o Python faz esse cálculo para nós.

### Informando início e fim

Às vezes, queremos pegar só um pedaço da string, a substring. Para isso, passamos tanto o início quanto o fim:

```python
nome[10:16]  # "Arthur"
```

Com o início no índice 10 e a parada no 16, o retorno é somente `Arthur`.

### Definindo o passo

Além do intervalo, podemos passar o **`step`**, que é o passo. Ele pode ser qualquer número inteiro, inclusive negativo.

O intervalo de 10 a 16 corresponde a `Arthur`. Se pedirmos as letras de 2 em 2, o resultado muda:

```python
nome[10:16:2]  # "Atu"
```

> [!exemplo] Por que o resultado é `Atu`?
> - Primeiro, o Python recupera o `A`.
> - Depois, conta 1, 2 e recupera o `t`.
> - Conta 1, 2 novamente e recupera o `u`.
> - Por fim, conta 1 e o trecho acaba: não existe o 2 para ele pegar.

### Copiando a string inteira

Se colocarmos apenas os dois-pontos entre os colchetes, sem `start` e sem `stop`, o retorno é uma cópia da string, exatamente inteira:

```python
nome[:]  # "Guilherme Arthur de Carvalho"
```

### Espelhando uma string

Há um truque bem famoso em Python para **espelhar** uma string. Basta não informar o `start` nem o `stop` e passar o `step` como `-1`:

```python
nome[::-1]  # "ohlavraC ed ruhtrA emrehliuG"
```

O Python cria uma cópia da string, porém invertida: é o espelhamento.

### Resumo das formas de fatiamento

| Forma | O que retorna | Resultado |
|---|---|---|
| `nome[0]` | O primeiro caractere | `G` |
| `nome[:9]` | Do início até o índice 8 | `Guilherme` |
| `nome[10:]` | Do índice 10 até o final | `Arthur de Carvalho` |
| `nome[10:16]` | Do índice 10 até o 15 | `Arthur` |
| `nome[10:16:2]` | O mesmo intervalo, de 2 em 2 | `Atu` |
| `nome[:]` | Uma cópia da string inteira | `Guilherme Arthur de Carvalho` |
| `nome[::-1]` | Uma cópia invertida da string | `ohlavraC ed ruhtrA emrehliuG` |

### O fatiamento na prática

Para ver o espelhamento e os demais exemplos de fatiamento funcionando, basta reuni-los em um arquivo, aqui chamado de `string3`, e colocar cada um dentro de um `print`. Ao executar o arquivo, os resultados aparecem na tela e confirmam que as fatias funcionam como esperado.

### Acesso com números negativos

O fatiamento também trabalha com **números negativos**, que servem para acessar a string a partir do final. Isso é útil quando interessa uma das últimas letras do texto.

Na aula, o exemplo é uma string com o nome do professor, que termina com as letras "h" e "o":

- para pegar a última letra, basta passar `-1`: o Python vai até o final da string e retorna a letra "o";
- para pegar a letra "h", que vem logo antes, basta passar `-2`.

| Número passado | Posição na string | Letra obtida |
|---|---|---|
| `-1` | última letra | "o" |
| `-2` | penúltima letra | "h" |

A mesma lógica vale para qualquer outro número negativo. É assim que se faz o acesso aos caracteres de uma string com a técnica de **fatiamento** em Python.

## Relacionado

- [[metodos-de-string-em-python-upper-lower-title-strip-center-e-join]]
- [[interpolacao-de-variaveis-em-strings-em-python-format-e-f-string]]
