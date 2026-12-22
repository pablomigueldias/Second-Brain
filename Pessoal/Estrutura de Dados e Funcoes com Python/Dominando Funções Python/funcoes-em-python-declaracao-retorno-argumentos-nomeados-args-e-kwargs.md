---
titulo: "Funções em Python: declaração, retorno, argumentos nomeados, *args e **kwargs"
tags: [python, fundamentos, conceitos, linguagens-de-programacao, paradigmas-de-programacao, estudo]
data: 2026-12-22
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 27
conceitos: [Função e identificador, Palavra reservada def, Bloco de código e indentação, Parâmetros e retornos, Argumento com valor default, Argumentos posicionais, Argumentos nomeados, args  kwargs]
---

# Funções em Python: declaração, retorno, argumentos nomeados, *args e **kwargs

> [!resumo] Do que se trata
> A aula explica o que é uma função em Python, um bloco de código com identificador, parâmetros e retornos, e como declará-la com a palavra reservada def. Em seguida mostra a diferença entre argumentos obrigatórios e com valor default, o retorno de um ou mais valores e a comparação entre argumentos posicionais e nomeados, incluindo a passagem de um dicionário com dois asteriscos. Por fim, apresenta *args e **kwargs na prática com a função exibir_poema, testada com o Zen do Python e completada com a data por extenso.

## Para lembrar

- **A declaração de uma função segue a ordem: def, espaço, identificador, parênteses e dois pontos; tudo o que estiver indentado abaixo faz parte do corpo da função.**
- **O valor default de um argumento só vale quando nada é passado; se um valor é informado na chamada, o default é descartado.**
- **Uma função em Python pode retornar mais de um valor, enquanto há linguagens em que ela só consegue retornar um.**
- **Argumentos posicionais passados fora de ordem são trocados sem que o Python acuse erro; nos nomeados, a ordem deixa de importar.**
- **Se o nome de um argumento muda na função, a chamada nomeada dá erro, mas a chamada posicional continua funcionando.**

## O que esta nota responde

- Como declaro uma função em Python e o que faz parte do bloco dela?
- Qual é a diferença entre passar argumentos posicionais e nomeados, e qual o risco de cada um?
- Para que servem *args e **kwargs e como o Python distribui os argumentos entre eles?

## Conceitos

**Função e identificador** · **Palavra reservada def** · **Bloco de código e indentação** · **Parâmetros e retornos** · **Argumento com valor default** · **Argumentos posicionais** · **Argumentos nomeados** · ***args e **kwargs**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Conceito e declaração de funções | ▪▪ |
| Bloco, chamada e argumentos obrigatórios/opcionais | ▪▪ |
| Valor default, retorno e argumentos nomeados | ▪▪ |
| Argumentos posicionais versus nomeados | ▪▪ |
| Dicionário com **, *args e **kwargs | ▪▪ |
| exibir_poema e distribuição dos argumentos | ▪▪ |
| Nomes livres para args e kwargs | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Função** | Bloco de código que tem um nome, chamado de identificador, e que pode ter um conjunto de entradas (os parâmetros) e um conjunto de saídas (os retornos). |
| **Identificador** | O nome da função. |
| **Parâmetros** | São as entradas da função, ou seja, os valores que enviamos para ela. |
| **Retornos** | São as saídas da função, ou seja, os valores que ela devolve. |
| **def** | Palavra reservada do Python para criar uma função; informa ao interpretador que o nome que vem depois é o identificador de uma função. |
| **Argumento obrigatório** | É declarado sem o sinal de igual e sem valor. Quem chama a função é obrigado a passar um valor para ele; se não passar, ocorre um erro. |
| **Argumento opcional** | É declarado com o sinal de igual e um valor. Se nada for passado na chamada, a função usa o valor padrão. |
| **Argumento nomeado** | É aquele argumento que é passado no padrão chave e valor. |
| ***args** | Parâmetro com um asterisco seguido do nome; a função recebe os valores em uma tupla. |
| ****kwargs** | Parâmetro com dois asteriscos seguidos do nome; a função recebe os valores em um dicionário. |

## Pegadinhas

- Declarar não é executar: na declaração, o interpretador só registra a referência da função em memória; o bloco só roda quando ela é chamada.
- Função sem return explícito não fica sem retorno: ela sempre retorna None.
- Return com valores separados por vírgula não devolve números soltos: devolve os valores dentro de uma tupla.
- O valor default só vale quando nada é passado; se algum valor é informado, o default é descartado.
- Inverter valores em argumentos posicionais não gera erro no exemplo salvar_carro: os dados ficam trocados sem aviso. Com argumentos nomeados, a ordem não importa.
- Mudar a ordem dos argumentos na função prejudica a chamada posicional; mudar o nome de um argumento quebra a chamada nomeada.

## Teste-se

> [!question]- Qual é a ordem dos elementos na definição básica de uma função?
> A palavra reservada def, um espaço, o identificador, abre e fecha parênteses e dois pontos. O código da função vem a partir da linha de baixo, indentado.

> [!question]- O que acontece ao chamar exibir_mensagem_2() e exibir_mensagem_3() sem argumento?
> exibir_mensagem_2() dá erro, porque nome é obrigatório. exibir_mensagem_3() funciona e usa o valor default, "anônimo".

> [!question]- O que uma função Python devolve quando retorna dois valores? E quando não tem return?
> Com dois valores, ela devolve uma tupla com os dois. Sem return explícito, devolve None.

> [!question]- Qual é a desvantagem dos argumentos posicionais e qual é a dos nomeados?
> Os posicionais dependem da ordem: se ela mudar, os dados ficam trocados sem aviso. Os nomeados dependem do nome do argumento: se ele for alterado na função, a chamada dá erro.

> [!question]- O que faz o ** antes de um dicionário na chamada de uma função?
> Diz ao Python que os valores para a função estão vindo de um dicionário. Ele "abre" o dicionário e o converte para algo muito parecido com a chamada por argumentos nomeados.

> [!question]- Como o Python sabe onde termina o args e começa o kwargs na chamada?
> Quando acabam os valores simples separados por vírgula e começa o mapeamento de chave-valor, ele entende que os próximos argumentos pertencem ao kwargs.

## Conteúdo

### Objetivo e pré-requisitos

O objetivo desta aula é entender o que são funções, como declará-las e como utilizá-las, partindo do zero para quem nunca ouviu falar no assunto. As funções também melhoram o nosso código em termos de legibilidade.

Os pré-requisitos são:

- Python instalado;
- VS Code instalado.

A aula tem uma única etapa: um estudo aprofundado sobre funções.

### O que é uma função

> [!definicao] Função
> Bloco de código que tem um nome, chamado de identificador, e que pode ter um conjunto de entradas (os parâmetros) e um conjunto de saídas (os retornos).

Uma **função** é, de forma simples, um bloco de código com nome. Esse nome é o **identificador** da função.

Imagine, por exemplo, um trecho com cinco linhas de código. Ao agrupar essas cinco linhas e dar um nome a elas, temos uma função: o nome é o identificador, e as cinco linhas são o bloco de código que ele representa.

### Entradas e saídas: parâmetros e retornos

Além de ter um nome e agrupar código, a função pode receber e devolver valores:

- **Parâmetros**: são as entradas da função, ou seja, os valores que enviamos para ela.
- **Retornos**: são as saídas da função, ou seja, os valores que ela devolve.

No caso do Python, a função não está limitada a um único valor de retorno: ela pode retornar vários.

```mermaid
flowchart LR
    A["Parâmetros (entradas)"] --> B["Função: identificador + bloco de código"]
    B --> C["Retornos (saídas)"]
```

### Funções e o paradigma estruturado

Programar baseado em funções é o mesmo que dizer que estamos programando de **maneira estruturada**. Essa é uma questão de paradigma de programação: as funções auxiliam a construir um programa no paradigma estruturado.

Esse tema não é aprofundado aqui, mas outro paradigma de programação aparece ao longo da trilha Python.

### Como declarar uma função: a palavra reservada `def`

Para criar uma função, o Python tem uma palavra reservada: `def`. Ela vem antes do nome porque precisamos mostrar ao interpretador Python que aquele nome não é uma variável nem um valor solto no código. Ele tem um papel específico: ser o identificador de um bloco de código, que chamamos de função.

Veja a declaração de uma função chamada `exibir_mensagem`:

```python
def exibir_mensagem():
```

Aqui, o papel do `def` é informar ao interpretador que `exibir_mensagem` é o nome de uma função. Neste caso, nenhum argumento ou parâmetro é informado, por isso os parênteses estão vazios.

A definição básica de uma função segue, portanto, esta ordem:

- a palavra reservada `def`;
- um espaço;
- o identificador, que é o nome escolhido para a função;
- abre e fecha parênteses, `()`;
- dois pontos, `:`.

Os parênteses admitem variações: eles também podem conter alguns valores.

O mais importante aqui é entender a definição de uma função: `def`, o nome do identificador, os parênteses e os dois pontos. O código da função vem a partir da linha de baixo.

```python
def exibir_mensagem():
    print("Olá, mundo")
```

### O bloco da função

A função segue a mesma ideia de **bloco** das estruturas de repetição e de condição. Os dois pontos abrem o bloco, e tudo o que estiver indentado, isto é, mais avançado para dentro, faz parte do corpo da função.

Quando o recuo volta, o código que vem a seguir já não faz mais parte dela.

### Três formas de declarar uma função

O exemplo da aula declara três funções, que se diferenciam pelo argumento que recebem:

| Função | Declaração | O que recebe | O que faz |
|---|---|---|---|
| `exibir_mensagem` | `def exibir_mensagem():` | Nada | Exibe o texto "Olá, mundo" |
| `exibir_mensagem_2` | `def exibir_mensagem_2(nome):` | O argumento `nome`, obrigatório | Exibe uma mensagem com o nome recebido |
| `exibir_mensagem_3` | `def exibir_mensagem_3(nome="anônimo"):` | O argumento `nome`, opcional | Usa "anônimo" quando nenhum nome é passado |

Na terceira função, a escrita do argumento com o sinal de igual (`nome="anônimo"`) é bem parecida com a definição de um dicionário.

### Declarar não é executar

Só declarar a função não é suficiente para que ela seja executada. Quando o interpretador passa pela declaração, ele registra a função em memória e guarda a referência, o apontamento para ela, mas não executa o bloco de código.

Para executar, é preciso **chamar a função**: escrever o nome dela, o identificador, e abrir e fechar parênteses. Caso ela tenha argumentos, os valores são passados no momento da chamada.

```mermaid
flowchart LR
    A["Declarar a função com def"] --> B["Interpretador registra a referência em memória"]
    B --> C{"A função foi chamada?"}
    C -->|"Sim"| D["O bloco de código é executado"]
    C -->|"Não"| E["Nada acontece"]
```

### Argumento obrigatório e argumento opcional

Tanto `exibir_mensagem_2` quanto `exibir_mensagem_3` têm o argumento `nome`. A diferença está em haver ou não um valor atribuído a ele na declaração:

- **Argumento obrigatório**: é declarado sem o sinal de igual e sem valor. Quem chama a função é obrigado a passar um valor para ele; se não passar, ocorre um erro.
- **Argumento opcional**: é declarado com o sinal de igual e um valor. Passá-lo na chamada se torna opcional; se nada for passado, a função usa o valor padrão. No exemplo, `nome` passa a valer "anônimo".

### Testando as funções na prática

O código da aula está na branch de estrutura de dados, no primeiro arquivo da pasta `funções`. O teste consiste em comentar as linhas de chamada e ir executando as funções uma a uma.

> [!exemplo] Nenhuma função chamada
> Com todas as chamadas comentadas, o arquivo é executado e não acontece nada. O motivo é o que foi explicado acima: o código só declarou as funções, e uma função que não é chamada não é executada.

Ao chamar a primeira função, o texto "Olá, mundo" aparece, como esperado:

```python
exibir_mensagem()
```

Em seguida, a chamada de cima é comentada e é a vez de `exibir_mensagem_2`, com um nome passado como argumento. O resultado também está correto: a função recebe o nome e o exibe dentro da mensagem.

Já ao retirar o nome da chamada, a execução dá erro:

```python
exibir_mensagem_2()
```

> [!atenção] Chamar sem o argumento obrigatório dá erro
> A mensagem de erro informa que a função tem um argumento obrigatório, chamado `nome`, e que ele precisa ser passado na chamada.

Como o argumento `nome` é obrigatório, é preciso passar um valor para ele na chamada. Com o valor informado, a função volta a funcionar.

Há duas formas de passar esse valor: indicando o nome do argumento ou passando o valor direto. O Python entende as duas, e o resultado é o mesmo.

### Argumento obrigatório e argumento com valor default

A diferença está na definição da função:

- **sem valor default**: quem chama a função é obrigado a passar o argumento;
- **com valor default**: passar o argumento é opcional.

A função da mensagem 3 é o segundo caso. Ela pode ser chamada sem definir o valor de `nome` ou com um valor para `nome`, e o resultado muda:

| Chamada | O que a função usa |
|---|---|
| Sem passar `nome` | Adota o valor default, "anônimo" |
| Passando um valor para `nome` | Ignora o valor default e usa o valor informado |

Ou seja, o valor definido na função só vale quando nada é passado. Se algum valor é informado, o default é descartado.

### Retorno de funções

Como já comentado no início da aula, o Python permite que uma função retorne mais de um valor. Há linguagens de programação em que a função só consegue retornar um único valor, mas no Python não é assim.

Dois exemplos mostram esse comportamento:

- uma função que recebe uma lista de números e retorna o total dela, ou seja, **um valor só**;
- uma função que recebe um número por argumento e retorna o antecessor e o sucessor dele, ou seja, **dois valores**.

Ao executar as duas, o funcionamento é o esperado, mas há um detalhe a destacar no segundo caso. No `return`, os valores são apenas separados por vírgula. Na hora de retornar, porém, a função não devolve dois números inteiros soltos: ela devolve os dois números dentro de uma tupla.

> [!exemplo] Por que uma tupla?
> A tupla é uma estrutura imutável. Por isso, faz total sentido que o Python retorne os valores embrulhados em uma tupla.

#### Função sem `return` explícito

Outro comportamento padrão do Python: se a função não tiver um valor de retorno explícito, ela sempre retorna `None`.

Ao executar uma função sem `return`, o resultado é justamente `None`. O Python adiciona esse retorno por padrão, então o efeito é o mesmo de escrevê-lo explicitamente:

```python
return None
```

### Argumentos nomeados

Os argumentos nomeados já apareceram no primeiro exemplo da aula, e agora vale entendê-los melhor.

> [!definicao] Argumento nomeado
> É aquele argumento que é passado no padrão chave e valor.

Como exemplo, considere a função `salvar_carro`, que recebe quatro argumentos:

- `marca`
- `modelo`
- `ano`
- `placa`

Existem algumas formas de chamar essa função. A primeira delas é passar só os valores.

A função `salvar_carro` pode ser chamada passando só os valores, de forma sequencial, ou passando o conjunto chave e valor. Nesse segundo caso, é preciso respeitar os nomes definidos na declaração da função: `marca`, `modelo`, `ano` e `placa`. Existe ainda uma terceira forma de chamada, que será comentada mais adiante.

Ao executar a função, ela insere o carro e exibe os dados na ordem esperada: marca Fiat, modelo Palio, ano 1999 e, por fim, a placa.

### Argumentos posicionais: o risco da ordem

Quando se passam apenas os valores, é a posição de cada um que define a qual argumento ele pertence. A desvantagem está justamente aí: se o usuário inverter os valores e colocar, por algum motivo, o modelo no lugar da marca, a troca simplesmente acontece.

O Python não tem como saber o que houve, porque, para o interpretador, nada está errado: ele recebeu um valor válido para a marca, um valor válido para o modelo e assim por diante.

Pode parecer que isso não acontece com quem presta atenção ao escrever o código. De fato, esse erro é mais difícil de ocorrer, porque quem usa a função `salvar_carro` geralmente a abre e confere a sequência dos argumentos. Porém, há uma situação que pode acontecer muito: a declaração da função mudar depois.

> [!exemplo] A ordem dos argumentos mudou e ninguém percebeu
> A função era declarada com `marca`, `modelo`, `ano` e `placa`. Alguém a alterou e colocou `modelo` como primeiro argumento, quando antes ele era o segundo.
>
> Quem alterou esqueceu de rodar os testes, ou não havia teste para esse fluxo. A mudança passou sem ninguém perceber e foi para a produção.
>
> Resultado: o Palio passa a ser exibido como marca e o Fiat, como modelo. Poderia ser pior: se o `ano` também mudasse de posição, os dados ficariam totalmente bagunçados.

### Argumentos nomeados: a ordem deixa de importar

Com **argumentos nomeados**, passados no padrão chave e valor, a chamada não sofre esse problema, porque diz explicitamente qual argumento está recebendo cada valor. A vantagem é manter os valores corretos independentemente da ordem, e por isso dificilmente se passa um valor trocado.

Essa forma, no entanto, também tem uma desvantagem em relação à primeira: ela depende do nome do argumento. Imagine o mesmo cenário, em que um desenvolvedor altera a função e não comunica ninguém, mas dessa vez modifica o nome do argumento `modelo`:

- a chamada posicional continua funcionando normalmente, pois não depende do nome;
- a chamada nomeada para de funcionar e dá erro, porque o Python não encontra mais o argumento `modelo`.

### Comparando as duas formas

Toda solução em computação tem um lado positivo e um lado negativo, e com os argumentos posicionais e nomeados em Python não é diferente:

| Situação | Argumentos posicionais | Argumentos nomeados |
|---|---|---|
| Como se passa | Só os valores, em sequência | Conjunto chave e valor |
| Valores passados fora de ordem | São trocados sem que o Python acuse erro | Continuam corretos, independentemente da ordem |
| Ordem dos argumentos alterada na função | Os dados ficam trocados, sem aviso | Continua funcionando |
| Nome do argumento alterado na função | Continua funcionando | Dá erro, pois o argumento não é encontrado |

### Passando um dicionário com dois asteriscos

Voltando à versão original do exemplo, a última linha mostra outra forma de chamar a função: passar um dicionário precedido de dois asteriscos (`**`).

Os dois asteriscos dizem ao Python que os valores para a função estão vindo de um dicionário. Por baixo dos panos, ele "abre" esse dicionário e o converte para algo muito parecido com a chamada por argumentos nomeados: `marca`, `modelo`, `ano` e assim por diante.

Com isso, fica mais completo o conjunto de formas de passar argumentos na execução de uma função.

### `*args` e `**kwargs`

Os parâmetros obrigatórios de uma função podem ser combinados com `args` e `kwargs`. Eles são definidos assim:

- `*args`: um asterisco seguido do nome;
- `**kwargs`: dois asteriscos seguidos do nome.

O nome `args` não é obrigatório: poderia ser `valores`, `numeros` ou qualquer outro. `args` e `kwargs` são apenas a convenção que se utiliza.

A diferença entre os dois está na estrutura em que o método recebe os valores:

| Parâmetro | Símbolo | Como a função recebe os valores | Como passar os valores na chamada |
|---|---|---|---|
| `args` | `*` | Em uma **tupla** | Separados por vírgula, ou uma lista ou tupla precedida de `*` |
| `kwargs` | `**` | Em um **dicionário** | Nomeados, com chave e valor, ou um dicionário precedido de `**` |

É por isso que a chamada anterior, com o dicionário, funcionou daquela forma: os dois asteriscos significam que se trata de um dicionário e, sendo um dicionário, é preciso informar a chave e o valor.

Com `args` a lógica é a mesma. Pode-se passar uma lista ou uma tupla com um asterisco na frente, ou passar os valores separados por vírgula, já que é justamente separando valores por vírgula que se cria uma tupla.

### Na prática: a função `exibir_poema`

O exemplo a seguir tem um nível de complexidade um pouco maior, mas tudo o que aparece nele já foi visto em algum momento.

A função `exibir_poema` recebe três argumentos: o primeiro, posicional, é a data por extenso; depois vêm `*args` e `**kwargs`.

```python
def exibir_poema(data_extenso, *args, **kwargs):
```

Dentro da função, cada grupo de argumentos recebe um tratamento.

**Os valores de `args`** são todos concatenados com `\n`, gerando uma nova string. O resultado é que cada valor fica em uma linha.

**Os valores de `kwargs`** passam por algumas etapas:

- como `kwargs` é um dicionário, usa-se `kwargs.items()`, que entrega uma lista de tuplas com chave e valor;
- essa lista de tuplas é iterada, separando a chave e o valor de cada item;
- para cada item, cria-se uma string com a chave, dois pontos e o valor;
- essas strings são unidas da mesma forma que os valores de `args`.

> [!exemplo] Da chave e valor para o texto
> Se a chave é `linguagem` e o valor dessa chave é `Python`, a string final fica `linguagem: Python`.

Essa string no formato `chave: valor` é montada para cada item, e as strings resultantes são unidas com um `join` que usa `\n` como separador. Por isso, o resultado fica com um metadado por linha.

### Montagem e exibição da mensagem

No final da função, a variável `mensagem` reúne as três partes do poema, separadas entre si por duas quebras de linha (`\n\n`):

- a data por extenso;
- o texto, formado pelos versos;
- os metadados, um por linha.

Depois de montada, a mensagem é exibida:

```python
mensagem = f"{data_extenso}\n\n{texto}\n\n{metadados}"
print(mensagem)
```

### Para que serve a função `exibir_poema`

A função **`exibir_poema`** serve para apresentar um poema completo na tela. Ela recebe três tipos de informação:

- a data em que o poema foi criado;
- a lista de versos do poema;
- as informações sobre ele, como o autor, se faz parte de um livro ou não, e assim por diante.

### Testando com o Zen do Python

Para testar a função, o texto escolhido é o Zen do Python, o "poeminha" da linguagem. Os versos são passados como valores separados por vírgula, e o autor e o ano entram no final, como argumentos de chave e valor.

Na primeira execução, a data por extenso não foi passada, e a chamada começava direto pelo título, "Zen do Python". Como o primeiro valor sempre vai para a data, o título acabou sendo tratado como se fosse a data por extenso.

A correção é passar a data como primeiro argumento:

```python
exibir_poema(
    "Sexta-feira, 26 de agosto de 2022",
    "Zen do Python",
    # demais versos, separados por vírgula
    autor="Tim Peters",
    ano=1999,
)
```

Agora a saída aparece na ordem esperada:

- no início, a data por extenso: sexta-feira, 26 de agosto de 2022;
- em seguida, todos os versos do poema;
- no final, os metadados: o autor, Tim Peters, e o ano da poesia, 1999.

### Como o Python distribui os argumentos

Na chamada, todos os parâmetros são passados separados por vírgula. Mesmo assim, o Python consegue dividi-los entre a data por extenso, o `args` e o `kwargs`, seguindo a ordem e o formato dos valores.

| Parâmetro | O que recebe | No exemplo |
|---|---|---|
| data por extenso | sempre o primeiro argumento | `"Sexta-feira, 26 de agosto de 2022"` |
| `*args` | todos os valores simples seguintes, separados por vírgula | os versos do Zen do Python |
| `**kwargs` | os argumentos no formato chave-valor | autor e ano |

O asterisco único representa uma **tupla**. Uma tupla é declarada com valores separados por vírgula, dentro de parênteses. Na chamada da função acontece algo parecido: os valores são passados em sequência, e tudo o que vier depois da data por extenso e for apenas um valor separado por vírgula entra em `args`. Assim, entra o título "Zen do Python", depois o verso que começa com "Beautiful is better", depois o que começa com "Explicit", e assim por diante.

Já o `kwargs` é uma estrutura de chave-valor. É isso que indica ao Python onde o `args` termina: quando acabam os valores simples e começa o mapeamento de chave-valor, ele entende que os próximos argumentos não pertencem mais ao `args`, e sim ao `kwargs`.

```mermaid
flowchart LR
    A["Argumentos da chamada"] --> B{"É o primeiro?"}
    B -->|"Sim"| C["Data por extenso"]
    B -->|"Não"| D{"É chave-valor?"}
    D -->|"Não"| E["args"]
    D -->|"Sim"| F["kwargs"]
```

### Os nomes `args` e `kwargs` não são obrigatórios

Um último ponto sobre esse assunto: os parâmetros que recebem os argumentos extras podem ter **qualquer nome**. `args` e `kwargs` não são palavras exigidas pelo Python.

> [!exemplo] Trocando os nomes por `lista` e `dicionario`
> No lugar de `args`, usa-se `lista`; no lugar de `kwargs`, usa-se `dicionario`. A troca é feita tanto na definição dos parâmetros quanto nos pontos em que eles são usados.
>
> Ao salvar e executar, o programa continua funcionando da mesma forma.

Isso acontece porque o Python não se orienta pelo nome, e sim por dois fatores:

- se o parâmetro tem **um asterisco** ou **dois asteriscos**;
- se os valores são passados na sequência correta.

| Com os nomes usuais | Com outros nomes | O que o Python observa |
|---|---|---|
| `*args` | `*lista` | um asterisco: valores separados por vírgula |
| `**kwargs` | `**dicionario` | dois asteriscos: pares de chave-valor |

Feita a demonstração, o exemplo volta a usar os nomes originais, `args` e `kwargs`.

### Completando o exemplo com a data

No exemplo, ainda faltava passar a data, e por isso o resultado aparecia estranho. Para corrigir, basta informá-la na chamada, em um formato mais simples: sexta, dia 26, agosto, 22.

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Python 3 → Python`

> [!quote]- 4 frase(s) descartadas como ruído de vídeo (inscrição, saudação, despedida)
> - E aí ela exibe uma mensagem, seja bem-vindo e exibe o nome.
> - E aí eu coloco a mensagem seja bem-vindo nome.
> - Seja bem-vindo, Guilherme.
> - seja bem-vindo anônimo, e depois ele coloca seja bem-vindo chap.
