---
titulo: "SQLite com Python e agendamento de scripts com cron jobs"
tags: [python, automacao, banco-de-dados, sql, dados, caso-pratico]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 7
conceitos: [Conexão com banco SQLite, Cursor, Commit, Marcadores de posição em SQL, Encerramento da conexão, Agendamento de tarefas, Módulo datetime, Cron job]
---

# SQLite com Python e agendamento de scripts com cron jobs

> [!resumo] Do que se trata
> A aula mostra como usar o SQLite em Python para criar um banco e uma tabela, confirmar alterações com commit, inserir e consultar usuários e fechar a conexão. Em seguida, apresenta o agendamento de tarefas, com o módulo datetime para registrar o horário de execução e os cron jobs para rodar scripts automaticamente. Por fim, monta uma função que gera um relatório de vendas e explica o fluxo prático da automação: criar o script, criar o cron job no servidor e deixar o cron verificar e executar.

## Para lembrar

- **`CREATE TABLE IF NOT EXISTS` cria a tabela apenas se ela ainda não existir, evitando erro quando ela já foi criada; `conn.commit()` confirma e salva as alterações no banco.**
- **No `INSERT INTO usuarios VALUES (?, ?)`, os `?` são marcadores de posição: os valores são passados separadamente, em uma tupla como `("Ana", 25)`.**
- **`conn.close()` libera os recursos alocados para a comunicação com o banco; conexões abertas sem necessidade podem causar problemas em aplicações maiores.**
- **`datetime.now()` retorna a data e o horário atuais do sistema no momento em que o script é executado, incluindo frações de segundo.**
- **Um cron job usa cinco unidades de tempo: o valor `8` na segunda posição indica execução às 8 da manhã, e os asteriscos nas posições de dia, mês e dia da semana indicam todos os dias.**

## O que esta nota responde

- Como crio uma tabela, insiro e consulto dados no SQLite usando Python?
- Por que preciso usar commit e fechar a conexão com o banco?
- Como faço um script Python rodar sozinho todos os dias às 8 da manhã com cron?

## Conceitos

**Conexão com banco SQLite** · **Cursor** · **Commit** · **Marcadores de posição em SQL** · **Encerramento da conexão** · **Agendamento de tarefas** · **Módulo datetime** · **Cron job**

## Mapa da aula

| Assunto | Prova |
|---|---|
| SQLite com Python e agendamento | ▪▪ |
| Datetime, expressão cron e relatório | ▪▪ |
| Automação com script e cron job | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Cursor** | O objeto responsável por executar os comandos SQL. |
| **Cron** | Sistema que permite executar comandos ou scripts automaticamente em horários definidos. |
| **Cron job** | Configuração responsável por dizer ao sistema quando o script deve ser executado. |
| **Agendamento de tarefas** | Em vez de rodar um script manualmente toda vez, configuramos um sistema para executá-lo em horários específicos. |
| **Módulo datetime** | Permite trabalhar com datas e horários em Python. |

## Pegadinhas

- Cron é o sistema que fica rodando em segundo plano e executa as tarefas; cron job é a configuração que diz quando o script deve ser executado.
- O script Python contém o trabalho a ser feito; o cron job só define quando esse trabalho acontece.
- conn.commit() confirma e salva as alterações no banco; conn.close() encerra a conexão e libera os recursos.
- A conexão (conn) é feita com o arquivo do banco; quem executa os comandos SQL é o cursor, criado a partir dela.
- Em 0 8 * * *, o 8 que indica as 8 da manhã está na segunda posição, não na primeira.
- No INSERT INTO usuarios VALUES (?, ?), os valores não vão direto na string: os ? são marcadores de posição e os dados são passados separadamente, em uma tupla.

## Teste-se

> [!question]- O que acontece se o arquivo do banco SQLite ainda não existir ao abrir a conexão?
> Ele é criado automaticamente.

> [!question]- Para que serve o IF NOT EXISTS no CREATE TABLE?
> Faz com que a tabela seja criada apenas se ainda não existir. Isso ajuda a evitar erros caso ela já tenha sido criada anteriormente.

> [!question]- Por que fechar a conexão com conn.close()?
> Porque uma conexão aberta mantém recursos alocados, que podem continuar ocupados de forma desnecessária e causar problemas em aplicações maiores. Fechar libera esses recursos e finaliza a comunicação de forma mais segura.

> [!question]- O que significa a expressão cron 0 8 * * *?
> Que a tarefa será executada todos os dias às 8 da manhã. Os asteriscos indicam que isso vale independentemente do mês, do dia ou do dia da semana.

> [!question]- O que datetime.now() retorna e por que é útil em scripts automatizados?
> Retorna a data e o horário atuais do sistema no momento da execução. Registrar esse horário ajuda a verificar se tudo está funcionando corretamente.

> [!question]- Como o cron sabe a hora de executar um script?
> Ele roda em segundo plano no sistema operacional e verifica constantemente se há tarefa agendada para aquele momento. Quando chega o horário definido, o sistema executa automaticamente o comando especificado.

## Conteúdo

### Criando o banco de dados e a tabela com SQLite

A primeira parte do código prepara o banco de dados: importa o módulo SQLite, abre uma conexão e cria a tabela que vai guardar as informações.

A **conexão** é feita com o arquivo de dados do banco. Se esse arquivo ainda não existir, ele é criado automaticamente. A conexão fica armazenada na variável `conn`.

A partir da conexão, cria-se um cursor:

```python
cursor = conn.cursor()
```

> [!definicao] Cursor
> O objeto responsável por executar os comandos SQL.

#### O comando de criação da tabela

Na sequência, o cursor executa o comando SQL que cria a tabela `usuarios`:

```sql
CREATE TABLE IF NOT EXISTS usuarios (
    nome TEXT,
    idade INTEGER
)
```

O `CREATE TABLE` indica que queremos criar uma tabela no banco de dados. Já o `IF NOT EXISTS` faz com que ela seja criada apenas se ainda não existir. Essa verificação ajuda a evitar erros caso a tabela já tenha sido criada anteriormente.

Dentro da definição da tabela, são especificadas duas colunas, que vão armazenar as informações dos usuários:

| Coluna | Tipo |
|---|---|
| `nome` | texto |
| `idade` | inteiro |

#### Confirmando as alterações

Após executar o comando, utilizamos o `commit`:

```python
conn.commit()
```

> [!atenção] Não pule o `commit`
> Esse passo é bem importante porque confirma as alterações feitas no banco de dados, garantindo que a tabela seja criada e realmente salva.

Por fim, um `print` exibe uma mensagem para verificar se tudo funcionou corretamente.

### Inserindo usuários na tabela

Com a tabela pronta, já é possível inserir usuários no banco de dados. Para isso, usamos novamente o objeto `cursor`, agora executando o comando `INSERT INTO`, que adiciona um novo registro à tabela `usuarios`:

```sql
INSERT INTO usuarios VALUES (?, ?)
```

Os símbolos de interrogação funcionam como **marcadores de posição**. Em vez de colocar os valores diretamente na string, passamos os dados separadamente, em forma de tupla:

```python
("Ana", 25)
```

Nesse exemplo, cada valor da tupla vai para uma coluna:

- `Ana` é inserida na coluna `nome`;
- `25` é inserido na coluna `idade`.

Ao final, o código também exibe uma mensagem.

### Consultando os dados

Para visualizar se a inserção deu certo, selecionamos todas as informações da tabela `usuarios`:

```sql
SELECT * FROM usuarios
```

O resultado retornado é `Ana` e `25`, justamente o registro que acabou de ser inserido.

### Fechando a conexão

Depois de realizar as operações de criação, inserção e leitura, é importante encerrar a conexão corretamente:

```python
conn.close()
```

Quando abrimos uma conexão com o banco de dados, o sistema mantém recursos alocados para essa comunicação. Se a conexão não for fechada, esses recursos podem continuar ocupados de forma desnecessária, o que pode, inclusive, causar problemas em aplicações maiores.

Com o `conn.close()`, informamos ao Python que não é mais preciso acessar o banco naquele momento e que o trabalho foi concluído com sucesso. Assim, os recursos são liberados e a comunicação com o banco é finalizada de uma forma mais segura.

### Scripts programados e agendamento de tarefas

Depois de aprender a coletar, processar e armazenar os dados, surge a necessidade de executar esses processos automaticamente. É para isso que serve o **agendamento de tarefas**: em vez de rodar um script manualmente toda vez, configuramos um sistema para executá-lo em horários específicos.

> [!exemplo] O arquivo de vendas da meia-noite
> Uma empresa precisa, todos os dias à meia-noite, ler um arquivo de vendas, processar os dados, atualizar um banco de dados e gerar um relatório.
> Tudo isso pode ser feito sem necessariamente haver intervenção humana, apenas com o script agendado.

```mermaid
flowchart LR
    A["Todos os dias à meia-noite"] --> B["Ler o arquivo de vendas"]
    B --> C["Processar os dados"]
    C --> D["Atualizar o banco de dados"]
    D --> E["Gerar o relatório"]
```

Por isso, esse tipo de automação é essencial quando trabalhamos com dados que precisam ser atualizados constantemente.

Um exemplo desse tipo de automação é um script que permite saber quando ele próprio foi executado. Esse registro de horário é o ponto de partida para gerar um relatório automático.

### Registrando o horário de execução com `datetime`

O **módulo `datetime`** permite trabalhar com datas e horários em Python. Ele ainda não tinha sido utilizado até aqui e, neste script, serve para descobrir o momento da execução.

Para isso, utiliza-se `datetime.now()`, que retorna a data e o horário atuais do sistema no momento em que o script está sendo executado. Depois, um `print` exibe essa informação:

```python
from datetime import datetime
print("Script executado em:", datetime.now())
```

A saída mostra uma data e um horário completos, com:

- ano, mês e dia;
- hora, minutos e segundos;
- até frações de segundos.

Esse tipo de informação é bem útil em scripts automatizados. Quando o pipeline de dados roda automaticamente, ele registra o horário da execução, o que ajuda a verificar se tudo está funcionando corretamente.

Em sistemas mais avançados, essas informações podem até ser armazenadas em logs, bancos de dados e outros destinos. Assim, elas ajudam a acompanhar o funcionamento do sistema ao longo do tempo.

### Agendando tarefas com cron jobs

Além de registrar quando um script rodou, é possível definir quando ele deve rodar. Para isso existem os cron jobs.

> [!definicao] Cron
> Sistema que permite executar comandos ou scripts automaticamente em horários definidos.

O **cron** funciona com base em uma expressão de tempo, que especifica quando a tarefa deve ser executada. No exemplo da aula, a expressão que define o agendamento de um script Python é:

```bash
0 8 * * *
```

Essa expressão é composta por cinco partes, que representam cinco unidades de tempo diferentes. Apesar da aparência, é bem tranquila de implementar:

- o valor `8`, na segunda posição, indica que a execução será às 8 da manhã;
- os asteriscos indicam que a tarefa será executada todos os dias, independentemente do mês, do dia ou do dia da semana.

### Gerando um relatório de vendas

Já o código que acompanha o exemplo cria uma função chamada `gerar_relatorio`. Ela representa um pequeno processo de análise de dados, semelhante ao que seria feito em um pipeline automatizado.

```python
from datetime import datetime

def gerar_relatorio():
    vendas = [120, 200, 150, 300]
    total = sum(vendas)
    agora = datetime.now()
    print("Relatório gerado em:", agora)
    print("Total de vendas:", total)

gerar_relatorio()
```

A função trabalha em quatro etapas:

```mermaid
flowchart LR
    A["Criar a lista vendas"] --> B["Somar com sum(vendas)"]
    B --> C["Obter data e hora com datetime.now()"]
    C --> D["Exibir horário e total com print"]
```

Primeiro, ela cria uma lista chamada `vendas`, com alguns valores numéricos. Esses valores representam, por exemplo, as vendas em determinado período.

Em seguida, a função `sum(vendas)` calcula o total de vendas. O resultado é `770`, o que faz sentido, porque é a soma dos valores 120, 200, 150 e 300.

Depois disso, `datetime.now()` obtém a data e o horário atuais. Esse valor é armazenado na variável `agora`, o que permite registrar o momento em que o relatório foi gerado.

Por fim, o `print` exibe as duas informações: primeiro o horário da geração do relatório e depois o total de vendas.

Essa geração de relatório simula um cenário real de automação. Em um sistema completo e mais realista, a função poderia ser executada automaticamente, todos os dias.

Em um sistema mais realista, a função que gera o relatório poderia ser executada automaticamente, todos os dias, por meio de um **cron job**. Nesse cenário, o script leria dados reais de um banco de dados ou de uma API, processaria as informações e geraria o relatório sem nenhuma intervenção.

### Como a automação funciona na prática

O processo tem duas partes: um script Python, que contém o trabalho a ser feito, e um cron job, que define quando esse trabalho acontece.

#### 1. Criar o script Python

O primeiro passo é criar um script, por exemplo `relatório.py`. Ele contém toda a lógica do processo:

- a leitura dos dados;
- o processamento;
- a geração dos resultados;
- a exibição ou o armazenamento das informações.

#### 2. Criar o cron job no servidor

Em seguida, cria-se um cron job no servidor.

> [!definicao] Cron job
> Configuração responsável por dizer ao sistema quando o script deve ser executado.

Essa configuração pode indicar, por exemplo, que o sistema deve executar o script todos os dias às oito da manhã.

#### 3. O cron verifica e executa

O **cron** fica rodando em segundo plano no sistema operacional e verifica constantemente se existe alguma tarefa agendada para aquele momento. Quando chega o horário definido, o sistema executa automaticamente o comando especificado.

```mermaid
flowchart LR
    A["Criar o script relatório.py"] --> B["Criar o cron job no servidor"]
    B --> C["Cron roda em segundo plano"]
    C --> D{"Há tarefa agendada para agora?"}
    D -->|"Não"| C
    D -->|"Sim"| E["Sistema executa o comando"]
```
