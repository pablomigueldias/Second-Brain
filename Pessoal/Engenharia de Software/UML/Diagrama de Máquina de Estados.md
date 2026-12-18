Link do conteúdo: [Diagrama de Máquina de Estados](https://www.youtube.com/watch?v=N0wc9sHp5yo&list=PLucm8g_ezqNqCRGHGHoacCo6N1bfN7hXZ&index=11)

## O que é

O diagrama de máquina de estados mostra em que situações um objeto pode se encontrar e o que o faz passar de uma para outra.

> [!definicao] Diagrama de Máquina de Estados
> **Diagrama comportamental** empregado para descrever como um sistema se comporta quando um evento ocorre, considerando todos os estados, transições e ações possíveis de um objeto.
>
> Também conhecido como **Diagrama de Transição de Estados** ou simplesmente **Diagrama de Estados**.

Duas ideias completam essa definição:

- **O que ele representa:** o estado ou situação na qual um objeto pode se encontrar ao longo da execução dos processos em um sistema.
- **Como ele representa:** mostrando o comportamento de um elemento por meio de um conjunto de transições de estado, a chamada **máquina de estados**.

## Para que serve

Os diagramas de máquina de estados são muito usados para modelar o comportamento de:

- interfaces;
- casos de uso;
- instâncias de classes.

Também são muito usados na modelagem de **sistemas reativos**.

## Elementos de um diagrama de estados

O diagrama é construído com poucas peças: os estados, as transições que os ligam e aquilo que dispara ou acompanha cada mudança.

### Estados

Os estados são as situações pelas quais o objeto passa. Há quatro tipos:

| Elemento | O que é |
|---|---|
| **Estado (simples)** | Condição ou situação na vida de um objeto que satisfaz alguma condição, realiza alguma atividade ou espera um evento |
| **Estado inicial** | Determina o início da modelagem dos estados de um elemento |
| **Estado final** | Indica o final dos estados modelados para o elemento |
| **Estado composto** | Estado que possui sub-estados |

![[Pasted image 20260105194608.png]]

### Transição

Se os estados são as situações, a transição é o que leva o objeto de uma a outra.

> [!definicao] Transição
> Movimento de um estado para outro estado. Representa um evento que causa uma mudança no estado de um objeto, levando a um novo estado.

Ela ocorre na seguinte sequência:

1. Um elemento está em um estado inicial.
2. Um evento ocorre.
3. Uma ação é realizada.
4. O elemento muda para um estado distinto.

```mermaid
flowchart LR
    A["Estado inicial"] --> B["Evento ocorre"]
    B --> C["Ação realizada"]
    C --> D["Estado distinto"]
```

![[Pasted image 20260105194949.png]]

### Evento, ação e atividade

Estes três elementos explicam o que provoca a mudança de estado e o que é executado na máquina de estados.

> [!definicao] Evento
> Incidente que leva os objetos a transicionar de um estado para o outro. É a ocorrência de um estímulo que pode disparar uma transição de estado, e pode ser **interno** ou **externo**.

Os tipos de eventos são:

- Sinal
- Chamada
- Temporizado
- Mudança

Já a ação e a atividade são execuções, e o que as diferencia é a atomicidade:

| Elemento | Execução | Descrição |
|---|---|---|
| **Ação** | Atômica | Completa-se sem interrupção, resultando em uma alteração de estado |
| **Atividade** | Não atômica | Execução atual em uma máquina de estados |

## Condicionais: pseudoestado de escolha

Nem sempre um estado leva a um único destino. O pseudoestado de escolha serve para representar o ponto em que o caminho depende de uma condição.

> [!definicao] Pseudoestado de escolha
> Ponto na transição de estados de um objeto no qual uma decisão será tomada, baseada em uma condição. É um **nó de decisão**, condicionado por condições de guarda para decidir qual o próximo estado a ser gerado para o objeto.

Quem define o caminho a seguir é a condição de guarda.

> [!definicao] Condição de guarda
> Condição avaliada após o disparo de um evento, e que determina como ocorrerá a transição.

> [!atenção] Várias possibilidades, uma só transição
> Pode haver múltiplas transições possíveis do mesmo estado com o mesmo disparo, mas só uma ocorrerá.

![[Pasted image 20260105200217.png]]

## Processos paralelos: bifurcação e união

Na escolha, apenas um caminho é seguido. Já as barras servem para representar processos que ocorrem em paralelo: uma os separa, a outra os reúne.

| Elemento | Quando ocorre | Efeito |
|---|---|---|
| **Barra de Bifurcação** | Duas ou mais transições partem de um mesmo estado | Haverá mais de um processo ocorrendo de forma paralela |
| **Barra de União/Junção** | Duas ou mais transições levam a um mesmo estado | Determina o momento em que dois ou mais processos paralelos se unem em um único processo |

![[Pasted image 20260105200649.png]]

## Operações realizadas em um estado

Um estado não é necessariamente uma pausa: o objeto pode trabalhar enquanto está nele.

> [!definicao] Atividades internas
> Atividades que um objeto pode realizar enquanto está em um estado.

Essas atividades podem ser detalhadas por meio das seguintes cláusulas:

| Cláusula | Quando a atividade é executada |
|---|---|
| `entry/` | Quando o objeto entra em um estado |
| `do/` | Enquanto o objeto está em um estado |
| `exit/` | Quando o objeto sai de um estado (antes da transição) |
| `on event/` | Em resposta a um evento (estímulo) |

![[Pasted image 20260105201007.png]]

## Como criar um diagrama de estados

Com os elementos conhecidos, a construção do diagrama segue estes passos:

1. **Determine os extremos:** o estado inicial e o estado final.
2. **Identifique os estados:** todos os possíveis para o processo modelado.
3. **Desenhe as transições:** use setas ou linhas para destacar as transições de controle de um estado para outro, conectando origem e destino.
4. **Rotule os eventos** que disparam essas transições.
5. **Estabeleça condições de guarda** para assegurar que as transições são apropriadas e relevantes.

> [!atenção] O papel da condição de guarda
> Uma condição de guarda força a verificação da transição contra uma condição antes de prosseguir.

## Exemplo de diagrama de estados

> [!exemplo] Diagrama de estados
> ![[Pasted image 20260105201622.png]]
