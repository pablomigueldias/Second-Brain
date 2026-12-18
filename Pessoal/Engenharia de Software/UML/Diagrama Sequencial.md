Link do conteúdo: [Diagrama Sequencial](https://www.youtube.com/watch?v=UVkj3ed0ZuM&list=PLucm8g_ezqNqCRGHGHoacCo6N1bfN7hXZ&index=9)

## O que é um Diagrama de Sequência

> [!definicao] Diagrama de Sequência
> Diagrama que enfatiza a **ordenação temporal das mensagens**: as interações aparecem na ordem em que ocorrem, ou seja, ele mostra uma sequência de eventos.

No geral, ele não nasce do zero. Apoia-se em dois outros diagramas:

- o **diagrama de casos de uso**, que define o caso de uso em que ele se baseia;
- o **diagrama de classes**, usado para definir os objetos envolvidos no processo.

```mermaid
flowchart LR
    A["Diagrama de Casos de Uso"] -->|"define o caso de uso"| C["Diagrama de Sequência"]
    B["Diagrama de Classes"] -->|"define os objetos"| C
```

Os Casos de Uso são refinados em **um ou mais** Diagramas de Sequência.

### Aplicações

O Diagrama de Sequência serve para:

- ajudar a identificar como os objetos no sistema interagem uns com os outros para implementar as funcionalidades definidas;
- visualizar como mensagens são trocadas entre os componentes;
- entender os requisitos de um sistema ou de parte dele;
- realizar a documentação de processos em um sistema em desenvolvimento;
- mostrar detalhes em diagramas de Casos de Uso.

## Componentes de um Diagrama de Sequência

Um Diagrama de Sequência costuma conter os seguintes elementos:

- Atores
- Objetos que participam da interação
- Mensagens trocadas (e seus parâmetros)
- Linhas de vida e Caixa de Ativação
- Operadores de Controle Estruturado
- Foco de Controle
- Gate

Vamos a cada um deles, começando por quem participa da interação.

### Atores

> [!definicao] Ator
> Papel que interage com o sistema e seus objetos.

Os atores são empregados para representar usuários humanos e outros elementos externos. Por isso, um ator está **sempre fora do escopo** do sistema modelado.

### Objetos

> [!definicao] Objeto
> Elemento que participa das interações no diagrama. Representa uma classe ou um objeto.

Os objetos interagem por meio de mensagens. No desenho, cada um é representado por um **retângulo com seu nome**, e a posição segue uma convenção:

- os objetos ficam no nível superior do diagrama, ao longo do eixo x;
- o objeto que inicia a interação é colocado à esquerda;
- os objetos subordinados ficam à direita.

![[Pasted image 20260105145117.png]]

### Linha de Vida

> [!definicao] Linha de Vida
> Elemento nomeado que representa um participante interno individual na interação.

A Linha de Vida de um objeto é uma **linha tracejada vertical**, que representa o período de tempo no qual o objeto existe.

![[Pasted image 20260105145335.png]]

### Foco de Controle

Existir não é o mesmo que estar trabalhando. A linha de vida mostra a existência do objeto; o foco de controle mostra quando ele está ativo.

> [!definicao] Foco de Controle (ou `Caixa de Ativação`)
> Período no qual um objeto está participando ativamente de um processo, ou seja, o tempo necessário para que ele complete uma tarefa.

É representado como um **retângulo na vertical**, dentro da linha de vida do objeto.

> [!atenção] Atores não precisam de caixa de ativação
> Como atores são elementos externos, eles não precisam de caixa de ativação.

![[Pasted image 20260105145721.png]]

### Tempo de Vida de um Objeto

> [!definicao] Tempo de Vida
> Tempo em que o objeto existe, independente de estar realizando algum processo ou não.

Quando um objeto não é mais necessário no sistema, seu tempo de vida pode expirar, e ele pode ser removido com uma mensagem de exclusão (`Destroy()`).

![[Pasted image 20260105153828.png]]

## Mensagens

Conhecidos os participantes, falta ver como eles se comunicam.

> [!definicao] Mensagem
> Demonstra a ocorrência de eventos (chamadas de métodos) ou a comunicação entre objetos, sem chamar métodos.

As mensagens mostram as informações que são enviadas entre os objetos. São representadas por uma **seta horizontal** que vai de uma linha de vida a outra, apontando para o destinatário da mensagem.

![[Pasted image 20260105150047.png]]

### Tipos de mensagens

Existem vários tipos de mensagens empregadas em diagramas de sequência. As mais comuns são:

| Tipo | Para que serve | Representação |
|---|---|---|
| Mensagem Síncrona | Espera por uma resposta antes de prosseguir | Seta de ponta sólida |
| Mensagem Assíncrona | Prossegue sem esperar por uma resposta | Seta de ponta linear |
| Auto-mensagem | Objeto realiza uma chamada a si mesmo | Seta que sai e volta ao mesmo objeto |
| Mensagem de Resposta | Identifica a resposta a uma mensagem enviada | Linha fina tracejada |
| Mensagem de Criação de Participante | Instancia um novo objeto | Seta tracejada com o rótulo `<<create>>` |
| Mensagem de Exclusão de Participante | Elimina um objeto | Seta que termina com um X |
| Mensagem de Guarda | Modela condições | Elipse ao redor da seta de mensagem |

### Mensagem Síncrona

> [!definicao] Mensagem Síncrona
> Mensagem que espera por uma resposta antes que a interação possa prosseguir.

O remetente espera até que o receptor tenha terminado o processamento da mensagem. Grande parte das mensagens é síncrona.

Usamos uma **seta de ponta sólida** para representar a mensagem síncrona.

![[Pasted image 20260105150550.png]]

### Mensagem Assíncrona

> [!definicao] Mensagem Assíncrona
> Mensagem que não espera por uma resposta do destinatário antes que a interação possa prosseguir.

Aqui, a interação prossegue independente de o destinatário processar a mensagem ou não.

Usamos uma **seta de ponta linear** para representar a mensagem síncrona.

![[Pasted image 20260105151917.png]]

### Mensagem de Criação de Participantes

> [!definicao] Mensagem de Criação
> Mensagem que permite instanciar um novo objeto no diagrama.

É usada porque, às vezes, é necessário que uma mensagem crie um novo objeto.

Representada por uma **seta tracejada** com o rótulo `<<create>>` em uma tag.

![[Pasted image 20260105152153.png]]

### Mensagem de Exclusão de Participante

> [!definicao] Mensagem de Exclusão
> Mensagem empregada para eliminar um objeto.

Com ela, a memória é desalocada pela destruição da ocorrência do objeto no sistema.

Representada por uma **seta que termina com um X**.

![[Pasted image 20260105152418.png]]

### Auto-Mensagem

> [!definicao] Auto-Mensagem
> Mensagem empregada quando um objeto necessita realizar uma chamada a si mesmo.

Pode ser síncrona ou assíncrona.

Representada com uma **seta que sai e volta ao mesmo objeto**.

![[Pasted image 20260105152557.png]]

### Mensagem de Resposta

> [!definicao] Mensagem de Resposta (ou de retorno)
> Mensagem que identifica a resposta a uma mensagem enviada para o objeto.

Ela pode retornar informações específicas ou apenas uma mensagem de êxito ou falha na execução de um método.

Representada por uma **linha fina tracejada** que aponta para o objeto que recebe o resultado de retorno.

![[Pasted image 20260105152837.png]]

### Mensagem de Guarda

> [!definicao] Mensagem de Guarda
> Mensagem usada para modelar condições.

É útil quando é necessário restringir o fluxo de uma mensagem de acordo com uma condição.

Representada por uma **elipse ao redor da seta de mensagem**, indicando a condição.

![[Pasted image 20260105153057.png]]

### Exemplos de mensagens

> [!exemplo] Exemplos de mensagens
> ![[Pasted image 20260105153221.png]]

## Gate

> [!definicao] Gate (Portão)
> É o final de uma mensagem, ou seja, um ponto de conexão entre uma mensagem que esteja dentro de um fragmento de interação e outra que esteja fora.

Os gates são representados como **pontos de conexão de mensagem no quadro** em si.

![[Pasted image 20260105153508.png]]

## Fragmentos Combinados e Controle Estruturado

Muitas vezes, uma sequência simples não basta: precisamos mostrar condicionais e loops, ou ainda a execução concorrente de várias sequências. Para isso, usamos os **`Operadores de Controle Estruturado`** (ou **`Operadores de Interação`**).

> [!definicao] Fragmento Combinado
> Define uma combinação de fragmentos de interação. É definido por um operador de interação e um operando de interação.

No diagrama, é uma **região retangular** com uma tag que informa o tipo de operador. Aplica-se às linhas de vida que atravessam seu corpo.

### Alguns tipos de Operadores de Interação

| Operador | Significado |
|---|---|
| `opt` | Execução opcional (um ou nada) |
| `alt` | Execução condicional (um ou outro) |
| `par` | Execução paralela |
| `loop` | Execução de loop (iteração) |
| `strict` | Ordem sequencial estrita |
| `neg` | Interação inválida |
| `ref` | Interação com outro diagrama |
| `break` | Quebra de execução (exceção) |
| `neg` | Negação |

![[Pasted image 20260105154639.png]]
