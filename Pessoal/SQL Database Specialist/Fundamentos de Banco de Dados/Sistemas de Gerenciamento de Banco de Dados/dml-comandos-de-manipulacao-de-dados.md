---
titulo: "DML - Comandos de Manipulação de Dados"
tags: [sql, dml, comandos-de-manipulacao-de-dados, insert, update, delete, clausula-where]
data: 2026-12-17
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 32
conceitos: [Comandos de manipulação de dados, INSERT, UPDATE, DELETE, Cláusula WHERE, Comando SELECT]
---

# DML - Comandos de Manipulação de Dados

> [!resumo] Do que se trata
> Aula sobre os comandos de manipulação de dados no SQL, incluindo INSERT, UPDATE e DELETE. Aula ensina como usar esses comandos para inserir, atualizar e excluir dados em uma tabela.

## Para lembrar

- **O comando INSERT é usado para inserir novos dados em uma tabela.**
- **O comando UPDATE é usado para atualizar dados existentes em uma tabela.**
- **O comando DELETE é usado para excluir dados de uma tabela.**
- **O comando SELECT é usado para recuperar dados de uma tabela.**

## O que esta nota responde

- Como usar o comando INSERT para inserir novos dados em uma tabela?
- Como usar o comando UPDATE para atualizar dados existentes em uma tabela?
- Como usar o comando DELETE para excluir dados de uma tabela?

## Conceitos

**Comandos de manipulação de dados** · **INSERT** · **UPDATE** · **DELETE** · **Cláusula WHERE** · **Comando SELECT**

## Mapa da aula

| ⏱ | Assunto | Prova |
|---|---|---|
| `00:00` | O Conceito de SQL | ▪▪▪ |
| `03:20` | O Comando INSERT INTO | ▪▪▪ |
| `18:40` | Riscos de Operações sem Condição | ▪▪▪ |
| `22:40` | Atualizando e Concatenando Dados | ▪▪▪ |
| `26:20` | Conclusão da Aula | ▪▪▪ |
| `30:00` | Testando a Lógica de Query com OR | ▪▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **DML** | Comandos de Manipulação de Dados |
| **SELECT** | Comando para selecionar dados |
| **INSERT** | Comando para inserir dados |
| **UPDATE** | Comando para atualizar dados |
| **DELETE** | Comando para deletar dados |

## Pegadinhas

- O comando SELECT é usado para selecionar dados, mas também pode ser usado para atualizar dados se não for usado com a cláusula WHERE.

## Teste-se

<details><summary>Qual é o comando usado para inserir dados?</summary>

O comando INSERT INTO é usado para inserir dados em uma tabela.

</details>

<details><summary>Qual é o comando usado para atualizar dados?</summary>

O comando UPDATE é usado para atualizar dados em uma tabela.

</details>

<details><summary>Qual é o comando usado para deletar dados?</summary>

O comando DELETE é usado para deletar dados de uma tabela.

</details>

## Conteúdo

`⏱ 00:00`

Se você teve alguma dificuldade ao ouvir sobre DQL e DML, saiba que este vídeo faz parte de uma série de aulas gratuitas sobre SQL Server. Você pode acompanhar todas as aulas desde o início na playlist do canal.

### O Conceito de SQL

O **SQL** pode ser entendido como uma conversa. Você está conversando com o editor do SQL, dizendo o que deseja. Por exemplo, você fala: "Eu quero selecionar coluna tal da tabela tal usando a tabela tal."

O comando `SELECT` é o que é executado no SQL Server. Para quem não sabe, `T-SQL` é o nome da linguagem do SQL. No entanto, tanto no SQL Server quanto no Oracle ou em qualquer outro sistema, a essência é a mesma. Muda pouca coisa na sintaxe; é quase 100% igual, ou seja, 95% igual.

O ponto principal é que você simplesmente fala o que quer fazer. Se você dominar essa estrutura, o resto ficará fácil. Ao dominar esse comando, você consegue fazer o que quiser com as tabelas, como inserir, atualizar e assim por diante.

### O Comando `INSERT INTO`

Vamos fazer um `INSERT` que já fizemos rapidamente em outra aula do canal: inserir o seu nome na tabela `alunos`.

Se pararmos para escrever, veremos que o `INSERT INTO` é a mesma coisa.

Para dar o nosso primeiro `INSERT INTO`, vamos começar.

Para adicionar um comentário no código, usamos um traço (`--`) na frente da linha. Se eu executar essa linha, ela não faz nada porque está comentada; ela serve apenas para o humano ler, não para o SQL. Chamamos isso de comentário no código.

O `INSERT INTO` funciona assim:

1.  `INSERT INTO`: Significa "inserir na".
2.  Você especifica a tabela onde deseja inserir.

Vamos inserir na tabela `tbo_alunos`, que é uma tabela que temos em nosso banco de dados.

Novamente, este é um vídeo de uma série. Temos o servidor online para você se conectar na primeira aula da playlist, e também temos a opção de baixar e usar o servidor na sua máquina.

Aqui nós vamos inserir na tabela `dbo.tbalunos`.

Na próxima linha, vamos escrever que queremos inserir em `dbo.tbalunos`. O sistema traz isso, facilitando muito. Ao digitar `tbalunos` e dar um tab, ele autocompleta.

Em seguida, eu falo: "Eu quero inserir em quais colunas?"

`⏱ 03:20`

Por que quais colunas? Porque algumas colunas na minha tabela não vão ser obrigatórias, você não concorda? Algumas vão ser obrigatórias, outras não. E às vezes eu não quero preencher todas as colunas. Vamos supor aqui que eu quero inserir todas, só para dar esse primeiro exemplo. ID, nome e sua rede social. O ID eu não vou... vou colocar nada, por quê? Porque ele é automático, ? Por ele ser automático, não tem como inserir, automaticamente o SQL vai colocar pra mim esse ID eu posso até tentar, quer ver, ó eu vim aqui e falar, insira na tabela DBO, TB, alunos e vou colocar as colunas ID, depois do ID Vem o nome Não precisa ser nessa ordem Sua rede social vendo que nessa ordem aqui a tabela Como assim, Ronan? nessa ordem Vou dar um select nele só pra vocês verem nessa tabela Vai ficar mais claro vendo? ID, nome e sua rede social Mas como eu tô descrevendo o SQL eu posso alterar a ordem eu quero colocar ID sua rede social e depois o nome também funcionaria, por que? porque na hora que eu for colocar aqui eu quero inserir nessa tabela esses valores aí eu vim aqui embaixo e falo colocando os valores e aí eu coloco na mesma ordem Correto? Só que a gente vai ter um problema com ID, ? Eu quero gerar o problema de propósito aqui pra vocês entenderem, bom? Então, ó, ID2, porque aqui 1. Então eu vou colocar ID2 ou ID4, colocar em ID aqui que eu quero colocar pra esse valor. Sua rede social, vou colocar aqui arroba BB, qualquer coisa, ? E quando eu coloco em... entre aspas simples, eu estou falando que isso aqui é um texto, e aí, depois aspas simples de novo, vou colocar aqui o nome, banana só que, eu posso colocar mais de um valor eu podia colocar uma vírgula aqui e dar uma outra linha então, isso aqui é uma linha é como se fosse uma linha Então eu posso colocar uma vírgula E passar outra linha E colocar aqui a meixa Quando eu rodo esta execução Ele vai tentar inserir Vou dar aqui um executar F5 no teclado com o texto selecionado, executar, opa, não dá para inserir valores explícitos para uma coluna identity, porque aqui que é uma coluna identity, é uma coluna de automática que vai automaticamente inserindo um ID a mais, identity, vai com... Colocando o ID a mais, ? Pode ser 1, pode ser 10, pode ser 100, isso também é personalizável. Mas no nosso caso, toda vez que eu insiro, automaticamente ele coloca o ID. Então, eu vou vir aqui, ó, tirar o ID porque é automático. Eu não posso inserir, entenderam? Porque essa coluna foi configurada assim. Então, eu vou tirar o 4 daqui e o 5 daqui. Agora, eu vou rodar novamente essa cláusula aqui, insira nesta tabela, nessas colunas, esses valores, perfeito? Então, quando eu colocar aqui, executar, duas linhas afetadas, se eu rodar novamente esse select aqui, selecione todas as colunas... colunas dessa tabela F5 Olha que legal deu certo então mesmo alterando aqui a ordem ele dá certo porque basta eu colocar na mesma ordem que aqui então sua rede social depois o nome eu posso colocar os campos que eu quero inserir o que mais que eu posso fazer aqui Como, por exemplo, a sua rede social não é obrigatório, eu podia apagar daqui, inserir só o nome. Então, estou falando o seguinte, insira nessa tabela, nessa coluna, essa linha. E aí, as outras colunas, ele vai colocar o que a gente chama de nulo, branco, vazio.

`⏱ 07:20`

campos que eu quero inserir o que mais que eu posso fazer aqui. Como, por exemplo, a sua rede social não é obrigatório, eu podia apagar daqui, inserir só o nome. Estou falando o seguinte: insira nessa tabela, nessa coluna, essa linha. E aí, as outras colunas, ele vai colocar o que a gente chama de **nulo**, branco, vazio.

### Comportamento de Colunas Opcionais

Ao rodar o comando `Insert int Duas linhas afetadas`, e depois dar um `select` para ver os dados da tabela, o resultado mostra `nulo`.

Por que ele colocou `nulo`?

Porque inseri `Banana` e `Ameixa` apenas na coluna `Acordou`. A coluna da rede social não foi preenchida, pois não era obrigatório. Ou seja, por aceitar estar vazio, aceitar nulos, ele colocou o nome `Banana` e `Ameixa` e deixou o restante vazio.

É muito simples: no `insert into`, você tem que passar as colunas e passar os dados obrigatórios. O que não for obrigatório, você não é obrigado a passar. Você pode passar dessa maneira, só as colunas e os valores.

### Visualizando Linhas com `SELECT VALUES`

Gostaria de deixar mais claro um ponto que eu gostaria de ter aprendido quando estava estudando `insert` e `select`.

Quando eu falo que isso aqui é uma linha, como assim?

Se eu vir aqui e falar o seguinte: `Selecionar tudo de Escrever Values (Banana, Ameixa)`, olha que interessante. Eu coloco entre parênteses e consigo dar um apelido para a tabela e sua coluna.

Por exemplo, posso falar: `tabela exemplo`, ou seja, `TB exemplo`, com a coluna, sei lá, `fruta`.

> [!exemplo] Demonstração de `SELECT VALUES`
> Por que isso é legal? Porque eu estou falando o seguinte: esse `Values` eu consigo enxergar exatamente que são duas linhas.
>
> *   `Banana`
> *   `Ameixa`
>
> Se eu tivesse mais uma coluna, por exemplo, um `ID`:
>
> *   `Banana` aqui e um `ID`, por exemplo, `1`.
> *   `Ameixa` aqui e um `ID`, por exemplo, `2`.
>
> É de fato uma tabela, são linhas.

Isso é importante porque, quando eu dou um `insert` aqui, fica muito claro que estou inserindo, na verdade, linhas naquela tabela.

Quando eu rodo um `select` e ele dá um erro, porque se eu passar o mouse, ele vai falar que falta uma coluna. Isso acontece porque aqui tem uma coluna e aqui tem duas. Por exemplo, `fruta` e `id da fruta`.

Ao rodar esse `select`, ele traz para mim uma tabela embaixo. Assim, consigo dar um nome para essas linhas. Eu falo que essas linhas se chamam `tb exemplo`, essa coluna é `fruta` e essa outra é `id da fruta`.

> [!atenção] O `VALUES` é uma ferramenta poderosa para visualização.
> Ele permite que você enxergue e crie linhas de dados de forma explícita, facilitando muito a compreensão do processo de inserção.

### Usando `SELECT` para Inserir

Quando aprendi, eu queria ter aprendido dessa maneira. O `Values` mostra que são linhas, criando linhas para mim.

Inclusive, consigo dar esse `Select` como exemplo, o que pode facilitar um pouco a mente de quem está aprendendo.

Quando damos o `insert into` automaticamente, estou falando que estou inserindo isso. Por exemplo, se tivesse uma coluna `id`, eu estou pegando esses valores e jogando no `insert`.

É possível usar um `select` de uma tabela para inserir em outra. Pensa comigo: se eu der um `select`, olha só que legal...

`⏱ 11:20`

`Select` nome from `tbalunos`. O que vai acontecer aqui? Ele vai me trazer somente a coluna `nome` da tabela `tbalunos`, com todas as linhas ali embaixo.

### Usando `SELECT` em `INSERT`

Se eu der um `INSERT`, olha aqui. Se eu falar o seguinte: insira na `dbo.tbalunos`, coloque na coluna `nome`, e eu colocar esse `select` aqui embaixo, o que vai acontecer?

Esse `select` me retorna os dados. Se eu falar `insira na dbo.tbalunos`... `tbalunos` isso aqui, ele aceita porque eu estou dizendo: pegue essas linhas e jogue na tabela.

> [!exemplo] Inserindo dados via `SELECT`
> O comando `INSERT` aceita receber dados de outra tabela.
> Ao usar um `SELECT` dentro do `INSERT`, você está dizendo ao banco de dados para:
> 1. Executar o `SELECT` (que retorna um conjunto de linhas).
> 2. Pegar essas linhas retornadas.
> 3. Inseri-las na tabela de destino (`dbo.tbalunos`).

### Comandos de Manipulação de Dados

Agora que aprendemos a dar um `insert into`, vamos aprender a deletar essa tabela inteira. Vamos aprender o `delete`, porque já que a gente sujou toda a tabela, eu vou dar um `delete` aqui, para que a gente possa limpar.

O `delete` é simples de ser utilizado, mas tem que tomar cuidado.

> [!atenção] Cuidado com o `DELETE`
> Se você der um `delete` por exemplo `from db.tbalunos`, você vai apagar todas as linhas.

### Usando a Cláusula `WHERE`

É por isso que a gente vai aprender mais sobre a condição. Como eu dou regras?

Ou seja, eu quero apagar todas as linhas onde o `nome` é igual a `ameixa`. Eu quero selecionar todas as linhas onde o `nome` é `ameixa`.

Vamos usar isso no `select` primeiro para ficar claro.

`Select all from dbo.tbalunos where nome igual 'ameixa'`

Olha só: pegue todo mundo da `dbo.tbalunos` onde o `nome` é `ameixa`. Quando eu der um `f5` aqui, ele trouxe todas as linhas cujo `nome` é `ameixa`.

O `where` aqui simplesmente coloca cláusulas para eu falar: eu quero todo mundo cujo `nome` é...

`⏱ 15:00`

ameixa. Se eu quisesse pegar todo mundo cujo nome é `ameixa` e também que não tenha rede social nula, eu poderia colocar: `o nome é ameixa and a sua rede social and not sua rede social`.

Eu quero pegar todo mundo cujo nome é `ameixa` e a sua rede social não é nula. Quando o `select` é executado, ele trouxe apenas essa linha, somente essa linha da tabela, onde o nome é igual `ameixa` e a rede social não é nula.

### Cláusulas `WHERE` e Operações de Dados

Explorar mais sobre cláusulas `WHERE` é um aquecimento para entender que, quando eu vou usar o `delete from`, eu tenho que colocar um `where`, sempre.

Uma coisa legal é que, antes de você sair deletando coisas, você pode dar um `select` e reaproveitar esse `where`.

Vamos supor que eu queira apagar todos os valores que tenham a rede social nula. Eu quero apagar todo mundo da minha tabela que tenha a rede social nula.

Como iniciante, o procedimento mais seguro é:

1.  Primeiro, eu dou um `select` para ver o que será afetado.
2.  Eu seleciono todo mundo que tem a rede social nula:
    `select * from tb alunos where sua rede social is null`
3.  Ao rodar o `f5`, peguei todas as linhas que eram nulas. Eu verifico se é isso mesmo que eu quero.

> [!exemplo] Processo de Segurança em `DELETE`
> Para garantir que a operação de exclusão está correta, o processo é:
> 1.  **Verificação:** Rodar um `select` com a cláusula `WHERE` desejada.
> 2.  **Confirmação:** Verificar se o resultado do `select` corresponde exatamente aos registros que devem ser apagados.
> 3.  **Execução:** Rodar o `delete from` com a mesma cláusula `WHERE`.

Quando eu der o `delete from`, ele vai deletar exatamente o que viria no `select`. É isso que você tem que entender no `delete`.

A mesma lógica se aplica ao `update`. Se eu colocar esse `where` (Ctrl C, Ctrl V), eu estou falando o seguinte: eu vou deletar exatamente aquilo. Quando eu uso o `select`, eu estou vendo; se eu uso o `delete`, ele vai apagar.

É muito mais fácil primeiro dar um `select` para garantir que o seu `select` está funcionando e que é isso que você quer apagar.

Basta eu rodar o `delete` agora. Após o `delete`, se eu olhar a tabela `tbalunos` com `select * from dbo.tbalunos`, vou notar que as linhas que tinham a rede social nula não existem mais.

Esse método de testar com `select` antes de dar o `delete` pode ser usado também para o `update`. Se eu quiser atualizar, eu também posso fazer a mesma coisa: testar com `select` para ver quem virá, e depois dar o `update`.

### Riscos de Operações sem Condição

> [!atenção] Perigo de Operações sem `WHERE`
> Se eu der um `delete` sem `where` (ou rodar a linha sem querer), ele vai apagar a sua tabela inteira, todas as linhas.
>
> Da mesma forma, o `select * from` sem o `where` traz tudo.
>
> Se eu der um `update` sem o `where`, sem uma condição, ele vai fazer para tudo. Por isso, é crucial tomar cuidado.

`⏱ 18:40`

> [!atenção] Segurança ao escrever comandos DML
> Para quem está começando, tome muito cuidado com a sintaxe dos comandos:

- Nunca escreva o seu `air` na linha de baixo.
- Nunca escreva o seu `air` sem deixá-lo junto com a tabela ou escreva tudo em uma linha só.

Isso é crucial porque, se você sem querer executar esta linha, vai apagar a tabela inteira.

Sempre escreva o começo do seu `delete` com o `where`.

### Boas Práticas na Execução de Comandos

Quando era iniciante, eu não tinha esse costume, mas o método recomendado é:

1.  Escreva o `where` primeiro.
2.  Escreva o `select` primeiro.
3.  Depois, escreva o seu `delete` ou o `update`.

Isso é feito para evitar que você escreva `delete from Tabela` e, se alguém esbarrar na sua mão e você der um `F5`, a tabela será perdida.

**Dica:** Primeiro teste no `select`, depois coloque o seu `delete` ou seu `update`.

### Finalizando o Aprendizado de DML

Vamos finalizar o aprendizado de DML, que é aprender sobre o `update`.

Já sabemos inserir e selecionar, e conseguimos deletar linhas. Mas, se eu quiser atualizar, por exemplo, eu quero pegar todo mundo que tem o nome "banana" e quero trocar a rede social para nulo, ou seja, limpar, quero que fique nulo todas as linhas cujo nome é "banana".

Antes de aprender o `update`, lembre-se que, tanto para `delete` quanto para `update`, você pode primeiro selecionar para testar sua cláusula `where` antes de executar a operação.

#### Testando a Cláusula `WHERE` com `SELECT`

Para ver quem queremos trazer todas as linhas cujo nome é "banana", fazemos o seguinte:

```sql
select * from db.alunos where nome = 'banana';
```

### Atualizando Dados com `UPDATE`

Para atualizar as linhas, nós usamos a cláusula `update`.

> Para atualizar, nós usamos a cláusula `Update`, e colocamos a tabela.
> Exemplo: `db.alunos`.
> O comando é estruturado assim:
> 1.  `UPDATE` (a instrução).
> 2.  A tabela (`db.alunos`).
> 3.  `SET` (a coluna que será alterada).
> 4.  O novo valor (nulo, neste caso).
> 5.  `WHERE` (a condição de filtro).

No exemplo, eu quero atualizar colocando, setando a coluna `rede_social` igual a nulo. Depois vem o `where`, onde eu só coloco `onde o nome é igual` a "banana".

> [!exemplo] Atualização de Linhas
> Se eu ler isso, fica claro que a SQL é falada, é muito tranquilo. Não é igual a programar em linguagens complexas, como C ou Pass, que realmente exigem quebrar a cabeça.

Basicamente, você está falando para o SQL o que você quer fazer:

> Eu quero atualizar essa tabela, setando a sua `rede_social` para ser igual a nulo, onde o nome for igual a "banana".

Quando eu rodo o comando, ele coloca nulo onde o nome é igual a "banana" nessa tabela. Ao dar um `F5` e rodar um `select all`, ele confirma que o valor foi colocado como nulo. É possível colocar múltiplas colunas.

`⏱ 22:40`

ele vai colocar nulo, onde o nome é igual a `banana` nessa tabela. Vamos dar um `F5`. Uma linha afetada. Se eu desse `SELECT` novamente aqui, um `SELECT ALL FROM F5`, ele colocou nulo aqui, e eu posso colocar múltiplas colunas.

### Atualizando e Concatenando Dados

Essa tabela não tem, mas eu podia colocar. Era para colocar sua rede social igual a nulo, certo? Eu quero setar que a sua rede social é igual a nulo e coloco vírgula. E eu quero colocar que o nome vai ser igual ao próprio nome concatenado com a letra, com a letra. Não colocar concatenado com o espaço é bom.

Olha só, além de trocar sua rede social para nulo, agora vou pegar o próprio nome da coluna e adicionar e concatenar com a palavra. Não é com a frase, é bom.

Quando eu vou dar novamente esse `UPDATE`, ele deu um erro para mim. Aqui é mais no caso, porque eu tenho que somar aqui os dois tipos de texto. Foi um erro besta aqui, mas vamos lá, vamos de novo. Coloco um `F5`, agora sim foi.

Eu falei que eu quero pegar o nome e adicionar o "é bom". Vamos ver o que aconteceu lá na tabela.

`SELECT FROM F5`

Olha aqui, `banana é bom`.

### Alterações em Colunas

Eu posso fazer mais de uma alteração. Posso adicionar um texto. Posso colocar para maiúsculo, por exemplo.

Agora eu quero pegar o nome apenas dessa linha e colocar para maiúsculo. Vou pegar e falar que o nome vai ser igual a `UPPER(Nome)`. Vou colocar para maiúsculo.

Quando eu rodar isso aqui, `F5`, zero linhas afetadas. Porque eu mudei o nome, eu fui burro agora, porque não tem mais ninguém com isso. Zero linhas afetadas, é claro. Não tem mais ninguém com o nome `banana`. Agora o nome é `Banana é bom`.

Então vamos usar o `ID` aqui. Quero pegar o `ID` igual a 2, aí ele vai direto nessa linha aqui, `ID` igual a 2. Quando eu rodar esse `UPDATE`, `F5`, uma linha afetada. Agora deu certo.

Vamos dar o `SELECT ALL` de novo. `F5` aqui, `banana é bom` em maiúsculo.

Eu posso atualizar usando o próprio valor da coluna. Eu posso atualizar várias colunas ao mesmo tempo.

### Cuidado com a Cláusula WHERE

Obviamente, cuidado novamente com o `WHERE`. Porque se eu tiro este `WHERE`, vamos fazer esse exemplo aqui só para ficar claro.

Vou colocar todos os nomes para maiúsculo agora. O que eu vou fazer? Vou apagar esse `WHERE` ou vou executar desse jeito?

Se eu executar desse jeito aqui, eu esqueço de executar o erro. Pode acontecer sem querer. Você pode fazer sem querer. Eu estou atualizando a minha tabela, colocando o nome sendo igual ao maiúsculo do nome em todas as linhas da tabela, porque não tem o `WHERE` aqui.

O que selecionado no meu `F5` não tem o erro. Então quando eu der um `F5` aqui, todas as linhas da minha tabela... vai ficar maiúsculo.

`F5`: Três linhas afetadas.

Ou seja, a tabela toda. Quando eu rodar esse `SELECT` aqui, `SELECT Tudo` maiúsculo. Ou seja, o `UPDATE` atualizou tudo.

> [!atenção] Cuidado com a cláusula `WHERE`. Se você a remover em um `UPDATE`, o comando será executado em *todas* as linhas da tabela, sem restrições, e todos os dados serão alterados.

### Conclusão da Aula

Para finalizar essa aula, quero explorar um pouquinho mais o `SELECT` aqui com vocês bem rapidamente nas tabelas que a gente importou.

O que eu queria dizer para vocês é que o que você viu aqui de `INSERT`, `DELETE`, `UPDATE` é basicamente muito do que você usa no dia a dia mesmo. Tem coisas muito complexas que dá para fazer que você vai ir aprendendo comigo aqui no canal, que vai avançar muito.

Esse basicão e o `SELECT` basicão das próximas aulas, que a gente vai explorar mais:

- Tipos de dados;
- `WHERE` as condições;
- `JOINs`.

Isso é 90% do seu dia a dia, até mais de 90%. Todo o resto é mais avançado, complexo, é para problemas específicos que você vai...

`⏱ 26:20`

tendo aí ao longo da sua jornada usando SQL, mas esse 90% já é o suficiente para a maioria das pessoas, é o que elas precisam no dia a dia. É por isso que estou trazendo um curso básico aqui para vocês.

Conta com o seu like, sua inscrição e a ajuda para compartilhar. Posta lá no LinkedIn que você está acompanhando este curso para eu saber quem você é, conhecer um pouco mais de você e também você me ajuda a compartilhar esse conteúdo. Todo mundo vai ver que você está se dedicando, e isso é mais um aprendizado na sua carreira.

### Explorando o `SELECT`

Vamos explorar aqui mais o `SELECT`. Como eu disse, nas próximas aulas a gente vai focar muito nisso. Vamos começar nessa aula.

Vou abrir uma nova consulta. Vou dar um `SELECT *` aqui.

```sql
SELECT * FROM sales.LT
```

O nome aqui é `Customer Address`. Dou um `F5` e temos aproximadamente 400 linhas.

No entanto, eu não quero o `Customer Address`. Vou alterar para `Address`.

### Usando Aliases (`AS`)

Nessa tabela, por exemplo, quero pegar todo mundo que é da cidade de Toronto. Como eu faço isso?

Se eu tentar escrever `city`, ele aparece, mas aparece um monte de coisa junto. Lembre-se do que ensinei: o **alias**, o apelido.

Sempre coloque um apelidinho. Por exemplo, `S` para `Address`.

Vou aqui e escrever `AS` e depois `ad`.

```sql
ad.
```

Olha como facilita para a gente, para não ter que ficar decorando a coluna da tabela. Imagina se você tivesse que decorar todas as colunas de todas as tabelas? É muita coisa.

Dá um nome, `ad`, e facilitou muito.

Vou para cima, vou para baixo e coloco aqui:

```sql
sit = 'Toronto'
```

Vamos dar um `F5` e trouxe todo mundo que é da cidade de Toronto.

> [!exemplo] O uso de Alias
> O alias permite simplificar nomes longos de colunas ou tabelas. Em vez de referenciar a coluna completa (`Customer Address`), podemos dar um apelido curto (`ad`). Isso torna o código mais limpo e fácil de ler, evitando que tenhamos que decorar nomes extensos de colunas.

### Filtragem Avançada com `WHERE`

Eu quero melhorar mais. Quero ver todo mundo que foi cadastrado no ano de 2005. Eu tenho aqui o `Modified Date` e quero saber todo mundo que foi criado ou modificado na data de 2005.

Vim aqui e coloquei: além de ser da cidade de Toronto, eu quero que também seja...

> [!atenção] Combinando Condições
> Para filtrar dados, usamos a cláusula `WHERE`. Quando precisamos aplicar múltiplas condições (ex: cidade = Toronto **E** ano <= 2005), combinamos essas condições usando operadores lógicos (`AND`, `OR`).

Para explorar um pouco mais, usamos a função de data. O ano do `ad.modifyDate` é igual a 2005 ou menor que 2005.

```sql
ad.modifyDate <= 2005
```

Essas são as pessoas que foram cadastradas no ano de 2005 para baixo. Elas também são da cidade de Toronto.

Eu poderia falar: não quero pegar só quem é de Toronto e tem um ano menor ou igual que 2005. Eu quero pegar todo mundo que é de Toronto e tem um ano menor ou igual que 2005 **ou** também mora, sei lá, numa outra cidade.

[inaudível]

`⏱ 30:00`

em Round Rock.

### Testando a Lógica de Query com `OR`

A partir da cidade de Toronto, quero pegar todo mundo que é de Toronto e o ano é menor ou igual a 25, ou só mora em Round Rock, independente da sua data de modificação. A condição é: `Or Ad.City Igual a Round Rock`.

Ao rodar essa `query`, é interessante notar que ela trouxe todo mundo que é de Toronto e a data é menor que 2005, e também trouxe a pessoa que mora em Round Rock.

Para explorar o conceito, vamos pegar outro exemplo. Além de Round Rock, podemos incluir outra cidade, como Richmond.

### Explorando Múltiplas Condições

Vamos rodar a query para incluir Richmond. O resultado é: todo mundo que é de Toronto e tem o ano menor ou igual a 2005, ou tem a cidade Round Rock, ou tem a cidade Richmond.

Ao analisar os dados, percebemos que, em 2007, a cláusula para Richmond não entra.

> [!exemplo] A Estrutura Lógica da Query
> O SQL exige que a condição seja: (Toronto E Ano < 2005) OU (Cidade = Round Rock, independente da data de modificação) OU (Cidade = Richmond, independente da data de modificação).

### A Importância da Ordem e dos Parênteses

É crucial explorar essas cláusulas para entender que a lógica pode ser "isso, é isso, ou somente aquilo, ou somente aquilo".

> [!atenção] O Poder dos Parênteses
> Os parênteses são importantíssimos. Ao fechar a cláusula, estamos definindo o que pode dar verdadeiro ou falso.

A condição de verdadeiro ou falso será explorada mais adiante, com calma. Por fim, eu gostaria de trazer aqui para vocês irem se acostumando com as cláusulas de `SELECT`, principalmente a colocação do alias.

Vou encerrar a aula por aqui.

## Relacionado

- [[linguagem-de-definicao-de-dados-ddl-e-linguagem-de-manipulacao-de-dados-dml]]
- [[jornada-da-formacao-sql-database-specialist]]
- [[modelagem-de-dados-implementacao-de-entidades-e-relacionamentos-com-sql]]
- [[sgbd-linguagens-interfaces-e-ambientes]]

---

## Revisão da transcrição

<details><summary>2 frase(s) descartadas como ruído de vídeo (inscrição, saudação, despedida)</summary>

- Sejam muito bem-vindos aqui ao meu canal, meu nome é Runevico e nesse vídeo nós vamos aprender sobre DML e DQL, que é aí o Insert, Update, Delete e também depois vamos entrar novamente aí no Select.
- eu estou pegando linhas e jogando na tabela, então se eu rodar isso aqui ele vai duplicar, 5 linhas afetadas, se eu der um select all from tb alunos Ele duplicou tudo Duplicou tudo Ele pegou aquelas linhas ali E jogou de volta Então fica muito mais fácil Entender o insert Eu estou inserindo linhas Isso aqui Por isso que quando eu dou values Na verdade eu estou criando linhas Escrevendo na mão, essas linhas, pra facilitar porque eu quero inserir, por exemplo aqui, João, então eu crio essas linhas e insiro na tabela show, então insert então, basicamente o que você tem que saber é isso, que eu posso inserir valores na mão que eu tô criando linhas na mão ou eu posso inserir linhas de outra tabela aqui, então eu posso dar um select um aspecto numa outra tabela trazer essas linhas jogar essas linhas usando insert into fechou pedir aqui rapidamente só para você deixar o seu like se inscrever aqui no canal se não for inscrito e ajude a compartilhar vocês estão vendo aqui que o conteúdo é de qualidade e totalmente gratuito então requer uma dedicação nossa aqui de produzir editar então eu preciso muito da sua ajuda para ir longe organicamente, então pega aqui esse conteúdo, compartilha bastante aí e se possível, me siga no Instagram arroba ronavico, o link aqui na descrição e também se quiser apoiar financeiramente um valor super baixo, um cafezinho por mês pra apoiar a gente aqui, a continuar com esses conteúdos, você pode virar membro aqui do canal, bom?

</details>
