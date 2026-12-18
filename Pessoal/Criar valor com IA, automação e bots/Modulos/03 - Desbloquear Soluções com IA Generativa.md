---
tema: "Desbloquear Soluções com IA Generativa"
curso: "Criar valor com IA, automação e bots"
fonte: "gravacao"
origem: "sistema:alsa_output (gravação de aula)"
data: 2026-06-21
tags: [estudo, ia-generativa, prompt, openai, automacao]
---

# Desbloquear Soluções com IA Generativa — prompts, ferramentas e casos reais

> Em uma frase: a IA generativa não é mágica de filme — é matemática preditiva, e o resultado que você tira dela é tão bom quanto o **prompt** que você dá.

## 👋 Vamos começar

Olá, Pablo! Você já viu IA generativa fazendo imagens engraçadas e vozes estranhas na internet. Mas ela também tem uso sério: realizar tarefas que você não teria tempo, dinheiro ou habilidade de fazer na mão.

Este módulo segue quatro passos, cada um apoiado no anterior:

```mermaid
flowchart LR
    A["Como a IA realmente funciona"] --> B["Como escrever bons prompts"]
    B --> C["Ferramentas do mercado"]
    C --> D["IA plugada numa automação de verdade"]
```

---

## 📖 Entendendo passo a passo

### A IA não "pensa" — ela prevê

A IA de hoje é um sistema de previsão: recebe uma entrada e calcula a saída mais provável. Saber disso serve para você ter a expectativa certa e usar bem a ferramenta.

A IA dos filmes, portanto, não existe (ainda). Para entender por quê, vale comparar como nós aprendemos com como o computador aprende.

> [!exemplo] Aprender a dirigir
> Dirigir é complexo, mas a gente chega no volante já carregando uma vida inteira de conhecimento sobre como o mundo e o nosso corpo funcionam.
>
> O computador **não tem nada disso de graça** — por isso fazer um carro autônomo é tão difícil.

Sem essa bagagem, o computador precisa ser **treinado em muitos e muitos dados**. Com esse mar de dados, ele cria um modelo preditivo.

> [!definicao] Modelo preditivo
> Um **modelo preditivo** responde à pergunta: dada uma entrada, qual a saída mais provável?

> [!definicao] Machine Learning
> **[[Machine Learning]]** é esse processo de treinar o computador com muitos dados até ele criar um modelo preditivo. É matemática complexa detectando padrões em dados.

> [!important] Guarde isto
> Quase toda "IA" de hoje é, mais precisamente, **machine learning**. O ChatGPT não está "conversando" com você; ele está **prevendo** as próximas palavras mais prováveis com base no que você escreveu.

> [!exemplo] A regressão linear do salto em distância (módulo 1)
> Aquele modelinho que previa a distância pela altura é a mesma ideia, só que o ChatGPT faz isso numa escala gigantesca.

Entender isso não é para "matar a graça" — é para você saber **o que esperar** e **como usar bem**.

### Prompt: lixo entra, lixo sai

O prompt é a instrução que você dá ao modelo, e é por ele que você controla o resultado. Como a saída é uma **previsão a partir da sua entrada**, a qualidade do que você pede determina a qualidade do que recebe.

O curso mostra isso com geração de imagem:

| Prompt | Texto | Resultado |
|---|---|---|
| **Pobre** | *"um gato"* | Genérico, às vezes esquisito |
| **Rico** | *"uma imagem realista de um gato caramelo ao lado de um carro, numa rua movimentada de uma cidade inglesa"* | Muito melhor |

> [!important] Guarde isto
> ***Garbage in, garbage out.*** Quanto mais **contexto, detalhe e objetivo** você der no prompt, melhor (e mais barata) a resposta.

#### Na prática: anatomia de um bom prompt

Um bom prompt diz quatro coisas:

1. **O que** você quer.
2. **Em que estilo ou formato**.
3. **Para quem ou com qual objetivo**.
4. **Com quais restrições**.

> [!exemplo] Do fraco ao forte
> - **Fraco:** "Escreva"
> - **Forte:** "Escreva um e-mail curto, tom amigável, agradecendo a visita de um cliente chamado João, citando que ele elogiou a sobremesa"

### Ferramentas de IA generativa (panorama)

As ferramentas de IA generativa são os produtos em que você aplica seus prompts, cada um voltado a um tipo de tarefa. O mercado muda rápido, mas estas são as favoritas citadas na aula:

| Ferramenta | Para que serve | Exemplo ou diferencial |
|---|---|---|
| **ChatGPT** | Conversa e tarefas de texto; hoje também imagens | Receitas, cartas de apresentação |
| **AWS PartyRock** | Cria *apps* de IA generativa usando só linguagem natural | Um gerador de cartões de Natal a partir de uma descrição de estilo |
| **Midjourney** | Geração de imagens e vídeos por IA | — |
| **Notion AI** | Parecido com ChatGPT, mas roda **dentro** do Notion | Tem o **contexto** dos seus documentos, o que melhora a qualidade das respostas |

> [!important] Guarde isto
> Dar **contexto** ao modelo (como o Notion AI faz com seus documentos) é uma das alavancas mais fortes de qualidade.

### Por que IA custa caro (poder de computação e tokens)

O custo da IA tem duas origens: o poder de computação para treinar e operar modelos, e a cobrança por uso quando o modelo é de terceiros. Conhecer as duas ajuda a prever a conta antes de ela chegar.

#### O custo de treinar

Treinar e operar modelos é **caro** porque consome **muito poder de computação**. Mas atenção: **nem todo modelo precisa disso**. O que pesa é o volume de dados, como mostra a comparação:

| | **Grok 2** (xAI, de Elon Musk) | **Classificação de imagens** (os 50 mil dígitos do módulo 1) |
|---|---|---|
| **Tipo de modelo** | Treinado com um volume gigantesco de dados | Modelo simples |
| **O que exige** | Cerca de **20 mil GPUs NVIDIA H100**, cada uma custando dezenas de milhares de libras | Um MacBook Pro, com bibliotecas como o **TensorFlow** |
| **Esforço de treino** | Enorme poder de computação | **Poucos minutos** |

#### O custo de usar

Quando você usa um modelo de **terceiros** (via API), normalmente há **custo por uso**, medido em tokens.

> [!definicao] Tokens
> **[[Tokens]]** são pedaços de texto, a unidade em que o uso do modelo é medido e cobrado.

> [!atenção] O custo escala
> Parece barato por chamada, mas, **multiplicado por milhares de execuções**, a conta cresce.

### Mãos à obra: IA dentro da automação do restaurante

Esta automação envia a cada cliente que avaliou o restaurante um **e-mail de agradecimento personalizado**, escrito por IA. Ela reúne tudo o que veio antes: previsão, prompt, contexto e custo.

No módulo 2, cada cliente que avaliava o restaurante era adicionado a uma lista de e-mail. Agora vamos **um passo além**: o conteúdo do e-mail é gerado a partir da **própria avaliação** que a pessoa deixou, usando o **primeiro nome** dela. Fica muito mais genuíno.

```mermaid
flowchart LR
    A["Cliente avalia o restaurante"] --> B["Contato entra na lista de e-mail (módulo 2)"]
    B --> C["Gatilho: novo contato na lista"]
    C --> D["Send Prompt: API da OpenAI gera o texto"]
    D --> E["Cliente recebe o e-mail personalizado"]
```

#### Na prática: o segundo Zap

1. **Gatilho:** "novo contato adicionado à lista de e-mail". Ele encadeia com a automação do módulo 2.
2. **Ação de IA:** usar a **API da OpenAI**, que já tem integração nativa no Zapier. O evento **"Send Prompt"** equivale a pedir algo ao ChatGPT e receber o texto de volta.
3. **Escolher o modelo:** a OpenAI tem vários, que variam em **preço e qualidade**. No curso usa-se o **GPT-3.5 Turbo Instruct**, que atende bem e é econômico.
4. **Montar o prompt:** colar um prompt-modelo e **substituir as chaves por variáveis** do contato (nome, nota, comentário da avaliação).
5. **Limitar o custo:** definir o **comprimento máximo** (máximo de tokens) para a chamada não sair cara.
6. **Testar:** rodar o passo, ver o e-mail gerado, ajustar o prompt se quiser, e então enviar.

**Resultado:** cada cliente recebe um e-mail que **parece escrito à mão**, sem ninguém escrever um por um. Economiza horas e ainda evita o tom robótico de um modelo único para todos.

---

## 🧠 Por que isso importa pra você

Esta é a ponte entre os dois primeiros módulos: você junta **automação** (módulo 2) com **IA** e desbloqueia coisas que automação pura não faz — gerar texto, personalizar, interpretar conteúdo.

Entender que é **previsão** (e não mágica) te deixa no controle: você sabe que o **prompt** é o volante e que **tokens custam dinheiro**. Essa mentalidade vale para qualquer ferramenta de IA que surgir.

## 📌 Resumo pra fixar

- IA hoje é, na real, **machine learning**: previsão de padrões a partir de muitos dados.
- O ChatGPT **prevê** texto, não "conversa".
- **Garbage in, garbage out**: a saída é tão boa quanto o **prompt**. Dê contexto, detalhe e objetivo.
- Ferramentas: ChatGPT, AWS PartyRock, Midjourney, Notion AI (esta com o bônus do contexto dos seus docs).
- Modelos grandes custam caro (Grok 2: ~20 mil GPUs H100); modelos simples treinam em minutos.
- Usar modelos de terceiros via API custa por **token** — barato por chamada, mas escala com o volume.
- Dá para **embutir IA numa automação** (Zapier + API OpenAI) para personalizar e-mails automaticamente.

## 🗝️ Palavras novas (do jeito simples)

| Termo | O que é |
|---|---|
| **[[IA Generativa]]** | IA que **cria** conteúdo novo (texto, imagem, áudio) a partir de um pedido. |
| **[[Prompt]]** | A instrução que você dá ao modelo; quanto melhor, melhor o resultado. |
| **[[Machine Learning]]** | Fazer o computador aprender padrões a partir de exemplos. |
| **[[Tokens]]** | Pedaços de texto pelos quais os modelos de IA cobram; medem o "tamanho" da interação. |
| **[[TensorFlow]]** | Biblioteca para treinar modelos de machine learning (ex.: classificar imagens). |
| **[[API OpenAI]]** | Porta de acesso aos modelos da OpenAI (GPT) para usar em apps e automações. |
| **Contexto** | Informação extra que você dá ao modelo para melhorar a resposta (ex.: seus documentos no Notion AI). |

## ✅ Teste-se (pra enraizar)

1. **P:** Por que dizemos que o ChatGPT não "conversa"?
   **R:** Porque ele apenas **prevê** as palavras mais prováveis com base na sua entrada — é matemática preditiva.

2. **P:** Termo mais preciso que "IA" para as ferramentas atuais?
   **R:** **Machine learning** (modelos que aprendem padrões a partir de dados).

3. **P:** O que significa "garbage in, garbage out" para prompts?
   **R:** Prompt vago gera resposta ruim; prompt detalhado e com contexto gera resposta boa.

4. **P:** O que diferencia o Notion AI do ChatGPT comum?
   **R:** Ele roda dentro do Notion e usa o **contexto** dos seus documentos para respostas melhores.

5. **P:** Por que treinar o Grok 2 foi tão caro?
   **R:** Exigiu enorme poder de computação (~20 mil GPUs H100) por ser treinado com um volume gigantesco de dados.

6. **P:** O que são tokens e por que importam?
   **R:** São os pedaços de texto pelos quais a IA cobra; parecem baratos, mas escalam com milhares de chamadas.

7. **P:** No segundo Zap, qual o gatilho e a ação principal?
   **R:** Gatilho: novo contato na lista; ação: gerar com a API da OpenAI um e-mail personalizado a partir da avaliação.

8. **P:** Como limitar o custo da chamada à OpenAI no Zapier?
   **R:** Definindo o comprimento máximo (máximo de tokens) da resposta.

## 🔗 Para continuar

- [[02 - Automatize o Seu Caminho Através do Caos]]
- [[04 - Resolução de Problemas Alimentada por Bots]]
- [[_Índice Criar valor com IA, automação e bots]]
