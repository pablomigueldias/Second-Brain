---
titulo: "Dados externos em Python: arquivos TXT, CSV e JSON, bancos de dados e APIs"
tags: [python, dados, banco-de-dados, fundamentos, conceitos, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 7
conceitos: [Dados externos, Arquivos de texto (TXT), CSV, JSON, Planilhas, Banco de dados, API, "Fluxo de acesso, processamento e salvamento de dados"]
---

# Dados externos em Python: arquivos TXT, CSV e JSON, bancos de dados e APIs

> [!resumo] Do que se trata
> A aula explica o que são dados externos e por que a maioria dos programas busca informações fora do próprio código, em arquivos de texto, planilhas, bancos de dados e APIs. Mostra o fluxo de trabalho com Python: acessar os dados, processá-los e salvar os resultados em um novo arquivo, relatório ou banco atualizado. Também apresenta os formatos mais comuns, TXT, CSV e JSON, e o papel dos bancos de dados, preparando a passagem da teoria ao código.

## Para lembrar

- **Dados externos são dados armazenados fora do programa, normalmente em arquivos ou sistemas que guardam as informações.**
- **API é uma forma de um sistema disponibilizar dados para que outros programas possam acessá-los.**
- **No CSV, os valores são separados por vírgula ou ponto e vírgula, e cada linha do arquivo representa uma linha da tabela.**
- **JSON (JavaScript Object Notation) organiza os dados em uma estrutura hierárquica parecida com dicionários e listas e não é exclusivo do JavaScript.**
- **Bancos de dados são sistemas criados especificamente para armazenar grandes quantidades de informações de forma organizada.**

## O que esta nota responde

- O que são dados externos e de onde eles podem vir?
- Qual a diferença entre TXT, CSV e JSON?
- O que um programa em Python faz com os dados depois de acessá-los?

## Conceitos

**Dados externos** · **Arquivos de texto (TXT)** · **CSV** · **JSON** · **Planilhas** · **Banco de dados** · **API** · **Fluxo de acesso, processamento e salvamento de dados**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Dados externos: conceito e fontes | ▪▪ |
| Python com dados externos, TXT e CSV | ▪▪ |
| JSON e retomada de banco de dados | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Dados externos** | Dados armazenados fora do programa, normalmente em arquivos ou sistemas que guardam as informações. |
| **Bancos de dados** | Sistemas criados especificamente para armazenar grandes quantidades de informações de forma organizada. |
| **API** | Uma forma de um sistema disponibilizar dados para que outros programas possam acessá-los. |
| **TXT** | Formato de texto, um dos mais simples que existem, que contém apenas texto simples, sem formatação especial. |
| **CSV** | Formato de arquivo em que os valores são separados por vírgula ou ponto e vírgula. Cada linha do arquivo representa uma linha da tabela. |
| **JSON** | Sigla de JavaScript Object Notation. Organiza os dados em uma estrutura parecida com dicionários e listas. |

## Pegadinhas

- Apesar do nome, o JSON não é exclusivo do JavaScript: é utilizado em várias linguagens, inclusive em Python.
- No CSV, o separador não é só a vírgula: os valores também podem ser separados por ponto e vírgula.
- CSV guarda dados em tabela, com cada linha do arquivo representando uma linha da tabela; JSON organiza os dados de forma hierárquica, em estrutura parecida com dicionários e listas.
- O Python não serve só para ler dados externos: também salva resultados, gerando um novo arquivo, um relatório ou atualizando um banco de dados.

## Teste-se

> [!question]- O que são dados externos?
> São dados armazenados fora do programa, normalmente em arquivos ou sistemas que guardam as informações.

> [!question]- Quais são as três origens de dados com que o Python consegue trabalhar?
> Arquivos, bancos de dados e APIs na internet.

> [!question]- Quais são as três etapas para usar um arquivo de texto em um programa?
> Abrir o arquivo, ler o conteúdo e trabalhar com as informações.

> [!question]- Por que o CSV é tão popular?
> Porque pode ser aberto facilmente por programas de planilha, como o Excel e o Google Sheets, e pode ser processado rapidamente pelo Python.

> [!question]- O que significa a sigla JSON e com que estruturas ele se parece?
> Significa JavaScript Object Notation. Sua estrutura é parecida com dicionários e listas.

> [!question]- Em que situação o JSON aparece com frequência?
> Na comunicação entre sistemas, como na internet. Quando um programa solicita dados de um serviço online, muitas vezes a resposta vem em JSON.

## Conteúdo

### Trabalhando com arquivos e dados externos

Este é o primeiro tópico da parte do curso em que começa a análise de dados. Antes de chegar às análises mais sofisticadas, feitas sobre conjuntos de dados gigantescos, é preciso aprender a trabalhar com arquivos e dados externos.

As aulas são conduzidas em um notebook, implementado passo a passo. Ele serve de base: depois, você pode atualizá-lo, modificá-lo da forma que achar mais interessante e fazer novos testes. Também pode compartilhar o resultado nas redes sociais e marcar a professora, para mostrar o que está aprendendo e se está gostando do curso.

### Dos dados no código aos dados externos

Quando começamos a programar, muitos exemplos usam dados que estão diretamente dentro do código: variáveis, listas ou números já escritos no próprio programa. Isso funciona muito bem para aprender os conceitos mais básicos.

Na prática, porém, a maioria dos programas não trabalha apenas com dados que estão dentro do código. Grande parte das informações que um programa utiliza vem de fora dele, e é a essas informações que damos o nome de **dados externos**.

> [!definicao] Dados externos
> Dados armazenados fora do programa, normalmente em arquivos ou sistemas que guardam as informações.

Por isso, em vez de escrevermos tudo manualmente dentro do código, o programa acessa esses dados quando precisa deles.

### De onde vêm os dados externos

As fontes mais comuns são os arquivos de texto, as planilhas, os bancos de dados e as APIs.

#### Arquivos de texto

Um arquivo de texto pode guardar, por exemplo, uma lista de nomes, de produtos ou de resultados de um experimento.

Colocar todos esses dados diretamente no código, um por um, é uma estratégia bem custosa, pois exigiria escrever milhares de dados manualmente. Em vez disso, o programa pode seguir três etapas:

```mermaid
flowchart LR
    A["Abrir o arquivo"] --> B["Ler o conteúdo"]
    B --> C["Trabalhar com as informações"]
```

Essa é a magia da programação: poder automatizar tudo o que conseguimos.

#### Planilhas

Outro exemplo são as planilhas. Até hoje, muitas empresas organizam seus dados dessa forma, em arquivos de Excel e arquivos CSV.

Um programa em Python consegue:

- ler essas planilhas;
- extrair os dados;
- fazer cálculos ou análises automaticamente.

#### Bancos de dados

Além dos arquivos, existem os famosos **bancos de dados**: sistemas criados especificamente para armazenar grandes quantidades de informações de forma organizada.

Aplicações de empresas, aplicativos e sites geralmente salvam seus dados em bancos de dados, e os programas acessam essas informações quando necessário.

#### APIs

Hoje, muitos dados também estão disponíveis na internet por meio das **APIs**.

> [!definicao] API
> Uma forma de um sistema disponibilizar dados para que outros programas possam acessá-los.

Por meio delas, um programa pode buscar diretamente em serviços online, por exemplo:

- dados de clima;
- preços de produtos;
- informações das redes sociais.

É nesse contexto, o de acessar e ler dados que vêm de fora do programa, que entra a magia do Python, e é um dos motivos de tanta paixão por essa e por outras linguagens de programação. O Python consegue trabalhar com três origens de dados:

- ler os dados que estão dentro de **arquivos**;
- acessar informações em **bancos de dados**;
- buscar dados em **APIs**, na internet.

### O que fazer depois de acessar os dados

Depois que o Python acessa os dados, o programa pode fazer o que quisermos com eles. O céu é o limite, mas alguns usos típicos são:

- processar as informações;
- realizar cálculos;
- organizar os dados;
- extrair padrões.

Além de ler, o Python também pode **salvar novos resultados**. Depois de analisar um conjunto de dados, por exemplo, o programa pode gerar um novo arquivo com o resultado da análise, salvar um relatório ou simplesmente atualizar um banco de dados.

```mermaid
flowchart LR
    A["Arquivos"] --> D["Python acessa os dados"]
    B["Bancos de dados"] --> D
    C["APIs"] --> D
    D --> E["Processa, calcula, organiza e extrai padrões"]
    E --> F["Salva: novo arquivo, relatório ou banco atualizado"]
```

### Por que aprender a trabalhar com dados externos

Trabalhar com dados externos é uma habilidade fundamental para quem usa Python no mundo real, e é por esse motivo que este curso existe. Embora o contexto aqui seja de aprendizagem, a intenção é deixar o aluno preparado para o mercado de trabalho.

Por isso, o percurso começa pela parte mais introdutória, que é acessar os dados, e segue até o final, com análises mais sofisticadas.

Assim, em vez de ficar apenas em pequenos exemplos de código, ao longo do curso vamos trabalhar com dados reais, que podem vir de arquivos, de sistemas, de serviços externos e de outras fontes.

### Os tipos mais comuns de arquivos de dados

Entendido o conceito de dados externos e a sua importância para a análise de dados, o próximo passo é conhecer os tipos de arquivo. Existem muitos, por isso o foco aqui está nos mais comuns.

#### TXT: texto simples

O **TXT** é o formato de texto e um dos mais simples que existem. Esse tipo de arquivo contém apenas texto simples, sem formatação especial, e pode guardar:

- frases;
- listas de informações;
- registros de dados;
- qualquer outro conteúdo textual.

Por ser extremamente simples, é fácil de ler e também fácil de escrever usando o Python.

#### CSV: dados em tabela

Outro tipo comum é o CSV, provavelmente o mais usado no ambiente de ciência e análise de dados, onde serve para guardar tabelas de dados.

> [!definicao] CSV
> Formato de arquivo em que os valores são separados por vírgula ou ponto e vírgula. Cada linha do arquivo representa uma linha da tabela.

Esse formato é bastante popular por dois motivos:

- pode ser aberto facilmente por programas de planilha, como o Excel e o Google Sheets;
- pode ser processado rapidamente pelo Python, a nossa linguagem preferida a partir de agora, neste curso.

Por isso, o CSV é bastante utilizado para conjuntos de **dados estruturados**.

#### JSON

Outro formato que não poderia ficar de fora dessa lista é o **JSON**.

### JSON

O **JSON** é um formato que organiza e representa informações de forma hierárquica, muito utilizado também na comunicação entre sistemas.

> [!definicao] JSON
> Sigla de *JavaScript Object Notation*. Organiza os dados em uma estrutura parecida com dicionários e listas.

Apesar do nome, o JSON não é exclusivo do JavaScript, ao contrário do que muitas pessoas acham. Ele é utilizado em várias linguagens diferentes, inclusive em Python, a linguagem deste curso.

Como a sua estrutura lembra dicionários e listas, ele permite representar as informações de forma mais hierárquica e organizada.

Por isso, o JSON aparece com frequência na comunicação entre sistemas, como na internet. Por exemplo, quando um programa solicita dados de um serviço online, muitas vezes a resposta vem no formato JSON.

### Banco de dados

Além dos formatos de arquivo, há também o **banco de dados**, já mencionado antes como outra opção.

### Da teoria ao código

É normal que, neste ponto, o texto simples e o CSV já pareçam claros, enquanto o JSON e o banco de dados ainda causem alguma confusão. Isso não é problema: é justamente para esclarecer esses formatos que o próximo passo é trabalhar com eles no código.
