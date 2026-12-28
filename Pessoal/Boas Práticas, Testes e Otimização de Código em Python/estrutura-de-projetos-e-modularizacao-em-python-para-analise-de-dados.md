---
titulo: "Estrutura de projetos e modularização em Python para análise de dados"
tags: [python, dados, organizacao, engenharia-de-software, fundamentos, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 6
conceitos: [Estrutura de projetos, Modularização, Separação das responsabilidades, Funções reutilizáveis (utils.py), Ponto de entrada e fluxo do pipeline (main.py), Testes de funções, Dependências do projeto (requirements.txt), Separação entre dados e código]
---

# Estrutura de projetos e modularização em Python para análise de dados

> [!resumo] Do que se trata
> A aula mostra como organizar um projeto de dados em pastas e arquivos, com src, main.py, utils.py, testes, data e requirements.txt, e explica a função de cada parte. Em seguida apresenta a modularização, que divide o código em partes com responsabilidades bem definidas: cálculo no utils.py, execução no main.py e validação na pasta testes. Por fim, usa a função calcular_soma para mostrar como o main.py chama funções prontas de outros módulos, o que traz reutilização, organização e manutenção mais simples.

## Para lembrar

- **O requirements.txt lista as dependências do projeto e permite que qualquer pessoa reproduza o ambiente e execute o código.**
- **Manter os dados na pasta data, separados do código, evita confusão e facilita o controle do projeto.**
- **Modularização é dividir o código em partes menores, cada uma com uma responsabilidade bem definida.**
- **O main.py não implementa os cálculos diretamente: ele define a ordem das etapas e chama funções de módulos como o utils.py.**
- **Se a lógica de um cálculo mudar, basta alterar a função no módulo, sem mexer em todo o código.**

## O que esta nota responde

- Como organizar as pastas e os arquivos de um projeto de análise de dados em Python?
- Qual é a diferença entre o que vai no main.py e o que vai no utils.py?
- Por que vale a pena modularizar o código de um pipeline de dados?

## Conceitos

**Estrutura de projetos** · **Modularização** · **Separação das responsabilidades** · **Funções reutilizáveis (utils.py)** · **Ponto de entrada e fluxo do pipeline (main.py)** · **Testes de funções** · **Dependências do projeto (requirements.txt)** · **Separação entre dados e código**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Estrutura de pastas e modularização | ▪▪ |
| Função reutilizável e papel do main.py | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Estrutura de projetos** | A forma como organizamos os arquivos e as pastas de um trabalho. |
| **Modularização** | Dividir o código em partes menores, cada uma com uma responsabilidade bem definida. |
| **src** | Pasta do código principal: scripts de processamento, análise e lógica do pipeline. |
| **main.py** | Arquivo que mostra o fluxo do pipeline e serve, geralmente, como ponto de entrada: chama as funções, define a ordem das etapas e controla a execução do processo. |
| **utils.py** | Arquivo com as funções auxiliares, como limpeza de dados e cálculos reutilizáveis. |
| **testes** | Pasta onde validamos se as funções estão funcionando corretamente. |
| **data** | Pasta com arquivos brutos, dados processados e resultados intermediários, mantidos separados do código. |
| **requirements.txt** | Arquivo que lista as dependências do projeto, ou seja, todas as bibliotecas necessárias. |
| **Separação das responsabilidades** | Princípio em que a função faz apenas o cálculo e não se preocupa com a leitura dos dados, com a visualização nem com a execução do pipeline. |

## Pegadinhas

- O main.py não implementa os cálculos diretamente; ele chama funções já definidas em módulos como o utils.py.
- A lógica reutilizável fica no utils.py; a ordem das etapas e o controle da execução ficam no main.py.
- A estrutura de pastas mostrada é um exemplo, não a única possível nem a melhor para todos os cenários.
- No exemplo calcular_soma, o que importa não é a complexidade da função, mas onde ela está: em um arquivo separado, como o utils.py.
- A pasta data guarda também dados processados e resultados intermediários, não só os arquivos brutos.

## Teste-se

> [!question]- O que é modularização?
> É dividir o código em partes menores, cada uma com uma responsabilidade bem definida.

> [!question]- Para que serve o requirements.txt?
> Ele lista as dependências do projeto. Com ele, qualquer pessoa consegue reproduzir o ambiente e executar o código.

> [!question]- Quais são as três responsabilidades do main.py?
> Chamar as funções, definir a ordem das etapas e controlar a execução do processo.

> [!question]- Por que calcular_soma deveria ficar no utils.py?
> Porque representa uma lógica reutilizável. Em um módulo separado, ela pode ser usada em diferentes partes do projeto sem duplicar o código.

> [!question]- Quais são os três benefícios de o main.py apenas chamar funções de outros módulos?
> Reutilização, organização e manutenção. Se a lógica mudar, basta alterar a função, sem mexer em todo o código.

> [!question]- Por que manter os dados separados do código?
> Porque evita confusão e facilita o controle do projeto.

## Conteúdo

### Estrutura de projetos

A **estrutura de projetos** é a forma como organizamos os arquivos e as pastas de um trabalho. Ela é fundamental na análise de dados profissional: quando o projeto cresce, não basta ter um código funcionando. É necessário organizá-lo de forma estruturada, que facilite a manutenção e a evolução do projeto.

É comum ter dúvida sobre a melhor forma de organizar, e a resposta depende do tipo de problema. O exemplo a seguir mostra uma estrutura de pastas bem definida, muito comum em projetos de análise e de engenharia de dados.

| Elemento | O que contém | Para que serve |
|---|---|---|
| `src` | Código principal: scripts de processamento, análise e lógica do pipeline | Concentrar o código do projeto |
| `main.py` | O fluxo a ser executado | Servir, geralmente, como ponto de entrada |
| `utils.py` | Funções auxiliares, como limpeza de dados e cálculos reutilizáveis | Reunir o que pode ser reaproveitado |
| `testes` | Testes das funções | Validar se as funções estão funcionando corretamente |
| `data` | Arquivos brutos, dados processados e resultados intermediários | Manter os dados separados do código |
| `requirements.txt` | Dependências do projeto, ou seja, todas as bibliotecas necessárias | Permitir que qualquer pessoa reproduza o ambiente e execute o código |

#### Por que ter uma pasta de testes

Em projetos de dados mais maduros, é importante validar se as funções estão funcionando corretamente. Um exemplo é garantir que uma função de transformação realmente retorne os valores esperados.

#### Por que separar os dados do código

Manter os dados em uma pasta própria, a `data`, é uma boa prática, porque evita confusão e facilita o controle do projeto.

#### Por que incluir o `requirements.txt`

Esse arquivo lista as dependências do projeto. Com ele, qualquer pessoa consegue reproduzir o ambiente e executar o código, o que facilita muito a vida de quem vai rodar o projeto.

> [!atenção] Não existe uma organização única
> Esta estrutura é um exemplo, não a única possível nem a melhor para todos os cenários. A escolha depende muito do que você está trabalhando.
> Em qualquer caso, preocupe-se em separar bem essas partes e não se esqueça do `requirements.txt`.

### Modularização

A modularização é um conceito essencial em projetos de análise de dados, pois define como o código será dividido.

> [!definicao] Modularização
> Dividir o código em partes menores, cada uma com uma responsabilidade bem definida.

Por isso, em vez de colocar tudo em um único arquivo, organizamos o projeto em pequenos módulos. No exemplo da aula, há uma separação clara entre três responsabilidades: o cálculo, a execução e os testes.

#### Cálculo: `utils.py`

As funções de cálculo costumam ficar no `utils.py`. Nele colocamos tudo o que pode ser reutilizado, como:

- funções de limpeza de dados;
- cálculos de métricas;
- transformações.

Isso evita a repetição e deixa o código mais organizado.

#### Execução: `main.py`

Já a função principal fica no `main.py`, o arquivo que mostra o fluxo do pipeline. Ele é responsável por:

- chamar as funções;
- definir a ordem das etapas;
- controlar a execução do processo.

#### Testes: pasta `testes`

Os testes ficam na pasta `testes`, onde validamos se as funções estão funcionando corretamente. Em análise de dados, isso é importante porque permite garantir que as transformações e os cálculos estão realmente corretos.

A relação entre as três partes pode ser vista assim:

```mermaid
flowchart LR
    A["main.py: execução do fluxo"] -->|"chama as funções"| B["utils.py: cálculos e funções reutilizáveis"]
    C["testes: validação"] -->|"verifica as funções"| B
```

#### O que se ganha com essa separação

Dividir as responsabilidades ajuda muito na qualidade do projeto. O código fica:

- mais legível;
- mais fácil de manter;
- mais fácil de escalar.

Por esses motivos, a modularização é tão importante na análise de dados.

A modularização é especialmente importante na análise de dados porque os pipelines podem crescer muito. Sem essa organização, o código rapidamente se torna difícil de entender e de manter.

### Um exemplo simples de modularização

O exemplo parte de uma função chamada `calcular_soma`, que recebe dois valores e retorna a soma entre eles:

```python
def calcular_soma(a, b):
    return a + b
```

O ponto importante aqui não é a complexidade da função, mas **onde ela está**. Ela deveria ficar em um arquivo separado, como o `utils.py`, porque representa uma lógica reutilizável.

Em análise de dados, uma função como essa pode representar cálculos como:

- total de vendas;
- média;
- métricas;
- transformações.

Quando a função é colocada em um módulo separado, é possível reutilizá-la em diferentes partes do projeto sem duplicar o código. No `main.py`, por exemplo, ela pode ser chamada sempre que for preciso realizar o cálculo.

Isso segue o princípio da **separação das responsabilidades**: a função faz apenas o cálculo e não se preocupa com a leitura dos dados, com a visualização nem com a execução do pipeline.

Por isso, mesmo sendo simples, o exemplo representa um padrão muito importante em um projeto de dados, que melhora o código: isolar a lógica do negócio em funções reutilizáveis.

### Usando a função na prática

Com a função definida, o código principal só precisa chamá-la, passando os valores 10 e 5:

```python
resultado = calcular_soma(10, 5)
print(resultado)
```

O resultado exibido é:

```text
15
```

O valor retornado pela função é armazenado na variável `resultado` e depois exibido pelo `print`.

Mais uma vez, o que importa não é a soma em si, mas o padrão aplicado: a lógica do cálculo está isolada na função, e o código principal apenas a utiliza.

### O papel do `main.py` nos projetos de dados

É exatamente assim que funcionam os projetos maiores de dados. O `main.py` não implementa os cálculos diretamente: ele chama funções que já estão definidas em módulos como o `utils.py`.

```mermaid
flowchart LR
    A["main.py"] -->|"chama com 10 e 5"| B["calcular_soma em utils.py"]
    B -->|"retorna 15"| C["resultado"]
    C --> D["print"]
```

Esse padrão traz três benefícios:

- **Reutilização:** a mesma função pode ser usada em diferentes partes do projeto.
- **Organização:** o código fica dividido por responsabilidade.
- **Manutenção:** se a lógica mudar, basta alterar a função, sem precisar mexer em todo o código.

> [!exemplo] O padrão em um pipeline de análise de dados
> Em análise de dados, isso é bem comum. Podemos ter, por exemplo, funções para limpar os dados e para normalizar valores.
> O pipeline, por sua vez, apenas orquestra essas etapas.

O exemplo da soma parece simples, mas representa muito bem a base de como se organiza um código profissional em análise de dados.
