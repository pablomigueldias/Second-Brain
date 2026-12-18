---
titulo: "Tipos de Dados em SQL: Texto, Número, Data e Nulo no SQL Server"
tags: [sql, banco-de-dados, sgbd, dados, fundamentos, conceitos]
data: 2026-12-18
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 18
conceitos: [Tipos de dados, Concatenação de textos, Conversão automática entre texto e número, Tipos inteiros (BigInt, Int, TinyInt), Float, Real e Money, Tipos de texto (char, varchar, nvarchar, text), Data e hora com GETDATE, Offset e hora UTC]
---

# Tipos de Dados em SQL: Texto, Número, Data e Nulo no SQL Server

> [!resumo] Do que se trata
> A aula apresenta os tipos de dados principais do SQL Server (texto, número e data), além do nulo, e mostra como o operador + concatena textos, soma números e pode falhar quando os dois se misturam. Em seguida detalha as variações de cada tipo: inteiros de tamanhos diferentes, Money, Float e Real para números, char, varchar, nvarchar e text para textos, e os tipos de data e hora, incluindo o offset e a hora UTC. Fecha com a importância de identificar o tipo antes de usar o dado, os tipos que é preciso dominar e uma menção ao binário e a outros tipos.

## Para lembrar

- **O sinal + concatena quando está entre textos ('bom dia' + 'olá') e soma quando está entre números (2 + 2 = 4).**
- **Em SELECT 2 + '2' o SQL transforma o texto em número automaticamente, mas SELECT 2 + 'A' gera erro ao converter para int.**
- **A grande diferença entre os tipos de número está em como o valor é salvo na tabela, ou seja, no espaço de memória que ele ocupa.**
- **Float e Real guardam números quebrados, com casas decimais, ao contrário de Int, BigInt e os demais inteiros; no SQL o decimal é escrito com ponto.**
- **Em empresa global, salva-se sempre a hora UTC (hora zero do globo) e aplica-se o offset do país para obter a hora local; Brasília é menos 3 em relação ao UTC.**

## O que esta nota responde

- Por que SELECT 2 + '2' funciona e SELECT 2 + 'A' dá erro no SQL Server?
- Qual é a diferença entre os tipos de número, como BigInt, TinyInt, Float, Real e Money?
- Como salvar data e hora em UTC e descobrir a hora local de cada país com o offset?

## Conceitos

**Tipos de dados** · **Concatenação de textos** · **Conversão automática entre texto e número** · **Tipos inteiros (BigInt, Int, TinyInt)** · **Float, Real e Money** · **Tipos de texto (char, varchar, nvarchar, text)** · **Data e hora com GETDATE** · **Offset e hora UTC**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Texto, número e conversão com + | ▪▪ |
| Data e hora, nulo, tipos principais | ▪▪ |
| Subtipos de número e armazenamento | ▪▪ |
| Subtipos de texto e de data | ▪▪ |
| Identificar tipos, foco e binário | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Tipos de dados** | Indicam que espécie de informação cada valor representa: um texto, um número, uma data. |
| **Concatenar** | Juntar um texto ao outro, usando o sinal + entre eles. |
| **GETDATE** | Função que traz a data e a hora atuais, do momento em que foi executada. |
| **Nulo (NULL)** | Tipo de dado que representa a ausência de valor. |
| **Money** | Serve para indicar que aquele número é um valor financeiro. Internamente, continua salvando apenas um número. |
| **Float** | Número com ponto flutuante, ou seja, com um ponto que vai estar em algum lugar. É um número com vírgula. |
| **Unicode** | Forma de salvar o texto que considera caracteres diferentes, os que precisam de mais bytes para serem salvos na memória. Cada letra ocupa mais espaço. |
| **UTC** | A hora zero do globo, a partir da qual se somam ou subtraem horas de acordo com o país. |
| **smalldatetime** | Tipo de data e hora que serve para não pegar, por exemplo, os milissegundos. |
| **Binário** | Tipo que serve para salvar imagens e arquivos. |

## Pegadinhas

- O + entre textos concatena; entre números, soma.
- 2 + '2' funciona, porque o SQL transforma o texto em número; 2 + 'A' dá erro ao converter para int.
- 'bom dia' + 'olá' + 2 não concatena o 2: dá falha ao converter, e é preciso transformar o 2 em texto antes.
- Somar NULL com 2 não dá 2, dá NULL; concatenar NULL com um texto também dá NULL.
- No SQL, o número decimal é escrito com ponto (2.0), não com vírgula, como se enxerga no Brasil.
- BigInt, Int e TinyInt são inteiros; Float e Real guardam números quebrados.

## Teste-se

<details><summary>Por que 2 + '2' funciona e 2 + 'A' dá erro?</summary>

No primeiro caso, o texto contém um número e o SQL o transforma em número automaticamente. No segundo, ele não consegue converter a letra A para int.

</details>

<details><summary>Um cálculo no SQL resultou em NULL. Qual é a causa provável?</summary>

Provavelmente faltou informação na tabela: algum dos valores somados era nulo. Somar ou concatenar com nulo sempre resulta em nulo.

</details>

<details><summary>Por que usar TinyInt em vez de BigInt para guardar uma idade?</summary>

O TinyInt vai de 0 a 255, o que basta para uma idade, e ocupa menos espaço na tabela. Com isso, o banco fica mais rápido e menor.

</details>

<details><summary>Qual é a grande diferença entre varchar e nvarchar?</summary>

É como o texto é salvo na memória e nas tabelas. O nvarchar é Unicode: permite caracteres especiais, que usam mais bytes, e por isso ocupa mais espaço.

</details>

<details><summary>Que tipo de texto usar para marcar compra (C) ou venda (V)?</summary>

O char, porque a coluna só vai ter um caractere.

</details>

<details><summary>Como uma empresa global deve salvar a hora e obter a hora de Brasília?</summary>

Salva sempre em UTC, a hora zero do globo. Para saber a hora de Brasília, que é menos 3 em relação ao UTC, usa o offset e subtrai 3 horas.

</details>

## Conteúdo

### Por que conhecer os tipos de dados

Os **tipos de dados** indicam que espécie de informação cada valor representa: um texto, um número, uma data. Quem abre a documentação do SQL Server, o banco usado nesta aula, encontra uma lista extensa. Só para números, por exemplo, há diversos tipos.

Antes de entrar nessa variedade, é preciso entender o básico: os tipos principais, usados no dia a dia. Depois disso, fica mais fácil compreender por que existe essa separação entre eles.

### Texto

O **texto** é o tipo mais intuitivo. No SQL, ele é escrito entre aspas simples:

```sql
-- Texto
SELECT 'bom dia'
```

O `SELECT` devolve `bom dia` como uma linha, ou seja, um registro.

Também é possível **concatenar** textos, isto é, juntar um ao outro. Para isso, usa-se o sinal `+` entre eles:

```sql
SELECT 'bom dia' + 'olá'
```

Quando o `+` aparece entre textos, o SQL concatena.

### Número

O **número** é apresentado aqui como um tipo básico, mas, assim como o texto, ele se divide em diversos tipos, que serão vistos adiante. Ao contrário do texto, é escrito sem aspas:

```sql
SELECT 2
```

O resultado vem como número. Por isso, o mesmo sinal `+` passa a ter outro efeito: entre dois números, ele não concatena, ele soma.

```sql
SELECT 2 + 2
```

O resultado é `4`.

### Quando texto e número se misturam

O tipo de dado se torna importante na hora de fazer operações, principalmente quando a mesma expressão mistura texto e número.

Se o texto contém um número, o SQL o identifica e o transforma em número automaticamente:

```sql
SELECT 2 + '2'
```

Já se o texto for uma letra, a conversão não é possível:

```sql
SELECT 2 + 'A'
```

Nesse caso, ocorre um erro: o SQL não consegue converter a letra `A` para `int`.

O mesmo tipo de falha aparece quando a intenção é concatenar um número como se ele fosse texto:

```sql
SELECT 'bom dia' + 'olá' + 2
```

O resultado é uma falha ao converter. Para que a concatenação funcione, seria preciso transformar o `2` em texto com as funções de conversão, que serão vistas mais para frente.

A tabela reúne o comportamento do `+` em cada situação:

| Operação | Exemplo | O que acontece |
|---|---|---|
| Texto + texto | `'bom dia' + 'olá'` | Concatena os textos |
| Número + número | `2 + 2` | Soma e resulta em `4` |
| Número + texto que contém número | `2 + '2'` | Transforma o texto em número automaticamente |
| Número + texto com letra | `2 + 'A'` | Erro ao converter para `int` |
| Textos + número | `'bom dia' + 'olá' + 2` | Falha ao converter; é preciso transformar o `2` em texto |

> [!atenção] Nem sempre a conversão é automática
> Quando o SQL não detecta a conversão automaticamente, é preciso transformar o texto em número, ou o número em texto, antes de fazer a operação. É por isso que entender os tipos de dados é importante.

### Data

Além do texto e do número, há um terceiro tipo bastante utilizado: a **data**. Ela também tem suas separações, como só data e hora.

### Data e hora

Além do texto e do número, há um terceiro tipo bastante utilizado: a **data**. Ela também tem as suas separações: só data, só hora ou data e hora juntas.

Para ver esse tipo na prática, usamos o `GETDATE`, que se escreve tudo junto. É uma função que traz a data e a hora atuais:

```sql
SELECT GETDATE()
```

O resultado é a data e a hora do momento em que a função foi executada. As funções têm uma aula só para elas nesta mesma playlist gratuita, que pode ser assistida depois. Por enquanto, basta saber que esta serve para pegar a data e hora da execução.

Seja data e hora, só data ou só hora, estamos diante de outro tipo importante, que aqui chamaremos de data e hora.

### Os três tipos que você já conhece

Texto, número e data e hora são os três tipos mais importantes de se entender. Cada um deles ainda se separa em subtipos. O número, por exemplo, pode ser gigante, pequeno ou com ponto, e isso será visto mais para frente.

São tipos que você já conhece de outras ferramentas, como o Excel. Não importa onde você vá mexer com dados: sempre haverá texto, número e data. Cada sistema os entende de uma maneira e tem as suas diferenças, mas os tipos estão lá.

### O nulo

Além desses três, o SQL tem o quarto e último dos tipos principais com que vamos lidar: o **nulo**, escrito `NULL`. É um tipo de dado que exige atenção, e precisamos saber que ele existe no SQL:

```sql
SELECT NULL
```

> [!definicao] Nulo (`NULL`)
> Tipo de dado que representa a ausência de valor.

Ele é importante por causa do efeito que tem nas cláusulas e nos cálculos em SQL: o `NULL` sempre acaba, entre aspas, "eliminando" os outros valores. Tudo o que se junta a ele vira nulo:

- somar `NULL` com `2` dá `NULL`;
- concatenar `NULL` com um texto também dá `NULL`.

> [!atenção] Cálculo que deu nulo
> Somar ou concatenar com nulo sempre resulta em nulo. Se você fez um cálculo no SQL e o resultado foi `NULL`, provavelmente faltou informação na sua tabela: algum dos valores somados ali era nulo.

### Por que chamar esses tipos de "principais"

Texto, número, data e hora e nulo são chamados de principais porque a própria documentação mostra que existem outros tipos. Entre eles aparecem:

- numérico exato;
- numérico aproximado;
- Unicode;
- binário;
- data e hora.

O número ajuda a entender essa ideia. Os exemplos vistos até aqui eram números exatos, mas também poderíamos ter um `2.0` e usá-lo em uma soma:

```sql
SELECT 2.0 + 2
```

O resultado é `4.0`. Ou seja, dá para somar um número com ponto, e ele continua sendo número. No Brasil, enxergamos esse mesmo valor com vírgula, mas aqui ele é escrito com ponto.

Por isso dizemos que esses tipos são os principais: apesar de haver vários tipos de número, todos ainda são número.

### O que diferencia os tipos de número

Existe uma leve diferença entre os tipos de número, como `bigint`, `bit` e `decimal`. A grande diferença entre eles está em como o valor é salvo na tabela.

A grande diferença entre os tipos de número está em como o valor é salvo na tabela, ou seja, no espaço de memória que ele ocupa.

### Tipos inteiros: o tamanho está no nome

O próprio nome do tipo já indica o tamanho: `BigInt` é o "grande inteiro", e existem também o pequeno inteiro e o minúsculo inteiro (`TinyInt`).

Ao criar uma tabela, você informa ao SQL que tamanho de número cada coluna precisa guardar, por exemplo, se ela deve aceitar um número gigantesco, de zero até um milhão. A documentação traz essas separações com os valores exatos de cada tipo, e não é preciso decorá-los.

> [!exemplo] A coluna de idade
> Imagine uma tabela com uma coluna para a idade de uma pessoa. A rigor, essa coluna nem deveria existir: a idade varia de acordo com a data de nascimento, então o valor deveria ser calculado. Mas suponha que você queira salvar a idade da pessoa naquele momento.
>
> Você precisaria de um `BigInt`, em que cabem números enormes? Não. Poderia usar um `TinyInt`, que vai de 0 a 255 e ocupa menos espaço na tabela. Com isso, o banco de dados fica mais rápido e ocupa menos espaço.

Essas separações, portanto, dizem basicamente quanto o tipo ocupa na memória e quais valores ele aceita. Mas todos eles são números.

### É preciso decorar os tamanhos?

Não é preciso decorar quantos bytes tem o `BigInt`; o próprio professor não decora. Essa informação só é usada na hora de criar tabelas bem feitas, pensando em performance.

Nesse momento, o ideal é que o desenvolvedor olhe para cada campo e se pergunte: "esse campo pode passar desse valor?". Conforme a resposta, ele escolhe `BigInt`, `Int` e assim por diante.

Este curso, porém, é mais focado no analista que está iniciando e que vai fazer mais consultas do que criar tabelas. Por isso, não há necessidade de decorar: quando precisar, basta olhar a documentação.

### `Money`: números que representam dinheiro

Além da separação por tamanho de armazenamento, há tipos como `Money`, `Float` e `Real`.

O **`Money`** serve para indicar que aquele número é um valor financeiro. Ele é salvo normalmente, como um número com ponto, igual ao do exemplo mostrado há pouco:

```sql
2.5 + 2
```

Ao tipar o valor como `Money`, o SQL começa a entender que ele terá duas casas decimais. Internamente, no entanto, ele continua salvando apenas um número. O tipo existe para você saber que aquilo se trata de dinheiro, mas, no final das contas, é tudo número.

### `Float` e `Real`: números com casas decimais

O **`Float`** e o **`Real`** servem para guardar números quebrados, isto é, valores com vírgula. Essa é a diferença em relação a `Int`, `BigInt` e os demais inteiros.

A escolha entre `Real` e `Float` depende também de quanto armazenamento você quer usar. Nos dois casos, trata-se de um número que vai ter ponto.

> [!definicao] Float
> Número com ponto flutuante, ou seja, com um ponto que vai estar em algum lugar, seja no `4.5`, seja no `0.` seguido de outras casas. É um número com vírgula.

### O texto também tem seus tipos

Assim como o número é separado em `BigInt`, `Int`, `Real`, `Money` e `Float`, o texto também é separado em alguns tipos. Mas, no final,

Assim como os números, o texto também é separado em alguns tipos, e a escolha entre eles muda a forma como o dado é salvo na tabela.

### Tipos de texto

O texto é separado em `char`, `varchar` e `text`. A grande diferença entre eles é o tamanho do que cada um guarda:

| Tipo | O que guarda | Exemplo da aula |
|---|---|---|
| `char` | Uma letra | `C` de compra, `V` de venda |
| `varchar` | Várias letras | Uma coluna que aceita textos de até 30 caracteres, como "bom dia" ou "olá" |
| `text` | Um valor gigantesco | — |

No dia a dia, o que você vai usar é o `varchar` ou o `char`. O `varchar` pode ser considerado o tipo de texto principal, ao lado do `nvarchar`.

> [!exemplo] Uma letra para identificar compra ou venda
> Imagine que você quer representar que houve uma compra, com `C`, ou uma venda, com `V`.
> A coluna será do tipo `char`, porque só vai ter um caractere: ou `C` de compra, ou `V` de venda.
> Assim, uma única letra na coluna já serve para identificar a informação.

Já quando a coluna precisa aceitar um texto, como "bom dia" ou "olá", ela é do tipo `varchar`. Essa mesma coluna poderia ser um `nvarchar`, se você quisesse aceitar caracteres especiais, ocupando mais espaço na memória.

### `varchar` e `nvarchar`

A grande diferença entre o `varchar` e o `nvarchar` é como o texto é salvo na memória e nas tabelas. O `nvarchar` ocupa mais espaço porque é **Unicode**.

> [!definicao] Unicode
> Forma de salvar o texto que considera caracteres diferentes, os que precisam de mais bytes para serem salvos na memória.
> Nela, cada letra corresponde a mais bytes, ou seja, ocupa mais espaço.

"Caracteres especiais", aqui, são aqueles caracteres estranhos, específicos, que precisam de mais bytes para serem salvos. É para isso que se usa o `N` do `nvarchar`.

O raciocínio completo fica assim:

- o `nvarchar` permite caracteres especiais;
- caracteres especiais usam mais bytes na memória;
- por isso, o `nvarchar` ocupa mais espaço que o `varchar`.

Essa é a grande diferença que você precisa saber entre os dois.

### Tipos de data e hora

Por último, há as separações de data e hora. Uma coluna desse grupo pode guardar:

- só a data;
- só a hora;
- data e hora juntas;
- data e hora com **offset**, que trabalha com fusos horários (*time zones*);
- `smalldatetime`, que serve para não pegar, por exemplo, os milissegundos.

#### O offset e a hora UTC

Os fusos horários também são tema de outras aulas do canal, principalmente sobre Power Platform. Eles importam quando você trabalha em uma empresa global: nesse caso, não se salva a hora do país, e sim sempre a hora zero do globo, chamada de **UTC**.

A partir dela, você subtrai ou soma horas, de acordo com o país cuja hora quer saber. Para isso se usa o offset.

> [!exemplo] O horário de Brasília
> Brasília é menos 3 em relação ao UTC.
> Você salva sempre a hora zero do globo e, para saber que horas eram no Brasil, move 3 horas.
> Para outro país, subtrai ou soma as horas de acordo com o fuso dele.

```mermaid
flowchart LR
    A["Salvar a hora em UTC (hora zero)"] --> B["Escolher o país"]
    B --> C["Somar ou subtrair as horas do offset"]
    C --> D["Hora local do país"]
```

Existem essas separações entre `date`, `datetime` e `smalldatetime`, mas, na hora de usar o SQL, o que importa é reconhecer que o valor é uma data.

### Identificar o tipo antes de usar o dado

Ao olhar para uma coluna ou um valor, o primeiro passo é identificar o que ele é: uma data, uma hora, um número ou um texto. Essa identificação orienta o que faz sentido fazer com o dado. Sabendo que um valor é uma data, por exemplo, você não vai pegá-lo e somá-lo com um inteiro como se os dois fossem a mesma coisa.

Na prática, o reconhecimento é visual. Ao ver um `date`, você sabe que é uma data; ao ver um `datetime`, sabe que é uma data com uma hora.

### Os tipos que você precisa dominar

Além de data, hora, número e texto, o SQL tem vários outros tipos de dados, como o binário. Este curso, porém, é focado em quem vai usar SQL em um banco de dados já existente, podendo até criar alguma coisa e construir tabelas. Os demais tipos são bem mais avançados e servem principalmente para a construção de sistemas, por isso não é preciso se preocupar com eles agora.

O que você tem que saber são os tipos apresentados nesta aula:

- texto;
- número;
- data;
- hora;
- nulo.

Com eles, você consegue construir consultas, funções e procedures e seguir tranquilamente no dia a dia. O foco do curso é a prática: a proposta não é dominar tudo sobre SQL, e sim aprender o que de fato se aplica no trabalho diário.

### Por curiosidade: o binário e os outros tipos

O tipo **binário** serve para salvar imagens e arquivos.

> [!atenção] Evite salvar imagens e arquivos no banco
> O tipo binário existe, mas não é ideal guardar esse tipo de conteúdo em um banco de dados. Usá-lo para isso já é começar meio errado.

Já os outros tipos são ainda mais específicos, voltados para fazer outras coisas dentro do SQL. Alguns deles podem aparecer futuramente, ao longo das aulas, e o conteúdo pode ser ampliado, sempre gratuitamente, se o curso crescer com a ajuda de quem o compartilha. Por enquanto, o foco fica no principal, que é o que você precisa no dia a dia.

## Relacionado

- [[comandos-sql-na-pratica-insert-delete-update-e-select-com-where]]
- [[sql-database-specialist-comandos-essenciais-para-gerenciamento-de-bancos-de-dado]]
- [[jornada-da-formacao-sql-database-specialist]]
- [[join-em-sql-inner-join-entre-tres-tabelas-on-e-filtro-com-where]]

---

## Revisão da transcrição

<details><summary>5 frase(s) descartadas como ruído de vídeo (inscrição, saudação, despedida)</summary>

- Sejam muito bem-vindos aqui ao meu canal, meu nome é Ronevico e nesse vídeo nós vamos aprender sobre os tipos de dados que temos dentro do SQL.
- Lembrando, esse vídeo aqui faz parte de um curso gratuito de SQL aqui do nosso canal, então é um curso completo aí para você que é analista, então fica aqui o convite.
- E já deixa o seu like, se inscreve no canal e ajuda a compartilhar.
- Me siga no Instagram, é o RoboRanaVico.
- Deixe seu like nesse vídeo, comenta, compartilha e ajuda a gente a ir mais longe aí.

</details>
