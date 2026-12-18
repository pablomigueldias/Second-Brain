Os relacionamentos estruturais de um diagrama de classes mostram como as classes se ligam entre si. São três, e a diferença entre eles está em duas perguntas: existe uma relação de "parte de um todo"? E, se existe, a Parte sobrevive sem o Todo?

```mermaid
flowchart LR
    A["Duas classes se relacionam"] --> B{"Uma é parte da outra?"}
    B -->|"Não"| C["Associação"]
    B -->|"Sim"| D{"A Parte existe sem o Todo?"}
    D -->|"Sim"| E["Agregação"]
    D -->|"Não"| F["Composição"]
```

## Associação (Relação Estrutural Simples)

A associação é o relacionamento mais básico: serve para indicar que duas classes se conhecem e se comunicam.

> [!definicao] Associação
> **Associação** é a relação em que duas classes se conhecem e se comunicam, mas sem que uma seja "parte de um todo". Elas são independentes.

Como não há Todo nem Parte, o fim de um dos lados não afeta a existência do outro.

> [!exemplo] Leitor e Livro
> Um `Leitor` está associado a um `Livro`: ele o pega emprestado.
> - Se o Leitor deixar de existir (cancelar o cadastro), o Livro continua existindo.
> - Se o Livro for descartado, o Leitor continua existindo.

**Visual**: uma linha simples conectando as classes.

## Agregação (Relação Todo-Parte "Fraca")

A agregação é um tipo especial de associação: serve para representar que uma classe "maior" é formada por classes "menores".

> [!definicao] Agregação
> **Agregação** é a relação em que uma classe "maior" (o **Todo**) é formada por classes "menores" (as **Partes**), com uma ligação **fraca** entre elas.

A palavra-chave é **fraca**, que aqui significa **independência de ciclo de vida**: a Parte pode existir sem o Todo.

> [!exemplo] Biblioteca e Livros
> Uma `Biblioteca` agrega `Livros`, que fazem parte do seu acervo. Porém, se a Biblioteca falir e o prédio for demolido, os Livros podem ser doados e continuarão existindo em outro lugar.

**Visual**: uma linha com um **losango vazado (em branco)** do lado da classe que representa o "Todo".

## Composição (Relação Todo-Parte "Forte")

A composição é a forma mais restrita de agregação: serve para representar um Todo cujas Partes dependem dele para existir.

> [!definicao] Composição
> **Composição** é a relação "Todo-Parte" com uma ligação existencial **forte**: as Partes não fazem sentido e não podem existir sem o Todo.

Enquanto na agregação os ciclos de vida são independentes, aqui há um **ciclo de vida compartilhado**: se o Todo for destruído, as Partes são destruídas junto com ele.

> [!exemplo] Livro e suas Páginas
> Um `Livro` é composto por `Capítulos` ou `Páginas`. Uma página não tem existência lógica no sistema fora do livro ao qual pertence.

> [!atenção] Apagar o Todo apaga as Partes
> Se o registro do Livro for apagado do sistema, os Capítulos daquele livro devem ser apagados obrigatoriamente.

**Visual**: uma linha com um **losango preenchido (escuro)** do lado da classe que representa o "Todo".

## Comparação dos três relacionamentos

| | Associação | Agregação | Composição |
|---|---|---|---|
| **Relação Todo-Parte** | Não há | Sim, "fraca" | Sim, "forte" |
| **Ciclo de vida** | Classes independentes | Independente: a Parte pode existir sem o Todo | Compartilhado: a Parte não existe sem o Todo |
| **Exemplo** | `Leitor` e `Livro` | `Biblioteca` e `Livros` | `Livro` e `Capítulos` ou `Páginas` |
| **Visual** | Linha simples | Losango vazado (em branco) do lado do Todo | Losango preenchido (escuro) do lado do Todo |

## Os três relacionamentos em um só diagrama

O diagrama abaixo reúne os exemplos anteriores. Repare que `Livro` participa das três relações: é emprestado pelo `Leitor`, é Parte da `Biblioteca` e é o Todo de suas `Páginas`.

```mermaid
classDiagram
    %% 1. Associação (Linha contínua simples)
    Leitor "1" -- "*" Livro : Pega emprestado >

    %% 2. Agregação (Losango vazado no lado do Todo)
    %% Lê-se: Biblioteca tem Livros, mas Livros sobrevivem sem a Biblioteca.
    Biblioteca o-- "*" Livro : Contém

    %% 3. Composição (Losango preenchido no lado do Todo)
    %% Lê-se: Livro é composto por Páginas. Se apagar o Livro, apagam-se as Páginas.
    Livro *-- "1..*" Pagina : Composto por

    class Biblioteca {
        +String nome
        +Endereco endereco
    }
    class Livro {
        +String titulo
        +String ISBN
    }
    class Leitor {
        +String nome
        +String matricula
    }
    class Pagina {
        +int numero
        +String conteudo
    }
```
