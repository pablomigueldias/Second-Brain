---
titulo: "Fundamentos de Algoritmos: Variáveis, Tipos de Dados e Estruturas de Controle"
tags: [fundamentos, pensamento-computacional, raciocinio-logico, conceitos, dados, variaveis, algoritmos]
data: 2026-08-19
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 11
conceitos: [Algoritmo, Variável, Constante, Tipos de Dados Primitivos, Numérico, Caractere (String), Booleano (Lógico), Processamento de Dados]
---

# Fundamentos de Algoritmos: Variáveis, Tipos de Dados e Estruturas de Controle

> [!resumo] Do que se trata
> Esta aula aborda os fundamentos de algoritmos, começando pela tipologia de dados (numérico, caractere, booleano) e a função das variáveis como estruturas mutáveis. São explorados os conceitos de constantes, o papel das variáveis em ação e controle, e o processamento de dados através de instruções e operações.

## Para lembrar

- **Os dados são o objeto de manipulação e processamento do computador, enquanto as instruções são as normativas ou diretivos utilizados para processar esses dados.**
- **Os tipos primitivos de dados são: numérico (inteiros e reais), caractere (string) e booleano (lógico), sendo o booleano atrelado à lógica booleana com apenas dois resultados possíveis: verdadeiro ou falso.**
- **Uma variável é uma estrutura mutável que pode receber e modificar seu valor, mas está restrita ao seu tipo de dado. Uma constante, por outro lado, é um valor fixo e inalterável.**
- **O nome de uma variável deve seguir boas práticas, sendo ideal que ele tenha sentido (ex: `nome_de_usuário`) e não deve utilizar palavras reservadas de uma linguagem de programação.**
- **Dentro do algoritmo, uma variável pode ter papel de Ação (modifica o estado do algoritmo/programa) ou de Controle (utilizada para controlar uma estrutura ou equação).**

## O que esta nota responde

- Qual é a função básica do computador em relação aos dados e às instruções?
- Qual a diferença entre variáveis e constantes em um algoritmo?
- Quais são os tipos de dados primitivos que um algoritmo deve conhecer?

## Conceitos

**Algoritmo** · **Variável** · **Constante** · **Tipos de Dados Primitivos** · **Numérico** · **Caractere (String)** · **Booleano (Lógico)** · **Processamento de Dados**

## Conteúdo

### Visão geral da aula

Esta terceira aula trata dos **fundamentos de algoritmos**: os conceitos básicos, como variáveis, tipos de dados, instruções e condições, que vão auxiliar na construção de um algoritmo.

O conteúdo está dividido em sete etapas:

| Etapa | Assunto |
|---|---|
| 1 | Tipologia e variáveis |
| 2 | Instruções primitivas |
| 3 | Estruturas condicionais e operadores |
| 4 | Estrutura de repetição |
| 5 | Vetores e matrizes |
| 6 | O que são funções |
| 7 | Instruções de entrada e saída |

Começamos pela primeira: tipologia e variáveis.

### A função do computador

A função do computador é **processar as informações** que passamos para ele. Essas informações são compostas por dois tipos de conteúdo: dados e instruções.

> [!definicao] Dados
> São os dados puros, o objeto de manipulação e de processamento do computador.

> [!definicao] Instruções
> São as normativas, as diretivas utilizadas pelo computador para executar determinadas ações, que irão processar os dados.

```mermaid
flowchart LR
    A["Dados"] --> C["Computador processa"]
    B["Instruções"] --> C
    C --> D["Dados tratados e processados"]
```

Se os dados são tratados e processados, a pergunta seguinte é: quais tipos de dados existem?

### Tipos primitivos de dados

Os **tipos primitivos** são os tipos básicos de dados, que servem para classificar o conteúdo que o computador manipula. São três: numérico, caractere e lógico.

| Tipo | O que representa |
|---|---|
| **Numérico** | Números inteiros e reais |
| **Caractere** | Tudo aquilo que não representa um número (embora até o próprio número possa ser um caractere) |
| **Lógico** (booleano) | Verdadeiro ou falso |

#### Numérico

O tipo numérico é o mais comum e se divide em inteiros e reais.

> [!definicao] Inteiros
> Todos os números positivos ou negativos que não possuem casas decimais.

> [!definicao] Reais
> Todos os números que compõem o nosso espectro de tipo numérico, positivos e negativos, com casas decimais.

Podemos usar tipos como `int`, `long` ou `float` para representar números reais. Cada um tem sua peculiaridade, mas o foco aqui fica em inteiros e reais.

#### Caractere

O caractere é tudo aquilo que não representa um número. Ainda assim, até o próprio número pode ser um caractere.

As letras têm uma representação específica: as **aspas duplas**.

> [!exemplo] Caractere ou string?
> Para designar a palavra `"programação"`, temos uma **string**, e não apenas um caractere.

Um caractere tem um limite de tamanho. Quando utilizamos esse tipo de dado na programação, o computador acaba convertendo-o para um valor numérico, pois entende qualquer instrução como zero e um.

Isso vale para tudo o que escrevemos: qualquer instrução passada via linguagem de programação, quando compilada e levada para um código de mais baixo nível, será interpretada pelo computador como zero e um.

```mermaid
flowchart LR
    A["Instrução em linguagem de programação"] --> B["Compilação"]
    B --> C["Código de mais baixo nível"]
    C --> D["Zero e um"]
```

#### Lógico (booleano)

O tipo **booleano**, ou lógico, está atrelado à lógica booleana, na qual há apenas dois resultados possíveis: verdadeiro ou falso.

| Resultado | Valor | No português estruturado |
|---|---|---|
| Verdadeiro | `1` | ponto `V` ou ponto `S` |
| Falso | `0` | ponto `F` ou ponto `N` |

Com isso, estão definidos os tipos de dados existentes. Falta saber como utilizá-los dentro de um programa, e é para isso que servem as variáveis.

### Variáveis

A variável é o meio pelo qual utilizamos os dados dentro de um programa.

> [!definicao] Variável
> Estrutura mutável que recebe um tipo de dado, mas cujo valor não é certo. Ela pode assumir qualquer um dos valores de um determinado conjunto, contudo está restrita ao seu tipo.

A variável é inconstante: pode receber um valor, ser sobrescrita, receber mais de um valor e modificar seu conteúdo. É também instável, incerta: não se sabe qual valor ela irá receber, mas se sabe o tipo.

Esse tipo funciona como um limite. Se a variável é do tipo numérico, vai receber numérico; se é do tipo `string`, vai receber `string`, e assim por diante.

> [!exemplo] Tipo conhecido, valor incerto
> Vamos supor:
>
> ```text
> a + b = c
> a - b = d
> ```
>
> - `c` recebe o somatório de `a` e `b`;
> - `d` recebe a subtração de `a` e `b`.
>
> Sei qual é o tipo, mas não tenho certeza do valor que irei receber. Isto é uma variável.

> [!exemplo] Analogia: a caixinha no armário
> Pense na variável como uma caixinha dentro de uma sucessão de armários. Ela identifica um determinado conteúdo, ou seja, um determinado dado e o tipo daquele dado.

### Nomenclatura e Tipos de Variáveis

O nome da variável serve para dizer o que ela guarda e segue regras ou, melhor dizendo, **boas práticas**:

- atribua um ou mais caracteres que deem sentido à variável, em vez de simplesmente `x` ou `x.igual a x`;
- escolha nomes que digam algo, que signifiquem uma coisa, como matrícula, CPF ou e-mail;
- não use espaços em branco.

> [!atenção] Palavras reservadas
> É vedada a utilização de palavras reservadas de uma determinada linguagem de programação.

Quanto ao conteúdo, uma variável pode receber caracteres, números e também o tipo booleano.

> [!exemplo] Nomes possíveis
> - `x2`
> - `nome_de_usuário`
> - `underline_telefone`
> - `user12`
> - `z4`
>
> Serem possíveis não quer dizer que sejam bons nomes. Os únicos aqui que querem dizer alguma coisa são `nome_usuário` e `telefone`.

### Papel da Variável: Ação e Controle

Dentro do algoritmo, a variável possui um papel, que pode ser de ação ou de controle.

| Papel | Quando ocorre |
|---|---|
| **Ação** | Quando ela modifica o estado do algoritmo, o estado do programa |
| **Controle** | Quando ela é utilizada para controle de alguma estrutura dentro do algoritmo ou do programa, ou então dentro de alguma equação |

### Constantes vs. Variáveis

A constante serve para guardar o que não muda. Tudo aquilo que é fixo ou estável já é uma constante, e não uma variável.

> [!definicao] Constante
> Valor inalterável, diferente da variável, que pode, sim, variar.

| | Variável | Constante |
|---|---|---|
| **Valor** | Pode variar | Inalterável |
| **Natureza** | Inconstante, instável | Fixa, estável |

Existem alguns tipos de constantes que podemos definir, e podemos utilizar uma variável para definir uma constante.

> [!exemplo] Constantes definidas a partir de variáveis
> | Nome | Valor recebido |
> |---|---|
> | `pi` | `3.14` |
> | `Phi` | `1.618` |
>
> O valor de `pi` não será modificado.
>
> Há também o caso de uma variável que recebe outra variável, chamada `recebido`, e uma constante `0.10`. Essa constante vai sempre se manter desse jeito, a não ser que eu a modifique.

### Processamento de Dados

Os dados existem para ser tratados e processados, e quem faz isso são as **instruções**: exatamente as operações que vão processar esses dados.

Elas são o assunto da próxima etapa.

## Relacionado

- [[fundamentos-de-algoritmos-conceito-estruturacao-e-formas-de-representacao]]
- [[visao-geral-da-carreira-em-ti-da-rede-a-ciencia-de-dados-e-programacao]]
- [[fundamentos-e-pilares-do-pensamento-computacional]]
- [[tecnicas-de-logica-de-programacao-linear-estruturada-e-modular]]
