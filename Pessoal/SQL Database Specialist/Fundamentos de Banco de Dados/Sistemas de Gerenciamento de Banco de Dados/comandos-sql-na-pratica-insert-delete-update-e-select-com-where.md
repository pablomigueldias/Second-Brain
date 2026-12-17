---
titulo: "Comandos SQL na Prática: INSERT, DELETE, UPDATE e SELECT com WHERE"
tags: [sql, dml, banco-de-dados, sgbd, fundamentos, operadores]
data: 2026-12-17
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 32
conceitos: [INSERT INTO, VALUES, Coluna IDENTITY, INSERT a partir de SELECT, DELETE, UPDATE, WHERE com AND, OR e parênteses, Alias]
---

# Comandos SQL na Prática: INSERT, DELETE, UPDATE e SELECT com WHERE

> [!resumo] Do que se trata
> A aula apresenta o SQL como uma conversa com o editor e ensina a inserir dados com INSERT INTO, usando VALUES ou um SELECT, incluindo a ordem das colunas e o erro da coluna IDENTITY. Em seguida mostra como apagar linhas com DELETE e atualizar com UPDATE, sempre testando o WHERE em um SELECT antes para não afetar a tabela inteira. Por fim, explora o SELECT com alias e filtros que combinam condições com AND, OR e parênteses.

## Para lembrar

- **No INSERT INTO, a ordem das colunas é livre: o que importa é colocar os valores na mesma ordem em que as colunas foram listadas no comando.**
- **Coluna IDENTITY é preenchida automaticamente pelo SQL Server, que recusa o INSERT quando se tenta informar um valor explícito para ela.**
- **O resultado de um SELECT pode alimentar um INSERT: basta indicar a tabela e a coluna de destino e colocar o SELECT logo abaixo, no lugar do VALUES.**
- **DELETE executado sem WHERE apaga a tabela inteira; por isso o WHERE deve ficar na mesma linha do comando, nunca separado na linha de baixo.**
- **Macete de segurança: escreva primeiro o WHERE, teste a condição em um SELECT, confira as linhas e só depois troque por DELETE ou UPDATE.**

## O que esta nota responde

- Como inserir várias linhas em uma tabela com INSERT INTO, e por que dá erro quando informo o ID?
- Como usar DELETE e UPDATE sem correr o risco de alterar ou apagar a tabela inteira?
- Como combinar condições com AND, OR e parênteses no WHERE de um SELECT?

## Conceitos

**INSERT INTO** · **VALUES** · **Coluna IDENTITY** · **INSERT a partir de SELECT** · **DELETE** · **UPDATE** · **WHERE com AND, OR e parênteses** · **Alias**

## Mapa da aula

| ⏱ | Assunto | Prova |
|---|---|---|
| `00:00` | INSERT INTO, comentários e coluna IDENTITY | ▪▪ |
| `07:20` | Nulos e VALUES como linhas | ▪▪ |
| `11:20` | INSERT com SELECT, DELETE e WHERE | ▪▪ |
| `18:40` | WHERE seguro e comando UPDATE | ▪▪ |
| `26:20` | SELECT com alias, AND e OR | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **T-SQL (Transact-SQL)** | A linguagem usada no SQL Server. |
| **INSERT INTO** | Serve para inserir dados em uma tabela; traduzido, significa "inserir na tabela tal". |
| **Comentário** | Linha com traços (--) na frente. O SQL a ignora, como se não houvesse nada ali: ela serve só para o humano ler. |
| **Coluna IDENTITY** | Coluna automática, que vai inserindo sozinha um ID a mais a cada novo registro. O incremento é personalizável: pode ser de 1, de 10, de 100. |
| **Nulo** | O que recebem as colunas não informadas no INSERT, ou seja, ficam em branco, vazias. |
| **VALUES** | Parte do comando que cria linhas. Cada conjunto de valores entre parênteses corresponde a uma linha, e cada valor dentro dele corresponde a uma coluna. |
| **DELETE** | Comando que apaga linhas de uma tabela. |
| **WHERE** | Cláusula que define a condição: quais linhas o comando deve considerar. |
| **UPDATE** | Comando que atualiza dados, alterando linhas que já existem. |
| **Alias** | O apelido da tabela. |

## Pegadinhas

- No INSERT, a ordem dos valores segue a lista de colunas escrita no comando, não a ordem em que as colunas aparecem na tabela.
- Coluna IDENTITY não se informa no INSERT: o SQL preenche o ID sozinho e recusa valores explícitos.
- Coluna não obrigatória deixada fora do INSERT fica nula; já o ID, também deixado de fora, é preenchido automaticamente.
- SELECT sem WHERE só traz todas as linhas; UPDATE sem WHERE atualiza todas e DELETE sem WHERE apaga todas.
- Com o mesmo WHERE, o SELECT apenas mostra as linhas; o DELETE apaga exatamente essas linhas.
- Com o WHERE na linha de baixo, executar só a linha do DELETE apaga a tabela inteira.

## Teste-se

<details><summary>Quais três perguntas o INSERT INTO responde, em sequência?</summary>

Em qual tabela quero inserir (INSERT INTO), em quais colunas (lista de colunas) e quais valores (VALUES).

</details>

<details><summary>Por que o INSERT com os IDs 4 e 5 deu erro, e como foi corrigido?</summary>

Porque o ID é uma coluna IDENTITY, que não aceita valores explícitos. A correção foi tirar o ID da lista de colunas e os valores 4 e 5.

</details>

<details><summary>Qual é o procedimento seguro antes de um DELETE ou UPDATE?</summary>

Testar a condição em um SELECT e conferir se as linhas são as certas. Só depois levar o mesmo WHERE para o DELETE ou o UPDATE.

</details>

<details><summary>Quais são as três partes do UPDATE?</summary>

O UPDATE com a tabela, o SET com a coluna e o novo valor, e o WHERE com a condição.

</details>

<details><summary>Como alterar várias colunas no mesmo UPDATE e juntar texto ao valor atual?</summary>

As colunas são separadas por vírgula no SET. Para juntar textos, usa-se o sinal de mais, como em nome = nome + ' é bom'.

</details>

<details><summary>Para que servem os parênteses na consulta de Toronto, Round Rock e Richmond?</summary>

Eles juntam a cidade de Toronto e o ano em uma única cláusula, que pode dar verdadeiro ou falso. As outras duas cidades ficam fora dela, como alternativas independentes.

</details>

## Conteúdo

`⏱ 00:00`

### SQL como uma conversa

Esta aula faz parte de uma série gratuita de vídeos de SQL Server. Os conceitos de DQL e DML foram vistos na aula anterior, e a playlist do canal permite acompanhar tudo desde o início.

Escrever SQL é como ter uma conversa com o editor: você diz o que quer, e ele executa. No `SELECT`, por exemplo, a frase é "quero selecionar a coluna tal da tabela tal".

A linguagem usada no SQL Server se chama **T-SQL** (Transact-SQL). Entre o SQL Server, o Oracle e os outros bancos, a sintaxe muda pouco: é cerca de 95% igual, com uma ou outra diferença.

Por isso, o mais importante é dominar a estrutura e entender que você está apenas dando comandos. Com isso, você consegue fazer o que quiser com as tabelas: inserir, atualizar e assim por diante.

### O que é o `INSERT INTO`

O **`INSERT INTO`** serve para inserir dados em uma tabela. Ele já apareceu rapidamente em outra aula do canal, para inserir o seu nome na tabela de alunos. Assim como o `SELECT`, ele pode ser lido como uma frase: traduzido para o português, significa "inserir na tabela tal".

### Comentários no código

Essa tradução pode ficar anotada no próprio código, como comentário:

```sql
-- inserir na tabela
```

> [!definicao] Comentário
> Linha com traços (`--`) na frente. O SQL a ignora, como se não houvesse nada ali: ela serve só para o humano ler. Se for executada, não faz nada.

### A estrutura do `INSERT INTO`

O exemplo da aula usa a tabela `dbo.tbalunos`, que já existe no banco de dados do curso. Para praticar, há duas opções equivalentes:

- conectar-se ao servidor online, apresentado na primeira aula da playlist;
- baixar o servidor e usá-lo na sua máquina.

O comando responde a três perguntas, nesta sequência:

| Parte | Pergunta que responde | No exemplo |
|---|---|---|
| `INSERT INTO` | Em qual tabela quero inserir? | `dbo.tbalunos` |
| Lista de colunas | Em quais colunas? | ID, nome e sua rede social |
| `VALUES` | Quais valores? | Os dados, na mesma ordem das colunas |

Ao digitar o nome da tabela, o editor sugere `tbalunos`, e a tecla `Tab` autocompleta, o que facilita muito.

#### Por que informar as colunas

Informamos as colunas porque algumas são obrigatórias e outras não, e às vezes não queremos preencher todas.

#### A ordem das colunas

Um `SELECT` na tabela mostra as colunas nesta ordem: ID, nome e sua rede social. No `INSERT`, porém, não é preciso segui-la. Você pode escrever ID, depois sua rede social e só então o nome.

Isso funciona porque o que importa é colocar os valores **na mesma ordem em que as colunas foram listadas no comando**.

#### Textos e várias linhas

Dois detalhes sobre os valores:

- o que vem entre aspas simples é um texto, como `'banana'`;
- é possível inserir mais de uma linha no mesmo comando, separando-as por vírgula.

### O erro da coluna `IDENTITY`

O ID dessa tabela é automático: o próprio SQL o preenche. Para ver o que acontece quando tentamos informá-lo, o exemplo provoca o erro de propósito, com os IDs 4 e 5:

```sql
INSERT INTO dbo.tbalunos (ID, SuaRedeSocial, Nome)
VALUES
(4, '@BB', 'banana'),
(5, '[inaudível]', 'ameixa')
```

Ao executar o texto selecionado com `F5`, o SQL Server recusa o comando e avisa que não é possível inserir valores explícitos em uma coluna identity.

> [!definicao] Coluna `IDENTITY`
> Coluna automática, que vai inserindo sozinha um ID a mais a cada novo registro. O incremento é personalizável: pode ser de 1, de 10, de 100.

Como a coluna foi configurada assim, não podemos inserir o ID manualmente. A cada inserção, o SQL o coloca por conta própria.

### Corrigindo o comando

A solução é tirar o ID da lista de colunas e também os valores 4 e 5:

```sql
INSERT INTO dbo.tbalunos (SuaRedeSocial, Nome)
VALUES
('@BB', 'banana'),
('[inaudível]', 'ameixa')
```

O comando agora diz: "insira nesta tabela, nestas colunas, estes valores". O resultado é **duas linhas afetadas**.

Para conferir, basta selecionar todas as colunas da tabela:

```sql
SELECT *
FROM dbo.tbalunos
```

Os registros aparecem corretamente, mesmo com a ordem das colunas alterada, porque os valores seguiram a ordem da lista: primeiro sua rede social, depois o nome.

### Inserindo só algumas colunas

Também podemos escolher apenas os campos que queremos preencher. Como a rede social não é obrigatória, dá para retirá-la e inserir só o nome:

```sql
INSERT INTO dbo.tbalunos (Nome)
VALUES
('banana')
```

Aqui a frase é: "insira nesta tabela, nesta coluna, esta linha". As outras colunas não informadas recebem o que chamamos de **nulo**, ou seja, ficam em branco, vazias. Já o ID continua sendo preenchido automaticamente.

`⏱ 07:20`

Quando o `INSERT INTO` informa só a coluna do nome, as colunas que ficaram de fora recebem **nulo**, ou seja, ficam vazias. Ao rodar o comando com banana e ameixa, o resultado é novamente de duas linhas afetadas.

Um `SELECT` na tabela mostra como os dados ficaram:

| nome | rede social |
|---|---|
| Banana | nulo |
| Ameixa | nulo |

O nulo aparece porque só inserimos os nomes banana e ameixa. Nada foi informado para a coluna da rede social. Como ela não é obrigatória, isto é, aceita estar vazia (aceita nulos), o banco gravou os nomes e deixou a rede social vazia.

A regra do `INSERT INTO` é simples:

- você passa as colunas e os valores correspondentes;
- os dados obrigatórios precisam ser informados;
- o que não for obrigatório pode ficar de fora.

### O `VALUES` cria linhas

Há uma forma de enxergar o `VALUES` que facilita muito o aprendizado do `INSERT` e do `SELECT`: cada item dele é uma **linha**. Dá para comprovar isso sem inserir nada, usando o `VALUES` dentro de um `SELECT`.

Para isso, colocamos o `VALUES` entre parênteses e damos um apelido para a tabela e para a sua coluna. Aqui, a tabela se chama `tb_exemplo` e a coluna, `fruta`:

```sql
SELECT *
FROM (VALUES ('Banana'), ('Ameixa')) AS tb_exemplo (fruta);
```

O resultado são exatamente duas linhas, uma com Banana e outra com Ameixa:

| fruta |
|---|
| Banana |
| Ameixa |

#### Acrescentando uma segunda coluna

A ideia fica ainda mais clara com mais uma coluna, por exemplo um ID numérico. Banana recebe o número 1 e Ameixa, o número 2.

Se acrescentarmos os números, mas mantivermos apenas o apelido `fruta`, o comando dá erro. A mensagem avisa que está faltando uma coluna, porque há um só nome de coluna para dois valores em cada linha. Por isso, é preciso nomear também a segunda, o id da fruta:

```sql
SELECT *
FROM (VALUES ('Banana', 1), ('Ameixa', 2)) AS tb_exemplo (fruta, id_da_fruta);
```

Agora o `SELECT` traz uma tabela completa:

| fruta | id_da_fruta |
|---|---|
| Banana | 1 |
| Ameixa | 2 |

O conjunto de linhas se chama `tb_exemplo`, a primeira coluna é `fruta` e a segunda é o id da fruta. É, de fato, uma tabela formada por linhas.

> [!definicao] `VALUES`
> Parte do comando que cria linhas. Cada conjunto de valores entre parênteses corresponde a uma linha, e cada valor dentro dele corresponde a uma coluna.

### O que o `INSERT INTO` faz com essas linhas

Com essa visão, o `INSERT INTO` fica mais fácil de entender: ele pega as linhas criadas pelo `VALUES` e as insere na tabela de destino.

No nosso caso, a inserção não tem o id da fruta, apenas o nome. Se a tabela tivesse uma coluna de id, o raciocínio seria o mesmo: os valores de cada linha seriam jogados nas colunas indicadas no `INSERT`.

```mermaid
flowchart LR
    A["VALUES cria as linhas"] --> B["INSERT INTO recebe as linhas"]
    B --> C["Linhas gravadas na tabela"]
```

### Inserindo a partir de um `SELECT`

Também é possível usar o `SELECT` de uma tabela para fazer a inserção.

`⏱ 11:20`

### Inserir dados a partir de um `SELECT`

Também é possível usar um `SELECT` de uma tabela para alimentar um `INSERT`. Para entender como isso funciona, comece olhando só para a consulta:

```sql
SELECT nome
FROM dbo.tbalunos;
```

Ela traz somente a coluna `nome` da `tbalunos`, com todas as linhas.

Como o `SELECT` retorna um conjunto de linhas, esse resultado pode ser entregue diretamente ao `INSERT`. Basta indicar a tabela e a coluna de destino e colocar o `SELECT` logo abaixo:

```sql
INSERT INTO dbo.tbalunos (nome)
SELECT nome
FROM dbo.tbalunos;
```

O banco aceita o comando porque ele diz, na prática: "pegue essas linhas e jogue na tabela".

### Apagar dados com `DELETE`

O **`DELETE`** é o comando que apaga linhas de uma tabela. Ele vem a calhar agora, porque os testes com `INSERT INTO` sujaram a tabela e é preciso limpá-la.

O comando é simples de usar, mas exige cuidado. Escrito desta forma, ele apaga todas as linhas da tabela:

```sql
DELETE FROM dbo.tbalunos;
```

É por isso que, antes de usá-lo, vale aprender sobre a condição, que é a maneira de dar regras ao comando. Com ela, dá para dizer, por exemplo: "quero apagar todas as linhas em que o nome é igual a ameixa".

### Filtrar linhas com `WHERE`

O **`WHERE`** é a cláusula que define a condição: quais linhas o comando deve considerar. Fica mais claro vê-lo primeiro em um `SELECT`:

```sql
SELECT *
FROM dbo.tbalunos
WHERE nome = 'ameixa';
```

A leitura é direta: pegue todo mundo da `dbo.tbalunos` em que o nome é ameixa. Ao executar, o resultado traz todas as linhas cujo nome é `ameixa`.

#### Combinar condições com `AND`

Também é possível exigir mais de uma condição ao mesmo tempo. Para pegar todo mundo cujo nome é ameixa e cuja rede social não é nula, junte as duas regras com `AND`:

```sql
SELECT *
FROM dbo.tbalunos
WHERE nome = 'ameixa'
  AND [sua rede social] IS NOT NULL;
```

Desta vez, a consulta traz apenas uma linha da tabela: a única em que o nome é igual a `ameixa` e a rede social não é nula.

Isso é só um aquecimento, pois as cláusulas `WHERE` ainda serão mais exploradas. Por enquanto, o essencial é entender que o `DELETE FROM` deve vir sempre acompanhado de um `WHERE`.

### Testar com `SELECT` antes de apagar

Antes de sair deletando, você pode fazer um `SELECT` e reaproveitar o mesmo `WHERE` no `DELETE`. Isso vale para o iniciante, que ainda não tem certeza do que está escrevendo, e também para quem já é avançado.

```mermaid
flowchart LR
    A["Escrever o SELECT com WHERE"] --> B["Executar e conferir as linhas"]
    B --> C{"São as linhas certas?"}
    C -->|"Não"| A
    C -->|"Sim"| D["Copiar o WHERE para o DELETE"]
    D --> E["Executar o DELETE"]
    E --> F["Conferir a tabela"]
```

Suponha que a tabela não possa mais ter rede social nula e que você queira apagar todas as linhas nessa situação.

#### Passo 1: selecionar o que seria apagado

Em vez de começar pelo `DELETE` com a condição que você acha que é a certa, selecione primeiro todo mundo que tem a rede social nula:

```sql
SELECT *
FROM dbo.tbalunos
WHERE [sua rede social] IS NULL;
```

O resultado mostra todas as linhas nulas. Agora verifique: é isso mesmo que eu quero? Se for, a cláusula `WHERE` está certa.

#### Passo 2: levar o mesmo `WHERE` para o `DELETE`

Copie a condição e cole-a no comando de exclusão:

```sql
DELETE FROM dbo.tbalunos
WHERE [sua rede social] IS NULL;
```

O `DELETE` vai apagar exatamente as linhas que o `SELECT` traria. A diferença é que, com o `SELECT`, você apenas vê as linhas; com o `DELETE`, elas são apagadas. Por isso é muito mais fácil garantir primeiro que o `SELECT` está funcionando e só depois rodar a exclusão.

Neste exemplo, a execução informa que sete linhas foram afetadas.

#### Passo 3: conferir a tabela

Consulte a tabela novamente:

```sql
SELECT *
FROM dbo.tbalunos;
```

As linhas que tinham a rede social nula não existem mais.

#### O mesmo vale para o `UPDATE`

Para atualizar dados, o procedimento é igual: teste a condição com `SELECT`, veja quais linhas estão vindo e só depois execute o `UPDATE`.

### O perigo de esquecer o `WHERE`

E se você executar, sem querer, um `DELETE` sem `WHERE`?

```sql
DELETE FROM dbo.tbalunos;
```

Ele apaga todas as linhas da tabela inteira. A lógica é a mesma do `SELECT` sem `WHERE`, que traz tudo: sem uma condição, o comando vale para todas as linhas. O `UPDATE` segue a mesma regra.

| Comando | O que acontece sem `WHERE` |
|---|---|
| `SELECT` | Traz todas as linhas |
| `UPDATE` | Atualiza todas as linhas |
| `DELETE` | Apaga todas as linhas |

> [!atenção] Nunca esqueça o `WHERE`
> Sem uma condição, o `UPDATE` e o `DELETE` agem sobre a tabela inteira. É preciso tomar muito cuidado.

`⏱ 18:40`

Um `update` sem `where`, assim como um `select` sem `where`, vale para todas as linhas da tabela, por isso é preciso tomar muito cuidado.

### Como escrever o `where` com segurança

Quem está começando nunca deve escrever o `where` na linha de baixo, separado do comando. Deixe-o sempre junto com a tabela ou escreva tudo em uma linha só:

```sql
delete from Tabela where ...
```

O motivo é simples: se o `where` estiver na linha de baixo e você, sem querer, executar só a linha do `delete`, vai apagar a tabela inteira. Por isso, escreva o começo do `delete` já com o `where`.

Outro bom costume, que o próprio professor não tinha quando era iniciante, é **começar pelo `where`**. Escreva primeiro o `where`, teste a condição em um `select` e só depois coloque na frente o `delete from` ou o `update`.

```mermaid
flowchart LR
    A["Escrever o where"] --> B["Testar com select"]
    B --> C["Conferir as linhas"]
    C --> D["Trocar por delete ou update"]
```

> [!atenção] Não deixe um `delete` sem `where` na tela
> Se você escrever só `delete from Tabela`, basta um amigo esbarrar na sua mão e o F5 ser apertado para a tabela ir para o saco. Teste primeiro no `select` e só depois coloque o `delete` ou o `update`. A dica vale principalmente para iniciantes.

### `update`: atualizar linhas

Para finalizar o aprendizado de DML, falta o **`update`**, o comando que atualiza dados. Já sabemos inserir, selecionar e deletar linhas; agora vamos alterar linhas que já existem.

Imagine que a tabela tenha várias pessoas com o nome "banana" e que você queira limpar a rede social de todas elas, ou seja, deixar essa coluna nula em todas as linhas cujo nome é "banana".

#### Primeiro passo: testar a condição no `select`

Tanto no `delete` quanto no `update`, dá para testar a cláusula `where` antes de alterar qualquer coisa. Então, primeiro, selecione as linhas cujo nome é "banana":

```sql
select * from dbo.TB_Alunos where nome = 'banana'
```

O resultado traz exatamente as linhas desejadas, portanto a condição está correta.

#### Segundo passo: escrever o `update`

O comando tem três partes: o `update` com a tabela, o `set` com a coluna e o novo valor, e o `where` com a condição.

```sql
update dbo.TB_Alunos set SuaRedeSocial = null where nome = 'banana'
```

> [!exemplo] Lendo o `update` em português
> O comando está em inglês, mas, traduzido, fica muito claro: "quero atualizar essa tabela, setando a sua rede social para ser igual a nulo, onde o nome for igual a banana".
>
> O SQL é quase falado. Não é como programar em linguagens complexas, como C, em que você realmente tem que quebrar a cabeça. Aqui, basicamente, você diz ao SQL o que quer fazer.

Ao executar, o SQL informa uma linha afetada. Um novo `select` na tabela confirma que a rede social dessa linha ficou nula.

### Atualizar várias colunas e usar o próprio valor da coluna

O mesmo `update` pode alterar múltiplas colunas: basta separá-las por vírgula no `set`. Além disso, o novo valor pode ser montado a partir do valor atual da coluna.

No exemplo, além de colocar a rede social como nula, o nome passa a ser o próprio nome concatenado com a frase " é bom":

```sql
update dbo.TB_Alunos set SuaRedeSocial = null, nome = nome + ' é bom' where nome = 'banana'
```

Na primeira tentativa, o comando deu erro, porque para juntar os dois textos é preciso somá-los, com o sinal de mais (`+`). Feita a correção, o `update` funciona, e o `select` mostra o nome como "banana é bom".

#### Colocar o texto em maiúsculo

Também é possível transformar o valor da coluna. Para deixar o nome em maiúsculo, usa-se `upper`:

```sql
update dbo.TB_Alunos set nome = upper(nome) where nome = 'banana'
```

Esse comando, porém, retorna zero linhas afetadas. O motivo é que o nome foi alterado no passo anterior: não existe mais ninguém chamado "banana", pois agora o nome é "banana é bom".

A solução é usar o ID, que vai direto na linha desejada:

```sql
update dbo.TB_Alunos set nome = upper(nome) where id = 2
```

Agora sim, uma linha é afetada, e o `select` mostra "BANANA É BOM" em maiúsculo.

Em resumo, o `update` permite atualizar uma coluna usando o próprio valor dela e atualizar várias colunas ao mesmo tempo.

### O que acontece no `update` sem `where`

O cuidado com o `where` vale novamente aqui. Suponha que você apague o `where` ou que, sem querer, selecione e execute só a parte do comando que vem antes dele:

```sql
update dbo.TB_Alunos set nome = upper(nome)
```

Como não há `where` no que foi executado, o nome é trocado pela sua versão em maiúsculo em todas as linhas da tabela. O resultado é de três linhas afetadas, ou seja, a tabela toda. O `select` confirma: todos os nomes ficaram em maiúsculo.

### O que você usa no dia a dia

Para finalizar a aula, a proposta é explorar um pouco mais o `select`, rapidamente, nas tabelas que foram importadas.

Antes disso, vale uma observação: o que foi visto de `insert`, `delete` e `update` é basicamente muito do que se usa no dia a dia. Existem recursos bem mais complexos, que serão aprendidos aos poucos no canal.

Esse básico, somado ao `select` básico das próximas aulas, representa 90% do dia a dia, até mais. Nessas aulas serão explorados:

- mais tipos de dados;
- o `where` e as condições;
- os joins.

Todo o resto, mais avançado e complexo, serve para problemas específicos.

`⏱ 26:20`

O restante do SQL, mais avançado e complexo, serve para problemas específicos que você vai ter ao longo da sua jornada. Os 90% básicos já são suficientes para a maioria das pessoas: é o que elas precisam no dia a dia e o que têm que aprender. É por isso que este curso é focado no básico.

O professor pede o like, a inscrição e a ajuda para compartilhar o curso. Sugere também postar no LinkedIn que você está acompanhando as aulas: assim ele conhece um pouco mais de você, o conteúdo circula e todo mundo vê que você está se dedicando a mais um aprendizado na carreira.

### Explorando mais o `SELECT`

As próximas aulas vão focar bastante no `SELECT`, mas já dá para começar a explorá-lo aqui. O ponto de partida é uma nova consulta que traz todas as colunas de uma tabela.

A tabela `SalesLT.CustomerAddress` retorna mais ou menos 400 linhas, mas não é a que interessa neste exemplo. A tabela certa é a `SalesLT.Address`, que tem a cidade e a data de modificação de cada endereço:

```sql
SELECT *
FROM SalesLT.Address
```

O primeiro objetivo é pegar todo mundo que é da cidade de Toronto.

### O alias facilita a escrita da consulta

Ao tentar escrever `City` direto na condição, o editor até sugere a coluna, mas ela aparece junto com um monte de outras coisas. Para resolver isso, usa-se o **alias**, o apelido da tabela, já ensinado antes.

Aqui, a tabela `Address` recebe o apelido `ad`. Depois disso, basta escrever `ad.` para ver as colunas dela e navegar pela lista, para cima e para baixo, até achar a desejada.

> [!atenção] Coloque sempre um apelido na tabela
> Com o alias, você não precisa decorar as colunas. Imagine decorar todas as colunas de todas as tabelas: é muita coisa.

### Filtrando por cidade

Com o alias definido, a condição compara a coluna `City` com o texto desejado, que vai entre aspas:

```sql
SELECT *
FROM SalesLT.Address AS ad
WHERE ad.City = 'Toronto'
```

O resultado traz todo mundo que é da cidade de Toronto.

### Somando uma segunda condição com `AND`

Dá para refinar mais a consulta. A tabela tem a coluna `ModifiedDate`, com a data em que o registro foi criado ou modificado. A ideia agora é que, além de ser de Toronto, o registro também seja do ano de 2005 ou anterior.

Para exigir as duas coisas ao mesmo tempo, usa-se o `AND` ("e"). Já a função `YEAR` extrai o ano da data. Essas funções serão ensinadas mais adiante; aqui, servem só para explorar um pouco mais.

```sql
SELECT *
FROM SalesLT.Address AS ad
WHERE ad.City = 'Toronto'
  AND YEAR(ad.ModifiedDate) <= 2005
```

O resultado são as pessoas cadastradas de 2005 para baixo e que também são da cidade de Toronto.

### Abrindo alternativas com `OR`

E se a consulta não quiser só quem é de Toronto com ano menor ou igual a 2005? Pode-se pedir também quem mora em outra cidade, como Round Rock, independente da data de modificação. Para isso, entra o `OR` ("ou"):

```sql
SELECT *
FROM SalesLT.Address AS ad
WHERE (ad.City = 'Toronto' AND YEAR(ad.ModifiedDate) <= 2005)
   OR ad.City = 'Round Rock'
```

A consulta traz todo mundo que é de Toronto com data até 2005 e também quem mora em Round Rock. Por acaso, o registro de Round Rock também é de 2005, então ele não deixa claro que a regra do ano não vale para essa cidade.

Por isso, vale acrescentar mais uma cidade, Richmond:

```sql
SELECT *
FROM SalesLT.Address AS ad
WHERE (ad.City = 'Toronto' AND YEAR(ad.ModifiedDate) <= 2005)
   OR ad.City = 'Round Rock'
   OR ad.City = 'Richmond'
```

Agora a diferença aparece: o registro de Richmond é de 2007 e, mesmo assim, veio no resultado. Isso acontece porque a cláusula do ano não se aplica a Richmond, só a Toronto.

A consulta aceita, portanto, qualquer um destes três casos:

| Cidade | Condição de ano |
|---|---|
| Toronto | Ano menor ou igual a 2005 |
| Round Rock | Nenhuma: vale qualquer data de modificação |
| Richmond | Nenhuma: vale qualquer data de modificação |

### O papel dos parênteses

Com essas cláusulas, é possível dizer "quero que seja isto e isto, ou somente aquilo, ou somente aquilo outro". É preciso explorar bastante essas combinações para entendê-las bem.

> [!atenção] Parênteses são importantíssimos
> Ao fechar um trecho entre parênteses, você diz que aquilo é uma cláusula, ou seja, algo que pode dar verdadeiro ou falso.

Na consulta acima, os parênteses juntam a cidade de Toronto e o ano em uma única cláusula. As outras duas cidades ficam fora dela, como alternativas independentes.

As condições, o verdadeiro e falso e o `WHERE` serão explorados com calma mais à frente. A intenção desta aula é você ir se acostumando com as cláusulas do `SELECT` e, principalmente, com o uso do alias.

## Relacionado

- [[dml-comandos-de-manipulacao-de-dados]]
- [[linguagem-de-definicao-de-dados-ddl-e-linguagem-de-manipulacao-de-dados-dml]]
- [[jornada-da-formacao-sql-database-specialist]]
- [[modelagem-de-dados-implementacao-de-entidades-e-relacionamentos-com-sql]]
