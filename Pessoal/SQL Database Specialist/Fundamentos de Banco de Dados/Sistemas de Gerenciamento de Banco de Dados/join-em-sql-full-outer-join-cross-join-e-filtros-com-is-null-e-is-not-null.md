---
titulo: "JOIN em SQL: FULL OUTER JOIN, CROSS JOIN e Filtros com IS NULL e IS NOT NULL"
tags: [sql, banco-de-dados, sgbd, dados, fundamentos, estudo]
data: 2026-12-18
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 20
conceitos: [FULL OUTER JOIN, CROSS JOIN, INNER JOIN, LEFT JOIN e RIGHT JOIN, Registros sem correspondência (nulos), Filtro com IS NULL e IS NOT NULL, Tabela gerada com VALUES, Tabela intermediária "de para"]
---

# JOIN em SQL: FULL OUTER JOIN, CROSS JOIN e Filtros com IS NULL e IS NOT NULL

> [!resumo] Do que se trata
> A aula apresenta os dois JOINs menos utilizados no dia a dia, o FULL OUTER JOIN e o CROSS JOIN, depois de relembrar INNER JOIN, LEFT JOIN e RIGHT JOIN com as tabelas Customer, CustomerAddress e Address. Mostra na prática como o FULL OUTER JOIN traz linhas com e sem correspondência, como um WHERE com IS NOT NULL o torna equivalente ao INNER JOIN e como o filtro oposto mantém somente os nulos. Por fim, usa pequenas tabelas geradas com VALUES para explicar o CROSS JOIN, que produz todas as combinações possíveis e não tem ON, e fecha com quando usá-lo e o que é mais importante nos joins.

## Para lembrar

- **O FULL OUTER JOIN traz tudo da tabela da esquerda e tudo da tabela da direita, com ou sem correspondência; onde não há correspondência, as colunas da outra tabela vêm com nulo.**
- **FULL OUTER JOIN com WHERE ... IS NOT NULL equivale ao INNER JOIN: no exemplo da aula, as duas consultas retornaram 417 linhas.**
- **Tirar o NOT da condição (WHERE ... IS NULL) faz o oposto: mantém somente as linhas sem correspondência.**
- **O CROSS JOIN gera todas as combinações possíveis entre as linhas das tabelas e, por isso, não tem cláusula ON.**
- **O VALUES transforma cada par de parênteses em uma linha, e os valores precisam ser separados por vírgula: SELECT * FROM (VALUES (1), (2)) AS numeros(numero).**

## O que esta nota responde

- Qual é a diferença entre FULL OUTER JOIN e INNER JOIN?
- Como faço um FULL OUTER JOIN trazer só os registros com correspondência ou só os sem correspondência?
- O que o CROSS JOIN faz e por que ele não tem ON?

## Conceitos

**FULL OUTER JOIN** · **CROSS JOIN** · **INNER JOIN** · **LEFT JOIN e RIGHT JOIN** · **Registros sem correspondência (nulos)** · **Filtro com IS NULL e IS NOT NULL** · **Tabela gerada com VALUES** · **Tabela intermediária "de para"**

## Mapa da aula

| Assunto | Prova |
|---|---|
| FULL OUTER JOIN e revisão dos JOINs | ▪▪ |
| Funcionamento do FULL versus INNER JOIN | ▪▪ |
| FULL OUTER JOIN filtrado com WHERE | ▪▪ |
| Filtro IS NULL, CROSS JOIN e VALUES | ▪▪ |
| CROSS JOIN na prática e prioridades | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **FULL OUTER JOIN** | JOIN que traz tudo o que é possível: tudo da tabela da esquerda e tudo da tabela da direita. Se houver correspondência entre elas, traz também a correspondência. |
| **INNER JOIN** | Traz apenas as correspondências entre as tabelas: só entra no resultado o que está nas duas. |
| **CROSS JOIN** | Junção que pega cada linha de uma tabela e a liga com todas as linhas da outra tabela, montando todas as combinações possíveis. |
| **VALUES** | Transforma cada um dos parênteses em uma linha. Essas linhas, por sua vez, podem ser transformadas em uma tabela. |

## Pegadinhas

- O INNER JOIN descarta quem ficou sem par; o FULL OUTER JOIN traz a linha mesmo assim, com nulo no lado sem correspondência.
- No FULL OUTER JOIN, linha que só existe na esquerda vem com nulo no lado direito; linha que só existe na direita vem com nulo no lado esquerdo.
- Para ficar só com as correspondências, o filtro usa IS NOT NULL com AND; para ficar só com quem não tem correspondência, usa IS NULL com OR.
- No exemplo, o FULL OUTER JOIN completo tem 890 linhas; com IS NOT NULL dos dois lados sobram 417, e com IS NULL de um lado ou do outro sobram 473.
- FULL OUTER JOIN com WHERE ... IS NOT NULL dá o mesmo resultado do INNER JOIN, mas não é a forma ideal: vai ter problema de performance.
- O CROSS JOIN não leva ON, ao contrário dos outros joins: ele não busca correspondência por chave, e sim todas as combinações.

## Teste-se

<details><summary>O que o FULL OUTER JOIN faz com as linhas sem correspondência?</summary>

Traz essas linhas do mesmo jeito, tanto as da esquerda quanto as da direita, e coloca nulo nas colunas do lado em que não houve correspondência.

</details>

<details><summary>Qual filtro faz o FULL OUTER JOIN do exemplo equivaler ao INNER JOIN?</summary>

WHERE c.CustomerID IS NOT NULL AND ad.AddressID IS NOT NULL. Ele elimina os nulos dos dois lados e deixa as mesmas 417 linhas do INNER JOIN.

</details>

<details><summary>Por que não usar FULL OUTER JOIN com WHERE no lugar do INNER JOIN?</summary>

Porque essa forma vai ter problema de performance. Quando o que se quer é o INNER, o ideal é usar o próprio INNER JOIN.

</details>

<details><summary>Que duas perguntas a consulta com CustomerID IS NULL OR AddressID IS NULL responde?</summary>

Quais customers não têm endereço cadastrado e quais endereços não têm customer cadastrado. No exemplo, são 473 linhas.

</details>

<details><summary>Por que o CROSS JOIN não usa ON?</summary>

Porque ele liga cada linha de uma tabela a todas as linhas da outra. Como o objetivo é obter todas as combinações, e não buscar correspondência por chave, o ON não faria sentido.

</details>

<details><summary>Qual é o papel da tabela CustomerAddress no exemplo?</summary>

Ela fica entre Customer e Address e funciona como um "de para". Guarda o ID do cliente e o ID do endereço, informando qual cliente mora em qual endereço.

</details>

## Conteúdo

### Os JOINs menos utilizados

Esta aula trata de dois JOINs menos utilizados no dia a dia. `INNER JOIN`, `LEFT JOIN` e `RIGHT JOIN` já foram vistos nas aulas anteriores, e o próximo passo é o `FULL OUTER JOIN`.

Vale a pena acompanhar as aulas do canal em sequência para ficar mais por dentro do assunto. O banco de dados usado aqui, com as tabelas prontas, pode ser baixado e importado seguindo essas aulas. Mesmo assim, dá para acompanhar esta tranquilamente, porque há um breve resumo das tabelas a seguir.

### O que é o FULL OUTER JOIN

> [!definicao] FULL OUTER JOIN
> JOIN que traz tudo o que é possível: tudo da tabela da esquerda e tudo da tabela da direita. Se houver correspondência entre elas, traz também a correspondência.

Em outras palavras, o **FULL OUTER JOIN** é um JOIN completo: achando ou não achando correspondência, ele traz tudo de todas as tabelas.

### As tabelas do exemplo

Para ver isso na prática, o ponto de partida é um `SELECT` já pronto, com dois `INNER JOIN` entre as mesmas tabelas das aulas anteriores. São três tabelas:

| Tabela | O que guarda |
|---|---|
| `Customer` | Os clientes |
| `CustomerAddress` | O ID do cliente e o ID do endereço |
| `Address` | Os endereços |

A tabela `CustomerAddress` fica no meio das outras duas e funciona como um "de para": ela informa qual cliente mora em qual endereço.

```mermaid
flowchart LR
    A["Customer (clientes)"] --- B["CustomerAddress (de para)"]
    B --- C["Address (endereços)"]
```

> [!exemplo] Como ler o "de para"
> Na tabela do meio, o cliente 1 está ligado ao endereço 2. Para saber qual é esse endereço, basta procurar o endereço 2 na tabela `Address`. Assim se descobre onde mora o cliente 1 da tabela `Customer`.

### Relembrando o INNER JOIN

O `INNER JOIN` traz apenas as correspondências entre as tabelas. Na consulta do exemplo, ele trabalha em duas etapas:

- primeiro, pega tudo da `Customer` e verifica se existe correspondência na `CustomerAddress`, a tabela do meio; se existir, traz essa correspondência;
- depois, faz a mesma coisa com a tabela de endereços, a `Address`.

Ao executar a consulta, o resultado tem 417 linhas. Ou seja, são as 417 correspondências entre as três tabelas, justamente porque o JOIN usado é o `INNER JOIN`.

### Relembrando o LEFT JOIN e o RIGHT JOIN

Ao contrário do `INNER JOIN`, o `LEFT JOIN` e o `RIGHT JOIN` permitem encontrar também os registros sem correspondência. No exemplo, existem dois casos:

- clientes que não têm nenhum endereço cadastrado;
- endereços cadastrados que não têm cliente, porque, por algum motivo, não foram atribuídos a ninguém.

Com esses JOINs, é possível dizer: "pegue todo mundo da `Customer` e, se não encontrar endereço, deixe nulo". É para isso que servem o `LEFT` e o `RIGHT`.

### Como o FULL OUTER JOIN se aplica ao exemplo

Já no caso do JOIN completo, a cláusula é escrita assim:

```sql
FULL OUTER JOIN
```

Aplicada às tabelas do exemplo, a instrução passa a ser: pegue tudo da tabela `Customer` e pegue tudo da tabela `CustomerAddress`.

No `full outer join`, além das duas tabelas completas, entra também a ligação entre elas, que é a parte do meio do desenho.

### Como o `full outer join` percorre as tabelas

O **`full outer join`** traz tudo dos dois lados, encontrando ou não a correspondência. Para isso, a busca acontece nos dois sentidos.

**Da esquerda para a direita.** Partindo de `customer`, ele procura cada cliente em `customer address`. Se o cliente 1 tem endereço, a linha vem com os dados das duas tabelas, porque a correspondência foi achada. Se não encontra, ele traz o cliente do mesmo jeito e deixa nulas as colunas do endereço.

**Da direita para a esquerda.** O mais interessante é que depois ele volta fazendo a busca no sentido contrário, justamente porque é um *full*. Se existe um endereço 2 que não tem cliente correspondente do outro lado, ele também vem no resultado, na forma `NULL` e `2`.

É como somar os dois comportamentos já vistos:

- como no `left join`: pegue o que está à esquerda; se não encontrar correspondência, coloque nulo;
- como no `right join`: pegue o que está à direita; se não encontrar correspondência, coloque nulo.

Em resumo, vale pensar matematicamente, pela teoria dos conjuntos: há dois conjuntos, e o `full` vai ligando tudo de um lado ao outro. Encontrando ou não a correspondência, ele traz tudo.

### Comparando com o `inner join`

O **`inner join`** pega apenas a correspondência exata, "de dentro": só entra no resultado o que está nas duas tabelas.

> [!exemplo] O `inner join` cliente a cliente
> - Cliente 1: está na outra tabela? Está. Então vem no resultado, com o seu endereço.
> - Cliente 2: está na outra tabela? Está. Então também vem.
> - Cliente 3: está na outra tabela? Não está. Então não vem.

Já o `full outer join` trabalha de outra forma, porque não descarta quem ficou sem par.

> [!exemplo] O `full outer join` linha a linha
> - O 1 existe na outra tabela? Existe. Então vem o 1 com o seu endereço.
> - O 2 existe na outra tabela? Não existe. Então vem o 2, com `NULL` no lugar do endereço.
> - O endereço 4 tem correspondência em algum cliente? Não. Então o lado do cliente fica nulo, e o endereço 4 aparece do outro lado.

A diferença entre os dois fica assim:

| Situação | `inner join` | `full outer join` |
|---|---|---|
| Está nas duas tabelas | Traz a linha | Traz a linha |
| Só existe na tabela da esquerda | Não traz | Traz, com nulo no lado direito |
| Só existe na tabela da direita | Não traz | Traz, com nulo no lado esquerdo |

### O `full outer join` na prática

Na consulta, a cláusula `inner join` é trocada por esta, em que `full` se escreve com dois "l" e `outer` com um "t" só:

```sql
full outer join
```

Ao executar, o resultado mostra esse comportamento visualmente. O customer 1, por exemplo, não tem endereço cadastrado. O banco procurou esse cliente na tabela de endereços, não encontrou e, por isso, trouxe o 1 com nulo em todas as colunas referentes ao endereço.

Ele repete essa verificação para todas as linhas. Já ao chegar a um cliente na faixa do 29 mil (número exato `[inaudível]`), a correspondência foi encontrada: o registro existe nas duas tabelas.

Quando chegou ao cliente da faixa dos 29 mil, o banco fez a mesma pergunta: existe esse cliente na tabela do lado? Dessa vez existe, por isso ele trouxe também os dados do endereço. É nesse ponto do resultado que as colunas antes nulas começam a ser preenchidas.

Quando os clientes acabam, o `FULL OUTER JOIN` faz o caminho inverso, da tabela da direita para a da esquerda. Ele pega, por exemplo, o endereço 879, que pertence à tabela mais à direita, e pergunta: esse endereço existe na outra tabela? Não existe. Mesmo assim, ele traz a linha e coloca nulo nas colunas do outro lado.

### O que o FULL OUTER JOIN traz

O **`FULL OUTER JOIN`** funciona como um `LEFT`, um `INNER` e um `RIGHT` ao mesmo tempo: ele traz tudo, colocando nulo onde não há correspondente.

- Traz as linhas que têm correspondência nas tabelas.
- Traz as linhas da esquerda que não têm correspondência na direita.
- Traz as linhas da direita que não têm correspondência na esquerda.

### Transformando um OUTER JOIN em INNER JOIN com WHERE

Um detalhe interessante, que muita gente pode perceber sem querer, é que um `OUTER JOIN` pode se tornar um `INNER JOIN` com o uso do `WHERE`.

A ideia é partir do resultado completo, com 890 linhas, e eliminar tudo o que é nulo à esquerda ou nulo à direita. Excluídas as duas pontas, sobra só o meio, que é justamente o `INNER`. Também dá para fazer o contrário: excluir somente o meio e ficar com as pontas.

```mermaid
flowchart LR
    A["FULL OUTER JOIN: traz tudo, com nulo onde não há correspondência"] --> B["WHERE: tira as linhas com nulo de um lado ou do outro"]
    B --> C["Sobra só o que tem correspondência: o INNER JOIN"]
```

Na prática, basta acrescentar ao `FULL OUTER JOIN` um filtro com duas condições:

```sql
WHERE c.CustomerID IS NOT NULL
  AND ad.AddressID IS NOT NULL
```

- `c.CustomerID IS NOT NULL` tira as linhas em que o `CustomerID` está nulo.
- `AND ad.AddressID IS NOT NULL` tira também as linhas em que o endereço está nulo.

Ao executar a consulta com esse filtro, o resultado tem 417 linhas, exatamente o mesmo do `INNER JOIN` feito antes.

> [!atenção] Cuidado com a performance
> Transformar um `OUTER JOIN` em `INNER JOIN` pelo `WHERE` serve aqui só como exemplo, para mostrar que é possível. Essa forma vai ter problema de performance: quando o que se quer é o `INNER`, o ideal é usar o próprio `INNER JOIN`.

### Conferindo a equivalência

Para comprovar, a mesma consulta foi copiada para uma nova janela, com todas as junções trocadas por `INNER JOIN` e sem as cláusulas do `WHERE`. O resultado também foi de 417 linhas.

| Consulta | O que ela pede | Linhas |
|---|---|---|
| `INNER JOIN` em todas as tabelas | Pegue tudo o que seja correspondente em todas as tabelas | 417 |
| `FULL OUTER JOIN` com `WHERE ... IS NOT NULL` | Traga tudo, tendo correspondência ou não, e depois tire o que não teve correspondência | 417 |

Isso ajuda a entender o `FULL OUTER JOIN`: ele traz as linhas tanto com correspondência quanto sem ela. O `WHERE`, por sua vez, funciona como pintar de branco, no diagrama dos conjuntos, tudo o que não tem correspondência, deixando só a parte de dentro.

### O caminho oposto: manter somente os nulos

Também é possível fazer o oposto e manter somente o que é nulo. Para isso, tira-se o `NOT` da condição, e o filtro passa a pedir tudo onde o `CustomerID` é nulo:

```sql
WHERE c.CustomerID IS NULL
```

Também dá para fazer o oposto e manter somente o que é nulo. Basta tirar o `NOT` do filtro e pedir tudo onde o `CustomerID` é nulo **ou** o `AddressID` é nulo:

```sql
WHERE CustomerID IS NULL
   OR AddressID IS NULL
```

O resultado são 473 linhas. No desenho dos conjuntos, é como se tivéssemos tirado toda a parte do `INNER JOIN`, mantendo apenas o que é nulo de um lado ou do outro.

### Como ler essa consulta

A leitura do `SELECT` se divide em duas partes:

- o `OUTER JOIN` traz todos os dados, correspondentes ou não;
- o `WHERE` filtra esse resultado, mantendo só o que **não** tem correspondência.

```mermaid
flowchart LR
    A["OUTER JOIN: todos os dados, com ou sem correspondência"] --> B["WHERE: CustomerID nulo OU AddressID nulo"]
    B --> C["Só o que não tem correspondência"]
```

Por isso, uma única consulta responde a duas perguntas ao mesmo tempo:

- todos os customers que não têm endereço cadastrado;
- todos os endereços que não têm customer cadastrado.

### A relação do `OUTER JOIN` com os outros joins

Depois que você entende o `LEFT`, o `RIGHT` e o `INNER`, fica muito mais fácil montar os seus selects. Com esses três, você consegue chegar aos mesmos resultados que o `OUTER JOIN` produz. O contrário também vale: com o `OUTER JOIN`, você chega aos resultados que o `LEFT`, o `RIGHT` e o `INNER` produzem.

O caminho é praticar: com o uso no dia a dia, você vai ficar craque nisso.

Em resumo, o `OUTER JOIN` não tem segredo, e o desenho dos conjuntos é a forma mais clara de enxergá-lo: ele traz tudo, de todas as tabelas.

### `CROSS JOIN`: todas as combinações possíveis

Por último, há mais um tipo de join, o `CROSS JOIN`.

> [!definicao] CROSS JOIN
> Uma forma de fazer combinações: o máximo de combinações possíveis entre duas tabelas.

O exemplo do **`CROSS JOIN`** não usa o nosso banco de dados. Ele é algo muito específico, e não foi possível montar uma pergunta que se encaixasse na nossa base. Por isso, vamos criar as tabelas de exemplo na própria consulta.

#### Relembrando: gerar uma tabela com `VALUES`

Nas aulas sobre `INSERT` e `SELECT`, vimos que é possível gerar uma tabela diretamente a partir de valores. Aqui, os valores são 1 e 2, a tabela se chama `numeros` e tem uma coluna chamada `numero`:

```sql
SELECT *
FROM (VALUES (1), (2)) AS numeros(numero);
```

É preciso separar os valores com vírgula: sem ela, a consulta não funciona.

É como se estivéssemos criando uma pequena tabela de exemplo, a tabela `numeros`, com uma coluna e duas linhas:

| numero |
|--------|
| 1      |
| 2      |

Ao executar o `SELECT`, o resultado é exatamente esse: a coluna `numero` com os valores 1 e 2.

> [!exemplo] Uma forma de entender o `VALUES`
> O `VALUES` transforma cada um dos parênteses em uma linha. Essas linhas, por sua vez, podem ser transformadas em uma tabela, chamada aqui, por exemplo, de `numeros`.

Essa tabela `numeros` tem, portanto, três linhas: o 1, o 2 e o 3. Com a mesma técnica, dá para montar uma segunda tabela, agora com as letras A, B e C. Ela se chama `letras` e tem uma coluna chamada `letra`:

```sql
SELECT *
FROM (VALUES ('A'), ('B'), ('C')) AS letras(letra)
```

O resultado são três linhas: A, B e C. Com essas duas tabelinhas prontas, já é possível ver o `CROSS JOIN` em ação.

### CROSS JOIN: todas as combinações possíveis

O **CROSS JOIN** serve para montar todas as combinações possíveis entre duas tabelas.

> [!definicao] CROSS JOIN
> Junção que pega cada linha de uma tabela e a liga com todas as linhas da outra tabela, montando todas as combinações possíveis.

No exemplo, o comando pega tudo da tabela `numeros` e faz um `CROSS JOIN` com a tabela `letras`:

```sql
SELECT *
FROM (VALUES (1), (2), (3)) AS numeros(numero)
CROSS JOIN (VALUES ('A'), ('B'), ('C')) AS letras(letra)
```

Ao rodar esse `SELECT`, cada número aparece ligado a cada uma das letras:

| numero | letra |
|---|---|
| 1 | A |
| 1 | B |
| 1 | C |
| 2 | A |
| 2 | B |
| 2 | C |
| 3 | A |
| 3 | B |
| 3 | C |

O 1 se combina com A, B e C; depois o 2 faz o mesmo; e, por fim, o 3.

### Por que o CROSS JOIN não tem ON

Nos outros joins, costumamos colocar o `ON` para indicar a condição que liga as tabelas. No `CROSS JOIN`, não se coloca nenhum `ON`, porque ele não faria sentido.

Como a ideia é pegar cada linha e ligá-la com todas as linhas da outra tabela, não há necessidade de dizer se existe uma chave ou não. O objetivo não é buscar uma correspondência por chave, e sim obter todas as combinações.

### Quando usar

O `CROSS JOIN` é muito simples, mas também bem específico. O próprio professor conta que o usou pouquíssimas vezes dentro do SQL. Ainda assim, uma hora você vai precisar dele: quando a necessidade for ligar uma linha com todas as linhas da outra tabela, basta lembrar do `CROSS JOIN`.

### O que é mais importante nos joins

> [!atenção] Priorize os joins principais
> Os mais importantes são o `INNER`, o `LEFT` e o `RIGHT`.

Já o `OUTER`, também visto nesta aula, é uma forma de abrir o leque para quando você precisar trazer mais informações de uma vez. Foi o que aconteceu no exemplo da aula, em que um único `SELECT` trouxe:

- todos os clientes que não têm endereço;
- todos os endereços que não têm cliente.

## Relacionado

- [[join-em-sql-left-join-right-join-e-registros-sem-correspondencia-com-is-null]]
- [[join-em-sql-inner-join-entre-tres-tabelas-on-e-filtro-com-where]]

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `tabela verde → tabela verdade`

<details><summary>1 frase(s) descartadas como ruído de vídeo (inscrição, saudação, despedida)</summary>

- entender sobre o cross join e o full alter join que são os últimos que faltam aí para a gente aprender aqui nesse curso gratuito de SQL então se você caiu aqui por acaso saiba que esse vídeo é de uma série de vídeos gratuitos aqui no nosso canal sobre SQL estamos usando aqui o SQL Server mas você pode aprender aí com qualquer banco que você esteja utilizando.

</details>
