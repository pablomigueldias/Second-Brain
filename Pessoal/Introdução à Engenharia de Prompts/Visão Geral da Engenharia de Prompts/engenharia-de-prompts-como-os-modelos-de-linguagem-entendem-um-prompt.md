---
titulo: "Engenharia de Prompts — como os modelos de linguagem entendem um prompt"
tags: [ia, prompt, conceitos, fundamentos, redes-neurais-artificiais]
data: 2026-12-20
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 4
conceitos: [Modelos de linguagem de grande escala (LLMs), Arquitetura Transformer, Mecanismo de atenção, Token, Tokenização, Embedding, Distribuição de probabilidades, Previsão do próximo token]
---

# Engenharia de Prompts — como os modelos de linguagem entendem um prompt

> [!resumo] Do que se trata
> A aula explica que os LLMs são treinados com grandes volumes de texto e geram linguagem calculando probabilidades a partir de padrões aprendidos, sem entender o texto como um humano. Apresenta a arquitetura Transformer e seus mecanismos de atenção, ilustrados pela analogia do editor experiente. Por fim, detalha o caminho do prompt até a resposta: tokenização, embeddings, camadas de redes neurais com transformadores e previsão repetida do próximo token por distribuição de probabilidades.

## Para lembrar

- **LLMs não entendem o texto como um ser humano: eles calculam probabilidades com base nos padrões aprendidos no treinamento.**
- **A arquitetura Transformer, apresentada no artigo 'Attention is All You Need', usa mecanismos de atenção que processam cada palavra considerando seu contexto em relação a todas as outras do texto, em vez de ler de forma linear.**
- **Token é a unidade básica em que o texto é dividido para o modelo processar, e pode ser uma palavra, parte de palavra ou um caractere; a tokenização varia conforme o modelo e o idioma.**
- **Embedding é a representação vetorial de cada token, que captura o seu significado.**
- **O modelo gera uma distribuição de probabilidades para prever o próximo token e repete esse processo até completar a sequência de resposta.**

## O que esta nota responde

- Como um modelo de linguagem processa o prompt que eu escrevo até gerar a resposta?
- O que é o mecanismo de atenção do Transformer e por que ele melhora a compreensão do contexto?
- O que são tokens e embeddings, e por que a tokenização muda conforme o modelo e o idioma?

## Conceitos

**Modelos de linguagem de grande escala (LLMs)** · **Arquitetura Transformer** · **Mecanismo de atenção** · **Token** · **Tokenização** · **Embedding** · **Distribuição de probabilidades** · **Previsão do próximo token**

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Modelos de linguagem de grande escala (LLMs)** | Modelos treinados com grandes volumes de dados textuais para compreender e gerar linguagem natural. |
| **Token** | Unidade básica em que o texto é dividido para o modelo processar. Um token pode ser uma palavra, uma parte de palavra ou até mesmo um caractere. |
| **Embedding** | Representação vetorial que captura o significado do token. |
| **Mecanismo de atenção** | Mecanismo do Transformer em que cada palavra é processada considerando o seu contexto em relação a todas as outras palavras do texto. |

## Pegadinhas

- LLMs não entendem o texto como um ser humano; eles calculam probabilidades com base nos padrões aprendidos no treinamento.
- O Transformer não processa o texto de forma linear, como outros modelos; com o mecanismo de atenção, cada palavra é processada em relação a todas as outras do texto.
- A tokenização não é fixa: varia conforme o modelo e conforme o idioma do texto.
- Token não é sinônimo de palavra: pode ser uma palavra, uma parte de palavra ou até um caractere.
- A ordem é tokens → embeddings, e não o contrário: primeiro o texto vira tokens, depois cada token é convertido em embedding.

## Teste-se

> [!question]- Em qual arquitetura os LLMs se apoiam principalmente e em que artigo ela foi apresentada?
> Na arquitetura Transformer, apresentada no artigo Attention is All You Need.

> [!question]- Qual a primeira coisa que o modelo faz ao receber um prompt?
> Converte o texto em uma sequência de tokens.

> [!question]- O que é um embedding?
> É uma representação vetorial que captura o significado do token.

> [!question]- Qual a sequência de processamento de um prompt até a resposta?
> Prompt → tokens → embeddings → camadas de redes neurais com transformadores → distribuição de probabilidades → próximo token. A previsão do próximo token se repete até a sequência de resposta estar completa.

> [!question]- De que fatores depende a tokenização de um texto?
> Do modelo e do idioma do texto processado.

> [!question]- No exemplo da aula com o tokenizer da OpenAI, em quantos tokens a frase foi dividida?
> Em 29 tokens, usando os modelos GPT-4 e GPT-4 Mini.

## Conteúdo

## Como os modelos de linguagem entendem um prompt

Esta etapa dá uma visão geral da engenharia de prompts. O ponto de partida é entender como um modelo de linguagem interpreta o texto que recebe.

### Modelos de linguagem de grande escala (LLMs)

Os **modelos de linguagem de grande escala**, ou **LLMs**, são treinados com grandes volumes de dados textuais para compreender e gerar linguagem natural.

Eles não entendem o texto como um ser humano. O que fazem é calcular probabilidades com base nos padrões que aprenderam durante o treinamento.

### A arquitetura Transformer

Os LLMs se apoiam principalmente na **arquitetura Transformer**, apresentada no artigo *Attention is All You Need*.

O Transformer usa **mecanismos de atenção**. Com eles, cada palavra é processada considerando o seu contexto em relação a todas as outras palavras do texto. Outros modelos, ao contrário, processam o texto de forma linear.

Por isso, os LLMs compreendem o contexto do prompt de maneira mais eficaz. O resultado são respostas mais coerentes e contextualmente relevantes.

> [!exemplo] A analogia do editor experiente
> Imagine um editor experiente revisando a frase "Ana pegou um livro porque achou interessante". Para compreendê-la por completo, ele não lê apenas palavra por palavra, em sequência. Ele busca em outras partes do texto informações como quem é Ana ou por que o livro é interessante.
> De maneira simplificada, esse processo de buscar conexões em diferentes partes do texto, sem seguir uma ordem rígida, funciona como o mecanismo de atenção do Transformer. O mecanismo destaca automaticamente os trechos relevantes para o contexto, e isso torna a análise mais precisa e mais rápida.

### Como o modelo processa um prompt

Quando você fornece um prompt ao modelo de linguagem, ele primeiro converte o texto em uma sequência de tokens. Essa sequência passa então pelas camadas de atenção e por outras transformações até gerar a resposta.

> [!definicao] Token
> Unidade básica em que o texto é dividido para o modelo processar. Um token pode ser uma palavra, uma parte de palavra ou até mesmo um caractere.

#### Tokenização na prática

Uma forma de observar esse processo é o *tokenizer* da OpenAI. No exemplo da aula, com os modelos GPT-4 e GPT-4 Mini, a frase original foi transformada em uma lista de 29 tokens.

> [!atenção] A tokenização não é fixa. Ela varia conforme o modelo e conforme o idioma do texto processado.

#### De tokens a resposta

Depois da tokenização, cada token é convertido em um embedding.

O **embedding** é uma representação vetorial que captura o significado do token.

Em seguida, os embeddings passam pelas camadas de redes neurais com transformadores. Nessas camadas, o modelo aplica as operações que lhe permitem entender o contexto.

Por fim, o modelo gera uma distribuição de probabilidades para prever o próximo token. Esse processo de prever o token seguinte se repete até que a sequência de resposta esteja completa.

```mermaid
flowchart LR
    A["Prompt"] --> B["Tokens"]
    B --> C["Embeddings"]
    C --> D["Camadas de redes neurais com transformadores"]
    D --> E["Distribuição de probabilidades"]
    E --> F["Próximo token"]
    F -->|"repete até completar a sequência"| D
```

De maneira simplificada, é assim que os modelos de linguagem entendem um prompt. A próxima aula trata de como funciona a memória desses modelos.

## Relacionado

- [[engenharia-de-prompts-pre-requisitos-ferramentas-e-conteudo-do-curso]]
- [[engenharia-de-prompts-roteiro-do-curso-visao-geral-aplicacoes-praticas-e-conside]]
- [[engenharia-de-prompts-o-que-e-e-por-que-importa]]
