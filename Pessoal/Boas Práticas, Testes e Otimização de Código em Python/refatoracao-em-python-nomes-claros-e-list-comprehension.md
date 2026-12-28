---
titulo: "Refatoração em Python: nomes claros e list comprehension"
tags: [python, otimizacao, estudo, conceitos, caso-pratico, refatoracao, boas-praticas]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 7
conceitos: [Refatoração, Nomes descritivos de funções e parâmetros, Legibilidade e manutenção de código, Separação de responsabilidades, Reutilização e teste de funções, List comprehension, Filtragem e transformação de listas, Clareza em pipelines de dados]
---

# Refatoração em Python: nomes claros e list comprehension

> [!resumo] Do que se trata
> A aula define refatoração como melhorar a qualidade do código sem alterar o resultado final, deixando-o mais claro, organizado e profissional. No primeiro exemplo, a função `calc` vira `calcular_soma`, mostrando como nomes descritivos facilitam leitura, manutenção, teste e reutilização, inclusive em pipelines de dados. No segundo, uma função que filtra números maiores que 10 e os multiplica por 2 troca o loop com `append` por uma list comprehension, o que torna a transformação mais legível e confiável.

## Para lembrar

- **Refatorar é melhorar a qualidade do código sem alterar o resultado final: o comportamento continua o mesmo.**
- **Um nome como `calc` não diz qual cálculo é feito; `calcular_soma` deixa a intenção evidente sem mudar o resultado.**
- **Função bem nomeada e com responsabilidade clara é mais fácil de testar e pode ser reutilizada em diferentes partes do projeto.**
- **A list comprehension `[numero * 2 for numero in lista if numero > 10]` substitui o loop com `append` por uma única expressão que filtra e transforma.**
- **Em Python, um asterisco (`*`) multiplica e dois asteriscos (`**`) elevam o número à potência.**

## O que esta nota responde

- O que é refatoração e por que ela não muda o resultado do código?
- Como transformar um loop com `if` e `append` em uma list comprehension?
- Por que trocar o nome de uma função de `calc` para `calcular_soma` melhora o código?

## Conceitos

**Refatoração** · **Nomes descritivos de funções e parâmetros** · **Legibilidade e manutenção de código** · **Separação de responsabilidades** · **Reutilização e teste de funções** · **List comprehension** · **Filtragem e transformação de listas** · **Clareza em pipelines de dados**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Refatoração: conceito e dois exemplos | ▪▪ |
| List comprehension e importância da refatoração | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Refatoração** | Melhorar a qualidade do código sem alterar o resultado final. O comportamento continua o mesmo, mas o código fica mais claro, mais organizado e mais profissional. |
| **List comprehension** | Um recurso que torna o código mais direto e mais legível: as várias linhas do loop e do append dão lugar a uma única expressão, em uma única linha. |

## Pegadinhas

- Refatorar não é mudar o que o código entrega; é melhorar a clareza e a organização mantendo o mesmo resultado.
- Um asterisco (*) multiplica; dois asteriscos (**) elevam o número. Para multiplicar por 2, o correto é * 2.
- O problema de processar_lista não é a lógica, que está correta, e sim a clareza: o nome é genérico e não diz o que a lista representa.
- A função calc não está errada: ela funciona corretamente, mas o nome não comunica que o cálculo é uma soma.
- A list comprehension não mudou a lógica da função: ela continua filtrando os números maiores que 10 e multiplicando por 2; o que mudou foi a forma de escrever.

## Teste-se

> [!question]- O que é refatoração?
> É melhorar a qualidade do código sem alterar o resultado final. O código fica mais claro, mais organizado e mais profissional.

> [!question]- Por que o nome calc é um problema, se a função funciona?
> Porque não é descritivo: não deixa claro se o cálculo é soma, média ou receita. Quem lê precisa parar para descobrir.

> [!question]- O que mudou na versão refatorada de calc?
> O nome da função passou a ser calcular_soma e os parâmetros a e b viraram numero1 e numero2. O resultado continua sendo a soma dos dois valores.

> [!question]- O que faz \[numero * 2 for numero in lista if numero > 10]?
> Para cada número na lista, se ele for maior que 10, ele é multiplicado por 2.

> [!question]- O que a list comprehension substitui na versão anterior da função?
> Substitui as várias linhas com o loop e o append por uma única expressão, em uma única linha.

> [!question]- Por que a clareza é ainda mais importante em pipelines de dados?
> Porque neles várias funções são encadeadas e precisam ser facilmente compreendidas para serem utilizadas de forma correta.

## Conteúdo

### Refatoração: melhorar o código sem mudar o resultado

**Refatoração** é o processo de melhorar a qualidade do código sem alterar o resultado final. Ela serve para deixar o código mais claro, mais organizado e mais profissional.

> [!definicao] Refatoração
> Melhorar a qualidade do código sem alterar o resultado final. O comportamento continua o mesmo, mas o código fica mais claro, mais organizado e mais profissional.

À medida que o código cresce, refatorar se torna muito comum, porque é preciso:

- organizar as funções;
- continuar melhorando os nomes;
- separar as responsabilidades;
- deixar o código mais claro.

Em essência, refatorar é tornar o código melhor sem mudar o que ele entrega.

### Primeiro exemplo: um nome que não comunica

A função abaixo recebe dois valores e retorna a soma deles:

```python
def calc(a, b):
    return a + b
```

Ela funciona corretamente, mas não é descritiva. Isso é um problema na análise de dados, porque o código precisa comunicar significado.

O nome `calc` não deixa claro o que está sendo calculado: é soma, é média, é receita? Quem lê precisa parar para descobrir.

#### A versão refatorada

Neste caso, refatorar significa melhorar o nome da função, que passa a se chamar `calcular_soma`. Os parâmetros também mudam, para `numero1` e `numero2`:

```python
def calcular_soma(numero1, numero2):
    return numero1 + numero2
```

O resultado final é o mesmo, mas há um ganho importante de clareza: ao ler o código, fica imediatamente evidente o que a função faz. Não é mais necessário se perguntar "cálculo do quê?", pois já se sabe que é um cálculo de soma.

| Aspecto | Antes | Depois |
|---|---|---|
| Nome da função | `calc` | `calcular_soma` |
| Parâmetros | `a`, `b` | `numero1`, `numero2` |
| O que o nome comunica | Não diz qual é o cálculo | Diz que é uma soma |
| Resultado | Soma dos dois valores | Soma dos dois valores |

#### O que se ganha com isso

A melhoria não altera o que a função entrega, mas traz vantagens práticas:

- **Legibilidade e manutenção:** o código fica mais fácil de ler e de manter, o que reduz a chance de erro.
- **Uso correto em pipelines de dados:** neles, a clareza é ainda mais importante, porque várias funções são encadeadas e precisam ser facilmente compreendidas para serem utilizadas de forma correta.
- **Teste e reutilização:** o código fica muito mais fácil de testar e de reutilizar. Uma função bem nomeada e com responsabilidade clara pode ser usada em diferentes partes do projeto sem gerar confusão.

Manter o mesmo funcionamento e comunicar melhor a intenção é exatamente o objetivo da refatoração.

### Segundo exemplo: filtrar e transformar uma lista

A próxima função recebe uma lista, percorre os valores e aplica uma regra: filtrar os valores maiores que 10 e multiplicá-los por 2.

```python
def processar_lista(lista):
    resultado = []
    for i in lista:
        if i > 10:
            resultado.append(i * 2)
    return resultado
```

O problema aqui não é a lógica, que está correta, e sim a clareza. O nome "processar" é genérico e não comunica bem o que está sendo feito.

Em análise de dados, isso é ainda mais crítico, porque não se sabe o que a lista representa: podem ser idades, vendas ou outra coisa.

#### A versão refatorada

A versão refatorada representa um padrão profissional:

```python
def processar_numeros(lista):
    return [numero * 2 for numero in lista if numero > 10]
```

Dois pontos merecem atenção:

- **O nome da função:** `processar_numeros` já comunica melhor o tipo de dado que está sendo usado.
- **A lógica:** continua a mesma, filtrar os números maiores que 10 e multiplicar por 2, mas agora escrita de uma forma mais legível.

### Refatorando com list comprehension

A nova versão da função para processar números mantém a mesma lógica, filtrar os números maiores que 10 e multiplicá-los por 2, mas agora utiliza o que chamamos de **list comprehension**, um recurso que torna o código mais direto e mais legível.

Na versão anterior, eram necessárias várias linhas: o loop e o `append`. Com a list comprehension, essas várias linhas dão lugar a uma única expressão, em uma única linha, que mostra o que está acontecendo: para cada número na lista, se ele for maior que 10, ele é multiplicado por 2.

Esse tipo de estrutura é bem comum, porque simplifica as transformações e deixa o código mais expressivo.

> [!atenção] Um asterisco ou dois?
> Um erro cometido durante a escrita do código foi usar dois asteriscos (`**`), o que elevaria o número em vez de multiplicá-lo. Para multiplicar por 2, o correto é usar um único asterisco: `* 2`.

### Por que essa refatoração importa

Essa refatoração é muito importante porque deixa as transformações mais claras. Isso ajuda a garantir que a lógica aplicada aos dados e os resultados sejam compreensíveis e também mais confiáveis.

O código continua fazendo a mesma coisa. A diferença é que agora ele está:

- mais limpo;
- mais eficiente;
- mais alinhado com as boas práticas.
