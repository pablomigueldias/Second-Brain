---
titulo: "Logging e pipeline de dados automatizado com Pandas"
tags: [python, automacao, dados, pandas, workflow, caso-pratico]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 6
conceitos: [Logging, Níveis de log, Pipeline de dados, Coleta de dados com read_csv, Processamento e limpeza de dados, Soma de valores com sum, Total por dia da semana, Função pipeline_restaurante]
---

# Logging e pipeline de dados automatizado com Pandas

> [!resumo] Do que se trata
> A aula mostra como monitorar scripts automatizados com o módulo logging e seus níveis de mensagem, e apresenta o pipeline de dados com as etapas de coleta, processamento, análise e resultados. Na prática, carrega com o Pandas um dataset de restaurante, interpreta suas colunas, soma as gorjetas e calcula o total por dia da semana. Por fim, reúne as etapas na função pipeline_restaurante, que gera um DataFrame de relatório, e compara esse modelo simples com as aplicações reais.

## Para lembrar

- **Logs são um registro de atividades do sistema: mostram quando ele foi executado, se ocorreu algum erro ou se tudo funcionou como esperado.**
- **Configurar o logging no nível INFO faz o sistema registrar mensagens a partir desse nível, e logging.info registra uma mensagem sobre a execução do script.**
- **Pipeline de dados é um processo organizado e automatizado que executa tarefas em sequência: coleta → processamento → análise → resultados.**
- **Na coleta com Pandas, read_csv carrega os dados direto da URL e head mostra as primeiras linhas, o que ajuda a entender rapidamente a estrutura do dataset.**
- **Em aplicações reais, o pipeline pode envolver múltiplas fontes de dados, transformações mais avançadas e integração com bancos de dados e sistemas de visualização.**

## O que esta nota responde

- Como uso o logging para monitorar um script automatizado em Python?
- Quais são as etapas de um pipeline de dados e o que acontece em cada uma?
- Como crio uma função em Python que coleta os dados, soma as gorjetas e gera um relatório automaticamente?

## Conceitos

**Logging** · **Níveis de log** · **Pipeline de dados** · **Coleta de dados com read_csv** · **Processamento e limpeza de dados** · **Soma de valores com sum** · **Total por dia da semana** · **Função pipeline_restaurante**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Logging, pipeline e coleta de dados | ▪▪ |
| Processamento de gorjetas e pipeline automatizado | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Logs** | Funcionam como um registro de atividades do sistema. Permitem acompanhar quando o sistema é executado, se ocorreu algum erro ou se tudo funcionou como esperado. |
| **Pipeline de dados** | Processo organizado e automatizado para executar várias tarefas de forma sequencial. |
| **Objetivo de um pipeline de dados** | Executar todas as etapas de coleta, processamento, análise e geração de resultados de forma integrada e automática. |

## Pegadinhas

- Configurar o nível INFO não registra só mensagens INFO: o sistema registra mensagens a partir do nível INFO.
- Limpeza e transformação (tratar valores ausentes, corrigir inconsistências) são do processamento; cálculos e estatísticas são da análise.
- O dataset da aula é de restaurante, não de e-commerce; ele só serve para pensar em um cenário de e-commerce ou de vendas.
- 731.57 é a soma de todas as gorjetas do dataset; 260 é o total só do sábado (Saturday).
- A coluna total_bill pode ser interpretada como o total de vendas; a coluna tip é o valor das gorjetas.

## Teste-se

> [!question]- Para que servem os logs em um script automatizado?
> Funcionam como um registro de atividades do sistema. Permitem acompanhar quando ele é executado, se ocorreu algum erro ou se tudo funcionou como esperado.

> [!question]- Quais são as quatro etapas do pipeline de dados, em ordem?
> Coleta, processamento, análise e resultados.

> [!question]- O que acontece na etapa de processamento?
> Os dados passam por limpeza e transformação, o que inclui tratar valores ausentes e corrigir inconsistências.

> [!question]- Quais recursos do Pandas carregam o CSV e mostram as primeiras linhas?
> O read_csv carrega os dados da URL e o head mostra as primeiras linhas. O head ajuda a entender rapidamente a estrutura dos dados.

> [!question]- Qual dia tem o maior total de gorjetas e qual tem o menor?
> O maior é o sábado (Saturday), com 260. O menor é a sexta-feira (Friday), com 51.96.

> [!question]- O que a função pipeline_restaurante faz quando é chamada?
> Define a URL do dataset, carrega os dados, soma as gorjetas com sum e cria o DataFrame relatório. Esse DataFrame contém apenas o total de gorjetas.

## Conteúdo

### Monitoramento com logging

Além do Chrome, a automação conta com outra parte importante, já vista antes: o monitoramento com `logging`. Usar logs é uma das formas mais comuns de monitorar scripts automatizados, tanto em grandes empresas quanto em médias e pequenas.

> [!definicao] Logs
> Funcionam como um registro de atividades do sistema. Permitem acompanhar quando o sistema é executado, se ocorreu algum erro ou se tudo funcionou como esperado.

O exemplo da aula segue esta sequência:

- **Importar o `logging`**: esse módulo registra mensagens durante a execução do programa.
- **Configurar o nível `INFO`**: como visto no curso anterior, o `INFO` retorna informações. Essa configuração define que o sistema deve registrar mensagens a partir do nível `INFO`, ou seja, mensagens informativas sobre o funcionamento do programa.
- **Registrar a mensagem com `logging.info`**: ele registra uma mensagem sobre a execução do script.

Em um cenário real, essa mensagem poderia ser salva em um arquivo de log ou exibida no console.

Com o log importado e configurado, é possível visualizar as informações registradas em diferentes níveis:

- `DEBUG`
- `INFO`
- `WARNING`
- `ERROR`

### Pipeline de dados

Um projeto prático de automação precisa seguir algumas etapas fundamentais, e elas são organizadas em um **pipeline de dados**.

> [!definicao] Pipeline de dados
> Processo organizado e automatizado para executar várias tarefas de forma sequencial.

Ao invés de realizar cada tarefa manualmente, o pipeline conecta todas as partes do processo em um fluxo contínuo:

```mermaid
flowchart LR
    A["Coleta"] --> B["Processamento"]
    B --> C["Análise"]
    C --> D["Resultados"]
```

| Etapa | O que acontece |
|---|---|
| Coleta | O sistema obtém informações de diferentes fontes, como arquivos, APIs ou bancos de dados. Dependendo da aplicação, esses dados podem ser atualizados constantemente. |
| Processamento | Os dados passam por limpeza e transformação, o que inclui tratar valores ausentes e corrigir inconsistências. |
| Análise | São aplicados os cálculos e geradas as estatísticas. |
| Resultados | Por fim, são gerados os resultados do processo. |

### Primeiro passo na prática: a coleta de dados

Para ver o pipeline funcionando, o exemplo é uma análise de vendas, pensada como a de um sistema online. As etapas serão analisadas separadamente mais adiante, mas o exemplo já dá uma visão do processo.

A coleta acontece assim:

- importar o Pandas;
- definir a URL com o dataset;
- carregar os dados da URL com `read_csv`, deixando para o Pandas todo o trabalho de leitura do CSV;
- visualizar as primeiras linhas do dataset com `head`.

Essa visualização com o `head` é importante porque ajuda a entender rapidamente a estrutura dos dados com os quais se está trabalhando.

#### O que as colunas representam

Na saída, aparecem colunas que representam aspectos de vendas:

| Coluna | O que representa |
|---|---|
| `total_bill` | Pode ser interpretada como o total de vendas |
| `sex` e `smoker` | Colunas categóricas, com características do cliente |
| `day` e `time` | O dia e o período da venda |
| `size` | A quantidade de pessoas |

> [!exemplo] Um dataset de restaurante para pensar em e-commerce
> Mesmo sendo um dataset de restaurante, ele funciona muito bem para pensar em um cenário de e-commerce ou de vendas. Isso porque reúne tipos bem diferentes de informação: valores numéricos, categorias e informações temporais.

Com os dados carregados e a estrutura compreendida, está concluído o primeiro passo do pipeline: a coleta de dados.

Com os dados coletados, podemos avançar para as próximas etapas: limpeza, transformação, análise e geração de resultados. Também podemos fazer o **processamento automático dos dados**, que é o foco desta aula.

### Somando as gorjetas do dataset

Um primeiro exemplo de processamento é trabalhar com a coluna `tip`, que representa o valor das gorjetas. Selecionamos essa coluna e aplicamos o método `sum`, que soma os seus valores.

O resultado exibido é **731.57**, a soma de todas as gorjetas registradas no dataset.

### Total de gorjetas por dia da semana

Depois da soma geral, calculamos também o total das gorjetas por dia. Os dias da semana aparecem em inglês no dataset, e o resultado mostra o valor de cada um:

| Dia no dataset | Dia da semana | Total de gorjetas |
|---|---|---|
| `Friday` | Sexta-feira | 51.96 |
| `Saturday` | Sábado | 260 |
| `Sunday` | Domingo | 247 |
| `Thursday` | Quinta-feira | 171 |

### Criando um pipeline automatizado

O passo seguinte é criar um pipeline automatizado com esse mesmo dataset. Para isso, usamos a função `pipeline_restaurante`, que representa um pipeline de dados simples: quando ela é executada, várias etapas acontecem automaticamente.

```mermaid
flowchart LR
    A["Definir a URL do dataset"] --> B["Carregar os dados"]
    B --> C["Somar as gorjetas com sum"]
    C --> D["Criar o DataFrame relatório"]
```

As etapas dentro da função são:

- **Coleta de dados:** definimos uma URL com o endereço do dataset e carregamos os dados a partir dela. É aqui que o pipeline obtém as informações que serão analisadas.
- **Análise de dados:** o código calcula o total de gorjetas com `sum`. Esse valor representa a soma de todas as gorjetas.
- **Geração do resultado:** o pipeline cria um DataFrame chamado `relatório`, que contém apenas uma informação: o total de gorjetas.

Quando a função é chamada, todo esse processo acontece automaticamente.

> [!definicao] Objetivo de um pipeline de dados
> Executar todas as etapas de coleta, processamento, análise e geração de resultados de forma integrada e automática.

### Do modelo simples às aplicações reais

Esse exemplo é um modelo simples. Em aplicações reais, o pipeline pode ser mais complexo e envolver:

- múltiplas fontes de dados;
- transformações mais avançadas;
- integração com bancos de dados;
- integração com sistemas de visualização.

O nível de dificuldade pode sempre aumentar, e há outras ferramentas e técnicas a buscar para cada uma dessas necessidades.

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `data set → dataset`
