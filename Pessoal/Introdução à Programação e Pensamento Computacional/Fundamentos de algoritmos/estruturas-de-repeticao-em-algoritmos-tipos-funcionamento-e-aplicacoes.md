---
titulo: "Estruturas de Repetição em Algoritmos: Tipos, Funcionamento e Aplicações"
tags: [algoritmos, fundamentos, pensamento-computacional, conceitos, estudo]
data: 2026-08-20
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 8
conceitos: [estruturas de repetição, loop infinito, condição de parada, laço enquanto (while), laço repita até (repeat-until), laço para (for), aninhamento de estruturas]
---

# Estruturas de Repetição em Algoritmos: Tipos, Funcionamento e Aplicações

> [!resumo] Do que se trata
> Apresenta o conceito, a finalidade e as vantagens das estruturas de repetição no controle de fluxo de algoritmos. Explica as diferenças práticas entre os laços com teste no início, com teste no final e com número fixo de iterações. Demonstra a possibilidade de aninhar estruturas de repetição com estruturas condicionais.

## Para lembrar

- **Toda estrutura de repetição exige uma condição de parada (por contagem prefixada ou condição satisfeita) para evitar loops infinitos.**
- **O uso de laços reduz a quantidade de linhas de código, melhora a compreensão e diminui a ocorrência de erros e inconsistências em relação à duplicação manual de instruções.**
- **Na estrutura 'enquanto' (while), o teste lógico é realizado no início antes do bloco; na estrutura 'repita até' (repeat-until), o teste ocorre ao final, garantindo que o bloco seja executado ao menos uma vez.**
- **A estrutura 'para' (for) possui teste no início e opera com um intervalo (range) definido, sendo utilizada quando o número exato de repetições é previamente conhecido.**

## O que esta nota responde

- Qual é a diferença de funcionamento entre as estruturas enquanto, repita até e para?
- Por que é obrigatório definir uma condição de parada em uma estrutura de repetição?
- Como funciona a combinação de estruturas de repetição com estruturas condicionais em um algoritmo?

## Conceitos

**estruturas de repetição** · **loop infinito** · **condição de parada** · **laço enquanto (while)** · **laço repita até (repeat-until)** · **laço para (for)** · **aninhamento de estruturas**

## Conteúdo

### Estruturas de repetição

Uma **estrutura de repetição** executa um determinado trecho de um programa mais de uma vez, a partir de certos parâmetros estabelecidos dentro dela. Ela serve para quando um pedaço do código precisa rodar várias vezes com parâmetros diferentes, por exemplo, com valores diferentes dentro das suas variáveis.

> [!definicao] Laço
> Controle de fluxo que repete um trecho do programa. **Laço**, **malha de repetição** e **`loop`** são sinônimos: palavras com o mesmo sentido.

#### Funcionamento: a condição de parada

A **condição de parada** é o que encerra a repetição, e toda estrutura de repetição exige uma. Ela pode variar:

- **número de repetições pré-fixado:** a quantidade de voltas já está definida;
- **condição a ser satisfeita:** o laço para quando ela se cumpre.

> [!atenção] Loop infinito
> Sem uma condição de parada, o programa entra em um `loop` infinito.

#### Vantagens: por que não só copiar o código?

Você pode estar pensando: "Não é só repetir meu código?". Não. Existem nuances relacionadas, e as vantagens da estrutura de repetição aparecem especialmente para quem está começando.

1. **Redução de linhas:** imagine fazer algo várias vezes usando `Ctrl + C`, `Ctrl + V`, `Ctrl + C`, `Ctrl + V`... Se você quiser fazer alguma modificação, terá que modificar tudo.
2. **Redução de erro e inconsistência:** com informação demais, o código fica muito poluído, a sua compreensão é prejudicada e você não consegue entendê-lo facilmente.

Ao utilizar essas estruturas, você garante, portanto, menos linhas, melhor compreensão e menos erros.

### Tipos de estruturas de repetição

Existe mais de uma estrutura de repetição. Alguns exemplos são:

| Em português | Em inglês |
| --- | --- |
| `enquanto` | While |
| `faça/enquanto` | Do-While |
| `repita até` | Repeat-Until |
| `para` | For |
| `dê até faça` | Do-While/For-Do |

Os exemplos a seguir, tirados do dia a dia, mostram como três delas funcionam: `enquanto`, `repita até` e `for`.

### `enquanto`: teste no início

O **`enquanto`** (While) faz o teste lógico antes de entrar no bloco. Ele serve para repetir uma instrução quando não se sabe quantas vezes ela será necessária.

> [!exemplo] Exemplo 1: o cortador de grama
> Um trabalhador tem uma casa e precisa cortar o jardim. Enquanto houver grama, ele corta a grama.
>
> Haverá um número de repetições, mas ele não sabe quantas vezes terá que passar o cortador até que toda a grama seja efetivamente cortada.
>
> - **Instrução repetida:** "Enquanto a grama estiver alta, cortar a grama."
> - **Condição de parada:** "A minha grama foi completamente cortada?" Se não, ele continua no `loop`: `enquanto grama alta, cortar grama`.

```mermaid
flowchart LR
    A["Início"] --> B{"A grama foi completamente cortada?"}
    B -->|"Não"| C["Cortar grama"]
    C --> D["Atualizar grama"]
    D --> B
    B -->|"Sim"| E["Sair do loop"]
```

#### Como seria em código

1. A variável `grama` começa como `false`.
2. O laço testa `enquanto grama == false`.
3. A cada volta, executa a instrução de cortar grama e atualiza `grama`.
4. Quando se percebe, dentro do `loop`, que a grama foi totalmente cortada, `grama` é atualizada para `true`. Essa atualização aciona a condição de parada, e o programa sai do `loop` do `enquanto`.

```text
grama = false
enquanto grama == false, faça
    cortar grama
    atualiza grama
```

> [!atenção] Comparação, não atribuição
> Em `grama == false`, estamos fazendo uma comparação, não uma atribuição.

### `repita até`: teste no final

O **`repita até`** (Repeat-Until) faz o teste lógico ao final do bloco. Ele serve para quando se sabe que a instrução será executada ao menos uma vez.

> [!exemplo] Exemplo 2: leitura de um livro
> Você procura determinado artigo dentro de uma revista ou de um livro e precisa ir virando as páginas. A ordem é: repita até encontrar o artigo.
>
> 1. Procura o artigo.
> 2. Vira a página.
> 3. Analisa o conteúdo.
> 4. Encontrou o artigo? Não. Continua.
>
> O número de repetições para este caso também é indefinido.

```mermaid
flowchart LR
    A["Procurar o artigo"] --> B["Virar a página"]
    B --> C["Analisar o conteúdo"]
    C --> D{"Encontrou o artigo?"}
    D -->|"Não"| A
    D -->|"Sim"| E["Sair do loop"]
```

A diferença entre as duas estruturas está, portanto, na posição do teste:

- **teste lógico no início:** usamos `enquanto`, como em `enquanto grama == false, faça`;
- **teste lógico no final:** usamos `repita até`.

### `for`: número de repetições definido

O **`for`** (`para`), o "`for` de D até", faz o teste no início e tem um número de repetições bem definido, ao contrário dos outros dois. Ele serve para quando se sabe de onde a repetição parte e até onde vai, por exemplo, do 1 até um determinado valor.

Esse intervalo, o **`range`**, determina o número de repetições dentro do loop, ou seja, quantas vezes a instrução vai se repetir.

> [!exemplo] Somatório de 1 até 10
> O `somatório` começa em zero. Para `início` de 1 até 10, `somatório` é igual a `somatório` mais `início`, e escreve-se o `somatório`.

```text
somatório = 0
para início de 1 até 10
    somatório = somatório + início
    escreva somatório
```

Os dois trechos dentro do `para` são as instruções repetidas a cada loop, isto é, a cada volta que o `for` der.

### Comparação entre as três estruturas

| Estrutura | Posição do teste | Número de repetições | Exemplo |
| --- | --- | --- | --- |
| `enquanto` (While) | Início | Indefinido | Cortar a grama |
| `repita até` (Repeat-Until) | Final (executa ao menos uma vez) | Indefinido | Procurar um artigo |
| `para` (For) | Início | Bem definido | Somatório de 1 até 10 |

### Estruturas combinadas

É possível mesclar as estruturas, utilizando uma dentro da outra. Pode-se colocar uma estrutura condicional dentro de uma estrutura de repetição, ou vice-versa.

> [!exemplo] Um `se` dentro de um `while`
> Enquanto uma determinada condição ocorrer, executa-se o que está dentro do laço. Nesse caso, há dentro dele uma estrutura condicional: `se` condição 2, executa as instruções, `fim C`.

```text
enquanto condição
    se condição 2
        executa as instruções
    fim C
```

Uma vez que a condição principal do `while` tenha sido satisfeita, o loop é encerrado.

### Próximo assunto: vetores e matrizes

Com as estruturas de repetição e as de condição já vistas, dá para ter uma noção do que utilizar e de quando utilizar cada uma. O próximo assunto é **vetores e matrizes**.

## Relacionado

- [[estruturas-condicionais-e-operadores-logicos-em-algoritmos]]
- [[operadores-variaveis-e-estruturas-de-controle-em-algoritmos]]
- [[fundamentos-de-algoritmos-conceito-estruturacao-e-formas-de-representacao]]
- [[decomposicao-conceitos-estrategias-e-aplicacoes]]
