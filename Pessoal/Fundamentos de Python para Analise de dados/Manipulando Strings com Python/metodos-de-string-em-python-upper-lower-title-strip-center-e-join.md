---
titulo: "Métodos de String em Python: upper, lower, title, strip, center e join"
tags: [python, fundamentos, linguagens-de-programacao, conceitos, estudo]
data: 2026-12-22
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 14
conceitos: [Classe string, Métodos de string, Conversão entre maiúsculas e minúsculas, Remoção de espaços em branco, Centralização de texto com center, Caractere de preenchimento, Junção com join, Iterável]
---

# Métodos de String em Python: upper, lower, title, strip, center e join

> [!resumo] Do que se trata
> A aula apresenta os métodos mais usados da classe string do Python, começando pela conversão entre maiúsculas e minúsculas com upper, lower e title. Em seguida, mostra como remover espaços em branco com strip, lstrip e rstrip, úteis quando o valor vem do usuário ou do banco de dados. Por fim, ensina a centralizar textos com center, a juntar caracteres com join e compara essas soluções com a versão feita à mão ou com um for.

## Para lembrar

- **upper() converte todos os caracteres para maiúsculo, lower() converte todos para minúsculo e title() deixa 'Python' só com o primeiro caractere em maiúsculo.**
- **strip() remove os espaços em branco dos dois lados da string; lstrip() remove só os da esquerda e rstrip() só os da direita.**
- **center(14) centraliza o texto em uma largura total de 14 caracteres, e o segundo parâmetro define o preenchimento: 'Python'.center(14, '#') gera ####Python####.**
- **Com center, se o texto mudar de 'Python' para 'Java', os espaços são redivididos automaticamente, sem refazer a conta da centralização.**
- **No join, primeiro vem o caractere de junção e o iterável vai entre parênteses, como em '.'.join(curso); funciona com todo tipo de iterável, inclusive strings.**

## O que esta nota responde

- Como remover os espaços em branco do início e do fim de uma string em Python?
- Como centralizar um texto e preencher os lados com um caractere como # em Python?
- Como funciona o join e em que ordem escrevo o separador e o iterável?

## Conceitos

**Classe string** · **Métodos de string** · **Conversão entre maiúsculas e minúsculas** · **Remoção de espaços em branco** · **Centralização de texto com center** · **Caractere de preenchimento** · **Junção com join** · **Iterável**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Apresentação da aula, upper, lower, title | ▪▪ |
| strip e variações, center e join | ▪▪ |
| Uso do join; prática de caixa/espaços | ▪▪ |
| center e join na prática | ▪▪ |
| join versus for e encerramento | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **upper** | Converte todos os caracteres para maiúsculo. |
| **lower** | Converte todos os caracteres para minúsculo. |
| **title** | Converte todos para minúsculo, exceto o primeiro caractere. |
| **strip** | Elimina os espaços em branco da esquerda e da direita. |
| **lstrip** | Left strip: remove só os espaços da esquerda. |
| **rstrip** | Right strip: remove só os espaços da direita. |
| **center** | Centraliza a string: posiciona o texto no meio de um espaço de tamanho definido, sem exigir que você calcule nada na mão. |
| **width** | Primeiro parâmetro do center: o tamanho total que a string vai ter. |
| **Caractere de preenchimento** | Segundo argumento do center, opcional, que ocupa os espaços que sobram. Se nenhum for informado, o Python usa espaço em branco. |
| **join** | Junta os caracteres de uma string colocando um separador entre eles. Funciona com todo tipo de iterável. |

## Pegadinhas

- lstrip remove os espaços da esquerda e mantém os da direita; rstrip faz o contrário.
- O número passado ao center é o tamanho total da nova string, não a quantidade de caracteres acrescentados: "Python".center(10, "#") acrescenta só 4 cerquilhas.
- No join, o separador vem antes do ponto e o iterável vai entre parênteses: ".".join(curso), não curso.join(".").
- O join coloca o separador apenas entre os itens, não depois do último: P-y-t-h-o-n; o for com letra + "-" deixa um traço sobrando: P-y-t-h-o-n-.
- O join funciona com string, mas seu uso mais frequente é com outros iteráveis, como as listas.
- Com "Guilherme", o title() não mostra diferença porque o nome já está no formato que ele produz, não porque o método deixou de funcionar.

## Teste-se

> [!question]- Qual a diferença entre strip, lstrip e rstrip?
> O strip remove os espaços em branco dos dois lados. O lstrip remove só os da esquerda e o rstrip, só os da direita.

> [!question]- O que "Python".center(10, "#") retorna e por quê?
> Retorna ##Python##. A string tem 6 caracteres e o total pedido é 10, então entram 4 cerquilhas: duas no começo e duas no fim.

> [!question]- O que o center usa se o segundo argumento não for informado?
> Usa espaço em branco, porque o caractere de preenchimento é opcional.

> [!question]- Como colocar um traço entre as letras da variável menu com join?
> Com "-".join(menu). O separador vem primeiro e o iterável vai entre parênteses.

> [!question]- Que problema o for tem ao juntar letras com traço, e o join não?
> O for deixa um traço sobrando no final, e seria preciso controlar o último caractere, possivelmente com enumerate. O join só coloca o separador entre os itens.

> [!question]- O que o title faz com uma palavra de letras misturadas?
> Converte todos os caracteres para minúsculo, exceto o primeiro, que fica em maiúsculo. No exemplo da aula, o resultado é Python.

## Conteúdo

### Strings e fatiamento: o que esta aula cobre

Esta aula trata de **strings** e **fatiamento**. As strings já apareceram no estudo dos tipos de dados, que foi o primeiro contato com elas. Agora o passo é mais aprofundado, porque a classe string do Python tem vários métodos, mais operações e um uso mais abrangente.

Os objetivos são:

- conhecer métodos úteis para manipular objetos do tipo string;
- aprender a interpolar valores de variáveis;
- entender como funciona o fatiamento.

O pré-requisito é ter o Python e o VS Code instalados no computador.

#### O recorte do conteúdo

A classe string é muito rica em Python: tem muitos métodos e bastante literatura para consumir. Só esse assunto já renderia um conteúdo bem extenso, dividido em várias séries de vídeos, o que ficaria longo e maçante.

Por isso, a aula não esgota o tema. Ela se concentra no mais importante: o que é usado no dia a dia e o que é mais necessário saber para trabalhar com strings em Python.

#### As etapas

| Etapa | Assunto | O que será visto |
|---|---|---|
| 1 | Métodos úteis | Não todos, mas os principais: os mais utilizados da classe string, que ajudam no dia a dia e que você provavelmente vai encontrar ao trabalhar com Python |
| 2 | Interpolação de variáveis | Como formatar strings colocando variáveis no meio delas para receber valor, algo muito importante e feito o tempo todo |
| 3 | Fatiamento | O que é e como funciona, com mais detalhes |
| 4 | Strings de múltiplas linhas | Uma visão rápida do assunto, na etapa final |

### A classe string no Python

A classe string do Python é famosa por ser rica em métodos e muito fácil de trabalhar. Isso merece destaque porque, em algumas linguagens, manipular sequências de caracteres não é um trabalho trivial. Na comparação, o código em Python é muito mais legível.

### Maiúsculas e minúsculas: `upper`, `lower` e `title`

Os três primeiros métodos convertem as letras de uma string entre maiúsculas e minúsculas.

> [!exemplo] A variável `curso`
> A variável `curso` armazena a palavra Python escrita, de propósito, com letras maiúsculas e minúsculas misturadas. Assim fica fácil perceber o que cada método faz.

```python
curso.upper()  # PYTHON
curso.lower()  # python
curso.title()  # Python
```

Cada método trata os caracteres de uma forma:

| Método | O que faz | Resultado com `curso` |
|---|---|---|
| `upper` | Converte todos os caracteres para maiúsculo | `PYTHON` |
| `lower` | Converte todos os caracteres para minúsculo | `python` |
| `title` | Converte todos para minúsculo, exceto o primeiro caractere | `Python` |

No caso do `title`, portanto, é o `P` que fica em maiúsculo.

### Cortando espaços em branco

Outros métodos bem úteis são os que cortam os espaços em branco da string. Eles entram em cena quando o valor vem de fora do código: às vezes ele é informado pelo usuário, em resposta a uma pergunta do programa, e às vezes é recuperado do banco de dados.

### Removendo espaços em branco: `strip`, `lstrip` e `rstrip`

Às vezes, o valor informado pelo usuário ou recuperado do banco de dados vem com espaços no início e no fim da string. Em muitos cenários, esses espaços não são desejados, nem de um lado nem do outro.

Para removê-los em Python, usamos o método **`strip`**, que elimina os espaços em branco da esquerda e da direita.

Quando a intenção é limpar apenas um dos lados, há duas variações:

| Método | Significado | O que remove |
|---|---|---|
| `strip` | — | Espaços da esquerda e da direita |
| `lstrip` | *left strip* | Só os espaços da esquerda |
| `rstrip` | *right strip* | Só os espaços da direita |

No exemplo, a variável `curso` guarda uma string com espaço no começo e no fim:

```python
curso = "  Python  "
curso.strip()
curso.lstrip()
curso.rstrip()
```

O `strip` limpa os dois lados. Já o `lstrip` remove todo o espaço do lado esquerdo e mantém o do direito, enquanto o `rstrip` faz o contrário: remove todo o espaço do lado direito e mantém o do esquerdo.

### Centralizando uma string: `center`

Outra operação muito útil é a centralização de strings. Suponha que a variável `curso` tenha o valor `Python` e que você queira criar uma nova string com esse texto centralizado, com alguns caracteres no início e no fim, na mesma quantidade de cada lado.

Para isso existe o método **`center`**, que tem dois argumentos:

- **o número de caracteres** que a nova string vai ocupar no total;
- **o caractere de preenchimento**, que é opcional e ocupa os espaços que sobram. Se nenhum for informado, o Python usa espaço em branco.

```python
curso = "Python"
curso.center(10, "#")
```

O resultado é:

```text
##Python##
```

> [!exemplo] De onde vêm as quatro cerquilhas
> A string `Python` tem seis caracteres, e pedimos um total de 10.
> Por isso, o `center` acrescenta mais quatro caracteres para completar os dez.
> Como o caractere escolhido foi a cerquilha, ele concatena duas no começo e duas no fim.

O texto já fica centralizado automaticamente, sem que seja preciso fazer essa implementação na mão. Isso é muito útil para montar um menu bonito na linha de comando ou exibir uma mensagem para o usuário.

### Juntando caracteres: `join`

A junção é feita com o método **`join`**. Sua escrita segue esta ordem:

- primeiro vem o caractere que queremos usar na junção, neste caso o ponto final;
- a partir desse caractere, chamamos o método com `.join`;
- entre parênteses, passamos o iterável, que aqui é a nossa string.

```python
curso = "Python"
".".join(curso)
```

O `join` funciona com todo tipo de iterável. Como a string é um tipo de iterável em Python, ela também funciona com ele, e por isso podemos passar diretamente a variável `curso`.

O comportamento do `join` é muito parecido com o de um `for`: ele percorre o iterável item por item e, a cada passagem, coloca o item e o caractere definido na instrução. Neste exemplo, ele passa letra a letra pela variável `curso` e vai colocando o ponto final entre elas, de modo que o resultado começa com `P.y.t` e segue assim com as demais letras.

O resultado do `join` é `p.y.t.h.o.n`. Não há ponto depois do `n`, porque ele é o último item da sequência: o caractere escolhido entra apenas **entre** os itens.

### Quando usar o `join`

O `join` é muito útil, embora seja menos comum com strings. Seu uso mais frequente é com outros iteráveis, que aparecem mais à frente no curso, como as listas.

> [!exemplo] Montar um path
> Um uso possível do `join` é montar um path para acessar um arquivo. Geralmente isso é feito passando uma lista de diretórios, e por isso o método é mais comum com listas.

Ainda assim, vale saber que ele também funciona com string. Quando você tem uma sequência de caracteres e quer colocar um determinado valor entre cada letra, não precisa escrever um `for`: basta usar o `join`.

### Maiúsculas e minúsculas na prática

Para fixar os métodos, vale testá-los um a um, por etapas. O primeiro arquivo, `string1`, corresponde à etapa 1 e começa com a definição da variável `nome`:

```python
nome = "Guilherme"

print(nome.upper())
print(nome.lower())
print(nome.title())
```

Cada método produz um resultado diferente:

| Método | O que faz |
|---|---|
| `upper()` | Deixa tudo em maiúsculo |
| `lower()` | Deixa tudo em minúsculo |
| `title()` | Deixa só a primeira letra em maiúsculo |

Com o valor `"Guilherme"`, o `title()` não mostra diferença, porque o nome já está do jeito que se quer. Para enxergar o efeito, bagunce um pouco a string, alterando as letras maiúsculas e minúsculas, e execute de novo. O `upper()` exibe todas as letras em maiúsculo, o `lower()` exibe todas em minúsculo e o `title()` deixa em maiúsculo só o primeiro caractere.

### Eliminando espaços em branco

O segundo exemplo trata da remoção de espaços em branco. O texto usado é `Olá mundo`, com dois espaços no início e quatro no final:

```python
texto = "  Olá mundo    "

print(texto)
print(texto.strip())
print(texto.rstrip())
print(texto.lstrip())
```

Ao exibir só `texto`, os espaços aparecem preservados. Já com `texto.strip()`, eles são cortados.

Também é possível cortar os espaços de um lado só: o `rstrip()` remove os da direita, e o `lstrip()` remove os da esquerda.

| Exibição | Espaços da esquerda | Espaços da direita |
|---|---|---|
| `texto` | Mantidos | Mantidos |
| `texto.strip()` | Removidos | Removidos |
| `texto.rstrip()` | Mantidos | Removidos |
| `texto.lstrip()` | Removidos | Mantidos |

> [!exemplo] Como enxergar os espaços da direita
> Os espaços do final são mais difíceis de ver no resultado. Para facilitar, coloque um ponto final depois do texto em todas as exibições e execute novamente.
>
> - No texto original, há espaço em branco antes do ponto.
> - Com `strip()`, os espaços do início e do fim somem.
> - Com `rstrip()`, o espaço da esquerda continua e o da direita é removido.
> - Com `lstrip()`, o espaço da esquerda é removido e só o da direita continua.

Por isso, a família do `strip` é a escolha quando é preciso remover espaços em branco de uma string.

### Junção e centralização

Por fim, restam os métodos de junção e de centralização de strings.

### Centralização com `center`

Por fim, vimos a centralização e a junção de strings. A centralização, feita com o método **`center`**, é útil para montar menus no terminal: ela posiciona o texto no meio de um espaço de tamanho definido, sem exigir que você calcule nada na mão.

Suponha que queremos montar um menu com a string `Python` no meio, cercada por cerquilhas. A forma manual é escrever tudo diretamente:

```python
print("####Python####")
```

O resultado tem 14 caracteres. Além da string `Python`, há 4 cerquilhas à esquerda e 4 à direita, ou seja, 8 caracteres a mais.

Em vez de contar esses caracteres, podemos usar o `center`. O primeiro parâmetro é o `width`, o tamanho total que a string vai ter. O método já centraliza o texto, dividindo os espaços igualmente entre a esquerda e a direita:

```python
menu = "Python"
print(menu.center(14))
```

O texto fica na mesma posição da versão manual. A diferença é que uma tem as cerquilhas e a outra tem apenas espaços em branco.

Para preencher esses espaços, basta informar um segundo parâmetro com o caractere desejado, neste caso a cerquilha:

```python
print(menu.center(14, "#"))
```

Agora a saída é igual à do menu escrito à mão:

```text
####Python####
```

#### Por que usar o `center`

O código fica muito mais simples, e você não precisa se preocupar com a conta da centralização:

- **Para aumentar o menu:** se amanhã você quiser mais caracteres, basta aumentar o `width`, sem calcular quantos vão à esquerda e quantos vão à direita.
- **Para trocar o texto:** se a string mudar de `Python` para `Java`, que tem menos caracteres, os espaços são redivididos automaticamente e o texto continua centralizado.

### Junção com `join`

O **`join`** serve para juntar os caracteres de uma string colocando um separador entre eles. Suponha que queremos um traço entre as letras de `Python`, para que a string final fique assim:

```text
P-y-t-h-o-n
```

Não é preciso fazer um `for` e imprimir item a item no terminal. Basta chamar o `join` a partir do separador:

```python
print("-".join(menu))
```

O resultado é exatamente o desejado, sem definir a string na mão nem criar uma iteração.

#### Como seria com um `for`

Para comparar, a versão com iteração percorre o menu letra a letra e imprime cada uma seguida do traço:

```python
for letra in menu:
    print(letra + "-", end="")
print()
```

O resultado é parecido, mas sobra um traço no final:

```text
P-y-t-h-o-n-
```

> [!atenção] O traço que sobra no final
> Com o `for`, você mesmo teria que controlar o último caractere. Seria preciso verificar se a iteração está na última letra, possivelmente usando um `enumerate` para saber se chegou ao último índice, e então cortar o traço excedente. Com o `join`, esse controle não é necessário.

Fazer essa junção com o `for` exigiria controlar o caractere que sobra no final: seria preciso, possivelmente, usar um `enumerate`, verificar se o laço chegou ao último índice e, aí, cortar esse caractere. Com o `join`, é muito mais simples: ele já entrega o mesmo resultado, sem nenhum desses controles.

Com isso se encerra a etapa 1. Ela já reúne bastante informação e mostra como o Python permite trabalhar com strings de uma forma bem prática.

## Relacionado

- [[conversao-de-tipos-em-python-construtores-int-float-e-str-divisao-com-e-e-f-stri]]
- [[tipos-de-dados-em-python-categorias-numericos-booleanos-strings-e-modo-interativ]]
- [[tipos-de-dados-em-python-inteiros-flutuantes-complexos-strings-e-booleanos]]
- [[variaveis-e-constantes-em-python-declaracao-atribuicao-convencoes-e-boas-pratica]]

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Python 3 → Python`
