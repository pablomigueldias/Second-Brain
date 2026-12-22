---
titulo: "Interpolação de Variáveis em Strings em Python: %, format e f-string"
tags: [python, variaveis, fundamentos, linguagens-de-programacao, estudo]
data: 2026-12-22
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 16
conceitos: [Interpolação de variáveis, Old style com %, "Marcadores %s, %d e %f", Método format, Argumentos nomeados, Interpolação com dicionário, f-string, Formatação de casas decimais e width]
---

# Interpolação de Variáveis em Strings em Python: %, format e f-string

> [!resumo] Do que se trata
> A aula ensina as três formas de inserir valores de variáveis em strings em Python: o old style com %, o método format e a f-string, que é a recomendada hoje. Mostra as variações do format, com chaves vazias, índices, argumentos nomeados e dicionário, e por que a dependência da ordem levou o % ao desuso. Termina com a formatação de casas decimais em f-strings, com e sem width, e com a prática de todas as formas no VS Code.

## Para lembrar

- **Interpolar é inserir o valor de variáveis dentro de uma string; em Python há três formas: o sinal %, o método format e a f-string, que é a recomendada e a mais usada no dia a dia.**
- **No old style, %s marca string, %d marca inteiro e %f marca ponto flutuante, e os valores entram na ordem em que aparecem nos parênteses: inverter as variáveis inverte a mensagem.**
- **No format com argumentos nomeados, o que importa é o identificador entre chaves: os valores podem ser passados em qualquer ordem e a mesma variável pode aparecer várias vezes na string.**
- **Para limitar casas decimais na f-string, use :.Nf dentro das chaves: com pi = 3.14159, f"{pi:.2f}" resulta em 3.14.**
- **A sintaxe completa da formatação decimal é dois pontos, width, ponto, número de casas e f, como em {pi:10.2f}; o width é opcional e, sem ele, nenhum espaço em branco é adicionado.**

## O que esta nota responde

- Quais são as três formas de interpolar variáveis em strings no Python e qual devo usar hoje?
- Como passo valores para o format usando índices, argumentos nomeados ou um dicionário?
- Como mostro um float com só duas casas decimais em uma f-string e para que serve o width?

## Conceitos

**Interpolação de variáveis** · **Old style com %** · **Marcadores %s, %d e %f** · **Método format** · **Argumentos nomeados** · **Interpolação com dicionário** · **f-string** · **Formatação de casas decimais e width**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Formas de interpolação e old style | ▪▪ |
| Método format: chaves vazias e índices | ▪▪ |
| Argumentos nomeados, dicionário e f-string | ▪▪ |
| Casas decimais e prática no VS Code | ▪▪ |
| Prática de format, f-string e decimais | ▪▪ |
| Width opcional e número de casas | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Interpolar** | Inserir o valor de variáveis dentro de uma string. |
| **Old style (%)** | Forma em que se coloca dentro da string um marcador que indica o local onde cada variável será substituída; depois da string vem o sinal % e, entre parênteses, as variáveis em ordem. |
| **%s, %d e %f** | Marcadores do old style conforme o tipo do valor: %s para string, %d para inteiro e %f para ponto flutuante. |
| **Método .format** | Evolução do old style, também compatível com Python 2, em que se abrem e fecham chaves no ponto em que a variável deve aparecer e se passam as variáveis dentro do .format no final da string. |
| **Índice no .format** | A posição, entre as chaves, da variável que deve entrar naquele ponto da string. É zero based: a primeira variável ocupa a posição 0. |
| **Identificador** | O nome que a variável tem dentro da string, colocado entre chaves. Na passagem, vai antes do =, na forma identificador=variável. |
| **f-string** | Forma muito parecida com o format, com a letra f na frente da string e o nome da variável diretamente entre as chaves, sem precisar do .format no final. |
| **Width** | O tamanho para exibir o valor: um número opcional colocado entre os dois pontos e o ponto da formatação. Quando omitido, o efeito é o mesmo de usar 0. |

## Pegadinhas

- O % ainda é compatível, mas não é mais recomendado; a forma recomendada hoje é a f-string.
- O índice do .format começa em 0, não em 1.
- Chaves vazias no .format não resolvem o problema da ordem: se as variáveis forem trocadas, os valores saem trocados, como no %.
- Inverter a ordem com %s e %d dá erro, porque uma string cai onde se espera um inteiro; com %s nos dois, o código executa, mas a informação sai trocada.
- Com chaves vazias ou %, a variável repetida precisa ser passada várias vezes; com índice ou nome no .format, ela é passada uma vez e reaproveitada.
- Em identificador=variável, antes do = vai o nome que está entre chaves na string; depois do = vai a variável com o valor. Se a string tem {name}, o argumento é name=nome, não nome=nome.

## Teste-se

> [!question]- Quais são as três formas de interpolar variáveis em Python e qual é a recomendada?
> O sinal de porcentagem (%), o método format e a f-string. A recomendada, e a mais utilizada no dia a dia, é a f-string.

> [!question]- Por que o % caiu em desuso?
> Pela complexidade com outros tipos de dados, como dicionários e tuplas, e pela dependência da ordem das variáveis. Com muitas variáveis, é fácil errar a ordem, e o código fica difícil de ler e manter.

> [!question]- Qual é a vantagem de usar índices no .format?
> O reaproveitamento: a variável é passada uma única vez e pode aparecer várias vezes na string, bastando repetir o índice. O índice também permite contornar a questão da ordem dos argumentos.

> [!question]- O que exibe "{1} {0}".format(idade, nome)?
> O nome e depois a idade. A contagem começa em zero, então idade está na posição 0 e nome na posição 1.

> [!question]- O que acontece se a f-string usar uma variável que não existe, como nome2?
> O Python reclama e informa que nome2 não está definido.

> [!question]- Qual é a diferença entre :10.2f e :.2f?
> Os dois exibem duas casas decimais. O :10.2f acrescenta espaços por causa do width 10; o :.2f, sem width, não acrescenta espaços.

## Conteúdo

### Interpolação de variáveis em strings

**Interpolar** é inserir o valor de variáveis dentro de uma string. Em Python, existem três formas de fazer isso:

- o sinal de porcentagem (`%`);
- o método `format`;
- a **f-string**.

As três serão vistas, mas com pesos diferentes. A primeira e a segunda aparecem com menos profundidade, e a terceira com um pouco mais, porque é a mais utilizada no dia a dia e a forma recomendada hoje.

| Forma | Situação atual |
|---|---|
| `%` (old style) | Nasceu junto com a linguagem, na época do Python 2. Ainda é compatível, mas não é mais recomendada e seu uso é raro |
| Método `format` | Segunda forma, vista com menos profundidade |
| f-string | Recomendada e a mais utilizada no dia a dia |

O `%` deixou de ser recomendado por causa da sua complexidade quando a interpolação envolve outros tipos de dados, como dicionários e tuplas.

### O problema a resolver

O exemplo parte de quatro variáveis: `nome`, `idade`, `profissao` e `linguagem`. A ideia é montar uma mensagem que diga o nome da pessoa, quantos anos ela tem, com o que trabalha e em qual curso está matriculada.

No exemplo, os valores são definidos de forma estática, mas poderiam ter vindo de um banco de dados ou ter sido digitados pelo usuário na linha de comando.

Uma maneira de juntar esses valores ao texto é concatenar com o caractere `+`. Isso funciona, porém o recomendado é utilizar uma das três formas de interpolação.

### Old style: interpolação com `%`

Nesta forma, você coloca dentro da string um marcador que indica o local onde cada variável será substituída. O marcador muda conforme o tipo do valor:

| Marcador | Tipo do valor |
|---|---|
| `%s` | String |
| `%d` | Inteiro |
| `%f` | Ponto flutuante |

Uma vez definidos os locais dentro da string, você escreve o sinal `%` depois dela e passa, entre parênteses, as variáveis em ordem:

```python
"Olá, me chamo %s. Tenho %d anos de idade, trabalho com %s e estou matriculado no curso de %s." % (nome, idade, profissao, linguagem)
```

O Python substitui os marcadores seguindo a sequência dos parênteses:

- o primeiro, `%s`, recebe `nome`;
- o segundo, `%d`, recebe `idade`, que é um valor inteiro;
- o terceiro, `%s`, recebe `profissao`;
- o quarto, `%s`, recebe `linguagem`.

> [!atenção] A ordem das variáveis importa
> Os valores entram na string na ordem em que foram passados dentro dos parênteses. Se você inverter as variáveis, a mensagem também sai invertida. Por isso, é superimportante manter a ordem.

#### Por que essa forma caiu em desuso

A dependência da ordem é um dos motivos que tornam o `%` complexo e o levaram ao desuso.

A string do exemplo é grande, mas nem tanto. Imagine uma duas ou três vezes maior, ou então uma do mesmo tamanho, porém toda composta por variáveis. Nos dois casos, a lista de variáveis entre parênteses ficaria enorme, e o programador poderia errar a ordem.

Se o programador errar a ordem dessa lista enorme, o valor errado vai parar no lugar em que deveria estar outra variável. O código fica muito difícil de manter e também de ler depois. Esse é um ponto muito negativo da abordagem classificada como **old style**.

### O método `.format`

Uma evolução do old style, também compatível com Python 2, é formatar a string com o **método `.format`**. As variáveis e a mensagem do exemplo continuam as mesmas; o que muda é a maneira de encaixar os valores no texto. O `.format` oferece várias formas de fazer isso.

#### Primeira forma: chaves vazias

Em vez de `%s` e `%d`, basta abrir e fechar chaves, `{}`, no ponto em que a variável deve aparecer. No final da string, coloca-se `.format` e, dentro dele, em sequência, as variáveis que vão preencher o template:

```python
"{} {} {} {}".format(nome, idade, profissao, linguagem)
```

O funcionamento é muito semelhante ao do método anterior, e por isso os problemas também se repetem: as variáveis precisam ser informadas em sequência e, se a ordem estiver errada, os valores saem trocados.

Comparada visualmente com o old style, essa primeira forma nem tem tanta vantagem:

- as chaves também ocupam dois caracteres, assim como `%s` e `%d`;
- a manutenibilidade do código é praticamente a mesma;
- o código acaba até aumentando, porque é preciso escrever a palavra `format`.

Dá até para considerar este exemplo um pouco negativo em relação ao anterior.

#### Segunda forma: índice da variável entre chaves

A diferença do `.format` está em uma capacidade um pouco maior de customização. É possível colocar entre as chaves a **posição** da variável que deve entrar naquele ponto da string.

Para demonstrar, a ordem das variáveis dentro do `.format` foi invertida: em vez de começar por nome, começa por linguagem. O que era o último passou a ser o primeiro, o penúltimo passou a ser o segundo e assim sucessivamente.

> [!atenção] A contagem começa em zero
> O índice é *zero based*: a primeira variável passada ao `.format` ocupa a posição 0, e não a posição 1.

As posições ficam assim:

| Índice | Variável |
|---|---|
| 0 | linguagem |
| 1 | profissão |
| 2 | idade |
| 3 | nome |

Na string, os índices aparecem na ordem 3, 2, 1 e 0:

```python
"{3} {2} {1} {0}".format(linguagem, profissao, idade, nome)
```

O Python respeita o número indicado: `{3}` pega o valor de nome, `{2}` o de idade, `{1}` o de profissão e `{0}` o de linguagem. Assim, mesmo com os argumentos invertidos, cada valor entra no lugar certo.

#### Por que usar o índice

À primeira vista, pode não ficar claro em que colocar um número ajuda. A vantagem surge quando a mesma variável aparece em várias partes da string.

> [!exemplo] Uma variável repetida na string
> Imagine que o nome apareça no começo da string, no meio, depois no final e ainda por último.
> Em vez de repetir a variável na passagem de argumentos (nome, nome, nome, nome), basta escrever `{3}` em cada um desses pontos, pois 3 é o índice que ela ocupa entre os argumentos.

Com as chaves vazias, esse reaproveitamento não é possível. No old style também não: a variável precisa ser passada várias e várias vezes. É por isso que existe esse outro formato dentro do `.format`.

#### Terceira forma: argumentos nomeados

Outra variação é passar os argumentos de forma **nomeada**. O código fica um pouco mais visual, porque mostra quais são as variáveis que vão entrar na string.

### Argumentos nomeados no `format`

Outra variação do `format` é passar os argumentos de forma nomeada. Ela é mais visual, porque a própria string mostra quais variáveis vão compô-la:

```python
"Olá, me chamo {nome}, eu tenho {idade} anos de idade, trabalho como {profissao} e estou matriculado no curso de {linguagem}.".format(
    nome=nome,
    idade=idade,
    profissao=profissao,
    linguagem=linguagem
)
```

Nesse exemplo, o ganho pode parecer pequeno: depois de "me chamo", é óbvio que vem um nome. No dia a dia de um programa, porém, nem sempre a mensagem deixa tão claro qual valor entra naquele miolo. Por isso, poder usar o nome da variável é muito útil: aumenta a **legibilidade** do código.

#### Como passar os valores

Agora não basta informar a variável. É preciso informar também o **identificador**, isto é, o nome que ela tem dentro da string. A forma é `identificador=variável`:

- antes do `=` vai sempre o identificador que foi colocado entre chaves na string;
- depois do `=` vai a variável que contém o valor.

No exemplo, os identificadores são iguais aos nomes das variáveis (`nome`, `idade`, `profissao` e `linguagem`) apenas para facilitar.

> [!atenção] O identificador precisa bater com o da string
> Se dentro da string estivesse `{name}` em vez de `{nome}`, o argumento também teria que ser `name`, como em `name=nome`.

### Passando os valores por um dicionário

A mesma ideia funciona com um dicionário. Em vez de passar `nome`, `idade`, `profissao` e `linguagem` um a um, define-se um dicionário `pessoa` com todos os valores, e é ele que vai para o `format`:

```python
pessoa = {
    "nome": "Guilherme",
    "idade": 28,
    "profissao": "programador",
    "linguagem": "Python"
}
```

Isso funciona porque todas as chaves do dicionário batem com os identificadores que estão dentro da string.

Tanto com argumentos nomeados quanto com o dicionário, a saída é a mesma:

```text
Olá, me chamo Guilherme, eu tenho 28 anos de idade, trabalho como programador e estou matriculado no curso de Python.
```

### f-string

A **f-string** é muito parecida com o `format`. A diferença é que não é mais preciso colocar o `.format` no final: o nome da variável vai diretamente entre as chaves.

```python
f"Olá, me chamo {nome}, eu tenho {idade} anos de idade, trabalho como {profissao} e estou matriculado no curso de {linguagem}."
```

A mensagem é a mesma, mas o código fica muito mais limpo e direto. Não é mais necessário, no final da string:

- relacionar cada identificador à sua variável;
- passar a sequência de variáveis;
- passar o índice.

#### Existe desvantagem?

Se fosse para citar uma, seria a repetição: quando a variável `nome` aparece várias vezes na mensagem, é preciso escrevê-la várias vezes dentro da string.

Ainda assim, essa desvantagem não chega a ser muito grande. O nome da variável ajuda a compor a legibilidade da string, e com isso a repetição volta a ser um ponto positivo.

### Formatação de valores decimais com f-string

A formatação serve para controlar como um valor é exibido. Imagine um `float` muito grande, do qual se quer mostrar só duas casas decimais depois da vírgula.

Com f-string, essa formatação é feita na própria string e, para valores decimais, usa um ponto (`.`).

### Formatando casas decimais com f-string

Para formatar um valor decimal em uma f-string, coloca-se, depois da variável, o **width** (o tamanho), um ponto e o número de casas desejado. Isso serve para exibir só parte das casas de um `float` muito longo.

A sintaxe tem estas partes, nesta ordem:

- `:` (dois pontos), que abre a formatação;
- o width, que é um número;
- `.` (ponto);
- outro número, que é a quantidade de casas decimais;
- `f`, que indica que o valor formatado é um `float`.

#### Sem width

O valor de pi é 3.14159, seguido de muitos outros números. Só nesse trecho já são cinco casas depois da vírgula, e queremos apenas duas. Basta informar essa quantidade depois do ponto:

```python
pi = 3.14159
print(f"Valor de pi: {pi:.2f}")
```

O `.2` faz com que só o `14` seja considerado depois da vírgula, e o resultado é `3.14`. Como nenhum width foi passado, ele vale zero, e por isso nenhum espaço em branco é adicionado.

#### Com width

A formatação é a mesma; a diferença é que agora se informa um width, neste caso `10`:

```python
print(f"Valor de pi: {pi:10.2f}")
```

O valor continua com duas casas, mas agora aparecem espaços em branco antes dele. Na contagem da aula, são dez espaços do width, fora o espaço que já estava escrito na própria string, o que totaliza onze espaços em branco.

Dessa forma, a formatação fica bastante simplificada.

### Praticando a interpolação no VS Code

Para testar as formas de interpolar variáveis, crie um arquivo chamado `string2.py` e copie para ele a definição das variáveis já usada antes. A mensagem é curta de propósito: exibe apenas o nome e a idade.

#### Primeira forma: porcentagem

Na primeira forma, usa-se o `%` depois da string e, entre parênteses, passam-se as variáveis:

```python
print("Nome: %s Idade: %d" % (nome, idade))
```

Ao executar, o programa exibe o nome, Guilherme, e a idade, 28.

É uma forma muito simples, mas tem desvantagens:

- com uma string muito grande, fica ruim de ler;
- com muitas variáveis, fica ruim de concatenar;
- é possível inverter a ordem das variáveis e errar a informação.

> [!exemplo] O que acontece quando a ordem é invertida
> Se as variáveis forem passadas como `(idade, nome)`, a execução dá erro, porque se tenta colocar uma variável do tipo string em um lugar que espera um inteiro.
>
> Trocando a marcação para deixar os dois como string, o código volta a funcionar:
>
> ```python
> print("Nome: %s Idade: %s" % (idade, nome))
> ```
>
> Só que a informação fica divergente: a idade aparece no lugar do nome, e o nome no lugar da idade.

Por isso, essa forma já não é muito utilizada.

#### Segunda forma: `format`

Na segunda forma, abrem-se e fecham-se chaves nos pontos em que os valores devem entrar, e as variáveis são passadas ao `format`:

```python
print("Nome: {} Idade: {}".format(nome, idade))
```

Também funciona, mas o problema é o mesmo: se a idade for trocada com o nome, o programa executa normalmente e exibe tudo trocado.

#### `format` com índices

Para contornar a questão da ordem, é possível passar os índices dentro das chaves. Cada índice indica a posição da variável no `format`:

```python
print("Nome: {1} Idade: {0}".format(idade, nome))
```

Aqui, `idade` está na posição 0 e `nome` está na posição 1. Ao executar, a mensagem é exibida conforme o esperado, porque o índice de cada valor foi informado.

Os índices passados entre chaves indicam a posição de cada variável que se quer utilizar. A vantagem dessa abordagem é o **reaproveitamento**: se for preciso exibir o nome de novo, basta repetir o índice dele na string. A variável é passada apenas uma vez ao `format` e pode ser utilizada quantas vezes for necessário, sem limite.

```python
"{1} {0} {1}".format(idade, nome)
```

### `format` com argumentos nomeados

Outra forma de usar o `format` é passar os valores **nomeados**. Em vez de depender da posição, cada valor recebe um identificador, e é esse identificador que aparece entre as chaves.

Como o que importa é o identificador, os valores podem ser passados em qualquer ordem. No exemplo, os identificadores são `name` e `age`. Mesmo trocando os dois de lugar na chamada, o código executa da forma esperada:

```python
"{name} {age}".format(age=idade, name=nome)
```

Essa abordagem é interessante por dois motivos:

- mantém o reaproveitamento, pois a mesma variável pode aparecer várias vezes na string;
- deixa a string muito mais fácil de entender, já que cada espaço tem um nome.

### `format` com um dicionário

Também é possível guardar os valores em um dicionário e entregá-lo ao `format`. Aqui não é importante entender o dicionário em detalhes, pois ele será visto em outros momentos. O objetivo é apenas definir os valores de nome e idade e usá-los na string.

A string continua com os identificadores entre chaves. A diferença está na chamada: em vez de passar item a item, usam-se os asteriscos seguidos do dicionário `dados`.

```python
dados = {"nome": nome, "idade": idade}
"{nome} {idade}".format(**dados)
```

O resultado também funciona. Com isso, dá para ver como o código foi ficando mais expressivo a cada forma de usar o `format`:

| Forma | Como a variável é identificada | Característica |
|---|---|---|
| Com índices | Pela posição | Passa uma vez e utiliza várias |
| Com nomes | Pelo identificador | Aceita qualquer ordem, permite reaproveitar e facilita a leitura |
| Com dicionário | Pelo identificador | Dispensa passar item a item |

### f-strings

Por fim, há a **f-string**, que utiliza a mesma formatação do `format`. O que a diferencia é que basta colocar a letra `f` na frente da string. Com isso, o Python já entende que o valor dentro das chaves é, na verdade, uma variável.

```python
f"{nome} {idade}"
```

Se for colocada uma variável que não existe, como `nome2`, o Python reclama e informa que `nome2` não está definido. Quando se usa uma variável já definida, o valor é exibido corretamente.

### Formatação de casas decimais

A f-string também permite formatar a exibição de números. Para o exemplo, define-se a variável `saldo` fora do dicionário, só por simplicidade, já que o dicionário não é o objetivo aqui:

```python
saldo = 45.435
f"{nome} {idade} {saldo}"
```

Ao executar, o saldo aparece com o valor cheio. Para exibi-lo com apenas duas casas, acrescenta-se a formatação depois do nome da variável, dentro das chaves, nesta ordem:

- dois pontos (`:`);
- o tamanho para exibir, chamado de **width**;
- um ponto (`.`);
- a quantidade de casas desejada;
- a letra `f`.

Com essa formatação, o saldo deixa de aparecer com o valor cheio e passa a ser exibido com apenas duas casas.

Com o formato composto por dois pontos, `width`, ponto, número de casas e a letra `f`, o valor passa a ser exibido com apenas duas casas decimais, no lugar das três que apareciam antes. Além de limitar as casas, a formatação também acrescentou espaços à exibição, por causa do 10 informado como `width`.

### O tamanho (`width`) é opcional

O argumento de tamanho, que no exemplo vale 10, não é obrigatório. Quando ele é omitido, o efeito é o mesmo de usar 0 nessa posição: o número continua formatado com as casas pedidas, mas sem os espaços.

| Formato | Resultado |
|---|---|
| `:10.2f` | duas casas decimais, com os espaços do tamanho 10 |
| `:.2f` | duas casas decimais, sem os espaços |

### O número de casas é você quem escolhe

A quantidade de casas decimais não precisa ser 2. Pode ser 1, por exemplo:

```python
:.1f
```

Basta trocar o número que vem depois do ponto, e o valor é formatado com a quantidade de casas escolhida.

## Relacionado

- [[metodos-de-string-em-python-upper-lower-title-strip-center-e-join]]
- [[conversao-de-tipos-em-python-construtores-int-float-e-str-divisao-com-e-e-f-stri]]
- [[variaveis-e-constantes-em-python-declaracao-atribuicao-convencoes-e-boas-pratica]]
- [[tipos-de-dados-em-python-inteiros-flutuantes-complexos-strings-e-booleanos]]

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Python 3 → Python`
