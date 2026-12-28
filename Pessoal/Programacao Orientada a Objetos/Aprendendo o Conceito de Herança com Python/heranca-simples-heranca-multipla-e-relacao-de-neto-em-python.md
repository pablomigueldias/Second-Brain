---
titulo: "Herança simples, herança múltipla e relação de neto em Python"
tags: [programacao-orientada-a-objetos, python, conceitos, fundamentos, estudo]
data: 2026-12-27
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 2
conceitos: [Herança simples, Herança múltipla, Classe base (classe pai), Classe filha, Relação de neto, Dependências cíclicas, Extensão de classes]
---

# Herança simples, herança múltipla e relação de neto em Python

> [!resumo] Do que se trata
> A aula define herança simples como o caso em que a classe filha herda de apenas uma classe pai, com a classe B estendendo a classe A. Em seguida apresenta a herança múltipla, em que uma classe filha herda de várias classes base, e explica que nem todas as linguagens a implementam por causa do risco de dependências cíclicas, embora Python a implemente. Por fim, diferencia a herança múltipla da relação de neto, na qual as classes formam uma sequência em vez de a filha se ligar diretamente a duas classes pai.

## Para lembrar

- **Na herança simples, a classe filha herda de apenas uma classe pai, também chamada de classe base.**
- **Na herança múltipla, uma classe filha herda de várias classes base: C estende A e também estende B.**
- **Python implementa herança múltipla, mas nem todas as linguagens o fazem, porque as dependências podem ficar cíclicas e não conseguir se resolver.**
- **Na relação de neto as classes formam uma sequência: B estende A, e C estende B.**
- **Na herança múltipla a classe filha se liga diretamente às duas classes pai, sem que uma classe pai precise estender a outra.**

## O que esta nota responde

- Qual é a diferença entre herança simples e herança múltipla?
- Por que algumas linguagens não implementam herança múltipla, e o Python implementa?
- Como diferenciar herança múltipla de uma relação de neto entre classes?

## Conceitos

**Herança simples** · **Herança múltipla** · **Classe base (classe pai)** · **Classe filha** · **Relação de neto** · **Dependências cíclicas** · **Extensão de classes**

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Herança simples** | Acontece quando a classe filha herda de apenas uma classe pai, também chamada de classe base. |
| **Herança múltipla** | Ocorre quando uma classe filha herda de várias classes base, ou classes pai. |

## Pegadinhas

- Herança múltipla não é relação de neto: na múltipla, C estende A e B diretamente; no neto, B estende A e C estende B, em sequência.
- No exemplo de herança múltipla, B não estende A: as duas são classes pai de C. É na herança simples e na relação de neto que B estende A.
- Nem todas as linguagens implementam herança múltipla, mas Python implementa.
- Classe base é a classe pai, não a filha: quem estende é a filha.

## Teste-se

> [!question]- O que caracteriza a herança simples?
> A classe filha herda de apenas uma classe pai, também chamada de classe base.

> [!question]- O que caracteriza a herança múltipla?
> Uma classe filha herda de várias classes base, ou classes pai.

> [!question]- Por que nem todas as linguagens implementam herança múltipla?
> Porque ela pode trazer um problema: as dependências podem ficar cíclicas e não conseguir se resolver.

> [!question]- Python implementa herança múltipla?
> Sim. Python implementa herança múltipla, embora nem todas as linguagens o façam.

> [!question]- Como as classes A, B e C se ligam em uma relação de neto?
> Elas formam uma sequência: B estende A, e C estende B. Assim, C se liga diretamente a B, que por sua vez estende A.

> [!question]- No exemplo de herança múltipla, qual é a relação entre A, B e C?
> C estende A e também B, sendo filha das duas ao mesmo tempo. Entre A e B não há herança, pois B não estende A.

## Conteúdo

### Herança simples

A **herança simples** acontece quando a classe filha herda de apenas uma classe pai, também chamada de classe base.

No exemplo já visto, há duas classes:

- a classe `A` é a classe base, ou classe pai;
- a classe `B` é a classe filha e estende a classe `A`.

É um conceito tranquilo de entender: uma única classe filha ligada a uma única classe pai.

```mermaid
flowchart LR
    B["Classe B (filha)"] -->|"estende"| A["Classe A (pai)"]
```

### Herança múltipla

> [!definicao] Herança múltipla
> Ocorre quando uma classe filha herda de várias classes base, ou classes pai.

Nem todas as linguagens implementam a **herança múltipla**. O motivo é um problema que ela pode trazer: as dependências podem ficar cíclicas e não conseguir se resolver. Python, no entanto, implementa herança múltipla.

No exemplo da aula, só a classe `C` tem esse comportamento: ela estende a classe `A` e também estende a classe `B`. Por isso, `C` é, ao mesmo tempo, filha de `A` e filha de `B`. Já entre `A` e `B` não existe o alinhamento do exemplo anterior, pois aqui `B` não estende `A`.

```mermaid
flowchart LR
    C["Classe C (filha)"] -->|"estende"| A["Classe A (pai)"]
    C -->|"estende"| B["Classe B (pai)"]
```

### Herança múltipla não é a relação de "neto"

A herança múltipla é diferente do comportamento de neto montado anteriormente. Para haver um neto, as classes precisam formar uma sequência: a classe `B` estenderia a classe `A`, e a classe `C` estenderia a classe `B`. Na herança múltipla, ao contrário, a classe `C` está ligada diretamente às duas classes pai.

| Situação | Quem estende quem | Ligação da classe filha |
|---|---|---|
| Herança simples | `B` estende `A` | `B` herda de apenas uma classe pai |
| Relação de neto | `B` estende `A`, e `C` estende `B` | `C` se liga diretamente a `B`, que por sua vez estende `A` |
| Herança múltipla | `C` estende `A` e também `B` | `C` se liga diretamente a `A` e a `B` |
