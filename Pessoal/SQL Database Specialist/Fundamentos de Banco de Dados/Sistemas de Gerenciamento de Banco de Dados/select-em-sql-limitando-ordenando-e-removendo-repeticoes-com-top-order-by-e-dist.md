---
titulo: "SELECT em SQL: Limitando, Ordenando e Removendo Repetições com TOP, ORDER BY e DISTINCT"
tags: [sql, banco-de-dados, sgbd, dados, fundamentos, estudo]
data: 2026-12-18
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 10
conceitos: [TOP, ORDER BY, ASC e DESC, DISTINCT, Alias de tabela, Ordenação por múltiplas colunas, Ordem de execução das operações na consulta]
---

# SELECT em SQL: Limitando, Ordenando e Removendo Repetições com TOP, ORDER BY e DISTINCT

> [!resumo] Do que se trata
> A aula ensina a limitar a quantidade de linhas de uma consulta com TOP e a ordenar o resultado com ORDER BY, em ordem crescente (ASC) ou decrescente (DESC), usando a tabela SalesLT.Product no SSMS. Mostra como combinar TOP e ORDER BY para obter os maiores ou menores valores, como ordenar por mais de uma coluna e como a sequência das colunas define a prioridade da ordenação. Por fim, apresenta o DISTINCT para listar valores sem repetição e a combinação de DISTINCT, TOP e ORDER BY na mesma consulta.

## Para lembrar

- **TOP N é escrito no próprio SELECT e limita quantas linhas a consulta retorna: em uma tabela de 295 linhas, TOP 100 traz apenas 100.**
- **ORDER BY entra no final do SELECT e, sem indicação de direção, ordena de forma crescente (ASC); para ir do maior para o menor, usa-se DESC.**
- **O ORDER BY é executado antes do TOP: por isso TOP 10 com ORDER BY StandardCost DESC traz os 10 maiores custos, e com ASC traz os 10 menores.**
- **No ORDER BY com várias colunas, cada uma tem sua própria direção e a ordenação segue a sequência em que foram escritas, como em ORDER BY p.StandardCost DESC, p.Weight ASC.**
- **Em consulta com DISTINCT, ordenar por uma coluna que não está no SELECT dá erro; a ordem das operações é obter os valores distintos, ordenar e só então aplicar o TOP.**

## O que esta nota responde

- Como faço para trazer os 10 produtos mais caros de uma tabela em SQL?
- Como ordeno uma consulta por duas colunas, uma decrescente e outra crescente?
- Por que o ORDER BY dá erro quando uso DISTINCT e ordeno por uma coluna que não está no SELECT?

## Conceitos

**TOP** · **ORDER BY** · **ASC e DESC** · **DISTINCT** · **Alias de tabela** · **Ordenação por múltiplas colunas** · **Ordem de execução das operações na consulta**

## Mapa da aula

| Assunto | Prova |
|---|---|
| TOP e preparação com alias | ▪▪ |
| ORDER BY, direções e TOP combinado | ▪▪ |
| Ordenação múltipla e DISTINCT com TOP | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **TOP** | Cláusula usada no SELECT para trazer as top N rows, ou seja, limitar quantas linhas a consulta retorna. |
| **Alias** | É um apelido dado à tabela. Com AS p, a tabela SalesLT.Product passa a ser chamada de p. |
| **p.*** | Todas as colunas da tabela p, ou seja, da tabela SalesLT.Product. |
| **ORDER BY** | Serve para ordenar o resultado da consulta. Entra no final do SELECT, seguido da coluna da tabela que vai definir a ordem. |
| **ASC (ascending)** | Ordem crescente, do menor para o maior; é o que vale quando nada é escrito. |
| **DESC (descending)** | Ordem decrescente, do maior para o menor. |
| **DISTINCT** | Lista os valores de forma distinta, ou seja, sem repetir. |

## Pegadinhas

- TOP sozinho não traz os maiores valores: traz só as primeiras linhas do SELECT; quem define quais são os maiores ou menores é o ORDER BY
- O TOP é escrito antes do ORDER BY, mas é aplicado depois: primeiro o ORDER BY ordena, só então o TOP 10 pega as linhas
- Não escrever nada depois da coluna no ORDER BY equivale a ASC, não a DESC
- Para pegar os 10 menores não se troca o TOP: inverte-se o ORDER BY para ASC; com DESC, o mesmo TOP 10 traz os 10 maiores
- Na escrita, o DISTINCT vem antes do TOP: é SELECT DISTINCT TOP 10, não SELECT TOP 10 DISTINCT
- Com SELECT DISTINCT só de StandardCost, ordenar por Weight dá erro, porque o peso não está mais na consulta

## Teste-se

<details><summary>O que acontece se você não escrever ASC nem DESC no ORDER BY?</summary>

A ordem é crescente, do menor para o maior. É a mesma coisa que pedir ASC.

</details>

<details><summary>Como trazer os 10 produtos com maior StandardCost?</summary>

Usando SELECT TOP 10 p.* FROM SalesLT.Product AS p ORDER BY p.StandardCost DESC. O ORDER BY ordena do maior para o menor e o TOP 10 pega as 10 primeiras linhas.

</details>

<details><summary>O que muda na consulta para trazer os 10 menores custos?</summary>

Só a direção do ORDER BY, que passa a ser ASC. O TOP 10 continua pegando as 10 primeiras linhas, que agora são as de menor custo.

</details>

<details><summary>Em que ordem são executados DISTINCT, ORDER BY e TOP?</summary>

Primeiro o DISTINCT obtém os valores distintos, depois o ORDER BY ordena e só então o TOP é aplicado.

</details>

<details><summary>Como ordenar por custo decrescente e, no empate, por peso crescente?</summary>

Com ORDER BY p.StandardCost DESC, p.Weight ASC. Entre produtos de mesmo custo, o mais leve aparece primeiro.

</details>

<details><summary>Por que ordenar por Weight dá erro no SELECT DISTINCT de StandardCost?</summary>

Porque o peso não está mais na consulta com DISTINCT. A solução é ordenar apenas por StandardCost.

</details>

## Conteúdo

### Limitando e ordenando resultados: `TOP`, `BOTTOM` e `ORDER BY`

As cláusulas `TOP`, `BOTTOM` e `ORDER BY` servem para trazer **N números** de uma consulta SQL, ou seja, uma quantidade definida de linhas, em vez da tabela inteira.

Elas complementam o que foi visto na aula anterior: o `SELECT` com `WHERE` e as condições `AND`, `OR` e `NOT`.

### O cenário: a tabela de produtos

A prática é feita no SSMS, com o banco de dados importado em uma aula anterior da série. Esse banco existe tanto localmente quanto na nuvem.

A tabela usada é a `SalesLT.Product`, uma tabela de produtos que traz, entre outras informações:

- o preço padrão;
- o preço listado;
- o peso;
- o tamanho (`size`).

Com esses dados, surgem perguntas muito comuns em relatórios, que precisamos saber responder com um `SELECT`:

- Quais são os 10 produtos mais caros?
- Quais são os cinco maiores produtos, isto é, os cinco com o maior `size`?
- Quais são os cinco produtos com o maior peso?
- Quais são os cinco produtos com o maior valor?

### `TOP`: limitando a quantidade de linhas

> [!definicao] TOP
> Cláusula usada no `SELECT` para trazer as *top N rows*, ou seja, limitar quantas linhas a consulta retorna.

O **`TOP`** é escrito no próprio `SELECT`, que continua aceitando a escolha das colunas normalmente. O número informado é o limite de linhas.

A tabela `SalesLT.Product` tem, no total, 295 linhas. Com `TOP 100`, a mesma consulta passa a trazer apenas 100:

```sql
SELECT TOP 100 *
FROM SalesLT.Product
```

Já com `TOP 1`, o resultado é uma única linha, a primeira desse `SELECT`:

```sql
SELECT TOP 1 *
FROM SalesLT.Product
```

É como se o banco reproduzisse a busca e, ao encontrar a primeira linha, já a devolvesse.

| Consulta | Linhas retornadas |
|---|---|
| Sem `TOP` | 295 (a tabela toda) |
| Com `TOP 100` | 100 |
| Com `TOP 1` | 1 (a primeira linha do `SELECT`) |

Sozinho, porém, o `TOP` pode não fazer tanto sentido: dificilmente queremos apenas "a primeira linha da tabela". Por isso entra em cena a segunda cláusula, o `ORDER BY`.

### Preparando a consulta para o `ORDER BY`

Para trabalhar com o **`ORDER BY`**, o primeiro passo é retirar o `TOP 1`, de modo que a consulta volte a trazer a tabela toda.

Em seguida, vale melhorar a escrita do `SELECT` em dois pontos:

- **Indentação:** organizar bem o código é um dos ensinamentos mais importantes da série.
- **Alias:** é um apelido dado à tabela. Aqui, com `AS p`, a tabela `SalesLT.Product` passa a ser chamada de `p`.

Com o alias definido, `p.*` significa "todas as colunas da tabela `p`":

```sql
SELECT
    p.*
FROM SalesLT.Product AS p
```

Com o apelido definido, `p.*` significa "todas as colunas da tabela `p`", ou seja, da tabela `SalesLT.Product`.

### Ordenando o resultado com `ORDER BY`

O **`ORDER BY`** serve para ordenar o resultado da consulta. Ele entra no final do `SELECT`, seguido da coluna da tabela que vai definir a ordem.

É aqui que o alias mostra sua utilidade: ao digitar `p.`, o editor já sugere as colunas daquela tabela. Basta escrever `p.` e as letras `st` para encontrar a coluna `StandardCost` com facilidade.

```sql
SELECT p.*
FROM SalesLT.Product AS p
ORDER BY p.StandardCost
```

Executada desse jeito, a consulta traz as linhas em ordem crescente de `StandardCost`, do menor para o maior. Isso acontece porque não escrever nada depois da coluna é a mesma coisa que pedir a ordem ascendente (*ascending*).

### Crescente ou decrescente: `ASC` e `DESC`

Para escolher a direção da ordenação, usa-se `ASC` ou `DESC` depois do nome da coluna:

| Palavra | Significado | Ordem das linhas |
|---|---|---|
| `ASC` (*ascending*) | Crescente; é o que vale quando nada é escrito | Do menor para o maior |
| `DESC` (*descending*) | Decrescente | Do maior para o menor |

Ao colocar `DESC`, portanto, o resultado se inverte: em vez de ir do menor para o maior, passa a ir do maior para o menor.

```sql
SELECT p.*
FROM SalesLT.Product AS p
ORDER BY p.StandardCost DESC
```

### Combinando `TOP` com `ORDER BY`

A ordenação permite responder a perguntas como: quais são os 10 maiores `StandardCost` da tabela? Para isso, coloca-se `TOP 10` antes de `p.*` e mantém-se a ordem decrescente:

```sql
SELECT TOP 10 p.*
FROM SalesLT.Product AS p
ORDER BY p.StandardCost DESC
```

O resultado são as linhas com os 10 maiores custos, por causa da ordem em que as operações acontecem: o `ORDER BY` é executado primeiro e só depois o `TOP 10` é aplicado, como se ele fosse feito sobre a consulta inteira já ordenada.

```mermaid
flowchart LR
    A["Linhas da consulta"] --> B["ORDER BY ordena as linhas"]
    B --> C["TOP 10 pega as 10 primeiras"]
    C --> D["Resultado"]
```

> [!exemplo] A comparação com o Excel
> É o mesmo que se faz em uma planilha: você filtra, classifica e então pega quantas linhas quiser.

Já para obter os 10 menores, basta usar a ordem crescente. O `TOP 10` continua pegando as 10 primeiras linhas, mas agora elas são as de menor custo:

```sql
SELECT TOP 10 p.*
FROM SalesLT.Product AS p
ORDER BY p.StandardCost ASC
```

Para pegar o final da lista, portanto, inverte-se o `ORDER BY`:

- com `DESC`, do maior para o menor, o `TOP 10` traz os 10 maiores;
- com `ASC`, do menor para o maior, o `TOP 10` traz os 10 menores.

### Ordenando por mais de uma coluna

Também é possível ordenar por mais de uma coluna. Isso é útil quando há empate na primeira: na tabela, alguns produtos têm o mesmo preço, mas pesos diferentes, e podemos querer que a ordem considere também o peso.

> [!exemplo] Custo decrescente, peso crescente
> Queremos o `StandardCost` do maior para o menor e o `Weight` (peso) do menor para o maior.
> Entre os produtos de mesmo preço, o mais leve deve ser o número 1, o seguinte o número 2, depois o número 3, o número 4 e assim por diante.

Para isso, basta escrever exatamente o que se deseja, indicando a direção de cada coluna: ordene `StandardCost` de forma decrescente e ordene `Weight` de forma crescente.

```sql
SELECT TOP 10 p.*
FROM SalesLT.Product AS p
ORDER BY p.StandardCost DESC, p.Weight ASC
```

Um detalhe sobre essa segunda coluna: `Weight` é uma palavra reservada.

Para ordenar uma coluna do maior para o menor e outra do menor para o maior, basta indicar a direção de cada uma no `ORDER BY`: a primeira com `DESC` (*descending*, decrescente) e a coluna `weight` com `ASC` (*ascending*, crescente).

```sql
ORDER BY
    p.StandardCost DESC,
    p.Weight ASC
```

### A ordem das colunas no `ORDER BY`

Ao rodar o `SELECT`, o resultado mostra que a ordenação segue a sequência em que as colunas foram escritas:

- primeiro, ele ordena tudo pela primeira coluna, de forma decrescente, do maior para o menor;
- depois, ordena pela segunda, `p.Weight`, de forma crescente, do menor para o maior.

Você pode, portanto, colocar múltiplas colunas no `ORDER BY` e combinar as direções da maneira que for preciso.

### `DISTINCT`: listar valores sem repetição

O `DISTINCT` apareceu na aula passada, mas foi pouco explorado. O **`DISTINCT`** lista os valores de forma distinta, ou seja, sem repetir. Ele é útil quando a tabela tem valores repetidos e você quer ver cada um deles uma única vez.

Para ver isso na prática, troque o `p.*` da consulta por apenas uma coluna, `StandardCost`, e acrescente o `DISTINCT`. Na escrita do comando, ele tem que vir antes do `TOP`.

> [!atenção] Erro ao ordenar por uma coluna que saiu da consulta
> Se o `ORDER BY` continuar usando `weight`, a consulta dá erro, porque o peso não está mais na consulta com `DISTINCT`. A solução é ordenar apenas por `StandardCost`.

### Combinando `DISTINCT`, `TOP` e `ORDER BY`

Com a ordenação corrigida, a consulta fica assim:

```sql
SELECT DISTINCT TOP 10
    p.StandardCost
-- FROM: a mesma tabela da consulta anterior, com o alias p
ORDER BY
    p.StandardCost DESC
```

Ela pode ser lida desta forma: selecione distintamente, sem repetir valores, os 10 `StandardCost`, ordenando o `StandardCost` de forma decrescente, do maior para o menor.

O resultado são 10 linhas distintas, com os 10 maiores valores da coluna, do maior para o menor.

Isso acontece porque as operações seguem uma ordem: primeiro ele obtém os valores distintos da tabela, depois ordena e só então aplica o `TOP 10`.

```mermaid
flowchart LR
    A["Valores da tabela, com repetição"] --> B["DISTINCT: valores sem repetição"]
    B --> C["ORDER BY DESC: do maior para o menor"]
    C --> D["TOP 10: as 10 primeiras linhas"]
    D --> E["Os 10 maiores valores distintos"]
```

### O que levar desta aula

O `DISTINCT` entrou aqui como um bônus e ainda será mais explorado em outros casos. O ensinamento principal é entender como usar o `TOP 10` junto com o `ORDER BY` para extrair os 10 maiores valores, os 10 menores e assim por diante.

A aula termina neste ponto porque o conteúdo é separado por temas, o que facilita encontrar o assunto de novo quando você quiser revê-lo e ajuda quem estiver buscando por ele no YouTube.

## Relacionado

- [[select-em-sql-colunas-apelidos-e-condicoes-com-where-and-or-in-like-e-between]]
- [[comandos-sql-na-pratica-insert-delete-update-e-select-com-where]]
- [[sql-database-specialist-comandos-essenciais-para-gerenciamento-de-bancos-de-dado]]
- [[jornada-da-formacao-sql-database-specialist]]

---

## Revisão da transcrição

<details><summary>2 frase(s) descartadas como ruído de vídeo (inscrição, saudação, despedida)</summary>

- É um treinamento totalmente gratuito aqui do canal, então vou pedir só aqui rapidamente no começo do vídeo, já deixa o seu like, se inscreve e compartilhando para que esse vídeo vá mais longe.
- Também me siga no Instagram, e se possível vire membro para apoiar a gente financeiramente a continuar trazendo conteúdos de qualidade gratuitos aqui para vocês.

</details>
