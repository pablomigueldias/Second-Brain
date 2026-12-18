Link do conteúdo: [Interação](https://www.youtube.com/watch?v=zzAQHa_PyPw&list=PLucm8g_ezqNqCRGHGHoacCo6N1bfN7hXZ&index=7)

## O que é uma interação

Antes de estudar os diagramas, é preciso entender o que eles representam: a troca de mensagens e dados entre elementos.

> [!definicao] Interação
> Uma **interação** especifica como mensagens e dados são trocados entre elementos. Ela é composta por uma sequência de mensagens.

Os elementos que participam de uma interação podem ser de dois tipos:

| Tipo de elemento | Exemplos |
| --- | --- |
| Humanos | um cliente, um professor |
| Não humanos | uma impressora, um software |

As mensagens não precisam surgir por acaso: o envio de uma mensagem pode ser disparado pela ocorrência de certos eventos.

```mermaid
flowchart LR
    A["Ocorre um evento"] -->|"pode disparar"| B["Envio de uma mensagem"]
    B --> C["Sequência de mensagens"]
    C -->|"compõe"| D["Interação"]
```

---

## O que são os diagramas de interação

Se a interação é a troca de mensagens, o diagrama de interação é a forma de desenhá-la.

> [!definicao] Diagramas de interação
> `Diagramas de interação` são diagramas usados para modelar aspectos **dinâmicos** e **concretos** de um sistema.

Cada diagrama mostra uma interação em um contexto específico, o que inclui:

- um conjunto de objetos;
- os relacionamentos entre esses objetos;
- as mensagens enviadas entre eles.

As interações aparecem em **ordem sequencial**, ou seja, na ordem em que ocorrem.

### Os quatro tipos

Os diagramas de interação são:

```mermaid
flowchart LR
    A["Diagramas de Interação"] --> B["Diagrama de Sequência"]
    A --> C["Diagrama de Temporização"]
    A --> D["Diagrama de Visão Geral de Interação"]
    A --> E["Diagrama de Comunicação"]
```

---

## Aplicações dos Diagramas de Interação

Os diagramas de interação podem ser empregados para diversos fins, do sistema visto como um todo até a comunicação entre processos:

- **Sistema e ambiente:** representar a interação de um sistema completo com o ambiente.
- **Partes de um sistema:** modelar a interação entre partes de um sistema, para mostrar um caso de uso específico.
- **Comunicação interprocessos:** modelar a comunicação interprocessos em que os elementos envolvidos devam observar protocolos específicos.
- **Programa em execução:** obter uma visão abstrata do que acontece quando um programa está em execução.

---

## Os diagramas, um a um

A seguir, um exemplo visual de cada um dos quatro tipos.

### Diagrama de Sequência

É o diagrama de interação **mais utilizado**.

![[Pasted image 20260102134425.png]]

### Diagrama de Comunicação

![[Pasted image 20260102134634.png]]

### Diagrama de Temporização

![[Pasted image 20260102134726.png]]

### Diagrama de Visão Geral de Interação

![[Pasted image 20260102134946.png]]
