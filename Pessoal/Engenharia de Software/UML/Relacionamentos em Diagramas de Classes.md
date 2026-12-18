Link do conteúdo: [Relacionamento Classes](https://www.youtube.com/watch?v=IJtQWLnHvcQ&list=PLucm8g_ezqNqCRGHGHoacCo6N1bfN7hXZ&index=3)

Os relacionamentos mostram como as classes de um diagrama se ligam umas às outras. Cada tipo responde a uma frase característica, que ajuda a reconhecê-lo:

| Relacionamento | Frase típica |
| --- | --- |
| Dependência | "Classe A depende da Classe B" |
| Associação | "Classe A tem uma Classe B" |
| Agregação | "Classe A possui uma Classe B" |
| Composição | "Classe A é parte da classe B" |
| Generalização / Especialização | "Classe A é um tipo de Classe B" |

Da dependência à composição, o vínculo fica cada vez mais forte ou mais específico:

```mermaid
flowchart LR
    A["Dependência"] --> B["Associação"]
    B --> C["Agregação"]
    C --> D["Composição"]
```

## Relacionamento de Dependência

A dependência mostra que uma classe precisa de outra em algum momento.

> [!definicao] Dependência
> Relacionamento fraco, usualmente transiente, que ilustra que uma classe usa informações e serviços de outra classe em algum momento, dependendo dela.

É do tipo **"Classe A depende da Classe B"**.

![[Pasted image 20260101214612.png]]

## Multiplicidade

A multiplicidade indica quantos objetos participam de uma associação.

> [!definicao] Multiplicidade
> Determina o número mínimo e o número máximo de objetos envolvidos na associação, de cada lado. Também pode especificar o nível de dependência entre os objetos.

Na notação, o primeiro valor é o mínimo e o segundo é o máximo. O asterisco (`*`) significa "muitos".

| Multiplicidade | Significado |
| --- | --- |
| `0...1` | No mínimo zero e no máximo um. Indica não obrigatoriedade do relacionamento. |
| `1...1` | Um e somente um. Um objeto da classe se relaciona com um objeto de outra. |
| `0...*` | Mínimo nenhum e no máximo muitos. |
| `1...*` | Mínimo um e no máximo muitos. |
| `*` | Muitos. |
| `2...7` | Mínimo 2 e no máximo 7. Ou seja, no mínimo duas e no máximo sete instâncias envolvidas no relacionamento. |

## Relacionamento de Associação

A associação representa um vínculo duradouro entre classes, mais forte do que a dependência.

> [!definicao] Associação
> Relacionamento que indica que a classe mantém uma referência a outra classe ao longo do tempo.

É do tipo **"Classe A tem uma Classe B"**.

![[Pasted image 20260101215618.png]]

A associação pode ter um nome e possui multiplicidade. Ela também pode conectar mais de duas classes, como se vê adiante na associação ternária.

### Navegabilidade

A navegabilidade mostra, por meio de uma seta, para que lado as informações seguem.

> [!definicao] Navegabilidade
> Identifica o sentido em que as informações são transmitidas entre os objetos das classes relacionadas. É representada pela seta.

Ela não é obrigatória no diagrama, e sua presença ou ausência muda a leitura:

| No diagrama | Relacionamento |
| --- | --- |
| Com seta de navegabilidade | Unidirecional |
| Sem seta de navegabilidade | Bidirecional |

### Associação Ternária

A associação ternária serve para ligar três classes em um mesmo relacionamento.

> [!definicao] Associação ternária
> Associação que conecta objetos de três classes. Um losango indica o ponto de convergência (conexão) das classes envolvidas.

![[Pasted image 20260101220238.png]]

Na prática, a ideia se estende às **associações n-árias**, que conectam qualquer número de objetos de classes.

## Relacionamento de Agregação

A agregação descreve uma classe que reúne outras. É um relacionamento mais específico do que a associação.

> [!definicao] Agregação
> Relacionamento que indica que uma classe é um contêiner ou uma coleção de outras classes.

É do tipo **"Classe A possui uma Classe B"**.

![[Pasted image 20260101220848.png]]

As classes contidas não dependem do contêiner. Assim, quando o contêiner é destruído, elas continuam existindo.

## Relacionamento de Composição

A composição também descreve um contêiner e seu conteúdo, mas agora os dois compartilham o mesmo destino. É uma variação mais específica da agregação.

> [!definicao] Composição
> Relacionamento que indica uma dependência de ciclo de vida forte entre as classes, de modo que, quando um contêiner é destruído, seu conteúdo também o é.

É do tipo **"Classe A é parte da classe B"**.

![[Pasted image 20260101221046.png]]

> [!atenção] Agregação ou composição?
> A diferença está no que acontece com o conteúdo quando o contêiner é destruído:
> - **Agregação:** as classes contidas continuam existindo.
> - **Composição:** o conteúdo é destruído junto.

## Relacionamento de Generalização / Especialização

A generalização / especialização representa a **herança** entre as classes, ligando o geral ao específico.

> [!definicao] Generalização / Especialização
> Relacionamento entre itens gerais (superclasses ou classes-mãe) e tipos mais específicos desses itens (subclasses ou classes-filha).

É do tipo **"Classe A é um tipo de Classe B"**.

![[Pasted image 20260101221410.png]]

A classe-filha herda propriedades da classe-mãe, principalmente atributos e operações, e pode possuir também os seus próprios.

## Classe Associativa

A classe associativa guarda informações que pertencem à associação em si, e não a uma das classes ligadas por ela.

> [!definicao] Classe associativa
> Classe produzida quando ocorrem associações com multiplicidade muitos (`*`) em todas as extremidades.

No geral, ela surge porque existem atributos da associação que não podem ser armazenados em nenhuma das classes envolvidas.

![[Pasted image 20260101221828.png]]

## Resumo da notação de Relacionamentos

A figura abaixo reúne a notação dos relacionamentos, para consulta rápida.

![[Pasted image 20260101222132.png]]

## Boas práticas ao criar diagramas de classe

Estas práticas ajudam a produzir diagramas claros e fiéis ao sistema:

- **Nome:** o nome da classe deve ser significativo, descrevendo um aspecto real do sistema.
- **Relacionamentos:** os relacionamentos entre os elementos devem ser identificados antes de criar o diagrama.
- **Atributos e operações:** devem ser especificados para cada classe.
- **Anotações:** sempre que necessário, acrescente anotações para ajudar a definir aspectos das classes ou de seus relacionamentos.
