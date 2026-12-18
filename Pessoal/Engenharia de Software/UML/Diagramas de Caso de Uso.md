Link do Conteúdo: [Diagramas Caso de Uso](https://www.youtube.com/watch?v=K-BaRfFx0mA&list=PLucm8g_ezqNqCRGHGHoacCo6N1bfN7hXZ&index=5)

Um diagrama de caso de uso mostra graficamente os atores, os casos de uso e as ligações entre eles. Para isso, a UML fornece uma notação padrão, usada em todos os diagramas desta nota:

![[Pasted image 20260102111716.png]]

Conhecidos os símbolos, o passo seguinte é entender como eles se conectam. O tipo de relacionamento depende de quais elementos estão sendo ligados:

| Elementos ligados | Relacionamentos possíveis |
| --- | --- |
| Ator e caso de uso | Associação |
| Caso de uso e caso de uso | Inclusão, extensão e generalização |
| Ator e ator | Generalização |

## Relacionamento entre Atores e Casos de Uso

Este é o relacionamento que liga um ator a um caso de uso.

> [!definicao] Associação
> A **associação** é o relacionamento por meio do qual um ator se relaciona com um caso de uso.

![[Pasted image 20260102111900.png]]

## Relacionamento entre Casos de Uso

Casos de uso também podem se relacionar entre si. As representações desses relacionamentos são:

![[Pasted image 20260102112035.png]]

A diferença central entre inclusão e extensão está na obrigatoriedade do comportamento:

| Relacionamento | O que acontece | Comportamento |
| --- | --- | --- |
| Inclusão | Um caso de uso inclui outro | Incondicional |
| Extensão | Um caso de uso estende a funcionalidade de outro | Opcional |

### Relacionamento de Inclusão

A inclusão serve para indicar que um caso de uso sempre incorpora outro.

> [!definicao] Inclusão
> Na **inclusão**, um caso de uso inclui outro caso de uso de forma incondicional.

![[Pasted image 20260102112352.png]]

### Relacionamento de Extensão

A extensão, ao contrário da inclusão, representa um comportamento opcional.

> [!definicao] Extensão
> Na **extensão**, um caso de uso pode estender a funcionalidade de outro caso de uso. Trata-se de um comportamento opcional.

![[Pasted image 20260102112523.png]]

Para detalhar o diagrama, também podemos usar **Pontos de Extensão** e **Notas Explicativas**:

![[Pasted image 20260102112646.png]]

## Relacionamento de Generalização

A generalização serve para representar elementos que compartilham uma mesma base, mas têm particularidades. Ela vale tanto para atores quanto para casos de uso.

> [!definicao] Generalização
> A **generalização** ocorre quando um ator ou caso de uso possui as mesmas características de um elemento base, porém com características específicas.

![[Pasted image 20260102112942.png]]

## Relacionamentos entre Atores

Assim como os casos de uso, os atores podem se relacionar entre si. Isso é feito por meio da generalização, vista na seção anterior.

![[Pasted image 20260102113226.png]]

## Boas práticas ao criar diagramas de casos de uso

As boas práticas servem para que o diagrama seja compreendido com facilidade. Elas se dividem em dois grupos: o que colocar no diagrama e como organizá-lo visualmente.

### Conteúdo do diagrama

- **Nomes:** use nomes únicos, identificáveis e capazes de identificar seu propósito.
- **Variantes:** fatore variantes, aplicando comportamentos a outros casos que estendem um caso de uso.
- **Fluxo de eventos:** sempre o descreva da maneira mais clara possível, de modo que observadores externos possam compreendê-lo.
- **Casos de uso:** exiba somente os importantes para a compreensão do comportamento do sistema (ou parte dele).
- **Atores:** siga o mesmo critério, exibindo somente os importantes para essa compreensão.

### Organização visual

- **Linhas:** distribua os elementos no diagrama de forma a minimizar o cruzamento de linhas, que interfere na compreensão.
- **Proximidade:** organize próximos entre si os elementos que têm comportamentos e papéis relacionados.
- **Destaques:** use notas e cores diferentes como indicações visuais para ressaltar características importantes.

> [!atenção] Inclusões e extensões complicadas
> Caso os relacionamentos de inclusão e extensão fiquem muito complicados, exiba-os em outro diagrama complementar.
