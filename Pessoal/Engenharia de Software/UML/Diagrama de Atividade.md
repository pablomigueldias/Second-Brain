Link do conteúdo: [Diagrama de Atividades](https://www.youtube.com/watch?v=_1vHj_j3zDY&list=PLucm8g_ezqNqCRGHGHoacCo6N1bfN7hXZ&index=10)

## Diagrama de Atividade

O diagrama de atividade mostra, passo a passo, como um trabalho flui dentro de um sistema.

> [!definicao] Diagrama de Atividade
> Tipo de diagrama **comportamental** que representa graficamente o fluxo de controle de uma atividade para outra, com a descrição das ações passo a passo em um sistema.

Em outras palavras, ele especifica a transformação de **entradas em saídas** por meio de uma sequência controlada e temporal de ações.

Para situá-lo, vale compará-lo com dois diagramas próximos:

| Comparado com | Relação com o diagrama de atividade |
| --- | --- |
| Fluxograma | É semelhante, porém o diagrama de atividade tem suporte a **concorrência** (paralelismo) e **sincronismo** de atividades. |
| Diagrama de estados | O diagrama de atividade é uma variação dele, que permite modelar comportamento baseado em fluxo. |

### Conceito-chave: atividade e ação

Todo o diagrama se apoia em dois conceitos de tamanhos diferentes: a atividade é o processo inteiro, e a ação é cada passo dentro dele.

> [!definicao] Atividade
> Uma `Atividade` é um processo de negócio. Muitas vezes descreve a implementação de um caso de uso.

> [!definicao] Ação
> Uma `ação` é um passo individual (**atômico**) dentro de uma atividade.

> [!exemplo] Loja online
> - **Atividade:** a venda de um produto online.
> - **Ação:** a adição de um produto a um carrinho de compras.

## Para que serve um diagrama de atividade?

O diagrama de atividade serve para tornar visível como um trabalho é realizado. Com ele, é possível:

- mostrar **interações** entre objetos;
- expressar **como** as ações são executadas;
- mostrar **o que** cada ação faz, isto é, as mudanças nos estados dos objetos;
- indicar **quando** as ações são executadas (sequência);
- indicar **onde** as ações são realizadas e **quem** as realiza.

Seu emprego mais comum é na captura de trabalhos que vão ser executados quando uma operação específica do sistema é disparada (ação).

Por isso, esses diagramas são muito úteis para a modelagem de **fluxos de trabalho** e de **processos**.

## Elementos de um diagrama de atividade

Os elementos são os símbolos que compõem o diagrama. Eles ficam mais fáceis de lembrar quando agrupados pelo papel que cumprem.

### Início, fim e conexão

Estes elementos delimitam a atividade e ligam seus passos.

| Elemento | O que representa |
| --- | --- |
| `Nó inicial` | Ponto de início da atividade modelada. |
| `Fluxo/Aresta` | Também chamado de **transição**. Descreve a sequência na qual as atividades se realizam. É a conexão entre duas ações, representada por uma seta. |
| `Nó Final de Atividades` | Ponto onde termina a atividade modelada. |

### Caminhos condicionais: decisão e intercalação

Este par trata das escolhas: a decisão abre os caminhos alternativos, e a intercalação os reúne.

| Elemento | Entradas | Saídas | Papel |
| --- | --- | --- | --- |
| `Decisão` | Um único fluxo | Vários fluxos | Inicia um condicional. |
| `Intercalação` | Vários fluxos | Uma única saída | Marca o final de um condicional iniciado por uma decisão. |

> [!definicao] Sentinela ou guarda
> Cada fluxo de saída de uma decisão possui uma sentinela, ou `guarda`, que é uma condição booleana escrita entre colchetes.

> [!atenção] Só um caminho é válido
> As sentinelas são **mutuamente exclusivas**.

```mermaid
flowchart LR
    D{"Decisão"} -->|"[guarda 1]"| A["Ação A"]
    D -->|"[guarda 2]"| B["Ação B"]
    A --> I{"Intercalação"}
    B --> I
```

### Caminhos paralelos: divergência e convergência

Este par trata da concorrência: a divergência separa o trabalho em tarefas paralelas, e a convergência volta a uni-las.

| Elemento | Nome em inglês | O que representa |
| --- | --- | --- |
| `Divergência` | *fork* | Ponto no qual duas ou mais tarefas podem se iniciar em paralelo. |
| `Convergência` | *join* | Ponto no qual duas ou mais tarefas paralelas se unem para dar início a uma nova tarefa única. |

```mermaid
flowchart LR
    F["Divergência (fork)"] --> A["Tarefa A"]
    F --> B["Tarefa B"]
    A --> J["Convergência (join)"]
    B --> J
    J --> N["Nova tarefa única"]
```

### Responsáveis e comunicação

Por fim, estes elementos mostram quem realiza o trabalho e como as ações se comunicam.

| Elemento | O que representa |
| --- | --- |
| `Partições` | Mostram **quem faz o quê**, ou seja, quem realiza cada ação ou conjunto de ações. Na UML 1.1 eram chamadas de "raias" ("swimlanes"). |
| `Sinais` ou `Mensagens` | Envio ou recebimento de sinais ou mensagens por uma ação. |

A figura a seguir acompanha os elementos descritos:

![[Pasted image 20260105185837.png]]

## Exemplo de Diagramas de atividades

Veja um exemplo de diagrama de atividades:

![[Pasted image 20260105190120.png]]
