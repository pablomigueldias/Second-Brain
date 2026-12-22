---
titulo: "Estruturas de Dados em Python: Visão Geral do Módulo e Acesso ao Repositório no GitHub"
tags: [python, estruturas-de-dados, fundamentos, ferramentas, setup, estudo]
data: 2026-12-22
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 6
conceitos: [Estruturas de dados em Python, Repositório no GitHub, Branch, Fork, git clone, git checkout, Organização dos arquivos por módulo]
---

# Estruturas de Dados em Python: Visão Geral do Módulo e Acesso ao Repositório no GitHub

> [!resumo] Do que se trata
> A aula apresenta o módulo de estruturas de dados em Python, que cobre listas, tuplas, conjuntos, dicionários e funções, com slides apoiados por arquivos de código prontos. Mostra o repositório da DIO no GitHub, encontrado pela busca "Trilha Python Dio", e como ele separa os arquivos de cada módulo em branches. Por fim, ensina a fazer o fork, clonar o projeto com git clone e alternar entre os módulos com git checkout.

## Para lembrar

- **Listas, tuplas, conjuntos e dicionários fazem parte da base da linguagem Python e são usados em aplicações web, desktop e de ciência de dados.**
- **No repositório "Trilha Python Dio", cada módulo fica em uma branch: a 00 é a de fundamentos e a 01 é a de estrutura de dados.**
- **O fork cria o repositório na sua própria conta do GitHub, e o endereço passa a ter o seu usuário seguido do nome do repositório.**
- **git clone \<url-do-repositorio> cria, na pasta atual do terminal, uma pasta com os arquivos do projeto.**
- **Depois de clonar, é preciso rodar git checkout \<branch-do-modulo> para acessar os arquivos do módulo, pois a pasta não abre na branch de estrutura de dados.**

## O que esta nota responde

- Como encontro e baixo os arquivos de código do curso de Python da DIO?
- Para que serve o fork e por que fazer isso antes de clonar o repositório?
- Como troco de branch para ver os arquivos de outro módulo?

## Conceitos

**Estruturas de dados em Python** · **Repositório no GitHub** · **Branch** · **Fork** · **git clone** · **git checkout** · **Organização dos arquivos por módulo**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Apresentação do módulo e repositório | ▪ |
| Fork, clonagem e troca de branch | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Fork** | Cria o repositório na sua própria conta do GitHub; o endereço deixa de apontar para o usuário original e passa a ter o seu usuário, seguido do nome do repositório. |
| **Clonagem** | Passo seguinte ao fork, que traz os arquivos do repositório para o seu computador. |

## Pegadinhas

- Fork não é clone: o fork cria o repositório na sua conta do GitHub; o clone traz os arquivos para o seu computador.
- A branch 00 é a de fundamentos, o primeiro módulo; a de estrutura de dados, o módulo atual, é a 01.
- Clonar não deixa você na branch de estrutura de dados: ainda é preciso mudar para a 01 com git checkout.
- Os módulos são separados por branches; os assuntos (listas, tuplas) são separados por pastas dentro da branch do módulo.
- O código do repositório nem sempre é exatamente igual ao do slide; o que se mantém é o conceito principal.

## Teste-se

> [!question]- Quais são os assuntos deste módulo?
> Listas, tuplas, conjuntos, dicionários e funções.

> [!question]- Como os arquivos do repositório do curso estão divididos?
> Por branches, de acordo com o módulo. Na gravação da aula existiam duas: 00 (fundamentos) e 01 (estrutura de dados).

> [!question]- O que muda no endereço do repositório depois do fork?
> Ele deixa de apontar para o usuário original e passa a ter o seu usuário, seguido do nome do repositório.

> [!question]- Qual é a sequência do fork até acessar os arquivos do módulo?
> Fazer o fork, copiar a URL, acessar a pasta de destino e executar o git clone. Depois, entrar na pasta do projeto e mudar de branch com git checkout.

> [!question]- Como ver os arquivos de outro módulo?
> Fazendo git checkout para a branch correspondente. Os arquivos exibidos na pasta passam a ser os daquele módulo.

> [!question]- Para que serve dar uma estrelinha no repositório?
> Para receber atualizações e ser notificado.

## Conteúdo

### Estruturas de dados em Python

Este módulo dá seguimento à formação e aprofunda o estudo das **estruturas de dados** em Python. Os assuntos são:

- listas;
- tuplas;
- conjuntos;
- dicionários;
- funções.

Essas estruturas são largamente utilizadas no desenvolvimento de código em Python, seja em aplicações web, em aplicações desktop ou em aplicações que envolvem ciência de dados. Além de muito úteis, elas fazem parte da base da própria linguagem.

Algumas delas já apareceram no módulo de fundamentos, mas em uma utilização bem simples: não foram discutidos os métodos que elas possuem nem as formas de tirar vantagem delas. A ideia deste módulo é fazer justamente isso.

### Como o módulo funciona

As aulas são conduzidas por slides, e os trechos de código que aparecem neles também existem como arquivos prontos. É a mesma dinâmica já vista bastante no módulo de fundamentos.

Esses arquivos ficam no repositório do curso, para que seja fácil:

- baixar o código;
- customizar e alterar os exemplos;
- executar tudo na própria máquina;
- acompanhar os slides sem a preocupação de digitar ao mesmo tempo.

Neste módulo, o mais importante é a troca de ideias: passar pelos slides e entender a explicação dos termos, e não necessariamente codificar. Isso porque os exemplos não mudam pelo fato de serem ou não executados na hora no VS Code. Ainda assim, quando surgir uma necessidade específica, o arquivo é alterado no VS Code para customizar o código e montar um exemplo diferente.

### O repositório do curso no GitHub

O repositório é uma novidade em relação ao módulo de fundamentos, pois não havia sido mostrado lá. Ele pertence à DIO (Digital Innovation One) e está no GitHub. Para encontrá-lo, acesse o GitHub e procure por "Trilha Python Dio".

O acesso provavelmente cairá na branch principal. A aparência dessa página pode estar diferente dependendo do momento em que você a acessar, porque ela ainda será customizada, com alguns links e todos os arquivos de todos os módulos.

### A organização por branches

O ponto que merece mais atenção é a forma como o projeto está dividido: os arquivos são separados por **branches**, de acordo com o módulo. Conforme as aulas são gravadas, os arquivos e o código vão sendo disponibilizados. No momento da gravação desta aula, existiam apenas duas branches:

| Branch | Módulo | O que contém |
|---|---|---|
| `00` | Fundamentos, o primeiro módulo do curso | Pasta de fundamentos, com todos os arquivos discutidos naquele módulo |
| `01` | Estrutura de dados, o módulo atual | Pasta de estrutura de dados, com os arquivos separados por assunto |

A pasta de estrutura de dados tem no GitHub a mesma organização que aparece no VS Code. Por isso, ao acessar a pasta de listas, você encontra todos os arquivos de listas; ao acessar a de tuplas, todos os arquivos de tuplas. Esses arquivos representam os códigos usados ao longo do módulo.

O caminho até os arquivos de um assunto é este:

```mermaid
flowchart LR
    A["GitHub"] --> B["Buscar: Trilha Python Dio"]
    B --> C["Branch 01"]
    C --> D["Pasta de estrutura de dados"]
    D --> E["Pasta do assunto: listas, tuplas"]
    E --> F["Arquivos de código"]
```

Esses arquivos representam os códigos que aparecem nos slides, durante a explicação de cada aula. Sempre que houver um trecho de código em um slide, ele também estará no repositório.

Por exemplo, ao abrir a pasta de listas e entrar no arquivo de fatiamento, você encontra um trecho de código que vai aparecer no slide. Nem sempre ele estará exatamente igual, mas o conceito principal será o mesmo no GitHub.

### Fork: o repositório na sua conta

Antes de clonar, o professor aconselha fazer um **fork** do repositório, que cria esse repositório na sua própria conta do GitHub. O endereço deixa de apontar para o usuário original e passa a ter o seu usuário, seguido do nome do repositório.

Na página do repositório, faça duas coisas:

- clique em **Fork**, para criar o repositório na sua conta;
- dê uma **estrelinha**, para receber atualizações e ser notificado.

O professor acredita que, ao fazer o fork ou dar a estrelinha, o GitHub já coloca você automaticamente para seguir o repositório.

### Clonando o repositório

Com o fork feito, o passo seguinte é a clonagem, que traz os arquivos para o seu computador:

- copie a URL do repositório;
- no terminal, acesse a pasta em que você quer colocar o projeto (na aula, foi usada a pasta `tmp`);
- execute o `git clone` com a URL copiada.

```bash
git clone <url-do-repositorio>
```

O comando cria uma pasta com o projeto da trilha Python. Basta acessá-la para começar a trabalhar.

```mermaid
flowchart LR
    A["Fazer o fork"] --> B["Copiar a URL"]
    B --> C["Acessar a pasta de destino"]
    C --> D["Clonar com git clone"]
    D --> E["Entrar na pasta do projeto"]
    E --> F["Mudar de branch com git checkout"]
```

### Mudando de branch para acessar cada módulo

Ao entrar na pasta recém-clonada, você ainda não está na branch de estrutura de dados. Por isso, para acessar os arquivos deste módulo, é preciso mudar de branch com o `git checkout`, informando a branch 01, de estrutura de dados:

```bash
git checkout <branch-do-modulo>
```

Feito o checkout, os arquivos do módulo já ficam disponíveis na pasta. Ao exibi-los em formato de árvore no terminal, fica mais fácil conferir que todos estão lá.

O mesmo processo vale para os outros módulos. Quando você avançar para outro módulo, ou se apenas quiser ver os arquivos de um que ainda não começou a estudar, faça o checkout para a branch correspondente.

> [!exemplo] Alternando entre módulos
> Na aula, o professor faz o checkout para o módulo de fundamentos e exibe os arquivos novamente: eles já foram alterados e passaram a ser os daquele módulo.
> Em seguida, ele volta para a branch de estrutura de dados, que será usada na tela sempre que for preciso dar algum exemplo.

Com isso, ficam apresentados o funcionamento deste módulo e a forma de acessar os arquivos codificados durante a preparação do material.

## Relacionado

- [[estruturas-condicionais-em-python-simples-compostas-e-aninhadas]]
- [[estruturas-de-repeticao-em-algoritmos-loops-for-e-while]]
- [[fundamentos-de-algoritmos-vetores-matrizes-e-estruturas-de-dados]]
- [[estruturas-de-repeticao-em-python-for-range-while-break-e-continue]]

---

## Revisão da transcrição

> [!quote]- 2 frase(s) descartadas como ruído de vídeo (inscrição, saudação, despedida)
> - Sejam bem-vindos ao módulo 2 do nosso curso Trilha 4.
> - mas como é que eu faço para baixar isso tem algum jeito especial alguma questão que eu tenho que me atentar não tem vem aqui na raiz do repositório clica no botão verdinho aqui de code copia aqui é a forma que você quer clonar pode ser HTTPS pode ser SSH escolhe aí se você já tem chave configurado no seu no seu repositório GitHub na sua conta que você consegue usar se não, você usa aqui o HTTPS, ?
