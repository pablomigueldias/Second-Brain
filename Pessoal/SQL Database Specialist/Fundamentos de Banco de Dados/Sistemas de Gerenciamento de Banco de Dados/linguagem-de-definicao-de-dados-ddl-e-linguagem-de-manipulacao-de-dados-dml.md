---
titulo: "Linguagem de Definição de Dados (DDL) e Linguagem de Manipulação de Dados (DML)"
tags: [conceitos, fundamentos, estudo, dados, sgbd, dml, ddl]
data: 2026-12-17
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 16
conceitos: [Linguagem de Definição de Dados (DDL), Linguagem de Manipulação de Dados (DML), Data Query Language, Data Transaction Language, Data Control Language]
---

# Linguagem de Definição de Dados (DDL) e Linguagem de Manipulação de Dados (DML)

> [!resumo] Do que se trata
> Aula sobre linguagens de definição de dados e linguagens de manipulação de dados, incluindo DDL, DML, Data Query Language, Data Transaction Language e Data Control Language.

## Para lembrar

- **A linguagem de definição de dados (DDL) é usada para criar, alterar e excluir objetos do banco de dados.**
- **A linguagem de manipulação de dados (DML) é usada para inserir, atualizar e excluir dados.**
- **O Data Query Language é usado para consultar dados.**
- **O Data Transaction Language é usado para controlar transações.**
- **O Data Control Language é usado para controlar acesso a dados.**

## O que esta nota responde

- O que é a linguagem de definição de dados (DDL)?
- O que é a linguagem de manipulação de dados (DML)?
- Como é feita a consulta de dados no Data Query Language?

## Conceitos

**Linguagem de Definição de Dados (DDL)** · **Linguagem de Manipulação de Dados (DML)** · **Data Query Language** · **Data Transaction Language** · **Data Control Language**

## Mapa da aula

| ⏱ | Assunto | Prova |
|---|---|---|
| `00:00` | Linguagem de Definição de Dados (DDL) | ▪ |
| `04:00` | Linguagem de Manipulação de Dados (DML) | ▪▪▪ |
| `08:00` | Data Query Language (DQL) | ▪▪▪ |
| `12:00` | Data Transaction Language (DTL) | ▪▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Definition Language (DDL)** | É a linguagem utilizada para lidar com os objetos do banco de dados, seja para criar, alterar ou dropar. |
| **Data Manipulation Language (DML)** | É a linguagem usada para manipular os dados nas tabelas, incluindo: - `INSERT` (inserir) - `DELETE` (retirar) - `UPDATE` (atualizar) - `SELECT` (consulta) |
| **Data Query Language (DQL)** | A linguagem usada para consultar dados, sendo o `SELECT` o comando principal. |
| **Data Transaction Language (DTL)** | É a linguagem que gerencia as transações, composta pelos comandos: `begin transaction`, `commit` ou `rollback`. |
| **Data Control Language (DCL)** | É a linguagem que gerencia as permissões e funções de acesso ao banco de dados. |

## Pegadinhas

- O `SELECT` e o DML

## Teste-se

<details><summary>Qual é a linguagem utilizada para lidar com os objetos do banco de dados?</summary>

Definition Language (DDL)

</details>

<details><summary>Qual é a linguagem usada para manipular os dados nas tabelas?</summary>

Data Manipulation Language (DML)

</details>

<details><summary>Qual é a linguagem usada para consultar dados?</summary>

Data Query Language (DQL)

</details>

<details><summary>Qual é a linguagem que gerencia as transações?</summary>

Data Transaction Language (DTL)

</details>

<details><summary>Qual é a linguagem que gerencia as permissões e funções de acesso ao banco de dados?</summary>

Data Control Language (DCL)

</details>

## Conteúdo

`⏱ 00:00`

### Linguagem de Definição de Dados (DDL)

Ao executar o comando, a tabela é criada no banco de dados. Após o `F5` (Comando concluído com êxito), ao atualizar (refresh), a tabela `tb_exemplo` aparece.

Existem comandos de definição para gerenciar a estrutura da tabela, permitindo alterar ou deletar a tabela.

#### Alterando Objetos

Para alterar uma tabela, utiliza-se o comando `ALTER TABLE`.

> Exemplo de alteração:
> `ALTER TABLE tb_exemplo ADD hora DATETIME`

Ao rodar este comando, é criada uma coluna `hora` do tipo `DATETIME`. Ao executar um `SELECT` em seguida, a nova coluna é visível.

Quando alteramos um objeto, estamos alterando sua definição. Nesse contexto, estamos trabalhando com o **Definition Language**.

#### Deletando Objetos

O último comando de definição de objetos é o `DROP`. Ele é usado para excluir um objeto do banco de dados.

> Exemplo de exclusão:
> `DROP TABLE tb_exemplo`

Ao rodar o `DROP TABLE`, o comando é concluído. Se você atualizar o banco de dados, a tabela não existirá mais, pois foi dropada.

> [!definicao] Definition Language (DDL)
> É a linguagem utilizada para lidar com os objetos do banco de dados, seja para criar, alterar ou dropar.

### Linguagem de Manipulação de Dados (DML)

O próximo tipo de linguagem é o **Manipulation**. Este é o que permite manipular os dados dentro das tabelas.

Manipular significa que haverá uma interação: inserir, retirar ou atualizar dados. Por isso, o `SELECT` é separado, pois ele é uma consulta (Query).

> [!definicao] Data Manipulation Language (DML)
> É a linguagem usada para manipular os dados nas tabelas, incluindo:
> - `INSERT` (inserir)
> - `DELETE` (retirar)
> - `UPDATE` (atualizar)
> - `SELECT` (consulta)

#### Prática com DML

Para começar, voltamos à tabela usando `CREATE TABLE`.

Para visualizar a tabela, utilizamos:
`SELECT * FROM tb_exemplo`

Para inserir uma linha na tabela, utiliza-se o `INSERT INTO`. É possível passar os valores diretamente ou especificar as colunas.

> Exemplo de inserção:
> `INSERT INTO dbo.tb_exemplo (id, nome) VALUES (1, 'Ronan')`

Podemos inserir mais valores, por exemplo:
`INSERT INTO dbo.tb_exemplo (id, nome) VALUES (2, 'Maria')`

Após rodar os comandos, o `F5` mostra que duas linhas foram afetadas. Para ver esses dados, utilizamos:
`SELECT * FROM dbo.tb_exemplo`

`⏱ 04:00`

Show de bola foi inserido. Inserir dados faz parte do **Data Manipulation Language (DML)**.

Vamos supor agora que o `ID2` não se chama mais Maria. O `ID2` agora se chama João; ele alterou o nome dele.

Para fazer isso, eu posso usar a cláusula `UPDATE`. Primeiro, eu defino qual tabela eu quero atualizar, que é a `dbo.tb` (exemplo). Depois, eu defino o que eu quero `SET` (coluna = João). Por fim, eu uso o `WHERE` para especificar a condição: onde o `id` é igual a 2.

A sintaxe é: `UPDATE` [tabela] `SET` [coluna] = [novo valor] `WHERE` [condição].

Vocês percebem que aquilo que eu falei na primeira aula — que é tudo uma leitura — se traduz assim: Atualizar a tabela, coloque este valor igual a esse, onde isso é igual a isso. É muito claro, não parece nem Programação, parece que você de fato está lendo um poema.

Quando eu rodo isso, aparece: "Uma linha afetada". Se eu fizer um `SELECT` novamente, o nome do `ID2` será João.

### Excluindo Dados (DELETE)

Agora eu quero apagar o `ID1`. Eu não quero mais ter essa linha na minha tabela. Para isso, usamos o `DELETE`.

A sintaxe é: `DELETE FROM tb exemplo WHERE id igual a 1`.

Quando eu rodo isso, aparece: "Uma linha afetada". Se eu faço um `SELECT` de novo, só tenho uma linha, porque aquela que tinha o `ID` número 1 foi deletada.

#### Resumo do DML

Os três comandos manipulam os dados da tabela:

- **Inserir** (Insert)
- **Atualizar** (Update)
- **Excluir** (Delete)

Esses três comandos fazem parte do Data Manipulation Language (DML).

### Data Query Language (DQL)

Agora você já sabe a diferença entre Definition e Manipulation. O **Data Query Language (DQL)** é o que a gente está usando aqui o tempo inteiro para ver a tabela.

O foco deste curso é muito em `SELECT`. Vamos aprender a usar `WHERE`, a usar `JOIN`, e tudo sobre `SELECT`, porque muito provavelmente você é um analista e trabalha com alguma ferramenta que precisa olhar para os dados da tabela.

> [!definicao] Data Query Language (DQL)
> A linguagem usada para consultar dados, sendo o `SELECT` o comando principal.

#### Observação sobre a Classificação

> [!atenção] O `SELECT` e o DML
> Em algumas literaturas, o `SELECT` fica dentro do DML. No entanto, hoje em dia, a maioria separa, assim como eu, porque se pensarmos, o `SELECT` eu não estou manipulando nada; eu posso inclusive tirar uma foto da tabela e mexer naqueles dados, eu não estou manipulando eles. Por isso, eu acho que ter um separado é mais correto.

`⏱ 08:00`

O aparato de Data Query é mais interessante, mas se você ver algum dia em algum lugar que não tem Data Query Language, saiba que eles colocam no DML. Vamos continuar agora para o **Data Transaction Language**.

### Data Transaction Language (DTL)

O DTL é muito legal, principalmente no SQL Server, que é a linguagem de transação.

> [!definicao] Data Transaction Language
> É o conjunto de comandos que permite controlar uma transação enquanto estamos fazendo nossos comandos.

Quando não colocamos a linguagem de transação, a ação simplesmente acontece.

### O Conceito de Transação

Uma transação é uma série de comandos que são abertos com o servidor, onde você faz o que precisa fazer. Depois, você fecha essa série de comandos.

> [!exemplo] Fluxo de Transação e Rollback
> Vamos ver na prática:
> 1. Temos um `UPDATE` que troca o nome de João para Maria.
> 2. Se eu rodar esse `UPDATE` sem usar a linguagem de transação, ele só executa, e a mudança é permanente.
> 3. Quando uso uma linguagem de transação, eu posso:
>    - Começar a transação.
>    - Fazer várias operações.
>    - Se der errado, cancelar.
>    - Se der certo, continuar.
> 4. **Passos da Transação:**
>    - `BEGIN TRANSACTION`: Iniciei uma transação. Estou falando para o SQL: "Comece um comando".
>    - O comando começa e abre uma transação aberta diretamente com o servidor.
>    - O `UPDATE` é executado, trocando o nome de João para Maria.
>    - Se eu der um `SELECT` neste momento, o resultado mostra Maria.
>    - **Importante:** A transação ainda não foi concluída; ela está aberta.
>    - `ROLLBACK`: Eu consigo cancelar tudo. Falo: "Cancele tudo que eu fiz até o momento nessa transação e feche essa transação."
>    - Após o `ROLLBACK`, se eu der um `SELECT` em outra consulta, o nome será João. A transação foi fechada, e todas as alterações foram desfeitas.

### Finalizando a Transação: Commit

O `ROLLBACK` é útil quando algo dá errado. Mas e quando tudo deu certo?

Se você quer garantir que tudo fique do jeito que tem que ficar, e não quer dar um `ROLLBACK`, você usa o comando `COMMIT`.

> [!definicao] Commit
> É o comando usado para garantir que todas as alterações feitas dentro de uma transação permaneçam no banco de dados.

**Resumo da Aplicação:**

| Situação | Comando | Resultado |
| :--- | :--- | :--- |
| Falha/Erro | `ROLLBACK` | Cancela tudo que foi feito na transação. |
| Sucesso | `COMMIT` | Garante que todas as alterações permaneçam no banco de dados. |

`⏱ 12:00`

Do jeito que eu queria, deu certo. Mas eu não quero dar um `rollback`. Eu só quero garantir que tudo fique do jeitinho que tem que ficar, que deu tudo certo.

A gente usa aqui o comando `commit`. Ou seja, `commit` de tudo certo. Marque aí que deu tudo certo. A gente roda aqui o `commit`.

Quando eu dou `F5`, aparece o comando concluído com êxito. A transação começou aqui no `begin transaction`. Eu fiz o que tinha que fazer e dei um `commit`. Ou seja, fechei a transação.

Não dá para dar `rollback` mais. Se eu escrever `rollback` e tentar rodar esse comando, ele não faz sentido, porque você não está no meio de uma transação.

Portanto, quando eu dei um `commit`, eu fechei aquela transação. Eu fechei aqueles comandos que eu estava dando. A mesma coisa aqui para o `commit`: se você der um `rollback`, ele vai voltar tudo e fechar a transação.

A linguagem de transação, que é `begin transaction`, `commit` ou `rollback`, fica muito mais clara agora, com esse exemplo.

> [!definicao] DTL (Data Transaction Language)
> É a linguagem que gerencia as transações, composta pelos comandos: `begin transaction`, `commit` ou `rollback`.

### Data Control Language (DCL)

O último tópico que temos é o **Data Control Language**. Eu não vou explorar muito, mas vou mostrar para que ele serve.

Dentro do servidor, nós logamos com login e senha. Como eu logo com login e senha, eu sou o administrador e tenho acesso a tudo. Mas às vezes a gente quer criar um tipo de usuário para alguém na sua empresa, só para ler uma determinada tabela, ler apenas tais tabelas, inserir ou atualizar algum tipo de tabela.

A gente dá essa permissão com comandos. Tudo isso que fazemos dá para fazer na mão também.

Por exemplo, nesse servidor, quando eu clico em segurança, ele abre os logons disponíveis e, abaixo, as funções que cada logon pode ter. O usuário padrão que eu criei aqui pode ser um `sysadmin` ou um `setup admin`. De acordo com a função que ele tem, ele ganha algum tipo de permissão para acessar uma determinada tabela ou função, e aí ele pode chamar no servidor.

Eu consigo fazer essa manipulação de dar acesso ou tirar via código usando esses comandos:

- `grant`: dar uma permissão.
- `revoke`: revogar essa permissão.
- `deny`: negar uma permissão.

Tudo isso que eu faço via código é possível também atualizando por aqui, colocando na mão o que eu quero que ele faça.

Porém, via código também é possível, usando esses três tipos: `grant`, `revoke` e `deny`.

Não vou mostrar isso aqui para não confundir a cabeça de vocês. O nosso foco maior neste treinamento não quer dizer que eu não vá ter aulas ensinando a usar esses comandos `grant`, `revoke` e `deny`. Não é isso. Mas eu quero que você entenda que o nosso foco aqui é este: principalmente o **Data Query Language**.

Então, o importante é entender a diferença.

## Relacionado

- [[sql-database-specialist-comandos-essenciais-para-gerenciamento-de-bancos-de-dado]]
- [[sgbd-abordagens-e-caracteristicas-essenciais]]
- [[modelagem-de-dados-implementacao-de-entidades-e-relacionamentos-com-sql]]
- [[sgbd-isolamento-abstracao-e-transparencia]]
