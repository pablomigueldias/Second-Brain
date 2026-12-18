---
titulo: "JOIN em SQL: LEFT JOIN, RIGHT JOIN e Registros sem Correspondência com IS NULL"
tags: [sql, banco-de-dados, sgbd, dml, caso-pratico, estudo]
data: 2026-12-18
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 17
conceitos: [INNER JOIN, LEFT JOIN, RIGHT JOIN, Tabela intermediária, Valores NULL em JOIN, Filtro com IS NULL, Primary key no teste de nulo, Repetição de linhas no JOIN]
---

# JOIN em SQL: LEFT JOIN, RIGHT JOIN e Registros sem Correspondência com IS NULL

> [!resumo] Do que se trata
> A aula revisa o INNER JOIN entre as tabelas Customer, CustomerAddress e Address e mostra seu limite: ele só traz o que existe em todas as tabelas unidas. Em seguida apresenta o LEFT JOIN, que traz tudo da tabela da esquerda e preenche com NULL o que não tem correspondência, comparando a contagem de linhas de cada consulta e explicando a busca linha por linha. Por fim, usa o filtro IS NULL para encontrar os 440 clientes sem endereço cadastrado e trata do RIGHT JOIN como o mesmo comando na ordem inversa, além de qual dos dois usar.

## Para lembrar

- **O INNER JOIN só traz os registros que existem nas duas tabelas, por isso não serve para descobrir quais clientes não têm endereço cadastrado.**
- **O LEFT JOIN traz tudo da tabela da esquerda e junta o que for correspondente da outra tabela; onde não há correspondência, os campos vêm com NULL.**
- **O LEFT JOIN pode retornar mais linhas que a tabela da esquerda: Customer tem 847 linhas e o resultado tem 857, porque um cliente com mais de um endereço aparece uma vez para cada endereço.**
- **Para achar quem não tem correspondência, filtre o LEFT JOIN com WHERE ca.CustomerID IS NULL: o resultado cai de 857 para 440 linhas, os clientes sem endereço.**
- **No teste de nulo, use a primary key da outra tabela: uma coluna que aceita nulo pode incluir linhas em que o JOIN deu certo, mas o campo estava vazio.**

## O que esta nota responde

- Qual é a diferença entre INNER JOIN, LEFT JOIN e RIGHT JOIN?
- Como descobrir quais clientes não têm endereço cadastrado usando LEFT JOIN?
- Por que o LEFT JOIN retornou mais linhas do que a tabela Customer tem?

## Conceitos

**INNER JOIN** · **LEFT JOIN** · **RIGHT JOIN** · **Tabela intermediária** · **Valores NULL em JOIN** · **Filtro com IS NULL** · **Primary key no teste de nulo** · **Repetição de linhas no JOIN**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Do INNER JOIN ao LEFT JOIN | ▪▪ |
| LEFT JOIN: conceito e comparação prática | ▪▪ |
| Busca linha a linha e nulos | ▪▪ |
| Filtro IS NULL e RIGHT JOIN | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **INNER JOIN** | Pega aquilo que é correspondente entre duas tabelas: só traz o que está na tabela A e também na tabela B. |
| **LEFT JOIN** | Traz tudo o que está na tabela da esquerda e, se houver algo correspondente na tabela da direita, traz também. As linhas da esquerda vêm de qualquer forma, tenham ou não correspondente. |
| **RIGHT JOIN** | É o inverso do LEFT JOIN: pega tudo o que está na tabela à direita e tenta fazer o JOIN com a que está à esquerda. |
| **LEFT JOIN filtrando onde B é nulo** | Traz somente o que está na tabela A e não existe na tabela B. |
| **CustomerAddress** | Tabela intermediária, que diz qual endereço é de qual cliente. |

## Pegadinhas

- O INNER JOIN não serve para achar clientes sem endereço, porque só traz o que existe nas duas tabelas; para isso se usa o LEFT JOIN com filtro IS NULL.
- O LEFT JOIN pode trazer mais linhas do que a tabela da esquerda tem: a Customer tem 847 linhas e o LEFT JOIN retornou 857, porque um cliente com mais de um endereço se repete.
- Linha repetida no resultado não é o mesmo que linha com NULL: a repetição indica mais de um endereço para o cliente; o NULL indica que nenhum endereço foi encontrado.
- LEFT JOIN sozinho traz tudo da tabela A (857 linhas no exemplo); com WHERE ca.CustomerID IS NULL traz só o que está em A e não existe em B (440 linhas).
- Nulo em coluna comum, como a ModifiedDate, não prova que o JOIN falhou, pois ela pode estar vazia por acaso; nulo na CustomerID, que é obrigatória, indica que não houve correspondência.
- Trocar LEFT por RIGHT e também inverter a ordem das tabelas não muda o resultado: continuam as mesmas 857 linhas.

## Teste-se

<details><summary>Por que o INNER JOIN não mostra os clientes sem endereço cadastrado?</summary>

Porque ele só traz o que existe nas duas tabelas. Um cliente sem endereço não tem correspondente na CustomerAddress e fica fora do resultado.

</details>

<details><summary>O que o LEFT JOIN coloca quando não encontra correspondência na tabela da direita?</summary>

Ele traz a linha da esquerda mesmo assim, com todas as colunas da outra tabela nulas.

</details>

<details><summary>Por que o LEFT JOIN retornou 857 linhas se a Customer tem 847?</summary>

Porque há clientes com mais de um endereço cadastrado. A linha do cliente aparece uma vez para cada endereço encontrado.

</details>

<details><summary>Qual filtro traz só os clientes sem endereço, e quantos são no exemplo?</summary>

O filtro é WHERE ca.CustomerID IS NULL, aplicado ao LEFT JOIN. O resultado são 440 clientes.

</details>

<details><summary>Por que usar a primary key no teste de IS NULL?</summary>

Porque uma coluna comum pode ser nula por acaso, mesmo quando o JOIN funcionou. A CustomerID é obrigatória, então, se veio nula, o registro não foi encontrado na outra tabela.

</details>

<details><summary>Qual é a diferença entre LEFT JOIN e RIGHT JOIN?</summary>

Só a tabela que serve de ponto de partida: o LEFT traz tudo da esquerda e o RIGHT traz tudo da direita. Invertendo as tabelas e o comando, o resultado é o mesmo.

</details>

## Conteúdo

### Do `INNER JOIN` ao `LEFT` e `RIGHT JOIN`

O **`INNER JOIN`** pega aquilo que é correspondente entre duas tabelas. É o que mais se usa no dia a dia: temos tabelas relacionadas e queremos juntar os dados, trazendo as linhas que têm essa relação.

Mas há outras necessidades possíveis, por exemplo:

- pegar tudo que está em uma tabela e não está em outra;
- pegar tudo que está em apenas uma tabela.

É aí que entram o `LEFT JOIN` e o `RIGHT JOIN`. Como a maior parte do curso, a diferença entre eles e o `INNER JOIN` é vista na prática, com a mão na massa.

### Preparação do ambiente

A aula usa o Studio já conectado ao banco de dados local. A conexão e a importação desse banco foram ensinadas nas primeiras aulas do curso, que é gratuito e pode ser acompanhado desde o começo. É preciso ter o banco preparado para fazer esta aula.

### Revisão: as três tabelas do exemplo

A aula anterior ensinou a fazer o `JOIN` usando três tabelas:

| Tabela | O que guarda |
|---|---|
| `Customer` | Os dados do cliente (*customer*) |
| `Address` | Os endereços cadastrados |
| `CustomerAddress` | Tabela intermediária, que diz qual endereço é de qual cliente |

```mermaid
flowchart LR
    A["Customer: dados do cliente"] --- B["CustomerAddress: qual endereço é de qual cliente"]
    B --- C["Address: endereços cadastrados"]
```

> [!exemplo] Seguindo o endereço 1086
> Na tabela intermediária, um determinado `CustomerID` tem o endereço `1086`.
> Procurando o `1086` na tabela de endereços, sabemos de quem ele é: pertence àquele cliente da outra tabela.

### Juntando as três tabelas com `INNER JOIN`

Para trazer tudo isso de uma vez, usamos o `INNER JOIN`. A ideia é: pegue tudo o que está em uma tabela, que também está na segunda e que também está na terceira, ou seja, os registros correspondentes.

A consulta é montada em etapas:

- selecione tudo de `SalesLT.Customer`, com o apelido `c`;
- faça o `INNER JOIN` com `SalesLT.CustomerAddress`, com o apelido `ca`, onde os registros sejam correspondentes;
- faça outro `INNER JOIN` com `SalesLT.Address`, com o apelido (*nickname*) `ad`, onde o `AddressID` seja igual nas duas tabelas.

```sql
SELECT *
FROM SalesLT.Customer AS c
INNER JOIN SalesLT.CustomerAddress AS ca
    ON -- [inaudível] (condição de correspondência entre c e ca)
INNER JOIN SalesLT.Address AS ad
    ON ad.AddressID = ca.AddressID
```

Esse `SELECT` pega os dados de `Customer`, junta com os de `CustomerAddress` e junta tudo com os de `Address`. No resultado aparece, por exemplo, a cliente Virginia e onde ela mora, mesmo estando essas informações em tabelas separadas.

### O limite do `INNER JOIN`

Vamos supor que seja preciso descobrir **qual cliente não tem endereço cadastrado**. O `INNER JOIN` não funciona nesse caso, porque só traz o que existe nas duas tabelas: tem que estar na tabela A e também na tabela B.

O desafio agora é outro: pegar o que está na tabela A e, se houver algo correspondente na tabela B, trazer também.

### O que faz o `LEFT JOIN`

É esse o papel do `LEFT JOIN` e do `RIGHT JOIN`: o nome indica o lado da tabela que deve vir por inteiro. No `LEFT JOIN`, é a da esquerda.

> [!definicao] LEFT JOIN
> Traz tudo da tabela da esquerda e traz também o que for correspondente da tabela com a qual se está fazendo o `JOIN`.

Em resumo, o **`LEFT JOIN`** traz tudo da tabela da esquerda e junta a isso o que for correspondente na tabela que entra no join. No desenho dos círculos, isso equivale a pegar a tabela A inteira e juntar a ela o que for possível da tabela B.

### `LEFT` ou `RIGHT`: a mesma ideia, em lados opostos

O `RIGHT JOIN` é o inverso: ele pega tudo da tabela da direita. Os dois fazem a mesma coisa, e a única diferença é a direção, de lá para cá ou de cá para lá.

Por isso, aqui vamos usar sempre o `LEFT`. Como a cláusula é escrita de uma tabela para a outra, fica mais fácil pensar a partir da esquerda.

> [!definicao] LEFT JOIN
> Pegue tudo o que está na tabela da esquerda e, se houver algo correspondente na tabela da direita, traga também.
> As linhas da esquerda vêm de qualquer forma, tenham ou não correspondente.

### Na prática: `Customer` e `CustomerAddress`

No exemplo há duas tabelas:

- `Customer`, a tabela da esquerda (em vermelho no desenho), que é a primeira a ser chamada;
- `CustomerAddress`, a tabela da direita (em azul no desenho), que entra no join.

Com o `LEFT JOIN`, a consulta pega todo mundo da `Customer`. Se houver correspondente na `CustomerAddress`, ele vem junto. Se não houver, não tem problema: a linha da `Customer` é trazida do mesmo jeito, e o que viria da direita aparece como nulo.

### Comparando os resultados

O `INNER JOIN` entre as duas tabelas traz 417 linhas, ou seja, as linhas que estão tanto na A quanto na B. Já o `LEFT JOIN` traz 857, porque inclui a tabela da esquerda inteira.

Para conferir o tamanho da tabela da esquerda, basta consultá-la sozinha:

```sql
SELECT *
FROM Customer
```

O resultado é de 847 linhas, ou seja, 847 clientes.

| Consulta | Linhas | O que traz |
|---|---|---|
| `INNER JOIN` | 417 | Só o que está nas duas tabelas |
| `LEFT JOIN` | 857 | Tudo da `Customer`, mais o que houver de correspondente na `CustomerAddress` |
| Só a `Customer` | 847 | Todos os clientes |

A `Customer` sozinha tem até menos linhas do que o `LEFT JOIN` retornou: 847 contra 857. Essa diferença será explicada em seguida.

### Como o `LEFT JOIN` percorre as linhas

O `LEFT JOIN` pega as 847 linhas da `Customer` e procura cada uma delas na tabela da direita, a `CustomerAddress`. A busca é feita linha por linha:

- pega a primeira linha da `Customer` e pergunta: "tem esse endereço na `CustomerAddress`?". Se tem, coloca no resultado;
- passa para a segunda linha e repete a pergunta: "tem esse endereço?"

Para cada linha da `Customer`, o `LEFT JOIN` pergunta se aquele cliente tem endereço na tabela de baixo. Se tem, ele coloca a linha no resultado. Depois continua procurando: se encontra outro endereço para o mesmo cliente, pega a linha do cliente de novo, porque há dois endereços cadastrados para aquele customer.

### Como o `LEFT JOIN` percorre as linhas

A busca se repete para todas as linhas da tabela `Customer`: cada cliente é comparado com todas as linhas da tabela de endereços.

> [!exemplo] Três clientes, três situações
> - **Cliente 1:** existe o 1 na `Customer` e existe o 1 na tabela de endereços. O resultado recebe a linha `1, 1`.
> - **Cliente 2:** o 2 é encontrado na tabela de endereços e entra no resultado como `2, 2`. A busca continua pelas demais linhas ("é 2? é 2?") e encontra o 2 outra vez. Por isso a linha `2, 2` se repete: uma vez para o endereço 1, outra para o endereço 2.
> - **Cliente 3:** a busca pergunta a cada linha "é o número 3?" e a resposta é sempre não. Como nenhum endereço foi encontrado, o resultado traz o 3 com `NULL` ao lado.

O resultado fica assim:

| Cliente na `Customer` | Cliente na tabela de endereços | O que aconteceu |
|---|---|---|
| 1 | 1 | Encontrou um endereço |
| 2 | 2 | Encontrou o primeiro endereço |
| 2 | 2 | Encontrou o segundo endereço |
| 3 | `NULL` | Não encontrou endereço |

O mesmo vale para o cliente 4 e os seguintes: todas as linhas da `Customer` são trazidas. Ou seja, o `LEFT JOIN` faz o `INNER JOIN` normalmente e, caso não encontre correspondência, coloca nulo.

Já a repetição do cliente 2 vem do próprio join: a linha aparece duas vezes porque havia mais de um endereço para aquele customer.

```mermaid
flowchart LR
    A["Pega uma linha da Customer"] --> B{"Tem endereço para esse cliente?"}
    B -->|"Sim"| C["Traz o join, uma linha por endereço"]
    B -->|"Não"| D["Traz o cliente com NULL"]
```

### O resultado na prática

A tabela `Customer` tem 847 linhas. Um `LEFT JOIN` dela com a tabela Customer Address equivale a dizer:

- pegue tudo da `Customer`;
- tente fazer o join com a Customer Address;
- se encontrar, traga o join;
- caso não encontre, coloque nulo.

Ao rodar esse `LEFT JOIN`, o resultado tem 857 linhas.

### Como descobrir quem não tem endereço cadastrado

Uma das coisas que esse `LEFT JOIN` permite explorar é quais clientes não têm endereço cadastrado. A pista está nos nulos.

No `LEFT JOIN` e no `RIGHT JOIN`, quando não dá para fazer o join, acontece o mesmo que no caso do cliente 3: a busca percorre a tabela de endereços até o fim e não acha ninguém. A linha do cliente é lançada mesmo assim, com todas as colunas da outra tabela nulas.

Neste exemplo, a `Customer` é a tabela da esquerda e a Customer Address é a tabela da direita. Como o join é um `LEFT`, ele parte da tabela da esquerda. Por isso, quando as colunas da tabela à direita estão nulas, significa que:

- foi encontrado um cliente, com seu Customer ID, na `Customer`;
- esse cliente não foi encontrado na Customer Address;
- portanto, o join não ocorreu.

Para identificar todos os clientes sem endereço cadastrado, basta então usar a cláusula `WHERE`, já vista em outra aula, para filtrar o resultado.

Para identificar todos os clientes sem endereço cadastrado, basta filtrar a consulta com a cláusula `WHERE`, trazendo apenas as linhas em que as colunas da tabela de alias `ca` vieram nulas.

### Filtrando quem não tem correspondência

Em princípio, o filtro poderia usar qualquer coluna da tabela `ca`, como a `AddressType`, seguida de `IS NULL`.

O mais interessante, porém, é sempre usar a **primary key** nesse caso. Uma coluna comum pode ser nula por acaso, mesmo quando o `JOIN` funcionou e trouxe informação. Isso poderia acontecer, por exemplo, com a row key ou com a `ModifiedDate`.

Já a `CustomerID` é obrigatória e com certeza estará preenchida. Por isso, se ela veio nula no `LEFT JOIN`, só há uma explicação: o registro não foi encontrado na outra tabela, ou seja, o `JOIN` não ocorreu.

> [!atenção] Use a primary key no teste de nulo
> Se o filtro usar uma coluna que aceita nulo, o resultado pode incluir linhas em que o `JOIN` deu certo, mas a coluna estava vazia. Com a `CustomerID`, que é obrigatória, o nulo indica que não houve correspondência.

O filtro fica assim, com o `IS NULL` já visto na aula de `WHERE`:

```sql
WHERE ca.CustomerID IS NULL
```

Essa condição diz: faça todo o `JOIN` e traga somente o que é nulo. Com ela, o resultado cai de 857 para 440 linhas. Essas 440 linhas são os 440 clientes que não têm endereço cadastrado.

### O LEFT JOIN em imagem

O desenho do `LEFT JOIN` ajuda a entender as duas situações vistas até aqui, em que A é a tabela da esquerda e B é a da direita:

| Consulta | O que ela traz |
|---|---|
| `LEFT JOIN` | Tudo o que está na tabela A. Se conseguir fazer o `JOIN` com a B, traz também os dados dela; senão, deixa nulo. |
| `LEFT JOIN` filtrando onde B é nulo | Somente o que está na tabela A e não existe na tabela B. |

A segunda linha é exatamente o que foi feito na consulta: pegar tudo o que está do lado esquerdo, onde o lado direito é nulo. Na prática, são só os clientes que não têm endereço.

### RIGHT JOIN: o mesmo comando, na ordem inversa

O **`RIGHT JOIN`** faz a mesma coisa que o `LEFT JOIN`, só que invertido. A diferença está em qual tabela serve de ponto de partida:

- `LEFT JOIN`: pegue tudo o que está na tabela à esquerda e tente fazer o `JOIN` com a que está à direita.
- `RIGHT JOIN`: pegue tudo o que está na tabela à direita e tente fazer o `JOIN` com a que está à esquerda.

> [!exemplo] Invertendo as tabelas e o comando
> Na consulta anterior, troque as tabelas de lugar: a que estava à esquerda vai para a direita, e a que estava à direita vai para a esquerda. Depois, troque `LEFT` por `RIGHT`.
>
> Ao executar, o resultado são as mesmas 857 linhas. Nada mudou, porque a cláusula é a mesma: só se inverteu a ordem em que o comando foi dado.

### Qual dos dois usar

Como o resultado é o mesmo, não faz diferença: você pode usar sempre o `LEFT JOIN`, por exemplo, ou escolher o que achar melhor.

A preferência do professor é pelo `LEFT JOIN`, porque ele fica melhor de ler e acompanha a ordem da escrita: pegue tudo o que está nesta tabela e, se achar correspondência na próxima, faça o `JOIN`.

Para finalizar a aula de `RIGHT JOIN` e `LEFT JOIN`, vem a seguir o desafio.

## Relacionado

- [[join-em-sql-inner-join-entre-tres-tabelas-on-e-filtro-com-where]]
