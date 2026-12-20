---
titulo: "Engenharia de Prompts — como os modelos de linguagem lembram do que foi dito"
tags: [prompt, ia, conceitos, fundamentos, chatbots, estudo]
data: 2026-12-20
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 3
conceitos: [memória persistente, janela de contexto, tokens, descarte de tokens antigos, analogia da lousa, contexto entre prompts, memória do ChatGPT, instruções personalizadas]
---

# Engenharia de Prompts — como os modelos de linguagem lembram do que foi dito

> [!resumo] Do que se trata
> A aula explica que os modelos de linguagem não têm memória persistente entre interações e mantêm o contexto de uma mesma conversa por meio da janela de contexto, que descarta os tokens mais antigos quando o limite é atingido. Um exemplo com perguntas sobre aliança e Azeroth mostra como o contexto anterior transforma uma resposta genérica em uma resposta específica sobre World of Warcraft. Por fim, apresenta recursos de chatbots como memória e instruções personalizadas do ChatGPT, que guardam informações entre conversas.

## Para lembrar

- **Modelos de linguagem não possuem memória persistente: quando uma interação termina, não lembram do que foi dito em conversas passadas.**
- **Janela de contexto é o limite de tokens que o modelo processa simultaneamente; ao atingir o limite, os tokens mais antigos são descartados para dar lugar aos novos.**
- **A mesma pergunta ('o que é aliança?') recebe resposta genérica sem contexto e resposta específica quando uma pergunta anterior sobre Azeroth ainda está na janela de contexto.**
- **Em conversas longas, é preciso reforçar as informações mais importantes para o modelo não perdê-las quando a janela enche.**
- **No ChatGPT, os recursos de memória e instruções personalizadas permitem armazenar informações entre chats e seguir diretrizes definidas pelo usuário; o tamanho da janela varia conforme o modelo.**

## O que esta nota responde

- Por que o modelo de linguagem não lembra do que eu falei em outra conversa?
- O que é a janela de contexto e o que acontece quando o limite de tokens é atingido?
- Como fazer o ChatGPT guardar informações e seguir minhas diretrizes entre chats?

## Conceitos

**memória persistente** · **janela de contexto** · **tokens** · **descarte de tokens antigos** · **analogia da lousa** · **contexto entre prompts** · **memória do ChatGPT** · **instruções personalizadas**

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Janela de contexto** | O limite de tokens que o modelo consegue processar simultaneamente. É nela que o modelo mantém as informações de uma mesma interação. |

## Pegadinhas

- Os modelos de linguagem não têm memória persistente entre interações, mas mantêm o contexto dentro de uma mesma interação por meio da janela de contexto.
- Quando o limite da janela de contexto é atingido, são descartados os tokens mais antigos, não os mais novos.
- O tamanho da janela de contexto depende do modelo utilizado; os recursos de memória dependem das funcionalidades do chatbot.
- Memória e instruções personalizadas do ChatGPT são recursos do chatbot que contornam a limitação; não são memória persistente do modelo em si.

## Teste-se

> [!question]- Os modelos de linguagem lembram de conversas passadas?
> De maneira geral, não. Eles não possuem memória persistente entre interações.

> [!question]- O que é a janela de contexto?
> É o limite de tokens que o modelo consegue processar simultaneamente. É nela que ele mantém as informações de uma mesma interação.

> [!question]- O que acontece quando o limite da janela de contexto é atingido?
> Os tokens mais antigos são descartados para dar lugar aos mais novos.

> [!question]- No exemplo de World of Warcraft, por que a segunda pergunta sobre 'aliança' recebe uma resposta específica?
> Porque a pergunta anterior sobre Azeroth ainda estava dentro da janela de contexto, e o modelo a usou como contexto. Por isso respondeu que a Aliança é uma das duas principais facções do jogo.

> [!question]- O que fazer se a conversa for longa a ponto de se aproximar do limite da janela?
> Reforçar as informações mais importantes para que o modelo mantenha o foco, já que ele começa a perder o que foi dito no início.

> [!question]- Que recursos do ChatGPT permitem guardar informações entre conversas?
> Memória e instruções personalizadas. Elas permitem armazenar algumas informações entre os chats e seguir diretrizes que você estabelecer.

## Conteúdo

### Como os modelos de linguagem lembram do que foi dito

De maneira geral, os modelos de linguagem **não possuem memória persistente** entre interações: depois que uma interação termina, eles não lembram do que foi dito em conversas passadas.

Dentro de uma mesma interação, porém, o modelo consegue manter o contexto do que foi dito. Isso acontece por meio da **janela de contexto**.

> [!definicao] Janela de contexto
> O limite de tokens que o modelo consegue processar simultaneamente. É nela que o modelo mantém as informações de uma mesma interação.

Cada modelo possui uma janela de contexto de tamanho diferente. Quando esse limite é atingido, os tokens mais antigos são descartados para dar lugar aos mais novos.

```mermaid
flowchart LR
    A["Nova informação na conversa"] --> B{"Limite da janela atingido?"}
    B -- "Não" --> C["Mantém todo o contexto"]
    B -- "Sim" --> D["Descarta os tokens mais antigos"]
    D --> E["Abre espaço para os tokens novos"]
```

> [!exemplo] A analogia da lousa
> Pense na lousa de uma sala de aula. Ela tem um espaço limitado onde o professor pode escrever. Conforme ele adiciona mais informações, esse espaço vai acabando, e ele precisa apagar o que escreveu no início para poder escrever coisas novas. A janela de contexto funciona basicamente assim: o modelo mantém as informações nessa janela e, quando o limite é alcançado, as informações mais antigas dão lugar às mais novas.

### Exemplo prático: o contexto mudando a resposta

Para ver a janela de contexto em ação, basta uma sequência de prompts bem simples:

| Ordem | Prompt | Contexto disponível | Resposta do modelo |
|---|---|---|---|
| 1 | "Em poucas palavras, o que é aliança?" | Nenhum | Uma resposta genérica |
| 2 | "O que é Azeroth?" | O prompt anterior | Um mundo fictício onde se passa a maior parte da história de *World of Warcraft* |
| 3 | "O que é a aliança?" | Os prompts anteriores, incluindo a pergunta sobre Azeroth | Uma das duas principais facções desse jogo |

Enviado sem nenhum contexto, o primeiro prompt leva o modelo a uma resposta genérica. Já no terceiro, a mesma pergunta recebe uma resposta específica, porque o modelo usa a pergunta anterior sobre Azeroth como contexto para o novo prompt. Isso só acontece porque essa pergunta ainda está dentro da janela de contexto.

Se a conversa continuasse e mais informações fossem adicionadas até o limite ser alcançado, o modelo começaria a perder o que foi dito no início. Por isso, seria necessário reforçar as informações mais importantes para que ele mantivesse o foco.

### Alternativas para guardar informações entre conversas

Alguns chatbots oferecem recursos que contornam essa limitação. O ChatGPT, por exemplo, tem funcionalidades como **memória** e **instruções personalizadas**, que permitem ao modelo:

- armazenar algumas informações entre os chats;
- seguir diretrizes que você estabelecer.

> [!atenção] O tamanho da janela de contexto varia de acordo com o modelo utilizado, e os recursos de memória variam de acordo com as funcionalidades do chatbot que você está usando.

Com essa noção básica de como funciona a memória desses modelos, o próximo passo é conhecer os elementos essenciais para construir um bom prompt.

## Relacionado

- [[engenharia-de-prompts-roteiro-do-curso-visao-geral-aplicacoes-praticas-e-conside]]
- [[engenharia-de-prompts-como-os-modelos-de-linguagem-entendem-um-prompt]]
- [[engenharia-de-prompts-pre-requisitos-ferramentas-e-conteudo-do-curso]]
