---
titulo: "Funções de Texto em SQL: UPPER, LOWER, LEFT, RIGHT, TRIM, REPLACE, STR, PATINDEX, SUBSTRING, LEN e FORMAT"
tags: [sql, banco-de-dados, sgbd, fundamentos, estudo]
data: 2026-12-18
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 16
conceitos: [Funções internas de texto, Conversão entre maiúsculas e minúsculas, Limpeza de espaços em branco, Substituição e repetição de texto, Conversão de número em texto com STR, Busca de padrão com PATINDEX, Extração de texto com SUBSTRING e LEN, Formatação de números e datas com FORMAT]
---

# Funções de Texto em SQL: UPPER, LOWER, LEFT, RIGHT, TRIM, REPLACE, STR, PATINDEX, SUBSTRING, LEN e FORMAT

> [!resumo] Do que se trata
> A aula apresenta as funções internas de texto do SQL, começando pelas básicas: UPPER e LOWER, LEFT e RIGHT, TRIM, LTRIM e RTRIM. Depois passa às intermediárias, com REPLACE para substituir, REPLICATE para repetir e STR para converter número em texto com tamanho e casas decimais definidos. Por fim, mostra como localizar e extrair partes de um texto combinando PATINDEX, SUBSTRING e LEN, e como formatar números e datas com FORMAT.

## Para lembrar

- **LEFT(texto, n) pega os n caracteres à esquerda e RIGHT(texto, n) pega os n à direita, como as funções esquerda e direita do Excel.**
- **TRIM tira os espaços em branco das duas pontas do texto; LTRIM tira só os da esquerda e RTRIM só os da direita.**
- **Em STR(número, tamanho, casas), o tamanho é o total de caracteres contando o ponto: STR(12.498, 5, 2) resulta em 12.50.**
- **PATINDEX('%South%', coluna) devolve a posição em que o padrão começa no texto, ou 0 quando ele não é encontrado.**
- **SUBSTRING(texto, início, quantidade) extrai parte do texto; somar PATINDEX e LEN da palavra procurada faz a extração começar logo depois dela.**

## O que esta nota responde

- Como extraio o trecho de um texto que vem depois de uma palavra específica em SQL?
- Como converto um número em texto controlando o tamanho e as casas decimais com STR?
- Qual é a diferença entre TRIM, LTRIM e RTRIM?

## Conceitos

**Funções internas de texto** · **Conversão entre maiúsculas e minúsculas** · **Limpeza de espaços em branco** · **Substituição e repetição de texto** · **Conversão de número em texto com STR** · **Busca de padrão com PATINDEX** · **Extração de texto com SUBSTRING e LEN** · **Formatação de números e datas com FORMAT**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Funções básicas de texto e limpeza | ▪▪ |
| REPLACE, REPLICATE e STR | ▪▪ |
| Localizar e extrair: PATINDEX e SUBSTRING | ▪▪ |
| LEN, extração combinada e FORMAT | ▪▪ |
| Encerramento e próximos vídeos | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Funções internas de texto** | Funções que já existem prontas no banco e servem para transformar o conteúdo de uma coluna. |
| **UPPER** | Coloca todo o texto em maiúsculo. |
| **LOWER** | Coloca o texto em minúsculo. |
| **LEFT** | Pega a quantidade indicada de caracteres à esquerda. |
| **RIGHT** | Pega a quantidade indicada de caracteres à direita. |
| **TRIM** | Corta os espaços em branco à esquerda e à direita de um texto. |
| **LTRIM** | Tira os espaços em branco só à esquerda. |
| **RTRIM** | Tira os espaços em branco só à direita. |
| **REPLACE** | Substitui, dentro de um valor de texto, um trecho por outro. |
| **REPLICATE** | Repete uma mesma letra, palavra ou trecho n vezes. |

## Pegadinhas

- TRIM tira os espaços dos dois lados; LTRIM tira só os da esquerda e RTRIM só os da direita.
- REPLACE troca um trecho por outro; REPLICATE repete o mesmo texto n vezes.
- No código, 12.498 é doze vírgula quatrocentos e noventa e oito, não doze mil: o ponto faz o papel da nossa vírgula.
- No STR, o tamanho é o total de caracteres contando o ponto, não só os dígitos.
- STR(12.498) sem tamanho e casas decimais não mantém os decimais: eles desaparecem e o resultado traz espaços em branco.
- PATINDEX procura um padrão e usa o %, como no LIKE; CHARINDEX procura uma cadeia de caracteres e não usa o %.

## Teste-se

<details><summary>Quais são as três informações que o REPLACE recebe, em ordem?</summary>

O texto em que a troca será feita, o que se quer trocar e o que entra no lugar.

</details>

<details><summary>Qual é o resultado de STR(12.498, 5, 2) e o que significam o 5 e o 2?</summary>

O resultado é 12.50. O 5 é o total de caracteres, contando o ponto, e o 2 é a quantidade de casas decimais.

</details>

<details><summary>O que significa o PATINDEX devolver 0?</summary>

Que o padrão procurado não foi encontrado naquele texto.

</details>

<details><summary>Quais são os três parâmetros do SUBSTRING?</summary>

O texto, a posição em que deve começar e a quantidade de caracteres a pegar à direita.

</details>

<details><summary>Por que usar LEN('South') em vez de somar 5 à mão?</summary>

Porque o texto buscado pode variar e nem sempre será South. Com o LEN, o tamanho é calculado em vez de ficar fixo.

</details>

<details><summary>Como formatar a data de hoje com ano em quatro dígitos, mês e dia em dois?</summary>

Com FORMAT(GETDATE(), 'yyyyMMdd'). O GETDATE() pega a data de hoje e o mês vai em maiúsculas.

</details>

## Conteúdo

### Funções internas de texto

As **funções internas** de texto já existem prontas no banco e servem para transformar o conteúdo de uma coluna, como a cidade (`City`) da tabela `Address`, usada nos exemplos a seguir. Na consulta, `ad` é o prefixo que identifica essa tabela.

O editor ajuda a trabalhar com elas de duas formas:

- o nome da função interna aparece em rosa, o que facilita reconhecer que aquilo é uma função;
- ao abrir o parêntese, ele mostra o que a função espera receber, por exemplo, um texto.

### Maiúsculas e minúsculas: `UPPER` e `LOWER`

A função `UPPER` coloca todo o texto em maiúsculo. Para comparar, a consulta traz a coluna original e, ao lado, a versão transformada:

```sql
SELECT
    ad.City,
    UPPER(ad.City) AS CidadeMaiuscula
```

O resultado é a cidade escrita toda em maiúsculas. Como já visto no curso, o `AS` dá um nome à coluna, deixando o resultado mais organizado.

O contrário de `UPPER` é `LOWER`, que coloca o texto em minúsculo. Dar um nome à coluna é opcional, e aqui ela fica sem nome:

```sql
LOWER(ad.City)
```

> [!atenção] Cuidado com a grafia
> `LOWER` se escreve com um `w` só.

Com esses dois exemplos já se percebe um padrão de uso das funções internas: o nome da função e, entre parênteses, o que ela precisa receber.

### Pedaços do texto: `LEFT` e `RIGHT`

Para pegar apenas as primeiras letras de um texto, como a primeira ou as duas primeiras letras da cidade, usa-se `LEFT`. Quem já trabalhou com Excel conhece a ideia: são as funções esquerda e direita (*left* e *right*), e aqui funcionam da mesma maneira.

A função recebe o texto e a quantidade de caracteres desejada. Para obter os dois caracteres à esquerda da cidade:

```sql
LEFT(ad.City, 2)
```

Já `RIGHT` faz o mesmo a partir da direita. A quantidade pode ser uma, duas, três letras ou outra. Para obter as três letras à direita:

```sql
RIGHT(ad.City, 3)
```

### Limpeza de espaços: `TRIM`, `LTRIM` e `RTRIM`

A função `TRIM` corta os espaços em branco à esquerda e à direita de um texto, ou seja, limpa esse texto. O texto escrito diretamente na consulta vai entre aspas simples:

```sql
SELECT TRIM(' ABC ')
```

O resultado é `ABC`, sem os espaços das pontas.

Essa limpeza também existe separada por lado: o `L` de `LTRIM` vem de *left* (esquerda) e o `R` de `RTRIM` vem de *right* (direita). Por isso, para tirar só os espaços em branco à esquerda, basta usar `LTRIM`.

### Resumo das funções básicas

Estas são as principais funções de texto, as mais básicas. São simples de usar, principalmente para quem já conhece alguma delas:

| Função | O que faz |
|---|---|
| `UPPER` | Coloca o texto em maiúsculo |
| `LOWER` | Coloca o texto em minúsculo |
| `LEFT` | Pega a quantidade indicada de caracteres à esquerda |
| `RIGHT` | Pega a quantidade indicada de caracteres à direita |
| `TRIM` | Tira os espaços em branco à esquerda e à direita |
| `LTRIM` | Tira os espaços em branco só à esquerda |
| `RTRIM` | Tira os espaços em branco só à direita |

### Funções de texto intermediárias

Depois das básicas vêm as funções que podemos chamar de intermediárias, que provavelmente também já são conhecidas. Para elas, o exemplo continua na tabela `Address`, mas com outra coluna: `AddressLine1`.

### `REPLACE`: substituir um texto por outro

Na coluna `AddressLine1` da tabela `Address`, é possível trocar uma palavra por outra com a função **`REPLACE`**. Ela substitui, dentro de um valor de texto, um trecho por outro.

A função recebe três informações, nesta ordem:

- o texto em que a troca será feita;
- o que se quer trocar;
- o que entra no lugar.

Para trocar `oc` por `banana` no endereço, por exemplo:

```sql
SELECT REPLACE(ad.AddressLine1, 'oc', 'banana')
FROM Address ad
```

No resultado, onde aparecia `oc` passa a aparecer `banana`.

O `REPLACE` é conhecido, pois existe em diversas ferramentas. Em algumas delas, a mesma ideia aparece com o nome de `SUBSTITUTE`: trocar, neste texto, esta palavra por essa.

### `REPLICATE`: repetir um texto n vezes

As funções anteriores são familiares para quem já usou Excel e outras ferramentas. Já a **`REPLICATE`** é um pouco diferente, e talvez você ainda não a conheça: ela repete uma mesma letra, palavra ou trecho n vezes.

Para escrever a letra `a` 5 vezes:

```sql
SELECT REPLICATE('a', 5)
```

O resultado é `aaaaa`: a função pega o texto e o replica a quantidade de vezes indicada.

O mesmo vale para um trecho maior. Para repetir `ABC` cinco vezes:

```sql
SELECT REPLICATE('ABC', 5)
```

O resultado é `ABCABCABCABCABC`, porque o comando diz: "replique este texto 5 vezes".

Ela é útil quando se quer ter o mesmo texto ou a mesma letra várias vezes, de forma dinâmica.

### `STR`: converter número em texto

A próxima função de texto parte de um número. A **`STR`**, de *string*, converte um número em texto, e é importante conhecê-la.

O exemplo usa o número `12.498`.

> [!atenção] O ponto é a nossa vírgula
> No código, o ponto faz o papel da vírgula usada no Brasil. Portanto, `12.498` é doze vírgula quatrocentos e noventa e oito, e não doze mil.

#### Sem informar o tamanho e as casas decimais

```sql
SELECT STR(12.498)
```

O resultado traz espaços em branco, e as casas decimais desaparecem. Por isso, na conversão com `STR`, é preciso dizer quantos caracteres se quer ver e quantas casas decimais devem aparecer.

#### Informando o tamanho e as casas decimais

O tamanho é o total de caracteres do texto, **contando o ponto**. Com tamanho 5, a contagem em `12.498` fica assim: `1`, `2`, `.`, `4`, `9`. São cinco caracteres, e o ponto entra na conta.

Para obter um texto de 5 caracteres com uma só casa decimal:

```sql
SELECT STR(12.498, 5, 1)
```

O texto resultante tem cinco caracteres, apesar de não parecer, porque a função preenche com branco o que falta. Para obter duas casas decimais:

```sql
SELECT STR(12.498, 5, 2)
```

Agora o resultado é `12.50`, ou seja, 12,50.

| Comando | Tamanho | Casas decimais | Resultado |
|---|---|---|---|
| `STR(12.498)` | não informado | não informadas | espaços em branco e nenhuma casa decimal |
| `STR(12.498, 5, 1)` | 5 | 1 | 5 caracteres, com branco no preenchimento |
| `STR(12.498, 5, 2)` | 5 | 2 | `12.50` |

Assim, ao converter um número para string, é possível controlar com o `STR` tanto a parte decimal quanto a quantidade de caracteres que aparece na coluna. É uma função fácil de utilizar, sem nada de complexo.

### Localizar e extrair partes de um texto

As próximas funções são um pouco mais complicadas. Elas servem para:

- identificar uma parte de um texto dentro de outro texto;
- extrair apenas uma parte de um texto.

> [!exemplo] Extrair o que está entre `South` e `Street`
> Suponha que, nos endereços, se queira extrair somente a parte que vem entre `South` e `Street`. Para isso, é preciso identificar onde está `South` e onde está `Street`, e só então pegar o que está no meio.

```mermaid
flowchart LR
    A["Endereço completo"] --> B["Identificar onde está South"]
    B --> C["Identificar onde está Street"]
    C --> D["Extrair o que está no meio"]
```

Para extrair o que está entre `South` e `Street`, no meio do endereço, é preciso primeiro saber em que posição do texto cada uma dessas palavras aparece. Por isso, antes de recortar o texto, vem a função que localiza posições.

### Encontrar a posição de um padrão: `PATINDEX`

A função **`PATINDEX`** procura um padrão (*pattern*) dentro de um texto e devolve o índice (*index*) em que ele está. O padrão pode ser uma palavra ou uma frase.

> [!definicao] Índice
> É a posição que algo ocupa dentro do texto. No texto `ABCD`, ao procurar o padrão `B`, o índice é 2, porque a letra B está na segunda posição.

#### `PATINDEX` e `CHARINDEX`

Existe também a função **`CHARINDEX`**, que procura uma cadeia de caracteres e devolve o seu índice. Ela funciona da mesma maneira, mas é menos utilizada.

| | `PATINDEX` | `CHARINDEX` |
|---|---|---|
| O que procura | Um padrão | Uma cadeia de caracteres |
| Usa o `%`, como no `LIKE` | Sim | Não |
| Uso | É a mais usada, por ser uma função "meio que mais nova" | É a menos utilizada |

#### Procurando `South` no endereço

Para achar a palavra `South`, o padrão precisa dizer: qualquer coisa antes, depois `South`, e depois qualquer coisa. É o mesmo papel que o `%` cumpre no `LIKE`. Em seguida, informa-se onde procurar, que neste caso é a coluna `AddressLine`:

```sql
PATINDEX('%South%', AddressLine)
```

O resultado muda conforme o endereço de cada linha:

- **0**: a palavra `South` não foi encontrada naquele endereço;
- **5**: há quatro posições antes, e `South` começa na quinta;
- **7**: em outro endereço, há seis posições antes, e `South` começa na sétima.

### Extrair uma parte do texto: `SUBSTRING`

A função **`SUBSTRING`** pega uma parte de um texto, ou seja, uma *substring* da *string*. Ela recebe o texto, a posição em que deve começar e a quantidade de caracteres a pegar à direita.

Para começar na posição 5 do `AddressLine` e pegar 10 caracteres:

```sql
SUBSTRING(AddressLine, 5, 10)
```

O resultado começa na posição 5 e traz 10 caracteres no total.

### Combinar as duas funções

O objetivo é extrair o `314`, que vem depois de `South` e antes de `Street`. O `PATINDEX` acha a posição de `South`, e o `SUBSTRING` recorta o texto a partir de uma posição. Falta definir qual é o ponto de início correto.

> [!atenção] Não comece na posição que o `PATINDEX` devolve
> Essa é a posição em que `South` começa. Se o recorte iniciar nela, a própria palavra `South` virá no resultado.

Para pular a palavra, soma-se à posição encontrada o tamanho do que foi procurado. Como `South` tem 5 letras, o início fica 5 caracteres depois:

```sql
PATINDEX('%South%', AddressLine) + 5
```

No endereço em que `South` está na posição 5, o cálculo é 5 + 5: o recorte começa 5 caracteres à direita do início da palavra e deve ir até a palavra `Street`, para pegar o `314`.

```mermaid
flowchart LR
    A["Achar a posição de South com PATINDEX"] --> B["Somar 5, o tamanho de South"]
    B --> C["Usar o resultado como início no SUBSTRING"]
    C --> D["Pegar o trecho até Street: 314"]
```

Para começar a extração depois da palavra `South`, o ponto de partida é a posição encontrada pelo `PATINDEX` mais o tamanho da palavra procurada, que é 5. Somar o número 5 à mão funciona nesse caso, mas e se o texto buscado for variável? Nem sempre a palavra procurada será `South`, e por isso o tamanho não deve ficar fixo.

### `LEN`: o tamanho de um texto

A função **`LEN`** traz o tamanho de uma palavra, ou seja, a quantidade de caracteres que ela tem. Para uma palavra de 3 letras, ela retorna 3; para `South`, retorna 5:

```sql
SELECT LEN('South')
```

### Combinando `SUBSTRING`, `PATINDEX` e `LEN`

Com o `LEN`, a posição inicial passa a ser calculada: procure onde está o padrão e some o tamanho do próprio padrão. No exemplo, isso significa procurar a palavra `South` e somar o tamanho dela, 5.

```sql
SUBSTRING(texto, PATINDEX('%South%', texto) + LEN('South'), 5)
```

Aqui, `texto` representa o texto em que a busca é feita. Ao executar, o resultado já começa depois da palavra `South`.

O último parâmetro diz quantos caracteres pegar. Com cinco caracteres, o resultado é o que está entre `South` e `Street`.

```mermaid
flowchart LR
    A["Achar a posição de South com PATINDEX"] --> B["Somar o tamanho da palavra com LEN"]
    B --> C["Começar a extração nesse ponto"]
    C --> D["Pegar 5 caracteres"]
    D --> E["Trecho entre South e Street"]
```

Também seria possível usar mais funções para identificar onde está a palavra `Street` e pegar o texto até ela, sem fixar os cinco caracteres. Isso exigiria procurar a palavra `Street` e fazer a conta de "vá daqui até ali", o que complicaria demais uma aula básica de funções internas.

> [!definicao] O essencial da `SUBSTRING`
> Vou em um texto, inicio em um index desse texto e pego x caracteres.

A `SUBSTRING` foi a função mais complexa até o momento. Se nem tudo ficou claro, tudo bem: procure entender pelo menos essa forma de funcionamento.

Existem diversas outras funções internas, que você vai aprender ao longo dos meses e anos desenvolvendo. Ao pesquisar como resolver algo, vai descobrir que há uma função ou outra para aquilo. As vistas aqui são as principais.

### `FORMAT`: formatando números e datas

A função **`FORMAT`** serve para aplicar uma formatação a um valor quando você precisar. Ela recebe o valor e, em seguida, o formato desejado.

#### Números

Um bom exemplo é um número de telefone com nove números. Na formatação, cada `#` representa um número: um `#` para o primeiro, depois um grupo de quatro e outro grupo de quatro.

```sql
FORMAT(telefone, '# #### ####')
```

Aqui, `telefone` representa o número a formatar. Ao executar, o número aparece com a formatação de um telefone. O mesmo recurso vale para dinheiro e para outros tipos de número.

#### Datas

O `FORMAT` não serve só para números: ele funciona para datas também. Usando `GETDATE()` para pegar a data de hoje, basta informar o formato com ano, mês e dia, como em outras formatações com que você já deve estar acostumado:

```sql
SELECT FORMAT(GETDATE(), 'yyyyMMdd')
```

O resultado é a data de hoje com o ano em quatro dígitos, o mês em dois e o dia em dois.

> [!atenção] O mês é maiúsculo
> Na formatação de datas, o mês é escrito com letras maiúsculas: `MM`.

#### O terceiro parâmetro

O `FORMAT` aceita ainda um terceiro parâmetro, referente à localização, como a dos Estados Unidos. Ele não é detalhado nesta aula; por enquanto, o importante é saber que existe.

O mais importante, ao final desta aula, é saber que essas funções existem: as que foram utilizadas aqui, como o `FORMAT` para datas e números, vão ser úteis no dia a dia.

Este é o primeiro vídeo sobre funções, e outros vídeos sobre o tema ainda virão.

## Relacionado

- [[select-em-sql-colunas-apelidos-e-condicoes-com-where-and-or-in-like-e-between]]
- [[comandos-sql-na-pratica-insert-delete-update-e-select-com-where]]
- [[linguagem-r-objetos-atribuicao-case-sensitivity-e-constantes-internas]]
- [[sql-database-specialist-comandos-essenciais-para-gerenciamento-de-bancos-de-dado]]
