---
titulo: "SELECT em SQL: Colunas, Apelidos e Condições com WHERE, AND, OR, IN, LIKE e BETWEEN"
tags: [sql, banco-de-dados, operadores, dml, sgbd, caso-pratico]
data: 2026-12-18
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 41
conceitos: [Comando SELECT, Apelidos de tabela e coluna com AS, Filtro de linhas com WHERE, Operadores lógicos AND, OR e NOT, Operador IN, Operador LIKE e wildcards, Intervalos com BETWEEN, Linguagem de alto nível]
---

# SELECT em SQL: Colunas, Apelidos e Condições com WHERE, AND, OR, IN, LIKE e BETWEEN

> [!resumo] Do que se trata
> A aula ensina a extrair dados de uma tabela com o SELECT, escolhendo todas as colunas ou só as desejadas, indentando o código e dando apelidos a tabelas e colunas. Em seguida, mostra como filtrar linhas com WHERE, usando os operadores <> e NOT, combinando condições com AND, OR e parênteses e comparando essa lógica com os filtros do Excel. Por fim, apresenta o IN para listas de valores, o LIKE com os wildcards %, _ e colchetes, os filtros numéricos com BETWEEN e exercícios práticos com endereços.

## Para lembrar

- **Depois de dar um apelido à tabela com AS, as colunas são chamadas no padrão tabela.coluna, como em att.id.**
- **O SQL permite repetir a mesma coluna com o mesmo nome no SELECT, mas isso gera erro depois, ao usar o resultado na programação, em uma view ou no Power BI.**
- **Com OR, basta que uma das condições seja verdadeira para a linha entrar no resultado: em 'United States AND Bothell OR Montreal', quem mora em Montreal aparece sem nenhuma exigência sobre o país.**
- **No LIKE, o % representa zero ou mais caracteres; sem ele no final, o padrão 'B[UAI]R' só aceita palavras que terminam exatamente no R.**
- **No LIKE, os colchetes definem quais caracteres são aceitos em uma posição: [UAI] aceita a letra U, A ou I.**

## O que esta nota responde

- Como filtrar linhas de uma tabela combinando AND, OR e parênteses no WHERE?
- Qual é a diferença entre %, _ e colchetes no LIKE?
- Quando devo dar apelido a uma tabela ou a uma coluna no SELECT?

## Conceitos

**Comando SELECT** · **Apelidos de tabela e coluna com AS** · **Filtro de linhas com WHERE** · **Operadores lógicos AND, OR e NOT** · **Operador IN** · **Operador LIKE e wildcards** · **Intervalos com BETWEEN** · **Linguagem de alto nível**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Introdução ao SELECT e às condições | ▪ |
| Leitura, indentação e apelido de tabela | ▪▪ |
| Escolha e apelidos de colunas | ▪▪ |
| Regras de apelido e início do WHERE | ▪▪ |
| WHERE com texto, <> e NOT | ▪▪ |
| Combinar condições com AND e OR | ▪▪ |
| OR, parênteses e lista de valores | ▪▪ |
| IN e LIKE com wildcards | ▪▪ |
| Colchetes e porcentagem no LIKE | ▪▪ |
| Outros wildcards, números e BETWEEN | ▪▪ |
| Exercícios com LIKE, YEAR e OR | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **SELECT** | Comando que extrai de uma tabela as linhas de que você precisa. |
| **Linguagem de alto nível** | Linguagem que é próxima da fala do ser humano. |
| **Asterisco (*)** | Representa todas as colunas da tabela. |
| **Alias** | Apelido (ou codename) dado a uma tabela com AS, que facilita a seleção das colunas. |
| **Alias de coluna** | Apelido que define o nome com que a coluna aparece no resultado. |
| **WHERE** | Cláusula que cria um filtro. A condição escrita nela é o próprio filtro. |
| **NOT** | Cláusula que serve para inverter o filtro. |
| **IN** | Forma de escrever uma cláusula para vários valores de uma vez; verifica se o valor da coluna está dentro de uma lista. |
| **Wildcards** | Caracteres especiais que usamos no texto do LIKE e que nos ajudam a montar o filtro. |
| **Porcentagem (%)** | Qualquer coisa: pode ter algo ou não ter nada (zero ou mais caracteres). |

## Pegadinhas

- Na fala dizemos "quero o 9 e também o 32", mas no SQL é OR, não AND: o AddressID não pode ser 9 e 32 ao mesmo tempo.
- AND com dois valores diferentes da mesma coluna (City = 'Bothell' AND City = 'Montreal') não traz nenhuma linha, porque a condição é impossível.
- Em "United States AND Bothell OR Montreal", a exigência de país vale só para Bothell; quem mora em Montreal entra seja qual for o país.
- _ é exatamente um caractere qualquer; % é zero ou mais caracteres.
- 'B[UAI]R%' aceita continuação depois do R; 'B[UAI]R' termina no R e, na aula, não trouxe nenhuma cidade.
- 'B%' busca o que começa com B; '%B%' busca o B em qualquer lugar do texto.

## Teste-se

<details><summary>Quais são as duas maneiras de trazer tudo o que não é United States?</summary>

Usar o operador de diferente (CountryRegion <> 'United States') ou inverter a condição com NOT (WHERE NOT CountryRegion = 'United States').

</details>

<details><summary>Por que City = 'Bothell' AND City = 'Montreal' não traz nenhuma linha?</summary>

Porque uma linha não pode ter dois valores de cidade ao mesmo tempo. Para aceitar uma cidade ou outra, usa-se OR.

</details>

<details><summary>Como escrever de forma mais curta AddressID = 9 OR AddressID = 32 OR AddressID = 453?</summary>

Com o IN: WHERE tbad.AddressID IN (9, 32, 453). Ele verifica se o valor da coluna está dentro da lista.

</details>

<details><summary>O que o padrão 'B[UAI]R%' busca?</summary>

Textos que começam com B, têm U, A ou I como segundo caractere e R como terceiro. Depois disso, pode haver ou não mais caracteres.

</details>

<details><summary>Qual condição com >= e <= equivale a AddressID BETWEEN 840 AND 870?</summary>

AddressID >= 840 AND AddressID <= 870. Os dois extremos entram no resultado.

</details>

<details><summary>Como filtrar os endereços de 2006 cujo AddressLine começa com 6?</summary>

WHERE tbad.AddressLine LIKE '6%' AND YEAR(tbad.ModifiedDate) = 2006. A função YEAR extrai o ano da data.

</details>

## Conteúdo

### O comando `SELECT`

O **`SELECT`** é o comando que extrai de uma tabela as linhas de que você precisa. Esta aula trata dele por completo, com várias dicas de uso, e dá atenção especial às condições, que são a parte mais importante.

O conteúdo faz parte de uma série de vídeos de SQL, um treinamento totalmente gratuito. O que se aprende aqui não fica preso a um produto: quem estuda SQL para Oracle, MySQL ou qualquer outro banco de dados consegue reproduzir os mesmos passos.

### Preparação: o banco de dados da série

As aulas anteriores da série mostram como preparar o banco de dados usado nos exemplos. Há dois caminhos:

- **Banco local:** importar o banco de dados na sua própria máquina.
- **Servidor online:** conectar-se ao servidor da série, opção útil se for mais fácil para você ou se o seu PC não [inaudível].

Quem ainda não viu essas aulas deve assisti-las antes de continuar.

### Por que as condições são tão importantes

O objetivo da aula é aprender a pegar linhas de uma tabela de acordo com uma **condição**. Nem sempre interessa trazer a tabela inteira: às vezes você quer apenas colunas específicas, às vezes apenas linhas específicas.

> [!atenção] Entender como criar uma condição é o mais importante
> A condição não serve só para o `SELECT`. Ela também é útil no `UPDATE` e em [inaudível], como já visto na aula passada. Por isso, vale reforçar esse aprendizado.

### SQL: uma linguagem próxima da fala humana

O funcionamento de uma consulta com `SELECT` já apareceu um pouco nas aulas anteriores, mas vale reforçar como é fácil escrever queries SQL em qualquer banco de dados. Essa facilidade vem do fato de o SQL ser uma linguagem de alto nível.

> [!definicao] Linguagem de alto nível
> Linguagem que é próxima da fala do ser humano.

Nesse aspecto, quase nada é tão próximo da nossa fala quanto o SQL. O COBOL talvez também seja bem próximo da linguagem humana. No SQL, porém, quando traduzimos o comando, percebemos que estamos de fato dizendo à máquina, quase como um ser humano falaria, o que queremos extrair.

Por exemplo, ao ler uma consulta traduzida para o português, ela começa assim: "selecionar a coluna..."

Lida em português, uma consulta SQL soa quase como uma frase: "selecionar a coluna tal da tabela tal e a coluna tal da tabela tal, usando a tabela tal". Em SQL, a mesma ideia aparece em inglês, porque a linguagem foi criada em inglês.

### Lendo uma consulta em SQL

No exemplo da aula, a consulta busca duas colunas da tabela de atualizações, que recebe o apelido `att`:

```sql
SELECT
    att.id,
    att.atualizacao
FROM atualizacoes AS att
```

A leitura é direta:

- `att.id`: a coluna `id` da tabela `att`;
- `att.atualizacao`: a coluna `atualizacao` da tabela `att`;
- `FROM atualizacoes AS att`: usando a tabela de atualizações, chamada de `att`.

Depois de dar o apelido à tabela, usamos o padrão `tabela.coluna`, ou seja, "a coluna tal da tabela tal". Também é possível colocar mais tabelas na consulta, o que será visto mais para frente. Por ora, o importante é perceber que o SQL é puramente falado.

### Por que indentar o código

A mesma consulta pode ser escrita toda em uma linha só:

```sql
SELECT att.id, att.atualizacao FROM atualizacoes AS att
```

As duas formas são iguais e as duas funcionam. O SQL não é como o Python, que exige tudo arrumado para funcionar.

A diferença está na legibilidade. A versão indentada é obviamente mais fácil de entender, porque está redigida de forma bonita, como se fosse um poema. Assim, ao reler a query cinco dias depois, você ainda entende o que está escrito.

> [!atenção] Crie o hábito de indentar
> Escreva sempre de forma indentada: dê um comando, dê um Tab, escreva o comando seguinte e assim por diante. O código fica fácil de ler depois.

### Os dois primeiros aprendizados

Antes de começar a escrever consultas, guarde duas ideias:

- **O SQL é muito falado e fácil de entender.** Nós redigimos o que queremos, basicamente em inglês. Há uma sintaxe a entender, mas não é nada complexo.
- **O código deve ser escrito de forma indentada**, para facilitar a leitura posterior.

### O primeiro `SELECT` no SSMS

Para praticar, abra uma nova consulta no SSMS e use a tabela `SalesLT.Address`.

Em vez de escrever todas as colunas da tabela, você pode usar o **asterisco** (`*`), que significa "todas as colunas". Já o traço (`--`) indica um **comentário**, útil para anotar o que o código faz:

```sql
SELECT
    * -- todas as colunas
FROM SalesLT.Address
```

Ou seja: selecione todas as colunas da tabela `SalesLT.Address`.

### Apelidos de tabela com `AS`

Uma boa prática é sempre dar um apelido à tabela, e é para isso que serve o `AS`.

> [!definicao] Alias
> Apelido (ou codename) dado a uma tabela com `AS`, que facilita a seleção das colunas.

Aqui, a tabela `SalesLT.Address` recebe o apelido `tbad`:

```sql
SELECT
    * -- todas as colunas
FROM SalesLT.Address AS tbad
```

O nome do apelido é livre: poderia ser `banana` ou `maçã`, não importa.

A vantagem aparece na hora de selecionar colunas. Ao digitar `tbad.`, o IntelliSense identifica que `tbad` é a `SalesLT.Address` e mostra apenas as colunas dessa tabela. Por isso, dê sempre um apelido: quando precisar selecionar uma coluna, basta digitar `tbad.` e escolher na lista do IntelliSense, sem precisar decorar nada de tabela nenhuma.

Com o apelido `tbad` definido para a tabela `SalesLT.Address`, basta digitar `tbad.` para ter acesso à lista de colunas, sem decorar nada.

### Trazendo todas as colunas com o asterisco

O **asterisco** (`*`) representa todas as colunas da tabela. Neste primeiro `SELECT`, a intenção é justamente trazer tudo, por isso ele é usado logo depois do apelido:

```sql
SELECT tbad.*
FROM SalesLT.Address AS tbad
```

Ao executar a consulta com `F5`, o resultado mostra quais colunas a tabela tem e todas as suas linhas: são 450 no total.

> [!atenção] Sempre dê um alias à tabela
> Crie o hábito de sempre dar um alias à tabela. Isso poupa tempo, porque basta digitar o apelido e o ponto para escolher a coluna.

### Escolhendo apenas as colunas desejadas

Em vez de trazer tudo, é possível informar exatamente quais colunas interessam. Imagine a montagem de um relatório que precisa só do ID do endereço, da cidade e do país/região. A linha com o asterisco é comentada, e as colunas entram uma a uma:

```sql
SELECT
    -- tbad.*
    tbad.AddressID,
    tbad.City,
    tbad.CountryRegion
FROM SalesLT.Address AS tbad
```

A vírgula indica que virá outra coluna em seguida.

Também não é preciso digitar o nome inteiro de cada coluna. O caminho mais prático é:

- digitar o apelido e o ponto (`tbad.`);
- começar a escrever o nome da coluna, como `co` para `CountryRegion`;
- selecionar a coluna na lista e apertar `Tab`.

Além de mais rápido, esse método é mais seguro, porque digitar tudo à mão abre espaço para errar o nome da coluna.

### Dando apelido às colunas

O mesmo `AS` usado para apelidar a tabela pode ser utilizado nas colunas. O **alias de coluna** é um apelido que define o nome com que ela aparece no resultado.

Isso é útil porque os nomes originais nem sempre ficam bons em um relatório. `AddressID` e `CountryRegion`, com tudo junto, ficam feios quando a ideia é exportar o resultado para o Excel e enviá-lo a alguém. Com o alias, dá para escolher um nome melhor e até traduzi-lo para o português: `AddressID` passa a ser `ID do endereço`.

#### Com `AS`: a forma recomendada

Escreve-se `AS` depois da coluna e, em seguida, o apelido entre chaves (`[ ]`). As chaves permitem usar espaço no nome, e não há nenhum problema em colocá-las sempre:

```sql
SELECT
    tbad.AddressID AS [ID do endereço],
    tbad.City,
    tbad.CountryRegion
FROM SalesLT.Address AS tbad
```

Ao executar, a primeira coluna já aparece no resultado como `ID do endereço`.

#### Com o sinal de igual

Outra maneira é colocar o apelido na frente da coluna, seguido de `=`:

```sql
SELECT
    tbad.AddressID AS [ID do endereço],
    Cidade = tbad.City,
    tbad.CountryRegion
FROM SalesLT.Address AS tbad
```

Também funciona: a coluna sai no resultado como `Cidade`.

#### Sem o `AS`

Há ainda quem escreva o apelido logo depois da coluna, sem o `AS`. O comando entende da mesma forma, e a coluna sai com o nome escolhido:

```sql
SELECT
    tbad.AddressID AS [ID do endereço],
    tbad.City Cidade,
    tbad.CountryRegion [Country Region]
FROM SalesLT.Address AS tbad
```

#### Comparando as três formas

| Forma | Exemplo | Observação |
|---|---|---|
| Com `AS` | `tbad.City AS Cidade` | Boa prática; é a que mais aparece nos `SELECT`s |
| Com `=` | `Cidade = tbad.City` | Funciona, com o apelido na frente da coluna |
| Sem `AS` | `tbad.City Cidade` | Funciona, e há pessoas que escrevem assim |

Como a boa prática é usar o `AS`, vale se acostumar a escrever a consulta desta maneira:

```sql
SELECT
    tbad.AddressID AS [ID do endereço],
    tbad.City AS Cidade,
    tbad.CountryRegion AS [Country Region]
FROM SalesLT.Address AS tbad
```

No resultado, `Country Region` aparece com espaço, o que deixa o nome da coluna mais legível.

O apelido da coluna funciona mesmo sem o `AS`, mas o recomendado é **sempre escrevê-lo**. O `AS` deixa claro que aquele nome é um apelido para a tabela ou para a coluna.

Sem ele, e sem os colchetes, você pode dar a uma coluna ou tabela, sem querer, um nome que é **palavra reservada** ou que chama uma função do SQL. Nesse caso, a consulta pode dar erro ou fazer algo diferente do esperado.

> [!atenção] "Mas funciona sem o `AS`!"
> Funciona, mas em algum momento você vai acabar cometendo um erro por causa disso. Por isso, coloque sempre o `AS`: `AS` Country Region, `AS` Cidade, e assim por diante.

### Quando dar apelido: tabela × coluna

A regra adotada na aula é diferente para cada caso:

| Onde | Dar apelido? | Motivo |
|---|---|---|
| Tabela | Sempre | É a nossa regra |
| Coluna | Só se quiser | Serve para melhorar o nome da coluna no resultado |

Na maioria das vezes, você não vai dar apelido nenhum às colunas. Mas, se quiser nomes diferentes no resultado, pode usar.

### Repetir colunas na consulta

O SQL permite trazer a mesma coluna mais de uma vez no mesmo `SELECT`. É possível, por exemplo, pedir a cidade de novo, de preferência com outro nome. Ao rodar a consulta, a cidade aparece duas vezes no resultado.

O SQL também deixa chamar a mesma coluna duas vezes **com o mesmo nome**. Na consulta simples, isso não causa problema: a coluna apenas se repete.

> [!atenção] Não deixe duas colunas com o mesmo nome
> O erro aparece depois, quando esse resultado for usado na programação, em uma view ou no Power BI, porque haverá duas colunas com o mesmo nome. Apesar de o SQL permitir, dê sempre nomes diferentes.

Até aqui, já vimos como fazer um `SELECT` básico, trazer colunas, dar nomes a elas e seguir as boas práticas, com o código indentado.

### Filtrar linhas com `WHERE`

O próximo ponto-chave é criar **condições** na consulta. Elas servem para trazer somente as linhas que interessam, já que uma tabela pode ter milhões delas.

Imagine que você queira apenas quem mora nos Estados Unidos, ou seja, as linhas em que o `CountryRegion` é `United States`. Para isso, entra uma nova cláusula, que já apareceu em outras aulas e agora será entendida de fato: o **`WHERE`**, que significa "onde".

Para praticar melhor as condições, a consulta volta a usar o asterisco, que traz todas as colunas. A leitura fica assim:

- selecione todas as colunas da `TBAD`;
- usando a tabela `Address` como `TBAD`;
- onde o `CountryRegion` da `TBAD` é igual a `United States`.

```sql
SELECT
    TBAD.*
FROM Address AS TBAD
WHERE TBAD.CountryRegion = 'United States'
```

O apelido `TBAD` foi escrito todo em maiúsculas para o código ficar mais organizado. Na condição, ele vem antes do nome da coluna, separado por um ponto.

Já o valor `United States` fica entre aspas porque é um **texto**. Os tipos de dados serão vistos com mais detalhe adiante, pois não são necessários neste momento.

O valor comparado com `CountryRegion` na condição do `WHERE` é um texto e, como no Excel, texto vai entre aspas. No SQL, usam-se **aspas simples**: `'United States'`.

### Filtrando com `WHERE`

Com isso, a primeira condição fica completa. Ela pede todas as colunas da tabela `SalesLT.Address`, apelidada de `TBAD`, mas só das linhas em que a coluna `CountryRegion` dessa tabela é igual a `United States`:

```sql
SELECT *
FROM SalesLT.Address AS TBAD
WHERE TBAD.CountryRegion = 'United States'
```

O resultado são 295 linhas, e todas têm `CountryRegion` igual a `United States`.

> [!definicao] WHERE
> Cláusula que cria um filtro. A condição escrita nela é o próprio filtro: aqui, ficam apenas as linhas em que `CountryRegion` é igual a `United States`.

### Trazendo o oposto: tudo o que não é `United States`

E se a ideia for o inverso, ou seja, pegar todas as outras linhas, as que não são `United States`? Há duas maneiras de fazer isso: usar o operador de diferente ou inverter a condição com `NOT`.

#### Primeira maneira: o operador `<>`

O **diferente** é escrito com o sinal de menor que seguido do sinal de maior que: `<>`.

> [!exemplo] Por que "menor que, maior que" significa diferente
> Matematicamente, a leitura é "menor que ou maior que", ou seja, não é igual.
> Pense na pergunta: qual número não é 1? É um número maior que 1 ou menor que 1.
> Se algo é menor ou maior, então é diferente. Por isso, lemos `<>` como "diferente de".

Para pegar todas as linhas em que `CountryRegion` é diferente de `United States`, basta trocar o operador:

```sql
SELECT *
FROM SalesLT.Address AS TBAD
WHERE TBAD.CountryRegion <> 'United States'
```

Agora a consulta traz as linhas do Canadá e também as de `United Kingdom`, que são os outros países existentes na tabela.

#### Segunda maneira: inverter a condição com `NOT`

A outra maneira parte da condição original, com o sinal de igual, e a inverte. A cláusula **`NOT`** serve para inverter o filtro, e com ela também é possível montar uma condição mais complexa e pedir o contrário dela inteira:

```sql
SELECT *
FROM SalesLT.Address AS TBAD
WHERE NOT TBAD.CountryRegion = 'United States'
```

A leitura é: traga as linhas em que *não* é verdade que a região é igual a `United States`.

> [!exemplo] O mesmo filtro no Excel
> Imagine o resultado da consulta copiado, com os cabeçalhos, para uma planilha do Excel, com um filtro aplicado às colunas.
> Filtrar somente `United States` é o mesmo que a consulta com `WHERE TBAD.CountryRegion = 'United States'` faz.
> Já o `NOT` equivale a abrir esse filtro e invertê-lo: desmarcar `United States` e marcar os outros.
> Ao confirmar, aparecem todas as linhas de Canadá e `United Kingdom`.

Ao rodar a consulta com a condição invertida pelo `NOT`, o resultado traz todo mundo que é do Canadá e do United Kingdom.

O **`NOT`** diz ao SQL: "eu não quero que isso seja verdade". Por isso, ele é importante quando se quer pegar o oposto de uma condição: você indica o que não quer ver e recebe todo o resto.

### Combinando condições no `WHERE` com `AND`

Até aqui, a condição era bem básica. O próximo passo é colocar mais cláusulas no `WHERE`.

Imagine que a busca seja por todo mundo que é dos Estados Unidos **e** mora na cidade de Bothell. A consulta é escrita praticamente como se fala: o país é igual a `United States` e a cidade é igual a `Bothell`.

```sql
WHERE tbad.CountryRegion = 'United States'
  AND tbad.City = 'Bothell'
```

O resultado traz quem mora nesse país e também mora nessa cidade. São quatro linhas, as únicas para as quais a condição é verdadeira.

> [!exemplo] O mesmo filtro no Excel
> Tudo o que estamos fazendo aqui é filtro. No Excel, seria o mesmo que filtrar o país por `United States` e, em seguida, a cidade por `Bothell`.
> Aparecem as mesmas quatro linhas. A diferença é que, no SQL, isso foi feito por meio da condição de uma query, ou seja, de uma consulta.

### Quando o `AND` não traz nenhuma linha

Agora vamos melhorar a busca. Além de quem mora nos Estados Unidos, na cidade de Bothell, queremos pegar também quem mora em uma cidade do Canadá: Montreal.

Para ver o que acontece, a primeira tentativa é acrescentar outro `AND`:

```sql
WHERE tbad.CountryRegion = 'United States'
  AND tbad.City = 'Bothell'
  AND tbad.City = 'Montreal'
```

Essa consulta não traz nenhuma linha. Para entender o motivo, basta ler a condição como ela foi escrita. A linha precisa atender a tudo isto ao mesmo tempo:

- ter o país igual a `United States`;
- ter a cidade igual a `Bothell`;
- ter também a cidade igual a `Montreal`.

Não é possível alguém morar em Montreal e em Bothell ao mesmo tempo. Uma linha não tem como ter dois valores de cidade: ou ela é de Bothell, ou é de Montreal.

> [!atenção] O SQL faz exatamente o que você fala
> A consulta não trouxe linhas porque a condição pedida é impossível. O erro está em usar `AND` para exigir dois valores diferentes da mesma coluna na mesma linha.

### Aceitando alternativas com `OR`

Para corrigir, é preciso voltar à busca original. O que queremos não é alguém que more nos Estados Unidos, em Bothell e em Montreal. Queremos que a pessoa more nos Estados Unidos, em Bothell, **ou** que more em Montreal.

Por isso, o último `AND` dá lugar ao **`OR`**:

```sql
WHERE tbad.CountryRegion = 'United States'
  AND tbad.City = 'Bothell'
  OR tbad.City = 'Montreal'
```

Agora sim, a condição a ser executada corresponde à busca que queríamos fazer.

Quando a consulta roda, ela traz todo mundo que mora em United States e na cidade de Bothell, ou que mora em Montreal, independentemente de qual seja o `country region` da pessoa neste segundo caso.

Isso acontece porque são **condições separadas**. Basta que uma delas seja verdadeira para a linha entrar no resultado:

- ou a pessoa é de United States **e** de Bothell;
- ou a pessoa mora em Montreal, sem nenhuma exigência sobre o país.

```mermaid
flowchart LR
    A["Todas as pessoas"] --> B["United States E Bothell"]
    A --> C["Montreal"]
    B --> D["OU: junta os dois resultados"]
    C --> D
```

### Comparando com os filtros do Excel

> [!exemplo] O mesmo filtro feito no Excel
> Primeiro, filtramos todo mundo que é de United States e da cidade de Bothell. Se, com esse filtro ativo, procurarmos Montreal na lista de cidades, ela nem aparece: como os dois filtros já foram feitos, o Excel não deixa buscar uma cidade que não é de United States.
>
> Para reproduzir o que o SQL faz, seria preciso trabalhar em duas etapas:
> - copiar o resultado do primeiro filtro para uma nova planilha;
> - limpar tudo e fazer o próximo filtro, agora só com a cidade de Montreal;
> - pegar esse segundo resultado e colocá-lo junto com o primeiro.

É exatamente isso que a consulta expressa: faço um filtro **ou** outro filtro. A pessoa mora em United States e também na cidade de Bothell, ou mora na cidade de Montreal.

### A importância dos parênteses

Os parênteses deixam claro o que acontece primeiro e o que acontece depois: um grupo de condições é avaliado e, em seguida, o outro.

> [!atenção] Coloque sempre os parênteses
> Ao combinar `AND` e `OR`, use sempre parênteses, porque a ordem de precedência define qual condição será feita primeiro.

Ficar bom nisso depende de prática. O exemplo ajuda a entender como se cria esse tipo de consulta, mas sozinho não é suficiente: na próxima vez que você for criar uma, vai testando, errando e aprendendo. É a prática que traz a perfeição na criação de consultas com `AND` e `OR`.

### Filtrando por uma lista de valores

Além dessas combinações, há outros tipos de cláusulas que podem ser criadas no `WHERE`. Uma delas é o filtro por uma **lista de valores**; depois dela, vem o `LIKE`.

A lista de valores serve para quando queremos pegar vários valores de uma vez. Vamos supor que a busca seja por quem tem o `addressid` igual a 9, e também por quem tem o `addressid` igual a 32, e também por quem tem o igual a 453. Ou seja, a mesma busca se repete várias vezes, mudando apenas o valor.

> [!atenção] Aqui não é `AND`, é `OR`
> Na fala, dizemos "quero o 9 **e** também o 32", o que leva ao erro de ligar as condições com `AND`. Só que não tem como o `addressid` ser 9 e 32 ao mesmo tempo. O correto é usar `OR`.

A condição correta pega todo mundo da `tbad` que tem o `addressid` igual a 9, ou igual a 32, ou igual a 453:

```sql
WHERE tbad.addressid = 9
   OR tbad.addressid = 32
   OR tbad.addressid = 453
```

Para trazer todos os registros da `tbad` em que o `AddressID` é igual a 9, 32 ou 453, a condição é escrita com vários `OR`. O problema é que essa lista de valores pode aumentar. Por isso, existe outra forma de escrever o mesmo filtro.

### O operador `IN`: filtrar por uma lista de valores

O **`IN`** é uma forma de escrever uma cláusula para vários valores de uma vez. Ele verifica se o valor da coluna está dentro de uma lista:

```sql
WHERE tbad.AddressID IN (9, 32, 453)
```

A leitura é direta: o `AddressID` está dentro desta lista de valores, ou seja, ou é 9, ou é 32, ou é 453. Ao rodar, a consulta funciona como a versão escrita com `OR`.

Para ampliar o filtro, basta colocar mais valores na lista, mesmo que sejam aleatórios, como o 11:

```sql
WHERE tbad.AddressID IN (9, 32, 453, 11)
```

O resultado traz os registros cujo `AddressID` está dentro (*in*) dessa lista.

### O operador `LIKE`: filtrar textos por padrão

O `LIKE` é o recurso mais legal para trabalhar com texto. Ele serve para filtros como "quero todos os registros em que a cidade começa com a letra B".

Antes de montar esse filtro, vale rodar a consulta sem o `WHERE`, para trazer todos os registros de volta. Para executar só uma parte do código, selecione o trecho que quer rodar e aperte `F5`.

> [!definicao] Wildcards
> Caracteres especiais que usamos no texto do `LIKE` e que nos ajudam a montar o filtro.

A tabela de wildcards usada na aula foi tirada do W3Schools. Esse tipo de referência é fácil de achar: basta pesquisar no Google, e costuma aparecer logo no primeiro link.

Quem já viu Regex, que tem um curso próprio no canal, também já conhece a ideia de wildcard. Lá existe o ponto asterisco (`.*`), e assim por diante. Já no SQL, temos a porcentagem (`%`).

#### A porcentagem (`%`): qualquer coisa ou nada

Para pegar as cidades que começam com a letra B, escrevemos o `B` seguido da porcentagem:

```sql
WHERE tbad.City LIKE 'B%'
```

O padrão diz que a cidade começa com a letra B e depois tem qualquer coisa. Ao rodar, a consulta traz todos os registros cuja cidade começa com B.

#### O underline (`_`): um caractere qualquer

Às vezes, queremos algo mais complexo. Para isso, podemos colocar também o underline, que representa um caractere qualquer naquela posição:

```sql
WHERE tbad.City LIKE 'B_%'
```

Aqui, a cidade começa com a letra B, depois vem um caractere qualquer e depois vem qualquer coisa, podendo ser zero ou mais caracteres.

| Wildcard | O que representa |
|---|---|
| `%` | Qualquer coisa: pode ter algo ou não ter nada |
| `_` | Um caractere qualquer |

#### Combinando os dois wildcards

Também podemos fixar outra letra depois do underline, como o R:

```sql
WHERE tbad.City LIKE 'B_R%'
```

Esse padrão busca, na coluna de cidade, todos os nomes que seguem esta sequência:

- a letra B;
- um caractere qualquer, seja a letra A, B ou X, não importa;
- a letra R;
- depois do R, qualquer coisa ou nada.

> [!exemplo] Cidades encontradas com `B_R%`
> - **Burnaby**: B, um caractere (`u`) e depois a letra R.
> - **Barrie**: B, um caractere (`a`) e depois a letra R.
> - **Berkshire**: B, um caractere qualquer (`e`) e depois a letra R.

O padrão com `LIKE` também traz o Berkshire porque ele tem a letra B, um caractere qualquer e depois a letra R. O `LIKE` serve justamente para isso: dizer que a palavra **se parece com** (*is like that*) determinado formato. Nesse caso, ela começa com B, tem um caractere qualquer, depois a letra R e, por fim, pode ou não ter mais caracteres.

### Caracteres específicos com colchetes

É possível ir mais fundo e dizer exatamente **quais caracteres** são aceitos em uma posição. Para isso, em vez do underline (`_`), que aceita qualquer caractere, usam-se os colchetes (*brackets*) com as letras permitidas.

Suponha que o Berkshire não deva aparecer no resultado. Ou seja, a letra E não interessa como segundo caractere, apenas U, A ou I. O padrão fica assim:

```sql
LIKE 'B[UAI]R%'
```

Cada parte do padrão tem um papel:

| Posição | Parte do padrão | O que significa |
|---|---|---|
| Primeiro caractere | `B` | Começa com a letra B |
| Segundo caractere | `[UAI]` | É a letra U, a letra A ou a letra I |
| Terceiro caractere | `R` | É a letra R |
| Restante | `%` | Pode ter ou não mais alguma coisa depois |

Ao rodar a consulta, o Berkshire some do resultado, porque seu segundo caractere é E, letra que não está entre as permitidas.

### O que acontece sem o `%`

Sem a porcentagem no final, o padrão muda de sentido:

```sql
LIKE 'B[UAI]R'
```

Agora ele diz que a palavra tem B como primeiro caractere, U, A ou I como segundo, R como terceiro, e **termina ali**. Nenhuma cidade é assim, por isso a consulta não traz nenhum resultado.

Todas as cidades encontradas antes têm a letra B, um desses caracteres, a letra R e depois alguma continuação. É por isso que o `%` é necessário: ele representa **zero ou mais caracteres** dali em diante.

### O wildcard mais usado: `%`

Existem outros **wildcards** além desses, e você pode ir aprendendo aos poucos. O que você mais vai utilizar, porém, é o da porcentagem, principalmente para buscar tudo o que contém determinado texto.

> [!exemplo] Cidades com a letra B em qualquer lugar
> Para pegar toda cidade que tem a letra B, coloca-se a porcentagem dos dois lados: `LIKE '%B%'`.
> Não importa se o B está no começo, no meio ou no fim do nome: o padrão diz que a letra aparece em qualquer lugar do texto.

Já quando a necessidade for mais específica, como começar com uma letra e ter outra determinada letra, você já sabe que também é possível montar esse padrão.

### Não é preciso decorar

Há quem decore todos os wildcards, mas isso não é necessário. O importante é entender que eles existem e como são utilizados. Quando precisar de um:

- pesquise no Google por "Wildcards SQL";
- dê uma olhada em como ele funciona com o `LIKE`;
- aplique na sua consulta.

Como o conceito já foi visto no curso, basta relembrar ou aprender rapidamente o caso específico.

### O oposto do que está nos colchetes

Um exemplo de outro wildcard é o que representa o **oposto** do que está nos colchetes. Os colchetes em si já foram usados no exemplo das cidades com U, A ou I.

O wildcard que representa o oposto do bracket faz exatamente isso: **inverte a condição**. Se o bracket busca o que está dentro dele, o oposto busca o que *não* é o que está ali. Quem já entendeu como usar o bracket já sabe usar o seu oposto.

Há também o wildcard de **range**, que representa um intervalo.

Uma pesquisa no Google pode mostrar outros tipos de wildcard, e isso não é problema: você já entendeu como se usa e para que serve. A ideia de todos os cursos e aulas do canal é justamente mostrar que o recurso existe e explicar como usá-lo. Com essa base, você consegue depois fazer as coisas sozinho.

### `WHERE` com valores numéricos

Até aqui, a cláusula `WHERE` foi usada com texto, e nesse caminho também apareceram um pouco de `AND` e `OR` e a cláusula `NOT`. Para finalizar o assunto, falta aplicá-la a **valores numéricos**, como o postal code ou o ID.

O objetivo é pegar todos os registros cujo address ID esteja dentro de uma faixa: maior ou igual a um valor e menor ou igual a outro. O enunciado inicial fala em 870 e 896, mas a consulta da aula é feita com 840 e 870.

A condição é montada em duas partes, unidas por `AND`:

```sql
WHERE tbad.AddressID >= 840
  AND tbad.AddressID <= 870
```

O resultado traz todo mundo que é maior ou igual a 840 e, ao mesmo tempo, menor ou igual a 870. O operador é o `AND` porque as duas condições precisam ser atendidas juntas.

Na primeira execução, é preciso atenção a cláusulas anteriores que tenham ficado na consulta, pois elas também interferem no resultado.

A escolha do operador depende da sua condição:

| O que você quer pegar | Operador |
|---|---|
| Algo maior | `>` |
| Algo menor | `<` |
| Algo igual | `=` |
| Algo maior ou igual | `>=` |
| Algo menor ou igual | `<=` |

### `BETWEEN`: o intervalo mais fácil de ler

O mesmo filtro pode ser escrito de outro jeito, melhor para ler e para falar: com o **`BETWEEN`**, que significa "está entre".

```sql
WHERE tbad.AddressID BETWEEN 840 AND 870
```

Essa consulta traz o mesmo resultado da anterior. A diferença está só na leitura, pois ela fica mais próxima da linguagem falada: "o address ID está entre 840 e 870".

> [!atenção] O `BETWEEN` inclui os dois extremos
> Ele equivale a "maior ou igual" e "menor ou igual". Portanto, o 840 e o 870 entram no resultado.

> [!exemplo] Bolinha cheia e bolinha vazia
> É a mesma ideia da matemática. Na bolinha cheia, aquela que a gente preenche, o valor entra no intervalo. Na bolinha vazia, o valor não entra.
> O `BETWEEN` é bolinha cheia dos dois lados.

Para números, é basicamente isso, sem muita frescura: ou o valor é igual, ou é maior, ou é menor. Por isso, eles são mais tranquilos de filtrar.

### Colocando em prática

O próximo passo é aplicar esses aprendizados criando cláusulas SQL.

O melhor dos mundos é tentar resolver cada exercício por conta própria, pensando antes de ver o resultado. Muita gente não vai fazer isso, mas vale a pena tentar: quem faz já passa a dominar SQL mais do que a maioria das pessoas, porque é só aprender.

Tente resolver cada exercício antes de ver o resultado. Quem faz isso já domina SQL mais do que a maioria das pessoas, porque basta aprender a usar o `WHERE` com o `SELECT` para se tornar alguém que entende de SQL.

### Exercício: endereços de 2006 que começam com o caractere 6

O enunciado pede todos os registros de `Address` de 2006 cujo `AddressLine` começa com o caractere 6. São duas condições, e a única novidade é como pegar o ano de 2006 a partir de uma data.

#### Primeira condição: começar com o caractere 6

Esta parte já é conhecida. Basta usar o `LIKE` com o `%` depois do 6, ou seja, o texto começa com 6:

```sql
WHERE tbad.AddressLine LIKE '6%'
```

O resultado ainda não atende ao pedido: aparecem também registros de 2005 e de 2007, e o exercício quer só os de 2006.

#### Segunda condição: o ano igual a 2006

Para filtrar pelo ano, é preciso uma função que o extraia da data. Ela já apareceu de passagem em uma das aulas anteriores, mas a situação serve para mostrar o que fazer quando você não sabe ou não lembra de um comando: pesquisar.

Uma opção é o Google. Outra é o Bing, disponível no Edge, que tem uma espécie de ChatGPT embutido e aceita perguntas diretas, como:

> Como pegar o ano de uma data no SQL Server?

Depois de alguns instantes, ele responde com um exemplo que usa a função `YEAR`, que devolve o ano de uma data.

Agora é só adaptar o exemplo: no lugar da data usada nele, entra a coluna `tbad.ModifiedDate`, e a nova condição se liga à primeira com `AND`:

```sql
WHERE tbad.AddressLine LIKE '6%'
AND YEAR(tbad.ModifiedDate) = 2006
```

O resultado traz apenas os endereços que começam com 6 e têm o ano igual a 2006.

> [!exemplo] O que fazer quando você não souber uma função
> Esta é a época mais fácil da programação que já existiu: quando o professor começou a programar, não havia ferramentas assim.
> Quando não souber algo, pesquise. Mesmo sem o ChatGPT ou o Bing, uma busca no Google leva facilmente à função de que você precisa.

### Próximo exercício: `AddressID` maior que 1000 ou `PostalCode` igual a 98011

O exercício seguinte pede todos os registros de `Address` que atendam a pelo menos uma destas condições:

- o `AddressID` é maior que 1000; ou
- o `PostalCode` é igual a 98011.

## Relacionado

- [[comandos-sql-na-pratica-insert-delete-update-e-select-com-where]]
- [[sgbd-abordagens-e-caracteristicas-essenciais]]
- [[sql-database-specialist-comandos-essenciais-para-gerenciamento-de-bancos-de-dado]]
- [[jornada-da-formacao-sql-database-specialist]]

---

## Revisão da transcrição

<details><summary>3 frase(s) descartadas como ruído de vídeo (inscrição, saudação, despedida)</summary>

- Muito bem-vindos aqui ao meu canal, meu nome é Rondavico e nesse vídeo nós vamos entender como utilizar o Select.
- Me siga no Instagram, arroba ronavico, o link aqui na descrição.
- muito sem custo nenhum de outros assuntos a gente tenta trazer o máximo possível mas obviamente que a gente tem que ganhar dinheiro também então dá essa força aí pelo menos não podendo ajudar financeiramente deixa o like compartilha e aí isso vai trazer um retorno para a gente ao longo prazo então muito obrigado a você que acompanhando aqui vamos lá vamos direto ao ponto chega de enrolação vamos voltar aqui para o treinamento, vamos aprender Select, pra gente dar Select aqui, nós vamos usar a nossa base que a gente importou numa aula, ?

</details>
