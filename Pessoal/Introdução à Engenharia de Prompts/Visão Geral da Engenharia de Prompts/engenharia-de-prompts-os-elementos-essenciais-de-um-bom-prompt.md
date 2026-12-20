---
titulo: "Engenharia de Prompts — os elementos essenciais de um bom prompt"
tags: [prompt, ia, fundamentos, conceitos, caso-pratico]
data: 2026-12-20
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 8
conceitos: [Instrução clara, Contexto adequado, Exemplos no prompt, Dados de entrada, Formato da saída, Ganchos narrativos, Iteração sobre a resposta]
---

# Engenharia de Prompts — os elementos essenciais de um bom prompt

> [!resumo] Do que se trata
> A aula apresenta os cinco elementos essenciais de um bom prompt (instrução clara, contexto adequado, exemplos, dados de entrada e formato da saída) usando do começo ao fim o exemplo da criação de uma história para uma campanha de RPG de mesa. Cada elemento acrescenta uma camada de informação ao pedido, e a aula mostra como especificar o formato da saída por quantidade de parágrafos e estrutura, juntando tudo em um único prompt. Por fim, analisa a história gerada, mostrando que ela atende a todos os requisitos, e aponta que é possível iterar sobre a resposta e aplicar os mesmos elementos em outros contextos.

## Para lembrar

- **A instrução é a tarefa específica que o modelo deve realizar e deve ser clara e sem ambiguidades, para evitar interpretações erradas.**
- **A instrução diz o que fazer; o contexto mostra em que situação aquilo acontece e pode oferecer ganchos narrativos que o modelo aproveita.**
- **Exemplos orientam o formato ou o estilo da resposta, servindo de referência de como a tarefa deve ser realizada.**
- **Dados de entrada são a informação ou o problema que o modelo deve processar: uma pergunta, uma situação ou um texto (como em um pedido de resumo).**
- **O formato da saída define comprimento, nível de detalhe ou formato da resposta, como lista de bullet points, JSON ou número de parágrafos com estrutura definida.**

## O que esta nota responde

- Quais são os elementos essenciais de um bom prompt?
- Qual a diferença entre instrução e contexto em um prompt?
- Como especificar o formato da saída que eu quero do modelo?

## Conceitos

**Instrução clara** · **Contexto adequado** · **Exemplos no prompt** · **Dados de entrada** · **Formato da saída** · **Ganchos narrativos** · **Iteração sobre a resposta**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Os cinco elementos de um prompt | ▪▪ |
| Prompt completo aplicado e resultado analisado | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Instrução** | A tarefa específica que você quer que o modelo realize. Deve ser clara e evitar ambiguidades, para que o modelo não interprete errado o que foi pedido. |
| **Contexto** | Informações que ajudam o modelo a entender melhor a tarefa e a produzir uma resposta mais precisa e relevante. |
| **Ganchos narrativos** | Pontos de partida que o modelo pode aproveitar para enriquecer ainda mais a história. |
| **Exemplos** | Orientam o modelo sobre o formato ou o estilo desejado para a resposta. Servem para ilustrar como queremos que a tarefa seja realizada ou para fornecer uma referência. |
| **Dados de entrada** | As informações ou o problema específico que você deseja que o modelo processe ou resolva, como uma pergunta, uma situação ou um texto. |
| **Formato da saída** | Especifica como você deseja que a resposta do modelo venha, em termos de comprimento, nível de detalhe ou formato. |

## Pegadinhas

- A instrução diz o que fazer; o contexto mostra em que situação aquilo acontece.
- No exemplo do RPG, os dados de entrada são os personagens e o vilão, não a descrição da maldição, que é o contexto.
- Os exemplos orientam o formato ou o estilo da resposta; o formato da saída é que especifica comprimento, nível de detalhe ou formato.
- Numa história, o formato da saída não foi lista de bullet points nem JSON: foi definido pela quantidade de parágrafos (dois a três) e pela estrutura de cada parte.

## Teste-se

> [!question]- Quais são os cinco elementos essenciais de um bom prompt?
> Instrução clara, contexto adequado, exemplos, dados de entrada e formato da saída.

> [!question]- Por que a instrução deve ser clara?
> Para evitar ambiguidades e impedir que o modelo interprete errado o que foi pedido.

> [!question]- Quais formas os dados de entrada podem ter?
> Uma pergunta, uma situação ou um texto, como quando se pede um resumo.

> [!question]- Que exemplos de formato da saída a aula cita?
> Uma lista de bullet points ou o formato JSON. No caso da história, a quantidade de parágrafos e a estrutura de cada parte.

> [!question]- Que estrutura foi pedida para a história do RPG?
> De dois a três parágrafos: uma introdução impactante, o primeiro desafio e um gancho final que motive os jogadores a explorar a cidade.

> [!question]- O que fazer se o resultado não for o ideal?
> Iterar sobre a resposta, pedindo alterações e sendo cada vez mais específico.

## Conteúdo

## Elementos essenciais de um bom prompt

Um bom prompt é composto por alguns elementos essenciais. Para mostrar cada um deles, a aula usa um mesmo exemplo do começo ao fim: a criação de uma história para um **RPG de mesa**. Cada elemento acrescenta uma camada de informação ao pedido.

### Instrução clara

A **instrução** é a tarefa específica que você quer que o modelo realize. Ela deve ser clara e evitar ambiguidades, para que o modelo não faça nenhuma interpretação errada do que foi pedido.

No exemplo do RPG, a instrução seria pedir *uma história para uma campanha de RPG de fantasia envolvendo um grupo de aventureiros presos em uma cidade amaldiçoada*.

Com essa instrução, o modelo entende três coisas:

- queremos uma história inicial para uma campanha de RPG;
- o gênero é fantasia;
- o cenário específico é a cidade amaldiçoada.

### Contexto adequado

O **contexto** fornece informações que ajudam o modelo a entender melhor a tarefa e a produzir uma resposta mais precisa e relevante. A instrução diz *o que* fazer; o contexto mostra *em que situação* aquilo acontece.

> [!exemplo] Contexto para a campanha de RPG
> "A cidade foi tomada por uma maldição que impede qualquer um de sair. Os moradores estão desaparecendo misteriosamente e as sombras parecem ganhar vida. Os jogadores são aventureiros que chegaram à cidade pouco antes da maldição começar, em busca de tesouros escondidos."

Esse contexto ajuda o modelo a criar uma história mais rica e conectada ao tema da campanha. Os detalhes fornecidos também oferecem possíveis **ganchos narrativos**, pontos de partida que o modelo pode aproveitar para enriquecer ainda mais a história.

### Exemplos

Os **exemplos** orientam o modelo sobre o formato ou o estilo que desejamos para a resposta. Eles servem para ilustrar como queremos que a tarefa seja realizada ou para fornecer uma referência. No caso de uma história, o exemplo pode ser um breve resumo de como ela deve se desenrolar.

> [!exemplo] Exemplo de início para a história
> "A história pode começar com os aventureiros sendo atacados por sombras vivas na entrada da cidade, forçando-os a buscar refúgio na taberna local. Lá eles encontram um velho contador de histórias que fala sobre uma relíquia perdida que pode quebrar a maldição."

Com esse exemplo, mostramos ao modelo que queremos uma introdução com ação e um gancho inicial interessante.

### Dados de entrada

Os **dados de entrada** são as informações ou o problema específico que você deseja que o modelo processe ou resolva. Podem ser:

- uma pergunta;
- uma situação;
- um texto, como no caso de prompts em que você pede ao modelo um resumo.

No exemplo do RPG, os dados de entrada são os personagens.

> [!exemplo] Dados de entrada: os personagens
> "Os aventureiros incluem um ladino sarcástico, um clérigo com uma conexão misteriosa com as sombras, um bárbaro e um mago que busca conhecimento proibido. O vilão principal é uma figura encapuzada que manipula a maldição das sombras."

Esses detalhes ajudam o modelo a personalizar a história para o grupo e para o tema da campanha.

### Formato da saída

O último elemento essencial é o **formato da saída**. Com ele, você especifica como deseja que a resposta do modelo venha, seja em termos de comprimento, de nível de detalhe ou de formato. Por exemplo, você pode pedir que a resposta seja retornada:

- em uma lista de *bullet points*;
- no formato `JSON`.

### Visão geral dos elementos

| Elemento | Função | No exemplo do RPG |
|---|---|---|
| Instrução clara | Define a tarefa específica, sem ambiguidade | História de fantasia com aventureiros presos em uma cidade amaldiçoada |
| Contexto adequado | Ajuda o modelo a entender a tarefa e a responder com precisão | A maldição, os desaparecimentos, as sombras vivas e a chegada dos jogadores |
| Exemplos | Orientam o formato ou o estilo da resposta | Ataque das sombras, refúgio na taberna e a relíquia perdida |
| Dados de entrada | Informação ou problema que o modelo deve processar | Os personagens e o vilão |
| Formato da saída | Define comprimento, detalhes ou formato da resposta | Lista de *bullet points* ou `JSON` |

### Especificando o formato da saída no exemplo

Neste exemplo, como o objetivo é criar uma história, o formato da saída é definido pela **quantidade de parágrafos** e pela estrutura de cada parte. A instrução acrescentada ao prompt foi:

> A história deve ter de dois a três parágrafos, começando com a introdução impactante, seguida pelo primeiro desafio e um gancho final que motive os jogadores a explorar a cidade.

Com essa especificação, o modelo sabe exatamente como estruturar a resposta para atender ao que se espera dele.

### Juntando todos os elementos

Reunidos, os elementos vistos formam um prompt completo, com:

- instrução clara;
- contexto adequado;
- exemplos;
- dados de entrada;
- formato de saída desejado.

Ao enviar esse prompt com todos os elementos, o modelo gerou a seguinte saída:

> [!exemplo] Saída gerada pelo modelo
> O grupo de aventureiros chega à cidade de Nocturnos atraído por rumores de um tesouro escondido nas catacumbas abaixo de suas ruas antigas. Porém, mal atravessam os portões da noite, uma escuridão repentina toma conta do lugar, e sombras ganham vida, atacando com fúria crescente. Em uma luta desesperada para sobreviver, o grupo se vê forçado a correr até a taberna local, onde o cheiro de vinho e madeira envelhecida se mistura ao ar pesado e denso. As portas se fecham com um estrondo, e os aventureiros se refugiam ofegantes, enquanto as sombras batem contra as paredes de madeira da taberna.
>
> Dentro, um velho contador de histórias, sentado em uma mesa próxima à lareira, observa os intrusos com olhos cansados. "Vocês chegaram na pior hora", diz ele com voz rouca, revelando que a cidade foi amaldiçoada por uma relíquia perdida, um artefato de poder. A sombra que assola Nocturnos não é apenas um pesadelo: é comandada por um ser encapuzado, um antigo mestre das trevas que há muito manipula a cidade. Para quebrar a maldição e libertar a cidade, a relíquia deve ser recuperada e destruída, mas ninguém que tenha saído em busca dela jamais voltou.
>
> Com o som de vidro quebrando e um grito distante, as sombras que rondam a cidade começam a se aproximar mais rapidamente. O contador faz uma pausa e, com um olhar preocupado, revela que o vilão não permitirá que a busca pela relíquia seja fácil. O grupo deve enfrentar os horrores de Nocturnos, resolver os mistérios que envolvem a cidade e encontrar o artefato antes que seja tarde demais, ou se tornará vítima da maldição que o prende ali para sempre.

### Analisando o resultado

A história retornada atende aos detalhes pedidos:

- seguiu o formato da saída, com no máximo três parágrafos;
- começou com uma introdução impactante;
- apresentou o primeiro desafio;
- terminou com um gancho que motiva os jogadores a explorar a cidade.

O modelo também considerou todo o contexto fornecido e levou em conta os dados de entrada. Isso mostra como um prompt construído com esses elementos faz o modelo retornar justamente o que se espera.

Se o resultado ainda não for o ideal, é possível explorar mais: iterar sobre a resposta, pedindo alterações e sendo cada vez mais específico.

### Aplicações em outros contextos

Os mesmos elementos servem para criar prompts em diferentes contextos, por exemplo:

- criar conteúdo para redes sociais;
- revisar um texto que você escreveu.

São várias as possibilidades e aplicações. Com isso, encerra-se esta etapa, com o convite a explorar cada vez mais a capacidade dos modelos de linguagem.

## Relacionado

- [[engenharia-de-prompts-roteiro-do-curso-visao-geral-aplicacoes-praticas-e-conside]]
- [[03 - Desbloquear Soluções com IA Generativa]]
- [[07 - Caso Manus - Configurando o Prompt]]
- [[engenharia-de-prompts-como-os-modelos-de-linguagem-entendem-um-prompt]]
