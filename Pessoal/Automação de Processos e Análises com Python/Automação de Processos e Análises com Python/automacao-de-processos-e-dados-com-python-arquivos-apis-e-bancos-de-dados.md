---
titulo: "Automação de Processos e Dados com Python: Arquivos, APIs e Bancos de Dados"
tags: [automacao, python, dados, banco-de-dados, conceitos, caso-pratico]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 10
conceitos: [Automação de processos, Pipeline de dados, Geração automática de relatórios, Coleta de dados da internet, Leitura e escrita de arquivos em Python, Módulo para CSV, Integração com APIs, Integração com bancos de dados]
---

# Automação de Processos e Dados com Python: Arquivos, APIs e Bancos de Dados

> [!resumo] Do que se trata
> A aula define automação como o uso de programas para executar tarefas sem intervenção manual constante, e mostra por que ela economiza tempo, reduz erros e viabiliza grandes volumes de dados, com o Python como linguagem direta ao ponto. Apresenta usos reais, como geração de relatórios, coleta de dados da internet e processamento diário de arquivos, e um primeiro exemplo que gera um arquivo de vendas, lê e processa as informações. Por fim, trata da integração com APIs, usando a Agify para estimar a idade a partir de um nome, e com bancos de dados para armazenar de forma estruturada os dados coletados.

## Para lembrar

- **Automação é o uso de programas para executar tarefas de forma automática, sem a necessidade de intervenção manual constante.**
- **Automatizar traz três vantagens principais: economia de tempo, redução de erros e processamento de grandes volumes de dados, inviável manualmente.**
- **Abrir um arquivo no modo "r" permite ler o seu conteúdo, etapa que vem antes de processar as informações.**
- **Combinar APIs com pipelines de dados permite criar sistemas totalmente automatizados, que buscam, limpam, transformam e analisam os dados.**
- **Bancos de dados são ideais, em vez de apenas arquivos, quando é preciso armazenar informações de forma mais estruturada.**

## O que esta nota responde

- O que é automação e por que vale a pena automatizar o trabalho com dados?
- Como gerar um arquivo de vendas com Python e depois ler e processar esses dados?
- Como integrar um programa Python com APIs e bancos de dados para automatizar a coleta e o armazenamento?

## Conceitos

**Automação de processos** · **Pipeline de dados** · **Geração automática de relatórios** · **Coleta de dados da internet** · **Leitura e escrita de arquivos em Python** · **Módulo para CSV** · **Integração com APIs** · **Integração com bancos de dados**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Automação: conceito, vantagens e usos | ▪▪ |
| Automação com arquivos e introdução a APIs | ▪▪ |
| Integração com APIs e bancos | ▪▪ |
| Etapas para inserir dados no banco | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Automação** | Uso de programas para executar tarefas de forma automática, sem a necessidade de intervenção manual constante. |
| **API** | Permite que um sistema disponibilize dados para outros sistemas. |

## Pegadinhas

- O modo "w" não acrescenta ao arquivo existente: ele apaga o conteúdo anterior; se o arquivo não existir, ele é criado.
- "w" abre o arquivo para escrita; "r" abre para leitura.
- Dizer que Python é simples não significa que seja uma linguagem fácil, e sim que é a mais direta ao ponto quando comparada com outras.
- O módulo csv é importado no exemplo de vendas.txt, mas ainda não é utilizado diretamente: a gravação é feita com o método write.
- Na resposta da Agify, count não é a idade: é a quantidade de registros usados na estimativa; a idade estimada vem em age.
- Inserir os dados não é a última etapa do trabalho com o banco: depois ainda é preciso confirmar a operação.

## Teste-se

> [!question]- Quais são as três vantagens da automação citadas na aula?
> Economia de tempo, redução de erros e processamento de grandes volumes de dados.

> [!question]- O que acontece ao abrir um arquivo no modo "w"?
> Se o arquivo não existir, ele é criado. Se já existir, o conteúdo anterior é apagado.

> [!question]- No exemplo de vendas.txt, para que serve linha.strip() e qual é o total exibido?
> linha.strip() remove os espaços extras de cada linha. O total exibido é 750, soma de 100, 200, 150 e 300.

> [!question]- Qual é o papel da biblioteca requests no exemplo da Agify?
> Ela permite ao Python enviar requisições HTTP para servidores da internet.

> [!question]- O que representam os campos count, name e age na resposta da Agify?
> count é quantos registros foram utilizados para gerar a estimativa, name é o nome consultado e age é a idade estimada.

> [!question]- Quais são as três etapas para inserir dados em um banco?
> Conectar ao banco, inserir os dados e confirmar a operação.

## Conteúdo

### O que é automação

A automação de processos e a análise de dados com Python retomam conceitos já discutidos anteriormente, agora com mais foco. Depois de aprender a trabalhar com dados em Python, limpar informações e criar pipelines de processamento, chega-se a um conceito muito importante na programação e na análise de dados: a **automação**.

> [!definicao] Automação
> Uso de programas para executar tarefas de forma automática, sem a necessidade de intervenção manual constante.

Em vez de repetir manualmente as mesmas ações, criamos scripts que realizam essas tarefas de forma mais rápida e mais consistente.

### Por que automatizar o trabalho com dados

A automação é especialmente importante no trabalho com dados porque, em muitos casos, é preciso executar as mesmas etapas várias vezes:

- carregar arquivos;
- limpar dados;
- aplicar transformações;
- gerar relatórios.

Fazer isso manualmente seria demorado e sujeito a erros. Com a automação, todo esse processo pode ser executado automaticamente, com apenas um comando.

```mermaid
flowchart LR
    A["Carregar arquivos"] --> B["Limpar dados"]
    B --> C["Aplicar transformações"]
    C --> D["Gerar relatórios"]
```

### Vantagens da automação

- **Economia de tempo:** tarefas que às vezes levariam horas ou até dias podem ser executadas em poucos segundos por um programa.
- **Redução de erros:** o processo deixa de depender da repetição manual, que é sujeita a falhas.
- **Processamento de grandes volumes de dados:** em ambientes reais, é comum trabalhar com milhares ou até milhões de registros. Processar tudo isso manualmente é inviável, mas com scripts automatizados se torna possível.

### Por que usar Python

O Python é muito utilizado para automação por ser simples, poderoso e fácil de compreender. Isso não quer dizer que ele seja uma linguagem fácil, e sim que, quando comparado com outras linguagens, é o mais direto ao ponto.

### Onde a automação é usada no mundo real

Para entender o conceito, é importante visualizar como ele é aplicado na prática. A automação está presente em diversas áreas e serve para tornar os processos mais rápidos, confiáveis e escaláveis.

Entre os cenários reais estão:

- geração automática de relatórios;
- coleta de dados da internet;
- processamento diário de arquivos;
- atualização de banco de dados;
- monitoramento de sistemas.

Os três primeiros merecem uma explicação mais detalhada.

#### Geração automática de relatórios

Este é um dos usos mais comuns. Em muitas empresas, os relatórios precisam ser produzidos diariamente ou semanalmente. Em vez de montá-los manualmente, um script pode ler os dados, processá-los e gerar o relatório automaticamente. Isso economiza tempo e garante consistência.

#### Coleta de dados da internet

Outro cenário frequente é a coleta de dados na internet. Os programas podem acessar APIs ou páginas web para obter informações atualizadas, como dados financeiros, clima e métricas de sistema. Esses dados podem ser coletados automaticamente.

#### Processamento diário de arquivos

A automação também é utilizada para processar arquivos que chegam todos os dias, o que facilita bastante a rotina de trabalho.

> [!exemplo] Os arquivos de vendas de uma empresa
> Uma empresa pode receber arquivos de vendas todos os dias. Um script pode ser configurado para tratar esses arquivos, limpar os dados, calcular os resultados e salvar todas as informações processadas, sem intervenção manual.

### Primeiro exemplo: o módulo para CSV

O primeiro exemplo prático começa com a importação do módulo para CSV, já conhecido desde os primeiros cursos.

Para entender o cenário de automação, um exemplo simples é criar automaticamente um arquivo de dados.

### Gerando um arquivo de dados automaticamente

O código começa importando o módulo `csv`, que já conhecemos dos primeiros cursos, embora neste caso ele ainda não seja utilizado diretamente. Em seguida, cria uma variável chamada `total`, que será usada nas etapas posteriores para somar valores.

Depois vem a estrutura que abre o arquivo `vendas.txt` no modo de escrita (`"w"`) e, dentro do bloco, o método `write`, que serve para gravar os dados no arquivo:

```python
import csv

with open("vendas.txt", "w") as f:
    f.write("100\n200\n150\n300\n")
```

> [!atenção] O modo de escrita apaga o conteúdo anterior
> Se o arquivo não existir, ele será criado. Se já existir, o conteúdo anterior será apagado.

No texto gravado, cada número representa um valor de venda, e o `\n` indica uma quebra de linha, para que cada valor fique em uma linha diferente. Por isso, o arquivo é criado com quatro linhas:

| Linha | Valor da venda |
|---|---|
| Primeira | 100 |
| Segunda | 200 |
| Terceira | 150 |
| Quarta | 300 |

O exemplo parece bobo, mas já mostra uma etapa comum de automação: a geração de dados ou arquivos de forma automática.

Em um cenário real, esses valores poderiam vir de:

- um sistema;
- uma API;
- um processamento anterior.

O programa seria então responsável por salvar essas informações para uso posterior. Por isso a automação é muito útil para criar registros, armazenar resultados e preparar os dados para as próximas etapas.

### Lendo e processando as informações

Depois de criar o arquivo de vendas, o próximo passo é, naturalmente, ler essas informações e processá-las. Esse é um exemplo clássico de tarefa com arquivos.

O processo segue estas etapas:

- **Abertura:** o código abre `vendas.txt` no modo leitura (`"r"`). Isso permite acessar o conteúdo e garante que o arquivo será fechado automaticamente no final do bloco.
- **Repetição:** um laço `for` percorre o arquivo linha por linha. A cada repetição, a variável `linha` recebe o conteúdo de uma linha do arquivo.
- **Limpeza:** dentro do laço, `linha.strip()` remove os espaços extras.
- **Soma:** o programa soma todos os valores do arquivo.
- **Resultado:** o `print` exibe o total obtido.

Como o arquivo contém os valores que definimos antes (100, 200, 150 e 300), a soma de todos eles resulta em **750**, que é o que o `print` mostra.

Esse exemplo é um pequeno fluxo automatizado: o programa lê dados de um arquivo, processa essas informações e gera um resultado automaticamente.

```mermaid
flowchart LR
    A["Ler os dados do arquivo"] --> B["Processar as informações"]
    B --> C["Gerar o resultado"]
```

Esse tipo de lógica é muito utilizado em sistemas reais para análise de dados, geração de relatórios e processamento de informações.

### Integração com APIs e bancos de dados

Depois de aprender a carregar dados de arquivos, podemos pensar em uma forma mais dinâmica de obtê-los: em vez de dados fixos, como os que vimos com CSV, dados que chegam por meio de APIs.

> [!definicao] API
> Permite que um sistema disponibilize dados para outros sistemas.

Com uma **API**, em vez de depender de arquivos locais, podemos buscar as informações na internet em tempo real. Isso torna os dados mais atualizados e permite automatizar completamente também o processo de coleta.

Na prática, o programa pode fazer uma requisição para um serviço online, receber os dados e já utilizá-los no pipeline da análise.

```mermaid
flowchart LR
    A["Requisição ao serviço online"] --> B["Recebimento dos dados"]
    B --> C["Uso no pipeline da análise"]
```

Esse tipo de integração com APIs é útil em diversos cenários. Dá para coletar, por exemplo:

- preços de produtos;
- informações financeiras e de investimentos (uma possibilidade técnica, não um incentivo a investir);
- dados de clima;
- métricas de redes sociais.

Quando combinamos **APIs com pipelines de dados**, conseguimos criar sistemas totalmente automatizados. O programa busca os dados, limpa, transforma, analisa e até gera relatórios, sem intervenção manual.

```mermaid
flowchart LR
    A["Buscar os dados na API"] --> B["Limpar"]
    B --> C["Transformar"]
    C --> D["Analisar"]
    D --> E["Gerar relatórios"]
```

### Exemplo: estimando a idade com a API Agify

Este exemplo, já visto no curso anterior, também cabe bem aqui. A API Agify estima a idade de uma pessoa com base no nome dela.

O programa segue estes passos:

- **Importar a biblioteca `requests`.** É ela que permite ao Python enviar requisições HTTP para servidores da internet.
- **Definir a variável `url`.** Ela contém o endereço da API que queremos acessar, no caso, a Agify. O parâmetro de nome, com o valor `Ana`, indica que queremos consultar informações relacionadas ao nome Ana.
- **Enviar a solicitação ao servidor.** O servidor recebe a solicitação, processa o pedido e retorna uma resposta contendo os dados. Essa resposta é armazenada na variável `resposta`.
- **Converter a resposta.** O resultado da conversão é armazenado na variável `dados`.
- **Exibir o resultado.** Por fim, `print(dados)` mostra o que a API retornou.

No resultado aparecem três informações principais:

| Campo | O que representa |
|---|---|
| `count` | Quantos registros foram utilizados para gerar a estimativa |
| `name` | O nome consultado |
| `age` | A idade estimada |

Vale testar o código com o seu próprio nome, trocando o valor do parâmetro.

O exemplo mostra que é possível integrar dados externos diretamente em um programa Python. A partir desse ponto, eles podem ser combinados com outros datasets, armazenados em arquivos e utilizados em análises ou em modelos, de forma automatizada. O céu é o limite do que se consegue fazer.

### Integração com bancos de dados

A integração com bancos de dados serve para automatizar o armazenamento dos dados. Depois de aprender a coletá-los automaticamente por meio de APIs, o próximo passo é armazená-los de forma organizada.

Por isso, em vez de guardar tudo apenas em arquivos, podemos utilizar **bancos de dados**, ideais quando precisamos armazenar informações de uma forma mais estruturada. Ao integrar o programa com um banco, salvamos os dados coletados e permitimos que eles sejam reutilizados posteriormente.

Na prática, isso significa buscar dados de uma API, processar essas informações e armazená-las em um banco de dados. Esse processo pode ser repetido várias vezes, criando um histórico de dados ao longo do tempo.

```mermaid
flowchart LR
    A["Buscar dados da API"] --> B["Processar as informações"]
    B --> C["Armazenar no banco de dados"]
    C -->|"repetir"| A
```

> [!exemplo] Coleta diária que vira histórico
> Podemos coletar diariamente informações de uma API, como preços, estatísticas ou informações de usuários, e inserir esses dados em uma tabela.
> Com o tempo, o banco de dados passa a conter um conjunto de informações que pode ser utilizado para análises e para modelos preditivos, entre outros usos.

#### Bibliotecas e etapas em Python

Em Python, há bibliotecas para trabalhar com bancos de dados locais e outras para acessar bancos mais sofisticados, como o MySQL ou o PostgreSQL.

Esse processo geralmente envolve três etapas, que começam por conectar ao banco e, em seguida, inserir os dados.

O processo de inserir dados em um banco geralmente envolve três etapas:

- conectar ao banco;
- inserir os dados;
- confirmar a operação.

São essas três etapas que serão colocadas em prática a seguir.
