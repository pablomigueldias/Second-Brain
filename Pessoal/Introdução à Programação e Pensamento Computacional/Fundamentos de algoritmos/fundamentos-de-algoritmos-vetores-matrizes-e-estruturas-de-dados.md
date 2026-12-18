---
titulo: "Fundamentos de Algoritmos: Vetores, Matrizes e Estruturas de Dados"
tags: [algoritmos, fundamentos, dados, variaveis, pensamento-computacional, estruturas-de-dados]
data: 2026-08-20
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 9
conceitos: [Vetor, Matriz, Estruturas de Dados, Container, Índices, Memória Contígua, Estrutura Abstrata de Dados]
---

# Fundamentos de Algoritmos: Vetores, Matrizes e Estruturas de Dados

> [!resumo] Do que se trata
> A aula aborda a definição e o uso de vetores e matrizes como estruturas de dados para organizar informações em memória. São apresentados exemplos práticos de como essas estruturas otimizam o código e a alocação de memória em comparação com variáveis separadas. Por fim, o conteúdo expande o conceito para outras estruturas de dados abstratas, como Pilha, Lista, Árvore e Grafo.

## Para lembrar

- **Um vetor é uma variável dimensionada com tamanho prefixado, podendo ser encarado como um *container* ou uma matriz unidimensional.**
- **Uma matriz é uma tabela organizada em linhas e colunas (M por N), sendo uma coleção de variáveis ou de vetores.**
- **As matrizes são contíguas em memória, o que permite o uso de índices (linha e coluna) para pesquisar e acessar elementos de forma eficiente.**
- **O uso de vetores e matrizes otimiza o código e a alocação de memória, além de melhorar a legibilidade e a manutenção do código.**
- **Estruturas de dados abstratas incluem Pilha, Lista, Árvore, Grafo, Lista Encaixada e Lista Circular, sendo cada uma adequada para diferentes cenários de resolução de problemas.**

## O que esta nota responde

- Qual a diferença entre usar variáveis separadas e usar vetores/matrizes para armazenar dados?
- Como as matrizes são organizadas na memória do computador e por que isso é importante?
- Quais são os principais tipos de estruturas de dados que um programador deve conhecer?

## Conceitos

**Vetor** · **Matriz** · **Estruturas de Dados** · **Container** · **Índices** · **Memória Contígua** · **Estrutura Abstrata de Dados**

## Conteúdo

### Fundamentos de Algoritmo: Vetores e Matrizes

Vetores e matrizes servem para guardar vários valores relacionados sob um único nome, em vez de espalhá-los por muitas variáveis separadas. Começamos pelo vetor, que é a base para entender a matriz.

#### O que é um vetor

> [!definicao] Vetor
> Um **vetor** é uma variável dimensionada, com uma sequência e um tamanho prefixado, que irá receber $N$ valores.

Um vetor também pode ser encarado de duas outras formas:

- como um ***container***, isto é, um recipiente de valores;
- como uma **matriz unidimensional**.

### Matrizes

Uma matriz organiza valores em duas direções, linhas e colunas, e serve para representar dados em forma de tabela.

> [!definicao] Matriz
> Uma **matriz** é uma tabela organizada em linhas e colunas no formato $M$ por $N$, onde:
> - $M$ representa o número de linhas (vertical);
> - $N$ representa o número de colunas (horizontal).

> [!atenção] Ordem de $M$ e $N$
> A descrição de $M$ e $N$ foi invertida na fala, mas o conceito a guardar é: $M$ linhas e $N$ colunas.

#### Matriz como coleção de vetores

As matrizes são uma coleção de variáveis ou, mais precisamente, uma coleção de vetores. Cada linha pode ser vista como um vetor: uma variável unidimensional com tamanho prefixado.

#### Índices e memória

Para navegar por essa coleção de vetores, precisamos dos **índices**, que determinam a linha e a coluna onde está cada elemento.

As matrizes são **contíguas em memória**, ou seja, seus elementos estão armazenados juntos dentro da memória do computador. É por isso que utilizamos os índices para pesquisar e puxar as informações dentro da matriz.

```mermaid
flowchart LR
    A["Índice da linha"] --> C["Posição na matriz"]
    B["Índice da coluna"] --> C
    C --> D["Elemento"]
```

### Exemplo Prático: Notas Escolares

As notas de uma turma mostram bem a passagem de variáveis soltas para vetores e, depois, para matrizes.

#### Um vetor por aluno

A primeira ideia é colocar as notas de cada aluno dentro de um vetor de duas posições.

> [!exemplo] Notas de dois alunos
> | Aluno | Nota 1 | Nota 2 | Vetor de notas |
> |---|---|---|---|
> | Aluno 1 | 10 | 5 | 10 e 5 |
> | Aluno 2 | 12 | 2 | 12 e 2 |
>
> Os valores que antes ficavam em quatro variáveis distintas agora são atribuídos a vetores.

> [!atenção] Exemplo apenas ilustrativo
> Esta não é necessariamente a melhor maneira de fazer. O objetivo é só visualizar como seria um vetor.

#### Comparação de eficiência

Imagine agora mais uma nota, por exemplo a P.F. Teríamos três variáveis para cada aluno, totalizando seis variáveis.

| Abordagem | O que é necessário |
|---|---|
| Variáveis separadas | Seis variáveis distintas |
| Vetores | Apenas dois vetores de três posições |

Ao utilizar vetores, você economiza em código e em alocação de memória. Além disso, as notas ficam contíguas em memória, o que é muito interessante.

#### Definindo o vetor de outra forma

Outra opção é colocar as notas de todos os alunos dentro de um mesmo vetor. Neste caso, a cada duas posições temos as notas de um aluno. Novamente, não é necessariamente a melhor maneira, apenas mais um exemplo.

Há diferentes formas de representar um vetor:

| Representação | Significado |
|---|---|
| Conjunto de 1 a 8 | Um intervalo (`range`) de 1 a 8: 8 posições, de inteiros |
| `(15)` | Vetor com o tamanho entre parênteses: 15 |
| `[]` | Colchetes sem nada dentro; uma representação em `C`, por exemplo |

Cada uma quer dizer a mesma coisa: embora os tamanhos sejam diferentes (15 em uma, 8 em outra), todas são representações de um vetor.

#### Das notas para uma matriz

Os dados dos alunos também podem ser colocados em uma matriz, extrapolando a ideia da tabela. Cada coluna passa a ter um papel fixo:

| Coluna | Conteúdo |
|---|---|
| 1ª | `ID` do aluno |
| 2ª | Nota 1 |
| 3ª | Nota 2 |
| 4ª | Nota 3 |
| 5ª | Nota 4 |
| 6ª | Média do aluno |

Cada linha funciona como uma **instância** de todas as notas relacionadas a um determinado aluno, aquele representado pela primeira coluna.

> [!exemplo] Como achar a média do quinto aluno
> 1. Na coluna 1, vá até a quinta posição: essa é a linha do aluno, $M = 5$.
> 2. Siga pelas colunas 2, 3, 4, 5 e 6 até a sexta, que guarda a média: $N = 6$.
> 3. O índice `5x6` corresponde exatamente à média do quinto aluno.

#### O que ganhamos com isso

Imagine colocar todos esses dados em variáveis distintas: a quantidade utilizada seria muito maior. Estruturas mais complexas, como a matriz, acabam facilitando o entendimento e a manutenção do código, e isso se reflete na forma como ele é escrito.

Com isso, conseguimos uma série de vantagens, entre elas:

- uma menor quantidade de linhas;
- otimização;
- melhor legibilidade.

### Estruturas de Dados

Estruturas de dados são formas de organizar informações para resolver problemas de maneira eficiente. A que vimos até aqui é apenas uma das existentes.

Ao avançar no assunto, chegamos aos **tipos abstratos de dados** e extrapolamos para outras estruturas:

- Pilha
- Lista
- Árvore
- Grafo
- Lista Encaixada
- Lista Circular

Há ainda uma série de outras estruturas, que podem ser utilizadas para outros fins.

> [!atenção] A escolha depende do cenário
> Cada cenário vai demandar uma estrutura diferente, que possa resolver o seu problema, com a sua particularidade, de uma maneira mais eficiente.

A próxima etapa trata do que é uma função.

## Relacionado

- [[estruturas-de-repeticao-em-algoritmos-tipos-funcionamento-e-aplicacoes]]
- [[05 - CNN - Redes Convolucionais]]
- [[fundamentos-de-algoritmos-variaveis-tipos-de-dados-e-estruturas-de-controle]]
- [[reconhecimento-de-padroes-conceitos-aplicacoes-e-mecanismos-de-classificacao]]
