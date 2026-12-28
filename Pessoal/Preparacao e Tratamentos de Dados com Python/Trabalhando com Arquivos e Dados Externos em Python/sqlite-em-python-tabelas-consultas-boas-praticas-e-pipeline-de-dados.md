---
titulo: "SQLite em Python: tabelas, consultas, boas práticas e pipeline de dados"
tags: [python, banco-de-dados, sql, dados, automacao, dml]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 6
conceitos: [Banco de dados, SQLite e módulo sqlite3, Conexão e cursor, Criação de tabelas com CREATE TABLE, Inserção e consulta com INSERT INTO e SELECT, Confirmação de alterações com commit, Boas práticas de segurança e integridade, Pipeline de dados]
---

# SQLite em Python: tabelas, consultas, boas práticas e pipeline de dados

> [!resumo] Do que se trata
> A aula explica o que é um banco de dados e mostra como usar o SQLite em Python, da importação do módulo sqlite3 à criação da conexão, do cursor e da tabela. Em seguida, ensina a inserir registros com INSERT INTO, confirmar alterações com commit e consultar dados com SELECT e fetchall. Por fim, apresenta boas práticas de segurança e integridade, a automatização de importação e exportação e um pipeline que lê um CSV, processa as informações e salva um relatório em JSON.

## Para lembrar

- **O módulo sqlite3 já vem na biblioteca padrão do Python, e sqlite3.connect("dados.db") cria o banco se o arquivo não existir ou se conecta a ele, sem substituí-lo, se já existir.**
- **O cursor é o objeto que envia os comandos para o banco de dados e recebe os resultados dessas operações.**
- **CREATE TABLE define a tabela e suas colunas com os tipos, como nome TEXT e idade INTEGER, e o commit da conexão confirma as alterações no banco.**
- **SELECT * FROM usuarios consulta todas as colunas da tabela usuarios, e o fetchall dá acesso aos registros retornados.**
- **Um pipeline automatiza a importação, a exportação e a geração de relatórios: parte de pessoas.csv, processa as informações e salva o resultado em relatório.json.**

## O que esta nota responde

- Como crio um banco de dados SQLite e uma tabela usando Python?
- Como insiro e consulto dados em uma tabela do SQLite pelo Python?
- Como funciona um pipeline que lê um CSV, processa os dados e gera um relatório em JSON?

## Conceitos

**Banco de dados** · **SQLite e módulo sqlite3** · **Conexão e cursor** · **Criação de tabelas com CREATE TABLE** · **Inserção e consulta com INSERT INTO e SELECT** · **Confirmação de alterações com commit** · **Boas práticas de segurança e integridade** · **Pipeline de dados**

## Mapa da aula

| Assunto | Prova |
|---|---|
| SQLite: conexão, tabela, inserção e consulta | ▪▪ |
| Leitura de registros, boas práticas, pipeline | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Banco de dados** | Sistema que permite guardar, organizar e acessar dados de maneira estruturada. |
| **Cursor** | Objeto responsável por enviar os comandos para o banco de dados e depois receber os resultados dessas operações. |
| **Automatizar a importação e a exportação** | Fazer com que os dados sejam processados automaticamente. |

## Pegadinhas

- Conectar a um banco já existente não substitui o arquivo; quem substituía o conteúdo era o write.
- sqlite3.connect não exige que o arquivo já exista: se não existir, o banco é criado automaticamente; se existir, o programa só se conecta a ele.
- A conexão liga o programa ao arquivo do banco; o cursor é quem envia os comandos e recebe os resultados.
- O commit é função da conexão, não do cursor, e confirma as alterações feitas no banco.
- No SELECT * FROM usuarios, o asterisco seleciona todas as colunas; quem indica a tabela é o FROM.
- CREATE TABLE cria a estrutura da tabela, com suas colunas; INSERT INTO é que grava os valores nela.

## Teste-se

> [!question]- Por que o SQLite é prático de usar em Python?
> Porque o módulo sqlite3 já vem incluído na biblioteca padrão do Python.

> [!question]- O que acontece ao executar sqlite3.connect("dados.db")?
> Estabelece-se a ligação entre o programa e o arquivo do banco. Se o arquivo não existir, o banco é criado automaticamente; se existir, o programa se conecta a ele sem substituí-lo.

> [!question]- Para que serve o commit?
> É a função da conexão que confirma as alterações feitas no banco.

> [!question]- Quais colunas e tipos tem a tabela usuarios?
> A coluna nome, do tipo TEXT, que armazena texto, e a coluna idade, do tipo INTEGER, que armazena valores numéricos inteiros.

> [!question]- O que se usa para acessar os registros retornados pelo SELECT?
> O fetchall. No exemplo, ele traz a única informação que tinha sido registrada no banco.

> [!question]- Quais são as etapas do pipeline mostrado no fim da aula?
> Ele parte do arquivo pessoas.csv, processa as informações, gera o resultado e o salva em relatório.json.

## Conteúdo

### O que é um banco de dados

Depois de aprender a salvar dados em arquivos, como `txt`, `csv` ou `json`, é importante conhecer outra forma de armazenamento: os bancos de dados.

Os arquivos são muito úteis para guardar dados simples. Já os bancos de dados são projetados especificamente para armazenar grandes volumes de informações.

> [!definicao] Banco de dados
> Sistema que permite guardar, organizar e acessar dados de maneira estruturada.

A diferença está na organização: em vez de armazenar tudo em um único arquivo, o **banco de dados** distribui as informações em tabelas.

### SQLite em Python

Entendido o conceito de banco e por que ele é utilizado, o próximo passo é criar um. O exemplo usa o **SQLite**, que tem uma vantagem prática: o módulo `sqlite3` já vem incluído na biblioteca padrão do Python. Assim como os módulos de JSON e de CSV, ele facilita muito o trabalho.

O caminho completo, da importação à consulta, é este:

```mermaid
flowchart LR
    A["Importar o sqlite3"] --> B["Conectar ao dados.db"]
    B --> C["Criar o cursor"]
    C --> D["Criar a tabela usuarios"]
    D --> E["Confirmar com commit"]
    E --> F["Inserir dados"]
    F --> G["Consultar dados"]
```

#### Importar o módulo

O primeiro passo é importar o `sqlite3`. Esse módulo fornece todas as ferramentas necessárias para criar, acessar e manipular bancos de dados SQLite diretamente a partir do Python.

```python
import sqlite3
```

#### Criar a conexão

Em seguida, cria-se uma **conexão** com o banco de dados por meio do `sqlite3.connect`. Esse comando estabelece a ligação entre o programa e o arquivo do banco, chamado `dados.db`.

```python
conexao = sqlite3.connect("dados.db")
```

O comportamento depende de o arquivo já existir ou não:

- se o arquivo ainda não existir, o banco de dados é criado automaticamente;
- se já existir, o programa simplesmente se conecta ao banco existente.

> [!atenção] Conectar não substitui o arquivo
> Ao contrário do `write`, que substituía o conteúdo do arquivo, a conexão com um banco já existente não o substitui.

#### Criar o cursor

Além da conexão, cria-se um objeto chamado `cursor`.

> [!definicao] Cursor
> Objeto responsável por enviar os comandos para o banco de dados e depois receber os resultados dessas operações.

O **cursor** funciona, portanto, como uma interface que permite ao programa executar as instruções do banco de dados.

### Criar uma tabela

Para criar uma tabela, usa-se um comando muito conhecido, o `CREATE TABLE`. No exemplo, ele indica que se quer criar uma nova tabela chamada `usuarios` dentro do banco de dados.

```sql
CREATE TABLE usuarios (nome TEXT, idade INTEGER)
```

Dentro dos parênteses ficam definidas as colunas que a tabela vai ter:

| Coluna | Tipo | O que armazena |
|---|---|---|
| `nome` | `TEXT` | Texto |
| `idade` | `INTEGER` | Valores numéricos inteiros |

Depois de executar esse comando, utiliza-se a função `commit` da conexão, que confirma as alterações feitas no banco.

```python
conexao.commit()
```

Com isso, a estrutura básica está pronta: há um arquivo de banco de dados, o `dados.db`, e uma tabela dentro dele. Agora já é possível inserir informações nessa tabela.

### Inserir dados

Para inserir informações, utiliza-se o comando `INSERT INTO`, indicando a tabela `usuarios` e os valores a gravar, que no exemplo são Ana e 25.

```sql
INSERT INTO usuarios VALUES ('Ana', 25)
```

Os valores ocupam as colunas correspondentes: no lugar de `nome` entra Ana, e no lugar de `idade` entra 25. Feito isso, as informações ficam registradas no banco de dados.

### Consultar dados

Depois de inserir as informações, o próximo passo é consultá-las. Não é preciso repetir a importação do módulo para isso. A leitura é feita com o seguinte comando, escrito em SQL:

```sql
SELECT * FROM usuarios
```

Cada parte tem um papel:

- `SELECT` é a palavra usada para consultar informações de uma tabela;
- `*` (asterisco) indica que se quer selecionar todas as colunas da tabela.

Já o trecho `FROM USUARIOS` indica que os dados devem ser buscados na tabela chamada `usuarios`.

```sql
SELECT * FROM USUARIOS
```

Depois que esse comando é executado, o banco de dados retorna os registros encontrados. Para acessar esses registros, utiliza-se o `fetchall`. O resultado, neste caso, é a única informação que de fato tinha sido registrada no banco de dados.

### Boas práticas de segurança e integridade

Quem trabalha com dados externos pode encontrar vários problemas:

- arquivos inexistentes;
- dados inválidos;
- arquivos corrompidos;
- erros de leitura.

Por isso é importante aplicar **boas práticas**, que serão aprendidas ao longo do curso, para que o sistema seja seguro e confiável. Por exemplo:

- verificar se o arquivo existe;
- tratar erros;
- validar dados.

De forma muito simples, um código com esses cuidados verifica, por exemplo, se há algum valor inválido e se há problema com os arquivos. Aqui, ele serve apenas como uma primeira amostra do assunto.

### Automatização de importação e exportação

Automatizar a importação e a exportação significa fazer com que os dados sejam processados automaticamente. Isso facilita o trabalho, porque evita ter de adicionar tudo manualmente no código.

Com a automatização, é possível:

- ler o arquivo de vendas todos os dias;
- processar os dados;
- gerar o relatório.

Também é possível escolher de quanto em quanto tempo o sistema deve fazer isso. Vale rodar o código de exemplo da aula e tentar entender o que está acontecendo nele, mas o importante, desde já, é saber que esse tipo de instrução existe e deve ser utilizado.

### Pipeline: juntando tudo o que foi visto

A aula começou pelos tipos de arquivos, passou pela criação deles e mostrou a importância de cada um: o CSV, o JSON, o TXT e também o banco de dados.

> [!atenção] Importante memorizar
> Podemos automatizar tanto a importação quanto a exportação e a geração de relatórios. Para isso, utilizamos o que se chama de **pipeline**.

A parte final do código tem exatamente o que já foi visto, só que combinando um pouco mais os elementos. Ela parte do arquivo `pessoas.csv`, processa as informações, gera o resultado e o salva em `relatório.json`:

```mermaid
flowchart LR
    A["pessoas.csv"] --> B["Processar as informações"]
    B --> C["Gerar o resultado"]
    C --> D["Salvar em relatório.json"]
```

O relatório pode ser visualizado dentro do próprio Google Colab e mostra o total de vendas: 83. Assim como ele, todos os arquivos usados ao longo da aula foram gerados e ficaram salvos no Google Colab.

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `comit → commit`
