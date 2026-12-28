---
titulo: "Clean Code em Python: boas práticas para análise de dados"
tags: [python, dados, otimizacao, organizacao, variaveis, fundamentos, clean-code]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 9
conceitos: [Clean Code (código limpo), Legibilidade, Manutenibilidade, Nomes descritivos de variáveis, Código que expressa a intenção, Funções pequenas e separação de responsabilidades, Mágica no código, Uso adequado de comentários]
---

# Clean Code em Python: boas práticas para análise de dados

> [!resumo] Do que se trata
> A aula apresenta o Clean Code como a prática de escrever código funcional, legível, organizado e fácil de manter, e mostra por que isso pesa em projetos de análise de dados, que crescem, mudam e são reutilizados. Compara um código ruim, com variáveis x, y e z e sem contexto, com uma versão melhor, cujos nomes expressam a intenção e conectam o código aos dados. Fecha com quatro regras principais (nomes claros, funções pequenas, evitar "mágica" no código e comentar apenas quando necessário) e com o que essas práticas trazem aos projetos.

## Para lembrar

- **Clean Code é escrever código que não seja apenas funcional, mas também legível, organizado e fácil de manter.**
- **Na prática, o código é muito mais lido do que escrito, porque análises são revisadas, pipelines são ajustados e o código é compartilhado.**
- **Código que retorna o resultado certo ainda pode ser ruim: z = x + y funciona, mas não é descritivo, não tem contexto e não comunica a intenção da análise.**
- **Em pipelines de dados, carregar, limpar e analisar ficam em etapas separadas, o que deixa o código mais organizado e fácil de testar.**
- **Números soltos como 0.8 ou 1000 são "mágica no código": devem ser nomeados e explicados, pois quem lê não sabe se são limite, regra de negócio ou erro.**

## O que esta nota responde

- O que é Clean Code e por que ele importa em análise de dados?
- Por que um código que funciona ainda pode ser considerado ruim?
- Quais são as quatro principais regras de boas práticas para escrever código limpo em Python?

## Conceitos

**Clean Code (código limpo)** · **Legibilidade** · **Manutenibilidade** · **Nomes descritivos de variáveis** · **Código que expressa a intenção** · **Funções pequenas e separação de responsabilidades** · **Mágica no código** · **Uso adequado de comentários**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Clean Code: definição, importância, exemplo ruim | ▪▪ |
| Nomes descritivos e intenção do código | ▪▪ |
| Quatro regras de boas práticas | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Clean Code (código limpo)** | Escrever código que não seja apenas funcional, mas também legível, organizado e fácil de manter. |
| **Função pequena** | Aquela que tem uma única responsabilidade. |
| **Mágica no código** | Valores ou operações que aparecem no código sem explicação. |

## Pegadinhas

- Código que retorna o resultado certo não é necessariamente código bom: z = x + y dá 30, mas não é claro nem comunica a intenção.
- O comentário deve explicar o porquê, não o quê: o que o código faz já está visível nele.
- Comentar linha por linha não é boa prática, embora quem começa a programar possa achar que é.
- "Limpeza" em Clean Code não tem sentido literal: significa que outra pessoa, ou você no futuro, entende rapidamente o que está sendo feito.
- Código limpo não é só questão de estilo: é prática profissional que garante qualidade, colaboração e escalabilidade.
- O código é muito mais lido do que escrito, e não o contrário.

## Teste-se

> [!question]- O que é Clean Code?
> É escrever código que não seja apenas funcional, mas também legível, organizado e fácil de manter.

> [!question]- Quais são as quatro principais regras de boas práticas da aula?
> Usar nomes claros, criar funções pequenas, evitar "mágica" no código e comentar apenas quando necessário.

> [!question]- Por que o código com x, y e z é ruim, se o resultado está correto?
> Porque não é descritivo, não tem contexto e não comunica a intenção da análise. Quem lê não sabe o que as variáveis representam.

> [!question]- Por que números soltos como 0.8 ou 1000 são perigosos na análise de dados?
> Porque quem lê não sabe se o número é um limite, uma regra de negócio ou um erro. Sempre que possível, esses valores devem ser nomeados e explicados.

> [!question]- O que um bom comentário deve explicar? Dê um exemplo.
> O porquê, e não o que o código já mostra. Por exemplo, por que um filtro foi aplicado ou por que um valor foi tratado de determinada forma.

> [!question]- Como dividir um pipeline de dados em funções pequenas?
> Uma função carrega os dados, outra faz a limpeza e outra cuida da análise. Assim o código fica mais organizado e fácil de testar.

## Conteúdo

### Boas práticas, testes e otimização em Python

Esta aula faz parte da construção de uma boa base em análise de dados e trata de um tema muito importante: boas práticas, testes e otimização de código em Python. O ponto de partida é o Clean Code.

### O que é Clean Code

**Clean Code**, ou **código limpo**, é a prática de escrever código que, além de funcionar, seja fácil de ler, de organizar e de manter.

> [!definicao] Clean Code (código limpo)
> Escrever código que não seja apenas funcional, mas também legível, organizado e fácil de manter.

"Limpeza", aqui, não tem o sentido literal da limpeza que fazemos em casa. Significa que outra pessoa, ou até você mesmo no futuro, consegue entender rapidamente o que está sendo feito.

### Por que isso importa em análise de dados

Em análise de dados, o código limpo é ainda mais importante, porque os projetos costumam crescer, evoluir e ser reutilizados. Sem boas práticas, o trabalho se torna custoso, tanto para quem está no time hoje quanto para quem vai trabalhar nele futuramente.

Além disso, é comum trabalhar com pipelines, transformações e análises que precisam ser revisadas ou ajustadas. Por isso, o código precisa ter duas qualidades além de funcionar:

- **Ser fácil de entender:** a lógica precisa estar certa e também ser clara. Ao analisar um dataset, por exemplo, deve ficar evidente o que está sendo calculado, qual métrica está sendo gerada e por quê.
- **Ser fácil de manter:** é comum que os dados mudem, que novas regras sejam adicionadas ou que novas análises se tornem necessárias. Um código bem estruturado facilita essas mudanças sem quebrar o que já funciona.

### O código é muito mais lido do que escrito

> [!atenção] Na prática, o código é muito mais lido do que escrito.

Em projetos de dados, isso acontece porque constantemente revisamos análises, ajustamos pipelines e compartilhamos o código com outras pessoas.

Por isso, escrever código limpo não é só uma questão de estilo. É uma prática profissional, importante para garantir a qualidade, a colaboração e a escalabilidade dos projetos.

### Resolver o problema da melhor forma possível

Um bom profissional não é aquele que apenas resolve o problema, mas aquele que tenta resolvê-lo da melhor forma possível. É nisso que o mercado está interessado.

Você pode até resolver um problema supercomplexo em um tempo muito rápido, mas ainda cabe perguntar:

- Você utilizou a melhor estrutura de dados para resolver aquele problema?
- Pensou em algo diferente, que justifique o que está fazendo?
- Pensou em uma análise mais complexa?
- O seu código está legível o suficiente?

Portanto, não basta só resolver o problema: é preciso resolvê-lo da melhor forma possível.

### Exemplo de código ruim

Para ver o que isso significa na prática, vale comparar um exemplo ruim com um exemplo bom. O código ruim usa três variáveis, `x`, `y` e `z`: `x` recebe 10, `y` recebe 20 e `z` é responsável por somar as duas.

```python
x = 10
y = 20
z = x + y
```

O resultado é `30`, como esperado. Ainda assim, este é um exemplo de código ruim: embora retorne o resultado correto, ele não é claro. Quem lê não sabe o que `x` representa, nem o que significam as outras variáveis.

Com nomes como `x` e `y`, não há como saber o que as variáveis guardam: são vendas, idades, valores financeiros, métricas?

Em análise de dados, isso é um problema sério, porque o código precisa **comunicar o significado**. Os dados sempre têm um contexto, e esse contexto deve estar sempre refletido no código.

> [!exemplo] As variáveis do primeiro estágio
> Em 2015, ainda na faculdade, a professora conseguiu um estágio em que fez de tudo: trabalhou como testadora, como dev e chegou a passar pela parte de liderança.
>
> Na hora de criar variáveis, ela inventava nomes sem significado, com um único raciocínio: "essa variável ainda não foi criada, então vou criar desse jeito".
>
> O instrutor da época chamou sua atenção: "pelo amor de Deus, olha isso aqui, tenho vergonha". Ela não sabia, estava aprendendo. Por isso conta a história: para que os alunos não repitam o mesmo erro.

### Falta de explicação sobre o objetivo

Outro ponto importante é que não existe nenhuma explicação sobre o que está sendo feito no código. Vemos apenas uma soma e um `print`, sem saber qual é o objetivo da operação.

Em projetos reais, isso dificulta a manutenção do código e também a colaboração. Outra pessoa que pegue esse código vai precisar adivinhar para que ele serve e o que está acontecendo.

Portanto, mesmo sendo simples e funcional, o código não segue boas práticas, porque:

- não é descritivo;
- não tem contexto;
- não comunica a intenção da análise.

> [!atenção] Funcionar não basta
> Esse tipo de código até pode funcionar em exemplos pequenos, mas pode se tornar um grande problema em projetos maiores, como os que vocês vão desenvolver ao longo da carreira.

### Uma versão melhor do código

A mesma operação pode ser escrita com nomes mais claros:

```python
numero1 = 10
numero2 = 20
soma = numero1 + numero2
print(soma)
```

O resultado continua sendo `30`. Esta versão ainda está um pouco confusa e não é o cenário ideal, mas já é mais clara do que a anterior e mostra um avanço importante em termos de boas práticas.

A melhoria está nos nomes das variáveis, que ficaram mais descritivos:

| Antes | Depois | O que melhora |
|---|---|---|
| `x` e `y` | `numero1` e `numero2` | A legibilidade: fica mais claro que estamos trabalhando com valores numéricos |
| Terceira variável, sem significado claro | `soma` | Fica explícito o que está sendo feito: uma operação de soma entre dois valores |

### Nomes que conectam o código aos dados

Embora o exemplo seja simples, esse tipo de melhoria é importante na análise de dados. Em projetos reais, usamos nomes como:

- `total_vendas`
- `media_idade`
- `receita_total`

Nomes assim ajudam a conectar o código com o significado dos dados. Essa clareza é fundamental, porque o código não serve apenas para executar operações, mas também para comunicar a lógica, as métricas e as decisões.

Ou seja, a segunda versão é melhor porque começa a **expressar a intenção**. Em análise de dados, o código que expressa sua intenção é muito mais fácil de entender, de revisar e de manter, o que facilita a nossa vida e a dos nossos colegas.

### Principais regras de boas práticas

No contexto da análise de dados, algumas regras de boas práticas ajudam a escrever um código que expressa sua intenção. Existem outras, mas estas quatro são as principais:

- usar nomes claros;
- criar funções pequenas;
- evitar "mágica" no código;
- comentar apenas quando necessário.

### Regra 1: usar nomes claros

A primeira regra é essencial em projetos de dados e em qualquer trabalho com código: o nome de uma variável ou de uma função deve refletir exatamente o que ela representa.

Por isso, em vez de nomes genéricos, usamos nomes como:

- `total_vendas`
- `media_gorjetas`
- `dados_clientes`

Nomes assim facilitam a leitura e evitam interpretações erradas.

### Regra 2: criar funções pequenas

Uma **função pequena** é aquela que tem uma única responsabilidade. Por exemplo, uma função carrega os dados, outra faz a limpeza e outra cuida da análise.

Essa divisão é muito comum em pipelines de dados, nos quais cada etapa do processo fica separada:

```mermaid
flowchart LR
    A["Carregar os dados"] --> B["Limpar os dados"]
    B --> C["Analisar os dados"]
```

Com as responsabilidades separadas, o código fica mais organizado e fácil de testar.

### Regra 3: evitar "mágica" no código

> [!definicao] Mágica no código
> Valores ou operações que aparecem no código sem explicação.

Um exemplo de **mágica no código** é usar números soltos, como `0.8` ou `1000`, sem nenhum contexto.

Na análise de dados, isso pode ser perigoso, porque quem lê não sabe se aquele número é um limite, uma regra de negócio ou um erro. Por isso, sempre que possível, esses valores devem ser nomeados e também explicados.

### Regra 4: comentar apenas quando necessário

A última regra trata dos comentários, que não devem repetir o óbvio. Quem começa a programar pode achar que comentar linha por linha é uma boa prática, como o próprio professor achava no início, mas não é.

> [!atenção] Comente o porquê, não o quê
> O comentário deve explicar o porquê, e não o que o código já mostra e está visível ali.

Em análise de dados, isso é importante para explicar decisões. Por exemplo:

- por que um filtro foi aplicado;
- por que um valor foi tratado de determinada forma.

### O que essas práticas trazem

Juntas, essas práticas transformam o código em algo mais profissional e já ajudam a ir muito bem em uma entrevista. Elas também facilitam a manutenção e a colaboração, além de tornar as análises mais compreensíveis e, de certa forma, mais confiáveis.
