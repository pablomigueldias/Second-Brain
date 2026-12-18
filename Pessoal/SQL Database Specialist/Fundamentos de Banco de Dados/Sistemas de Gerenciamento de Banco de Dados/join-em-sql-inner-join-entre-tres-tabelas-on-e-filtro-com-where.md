---
titulo: "JOIN em SQL: INNER JOIN entre Três Tabelas, ON e Filtro com WHERE"
tags: [sql, banco-de-dados, sgbd, dados, fundamentos, estudo]
data: 2026-12-18
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 23
conceitos: [JOIN, INNER JOIN, Cláusula ON, Tabela de relacionamento (CustomerAddress), Repetição de dados, Apelidos de tabela (alias), Junção de três tabelas, Filtro com WHERE após o JOIN]
---

# JOIN em SQL: INNER JOIN entre Três Tabelas, ON e Filtro com WHERE

> [!resumo] Do que se trata
> A aula explica por que os dados de endereços e clientes ficam em tabelas separadas, ligadas pela tabela CustomerAddress, evitando a repetição que haveria em uma tabela única. Mostra como escrever o INNER JOIN com apelidos e a cláusula ON, juntando primeiro Address com CustomerAddress pelo AddressID e depois Customer pelo CustomerID para trazer o nome e a empresa do cliente. Por fim, filtra o resultado da junção com WHERE e retoma as vantagens da separação, como atualizar um dado em um lugar só e cadastrar mais um endereço para o mesmo cliente.

## Para lembrar

- **Guardar tudo em uma tabela única obriga a repetir os dados do cliente a cada novo endereço; por isso cada assunto fica em sua própria tabela e uma terceira, a CustomerAddress, relaciona as duas.**
- **O INNER JOIN traz só as linhas correspondentes, ou seja, as que estão na tabela A e também na tabela B.**
- **O ON informa qual coluna liga as tabelas: INNER JOIN SalesLT.CustomerAddress AS ca ON ad.AddressID = ca.AddressID.**
- **Para chegar ao nome do cliente é preciso um segundo join, com a tabela Customer pela coluna CustomerID, que funciona como um PROCV.**
- **O WHERE é colocado após o JOIN: primeiro são feitas todas as junções, depois o filtro é executado, como em WHERE ad.AddressID = 11.**

## O que esta nota responde

- Por que os dados de clientes e endereços ficam em tabelas separadas em vez de uma só?
- Como faço um INNER JOIN entre três tabelas para descobrir o nome de quem mora em um endereço?
- Onde coloco o WHERE em uma consulta com JOIN e em que ordem ele é executado?

## Conceitos

**JOIN** · **INNER JOIN** · **Cláusula ON** · **Tabela de relacionamento (CustomerAddress)** · **Repetição de dados** · **Apelidos de tabela (alias)** · **Junção de três tabelas** · **Filtro com WHERE após o JOIN**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Tabelas separadas e necessidade do JOIN | ▪ |
| INNER JOIN: conceito e consultas iniciais | ▪▪ |
| Cláusula ON, correspondências e colunas | ▪▪ |
| Segundo JOIN para buscar o cliente | ▪▪ |
| Colunas, WHERE e não repetição | ▪▪ |
| Atualização única e relacionamentos entre tabelas | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **INNER JOIN** | Junção "pela parte de dentro": pega as linhas correspondentes, ou seja, as que estão na tabela A e também na tabela B. |
| **ON** | Informa qual coluna será usada para fazer a busca na junção das duas tabelas. |
| **CustomerAddress** | Tabela que guarda a relação entre Address e Customer: qual endereço é de qual cliente. |
| **Matches** | Correspondências encontradas pelo SQL entre as tabelas. |
| **Shipping** | Tipo de endereço: de entrega. |

## Pegadinhas

- O INNER JOIN não para na primeira correspondência: se o 11 existe uma vez em uma tabela e duas na outra, o resultado são duas linhas
- As 417 linhas do resultado contam correspondências, não endereços distintos: um mesmo endereço pode aparecer mais de uma vez
- No segundo JOIN, o CustomerID da customer é comparado com o da ca (CustomerAddress), não com o da ad (Address)
- A ordem dos lados da igualdade no ON não interfere no resultado: customer.CustomerID = ca.CustomerID equivale a ca.CustomerID = customer.CustomerID
- O WHERE vem depois do JOIN, não antes: primeiro são feitas todas as junções, depois o filtro é executado
- Fazer o JOIN com Customer não basta para ver os dados dela: sem indicar as colunas no SELECT, a consulta roda, mas eles não aparecem

## Teste-se

<details><summary>Por que os dados ficam em tabelas separadas?</summary>

Para não repetir o dado. Em uma tabela única, cada novo endereço obrigaria a repetir todos os dados do cliente.

</details>

<details><summary>Quais colunas ligam as três tabelas nos dois JOINs?</summary>

O AddressID liga Address a CustomerAddress. O CustomerID liga CustomerAddress a Customer.

</details>

<details><summary>Se o endereço 11 aparece uma vez em Address e duas em CustomerAddress, quantas linhas o INNER JOIN devolve?</summary>

Duas linhas. A linha se repete uma vez para cada correspondência encontrada.

</details>

<details><summary>Por que juntar Address com CustomerAddress antes de buscar o nome do cliente?</summary>

Porque o CustomerID vem da tabela CustomerAddress. Só depois do primeiro JOIN dá para usá-lo na junção com Customer.

</details>

<details><summary>Como filtrar a consulta para trazer só quem mora no endereço 11?</summary>

Com WHERE ad.AddressID = 11, colocado depois de todas as junções.

</details>

<details><summary>Se a empresa do Gregory mudar, onde se faz a alteração e o que acontece?</summary>

Altera-se uma única vez, na tabela Customer, onde há uma linha só para ele. No próximo SELECT, o novo nome aparece em todos os endereços dele, e os relatórios também passam a mostrá-lo.

</details>

## Conteúdo

### Por que os dados ficam em tabelas separadas

Esta aula usa o banco de dados criado nas aulas anteriores. Vale assistir a elas antes, para chegar aqui mais preparado.

Entre as tabelas desse banco, três interessam agora:

| Tabela | O que guarda |
|---|---|
| `Address` | Os endereços |
| `Customer` | Os clientes (*customers*) |
| `CustomerAddress` | A relação entre os dois: qual endereço é de qual cliente |

Os dados não estão todos em uma única planilha ou em uma única tabela. Para entender o motivo, imagine como seria o contrário.

### O problema da tabela única

Se tudo ficasse em um só lugar, cada linha teria de trazer os dados do endereço e também os do cliente:

> [!exemplo] O cliente Ronan em uma tabela só
> O cliente Ronan tem dois endereços. Na tabela única, ele aparece duas vezes:
>
> | Rua | CEP | Cliente |
> |---|---|---|
> | Ruazinha | CEP tal | Ronan |
> | Rua número 2 | outro CEP | Ronan |
>
> E assim por diante, a cada novo endereço.

Essa tabela também ficaria cheia de colunas. O endereço pode ter rua, CEP, país e estado. O cliente, por sua vez, tem nome, idade, data de nascimento e data em que foi criado.

O problema maior é a **repetição de dados**. Toda vez que uma rua nova fosse salva, seria preciso repetir o cliente Ronan, a data de nascimento dele e qualquer outro dado que ele tivesse. Repetir isso em várias colunas e várias linhas não faz sentido.

### A solução: uma tabela para cada assunto

Por isso, os dados são salvos em tabelas separadas: uma só para o endereço e outra só para o cliente. Quando é preciso dizer que um endereço pertence a um cliente, essa informação é inserida na terceira tabela, a `CustomerAddress`, que relaciona as outras duas.

### Seguindo a relação: quem mora no endereço 11?

Com os dados separados, é possível descobrir quem mora em um endereço percorrendo as três tabelas:

```mermaid
flowchart LR
    A["Address: endereço 11"] --> B["CustomerAddress: qual cliente mora no 11"]
    B --> C["Customer: nome e empresa do cliente"]
```

- **Na tabela `Address`**, o endereço número 11 tem seus próprios dados: rua, número, cidade, província, região e CEP (*postal code*).
- **Na tabela `CustomerAddress`**, encontra-se qual cliente mora nesse endereço. Ela informa também o tipo do endereço, que neste caso é *shipping*, ou seja, de entrega.
- **Na tabela `Customer`**, descobrem-se os dados desse cliente: é o Mr. John, que tem o nome Beaver, e ali consta também a empresa em que ele trabalha.

### Onde entra o `JOIN`

São, portanto, três tabelas que precisam ser relacionadas. O objetivo é fazer um `SELECT` no SQL Server que traga de uma só vez quem mora no endereço 11 e qual é o nome dessa pessoa, sem consultar tabela por tabela.

Para relacionar as tabelas nessa consulta, utiliza-se o `JOIN`.

Para descobrir quem mora no endereço 11 e qual é o nome dessa pessoa, é preciso utilizar o `JOIN`, que relaciona as três tabelas. Essa é a grande mágica do comando: reunir numa linha só dados que estão em tabelas diferentes.

### O `INNER JOIN`: as linhas correspondentes

O `JOIN` costuma ser representado por aquele famoso desenho matemático dos conjuntos, que você provavelmente já viu. O primeiro tipo a estudar é o `INNER JOIN`.

> [!definicao] INNER JOIN
> Junção que pega as linhas correspondentes, ou seja, as que estão na tabela A **e** também na tabela B.

No nosso caso, o **`INNER JOIN`** serve para pegar quem está na tabela de endereços (`Address`) e também está na de clientes (`Customer`), juntando as duas informações.

Como a ideia pode parecer confusa no início, vale acompanhar com os números das tabelas:

> [!exemplo] Ligando o endereço 11 ao cliente
> - Na tabela de endereços, pegamos a linha que tem o número `11`.
> - Ligamos esse `11` ao `11` correspondente na tabela `CustomerAddress`.
> - Nessa linha está o número `29545`, que ligamos ao mesmo `29545` na tabela de clientes.
>
> O resultado é trazer tudo numa linha só.

```mermaid
flowchart LR
    A["Address: endereço 11"] -->|"11 = 11"| B["CustomerAddress: 11 e 29545"]
    B -->|"29545 = 29545"| C["Customer: cliente 29545"]
```

### Conferindo as tabelas no editor

Antes de juntar, o primeiro passo é ver as tabelas. Para não trazer tudo, o que não é necessário agora, usamos o `TOP 5`, que já conhecemos. Os nomes ficam entre colchetes, para não dar erro:

```sql
SELECT TOP 5 *
FROM [SalesLT].[Address]
```

O resultado são cinco endereços. Repetimos a consulta nas outras duas tabelas:

```sql
SELECT TOP 5 *
FROM [SalesLT].[CustomerAddress]

SELECT TOP 5 *
FROM [SalesLT].[Customer]
```

Com isso, confirmamos que as tabelas do Excel são as mesmas que estão no banco. Para a planilha, foram copiadas só cinco linhas de cada uma, para facilitar.

### Escolhendo as colunas do endereço

O objetivo é juntar essas tabelas com um `JOIN`, para trazer as linhas correspondentes. A primeira junção é a de `Address` com `CustomerAddress`.

Para não ficar confuso, diminuímos a quantidade de dados. Damos à tabela `Address` um alias, `AD`, de *address*, e pedimos só três colunas:

- o ID do endereço;
- a rua, que está na coluna da linha 1 do endereço;
- a cidade.

```sql
SELECT
    AD.AddressID,
    AD.AddressLine1,
    AD.City
FROM [SalesLT].[Address] AS AD
```

Seria possível trazer todas as colunas, mas aqui elas não interessam. Também retiramos o `TOP 5`, e a consulta passa a considerar a tabela inteira.

### Trazendo os clientes de cada endereço

Já temos os dados referentes ao endereço. Agora falta trazer os clientes que moram nele, e é para isso que entra o `JOIN`.

A operação equivale a um PROCV do Excel: queremos juntar a tabela de endereços com os dados da outra tabela, a `CustomerAddress`, que é onde estão o `CustomerID` e o `AddressID`.

Na prática, o raciocínio é este:

- pegar a linha de número `11`;
- procurar todas as linhas `11` na outra tabela;
- pegar os dados encontrados e colocá-los ao lado.

Para isso, começamos a cláusula com o `INNER JOIN`, indicando que queremos pegar tudo o que está dentro da junção:

```sql
SELECT
    AD.AddressID,
    AD.AddressLine1,
    AD.City
FROM [SalesLT].[Address] AS AD
INNER JOIN
```

O **`INNER JOIN`** serve para pegar tudo o que está dentro da junção de duas tabelas, ou seja, as linhas que têm correspondência nas duas.

A ideia vem da teoria dos conjuntos: existe uma tabela A e uma tabela B, e o que interessa é o que pertence às duas ao mesmo tempo.

> [!definicao] INNER JOIN
> Junção "pela parte de dentro": imaginando as duas tabelas como dois conjuntos, traz tudo o que pertence a ambas, isto é, as linhas correspondentes nas duas tabelas.

### Escrevendo a cláusula

A segunda tabela da junção é a `SalesLT.CustomerAddress`, que recebe o apelido `ca`, de *Customer Address*. A tabela de endereços já está sendo chamada de `ad`.

Não basta dizer que as duas tabelas devem ser unidas: é preciso informar também qual coluna será usada para fazer a busca. Esse é o papel do `ON`. Aqui, a junção acontece onde o `AddressID` da tabela `ad` é igual ao `AddressID` da tabela `ca`:

```sql
INNER JOIN SalesLT.CustomerAddress AS ca
ON ad.AddressID = ca.AddressID
```

A cláusula é simples e pode ser lida assim:

- selecione todas as linhas de `Address`;
- junte com `CustomerAddress` pela parte de dentro, pegando tudo o que pertence às duas tabelas;
- faça isso onde `ad.AddressID` é igual a `ca.AddressID`.

### O que o SQL faz com essa cláusula

Com a condição definida, o SQL pega uma linha da primeira tabela e procura na segunda até achar o mesmo valor. No caso da linha 11, ele busca até encontrar o 11.

Quando encontra, copia a linha da primeira tabela com todos os dados e soma a ela as colunas da linha correspondente na outra tabela. O resultado é uma nova linha, com as colunas das duas.

A busca, porém, não para na primeira correspondência. Depois de montar essa linha, o SQL continua procurando e, se achar outro 11, repete o processo.

```mermaid
flowchart LR
    A["Pega a linha 11 de Address"] --> B["Procura o 11 em CustomerAddress"]
    B --> C{"Achou um 11?"}
    C -->|"Sim"| D["Cria uma linha com as colunas das duas tabelas"]
    D --> E["Continua procurando"]
    E --> C
    C -->|"Não há mais"| F["Termina a busca do 11"]
```

> [!exemplo] Quando o 11 aparece duas vezes
> Suponha que, na segunda tabela, exista uma outra linha 11, para um outro cliente.
> Pense nas colunas da primeira tabela como verdes e nas da segunda como vermelhas.
> Ao achar o primeiro 11, o SQL junta as colunas verdes com as vermelhas e cria uma linha.
> Ele continua procurando, acha o outro 11 mais abaixo e cria uma segunda linha, juntando de novo as colunas verdes com as vermelhas.
> Como há um 11 na primeira tabela e dois na segunda, o resultado são duas linhas.

É um comportamento matemático, igual ao de conjuntos: a linha se repete uma vez para cada correspondência encontrada.

### Escolhendo as colunas do resultado

A junção dá acesso a todas as colunas das duas tabelas, as verdes e as vermelhas, mas não é obrigatório trazer tudo. É possível escolher quais colunas aparecem no resultado.

Neste exemplo, são trazidos os dados da tabela `ad` e, depois da vírgula, só duas colunas da segunda tabela: `CustomerID` e `AddressType`.

```sql
SELECT ad.*, ca.CustomerID, ca.AddressType
FROM SalesLT.Address AS ad
INNER JOIN SalesLT.CustomerAddress AS ca
ON ad.AddressID = ca.AddressID
```

Ao rodar a consulta, as duas tabelas aparecem juntas em um resultado de 417 linhas. Isso significa que o SQL encontrou 417 *matches*, ou correspondências, entre elas.

Esse número conta correspondências, e por isso um mesmo endereço pode aparecer mais de uma vez. Se o 11 existir uma vez em uma tabela e duas vezes na outra, o `INNER JOIN` devolve duas linhas para ele.

O `INNER JOIN` devolve duas linhas porque pega tudo o que existe nas duas tabelas ao mesmo tempo: o 11 está em uma e também está na outra, então cada correspondência entra no resultado.

### O resultado do primeiro join

Com o join feito, o resultado reúne as colunas das duas tabelas lado a lado. Para visualizar, pense em cores: os dados de uma tabela são os "verdes" e os da outra são os "vermelhos". O join coloca juntas as colunas verdes e as vermelhas que você quer ver.

Na consulta, é exatamente isso que acontece:

- uma parte das colunas vem da primeira tabela, a `Address`, de alias `ad`;
- a outra parte vem da segunda tabela, a `CustomerAddress`, de alias `ca`.

### O que ainda falta: o nome do cliente

Esse resultado ainda não traz o nome do cliente. Mas, agora que o join foi feito, já se sabe que determinado `CustomerID` mora em determinado endereço ou, neste caso, tem esse endereço como *shipping*.

O próximo objetivo é descobrir quem é esse cliente:

- o primeiro nome;
- o último nome;
- a empresa da pessoa.

Essas informações estão em outra tabela, a `Customer`. Por isso, é preciso fazer uma nova busca, ou seja, mais um join, e a coluna que permite essa busca é o `CustomerID`.

> [!exemplo] O join como um PROCV
> Buscar o nome do cliente é, entre aspas, dar um PROCV na tabela `Customer`.
> Imagine o resultado que já temos, com as colunas vermelhas e as verdes, como uma tabela. A `Customer` é outra tabela.
> O join pega o `CustomerID` desse resultado, por exemplo `29503`, procura esse número na tabela `Customer` e, ao encontrar, junta as colunas que você quiser.

### Por que juntar `Address` com `CustomerAddress` primeiro

A ordem do raciocínio importa porque o `CustomerID` vem da tabela `CustomerAddress` (`ca`). Primeiro é preciso saber quem mora no endereço 11. "Mora" é só um modo de exemplificar: a pergunta é quem se relaciona com esse endereço.

O primeiro join responde a isso, deixando as colunas vermelhas junto com as verdes. Só então dá para pegar o `CustomerID` que veio da `CustomerAddress` e juntá-lo com a tabela `Customer`.

```mermaid
flowchart LR
    A["Address (ad)"] --> J1["1º INNER JOIN"]
    B["CustomerAddress (ca)"] --> J1
    J1 --> R["Endereço + CustomerID"]
    R --> J2["2º INNER JOIN pelo CustomerID"]
    C["Customer"] --> J2
    J2 --> F["Endereço + dados do cliente"]
```

### Escrevendo o segundo join

Depois da primeira junção, acrescenta-se abaixo dela outro `INNER JOIN`, que junta tudo isso com a tabela `SalesLT.Customer`. O alias escolhido é o próprio nome `customer`, e a condição diz que o `CustomerID` da `customer` tem que ser igual ao `CustomerID` da `ca` (e não da `ad`):

```sql
INNER JOIN SalesLT.Customer AS customer
    ON customer.CustomerID = ca.CustomerID
```

A ordem dos lados da igualdade não interfere no resultado. O que importa é declarar exatamente que uma coluna tem que ser igual à outra. Por isso, a condição também pode ser escrita assim:

```sql
INNER JOIN SalesLT.Customer AS customer
    ON ca.CustomerID = customer.CustomerID
```

Ao rodar, a consulta é executada, mas ainda não foi informado quais colunas da nova tabela devem aparecer.

Sem indicar quais colunas da tabela `Customer` queremos, o `JOIN` é executado, mas os dados dela não aparecem no resultado. Vale pensar nas três tabelas como cores: o verde e o vermelho já foram unidos e seus dados já estão disponíveis. Falta dizer quais colunas trazer da junção com o azul, que é a `Customer`.

### Escolhendo as colunas da terceira tabela

Da tabela `Customer`, interessam o primeiro nome, o último nome e o nome da empresa. Por isso, acrescentamos estas colunas ao `SELECT`:

```sql
customer.FirstName,
customer.LastName,
customer.CompanyName
```

Ao executar a consulta, o resultado passa a mostrar, em cada linha:

- o endereço, com a rua e a cidade;
- o `CustomerID`;
- o tipo do endereço;
- o primeiro nome e o último nome;
- a empresa.

O raciocínio foi simples: escolher as colunas desejadas, juntar a primeira tabela com a segunda e depois juntar o resultado com a terceira, até ter todos os dados. Com esse `SELECT`, sabemos o nome e a empresa da pessoa que mora em cada endereço, e vice-versa.

### Filtrando o resultado do `JOIN` com `WHERE`

Imagine a seguinte pergunta sobre esse banco de dados: qual é o nome da pessoa que mora no endereço de ID número 11?

Para respondê-la, é preciso montar todo o `JOIN` anterior, que parece difícil, mas com a prática se mostra que não é. Depois dele, entra o já conhecido `WHERE`:

```sql
WHERE ad.AddressID = 11
```

O `WHERE` é colocado após o `JOIN`: primeiro são feitas todas as junções, depois o filtro é executado. O resultado traz quem tem o `AddressID` igual a 11.

O `JOIN` é necessário porque o nome da pessoa não existe na tabela `Address`. É preciso ir até a `CustomerAddress`, que faz a junção, e então buscar o nome na `Customer` por meio do `CustomerID`:

```mermaid
flowchart LR
    A["Address: AddressID = 11"] --> B["CustomerAddress: faz a junção"]
    B --> C["Customer: nome pelo CustomerID"]
```

A partir daí, há infinitas cláusulas possíveis. Por exemplo:

- o nome de todas as pessoas que moram nos Estados Unidos (`United States`);
- o nome de todas as empresas que estão no Canadá.

Em todos esses casos, é preciso juntar os dados para poder fazer o `WHERE`. Por isso o `JOIN` é tão importante.

### Por que os dados ficam em tabelas separadas

Antes de prosseguir, é importante entender por que existe uma tabela só de endereços, em vez de tudo ser salvo em um lugar só. O motivo é **não repetir o dado**.

> [!exemplo] Um novo endereço para o Gregory
> O Gregory já está cadastrado e tem o seu ID. Se for preciso cadastrar outro endereço para ele, não é necessário repetir todos os seus dados:
>
> - cadastra-se o novo endereço na base, por exemplo, com o ID `6666`, a rua "ruazinha 1" e os demais dados;
> - informa-se que esse endereço recém-cadastrado é do Gregory;
> - informa-se o tipo do endereço, por exemplo, uma casa.

Ou seja, cadastramos um novo endereço e dizemos a qual pessoa ele pertence. Como os dados do Gregory já existem no banco, não é preciso cadastrá-lo novamente.

Quando o Gregory ganha mais um endereço, só é preciso cadastrar o novo endereço e dizer que ele pertence ao Gregory, que já existe no banco. É por isso que **separamos as tabelas no banco de dados**: o dado da pessoa fica em um lugar, os endereços ficam em outro, e o relacionamento liga os dois.

### Atualizar em um lugar só

A separação também ajuda quando um dado muda.

> [!exemplo] O Gregory mudou de empresa
> Vamos supor que a empresa do Gregory não seja mais `Family Favorites Bike Shop` e que o novo nome seja `Bananinhas`.
>
> A alteração é feita uma única vez, na tabela de `Customer`. No próximo `SELECT`, ou seja, quando o `JOIN` for executado novamente, `Bananinhas` aparece como a empresa do Gregory tanto em um endereço quanto no outro.

Isso acontece porque as duas linhas do resultado buscam a empresa no mesmo registro de `Customer`. A atualização é feita em um lugar só, que é o correto, e pronto.

O mesmo vale para o restante do sistema: todos os relatórios olham para esse mesmo dado, em `Customer`. Depois da atualização, todos passam a mostrar `Bananinhas` como a empresa dessa pessoa.

O motivo é que existe **uma linha só** para o Gregory. Não é preciso ter várias e várias linhas repetindo qual é a empresa dele.

```mermaid
flowchart LR
    A["Atualiza a empresa em Customer"] --> B["Uma única linha do Gregory"]
    B --> C["Endereço 1 mostra Bananinhas"]
    B --> D["Endereço 2 mostra Bananinhas"]
    B --> E["Relatórios mostram Bananinhas"]
```

### Cadastrar mais um endereço

O cadastro de um novo endereço segue a mesma lógica. Imagine que o Gregory criou outro lugar para entregar os produtos, uma nova empresa. Basta:

- cadastrar o novo endereço;
- informar de quem é esse novo local, ou seja, que ele pertence ao Gregory;
- deixar o usuário como está, sem cadastrá-lo de novo.

A cada novo local, basta ir cadastrando os endereços. É para isso que servem os **relacionamentos entre as tabelas**.

### Praticando a junção

Vale reforçar ao máximo como a junção funciona: pegamos a coluna de uma tabela e a juntamos com a coluna da outra.

Para praticar, o próximo exemplo é um exercício, que começa com o enunciado "exibir os dados..."

## Relacionado

- [[sgbd-etapas-estrutura-e-fases]]
- [[comandos-sql-na-pratica-insert-delete-update-e-select-com-where]]
- [[sgbd-classificacao-performance-e-modelo-relacional]]
- [[sgbd-vantagens-otimizacao-e-integridade-dos-dados]]

---

## Revisão da transcrição

<details><summary>1 frase(s) descartadas como ruído de vídeo (inscrição, saudação, despedida)</summary>

- Bem-vindos aqui ao meu canal, meu nome é Rony Vico e nesse vídeo nós vamos aprender a como fazer Joins, juntar dados de tabelas Nós vamos ver na prática como criar esses Joins no nosso Select, dentro ali do nosso SQL Server E se você vendo esse vídeo aqui, saiba se pode ter caído aqui pela primeira vez vídeo de uma série de vídeos de SQL do nosso curso gratuito aqui do canal, ?

</details>
