Link do conteúdo: [Casos de uso](https://www.youtube.com/watch?v=ePX-S4Leq7Y&list=PLucm8g_ezqNqCRGHGHoacCo6N1bfN7hXZ&index=4)

## O que são Casos de Uso

Casos de uso descrevem o que um sistema deve fazer do ponto de vista de quem interage com ele. Eles são necessários porque sistemas não existem de forma isolada: há sempre a interação com humanos ou máquinas.

> [!definicao] Caso de Uso
> De acordo com Booch, Rumbaugh e Jacobson:
>
> "Um **Caso de Uso** especifica o comportamento de um sistema (ou parte), e é uma descrição de um conjunto de sequência de ações para produzir um resultado observável do valor de um ator"

Usamos casos de uso para captar o comportamento **pretendido** de um sistema, sem especificar como esse comportamento é implementado.

### Características

Um caso de uso executa uma quantidade específica de trabalho e realiza algo que seja de valor para um ator.

> [!exemplo] Trabalho com valor para o ator
> O cálculo de um resultado.

Casos de uso representam aspectos do comportamento de uma classe e modelam **requisitos**.

Eles também podem ter **variantes**, isto é, casos de uso que:

- são versões especializadas de outros casos;
- são incluídos como parte de outro caso de uso;
- estendem o comportamento de um caso base.

Essas três formas reaparecem adiante, na seção sobre relacionamentos.

## Aplicações dos Casos de Uso

No geral, empregamos casos de uso com duas finalidades: delimitar o que o sistema faz e descobrir quem interage com ele.

| Finalidade | O que permite |
|---|---|
| **Definir Escopo** | Visualizar e entender as funcionalidades presentes no sistema |
| **Identificar Papéis** | Identificar quem interage com o sistema e com quais funcionalidades essa interação ocorre |

> [!atenção] Para que NÃO servem
> Os casos de uso NÃO são empregados para detalhar a implementação de funcionalidades.

## A Importância dos Casos de Uso

Casos de uso aproximam quem conhece o domínio de quem constrói o sistema, e ainda apoiam os testes:

- **Especialistas do domínio:** podem especificar sua visão externa, de modo que os desenvolvedores possam construir a visão interna.
- **Desenvolvedores:** podem abordar um elemento e compreendê-lo, entendendo como ele deve ser utilizado.
- **Testes:** os casos de uso servem como base para testar cada elemento.

## Assunto

O assunto é aquilo que os casos de uso descrevem. No geral, representa um sistema ou um subsistema.

> [!definicao] Assunto
> Um **Assunto** é uma classe descrita por um conjunto de casos de uso.

Cada caso de uso modela um comportamento dessa classe. Em conjunto, eles descrevem o comportamento completo do assunto.

## Nomes

Todo caso de uso possui um nome, que o identifica e o diferencia dos demais casos de uso do sistema.

O nome é uma sequência de caracteres de texto e deve ser único no pacote que o contém. No geral, os nomes são **expressões verbais ativas**, que nomeiam um comportamento específico do sistema.

> [!exemplo] Nomes de casos de uso
> - Fazer pedido
> - Pagar Fatura
> - Ler Sensor

## Atores

Um caso de uso representa um requisito funcional do sistema como um todo e envolve a interação de atores com o sistema.

> [!definicao] Ator
> Um **Ator** representa um conjunto de papéis que os usuários dos casos de uso desempenham ao interagir com eles.

Atores são elementos **externos ao sistema** e podem ser:

- humanos;
- organizações;
- sistemas automatizados (equipamentos, outros sistemas, etc.).

![[Pasted image 20260102101032.png]]

### Atores e Casos de Uso

Atores se conectam a casos de uso por uma relação de **associação**. Ela indica que o ator e o caso de uso se comunicam entre si, com a possibilidade de enviarem e receberem mensagens.

> [!exemplo] Cliente e "Fazer um Pedido"
> Para um caso de uso "Fazer um Pedido", pode haver um ator "Cliente" que se comunica com o caso de uso por uma associação.

> [!atenção] Nome do ator
> O nome de um ator deve sempre informar seu papel, e não quem é representado.

![[Pasted image 20260102101437.png]]

### Como identificar atores

Podemos identificar os atores que farão parte de um caso de uso fazendo perguntas como:

- Que organizações, pessoas ou entidades vão usar o sistema ou são importantes para a realização de funções?
- Quais sistemas se comunicam com o sistema desenvolvido?
- Quem pode se interessar por algum requisito funcional do sistema?
- Quem deve receber informações sobre ocorrências do sistema?

Atores semelhantes devem ser organizados em uma hierarquia de **generalização / especialização**.

## Como identificar os Casos de Uso

Conhecidos os atores, o passo seguinte é descobrir o que eles precisam do sistema. Para isso, podemos fazer perguntas como:

- Quais as funcionalidades pretendidas para o sistema?
- Quais informações o sistema precisa retornar?
- O sistema precisa realizar ações que se repetem no tempo?

Além das perguntas, convém:

- elencar as necessidades e os objetivos de cada ator em relação ao sistema;
- considerando os requisitos funcionais, determinar um ou mais casos de uso que os implementem.

## Relacionamentos

Os relacionamentos mostram como atores e casos de uso se ligam. O tipo disponível depende de quais elementos estão sendo conectados:

| Entre | Relacionamentos possíveis |
|---|---|
| Casos de uso e atores | Associação |
| Casos de uso | Generalização |
| Casos de uso | Extensão / Estendido (extends) |
| Casos de uso | Inclusão (includes) |
| Atores | Generalização |

![[Pasted image 20260102103835.png]]

## Fluxo de Eventos

O fluxo de eventos é a forma de especificar o comportamento de um caso de uso.

> [!definicao] Fluxo de Eventos
> O **Fluxo de Eventos** especifica o comportamento de um caso de uso. Nele incluímos:
> - quando e como o caso de uso se inicia e termina;
> - quando ele interage com os atores;
> - os objetos transferidos;
> - o fluxo básico e os fluxos alternativos do comportamento.

### Formas de especificar

Os fluxos de eventos podem ser especificados de várias maneiras, como:

- Texto informal (usado no exemplo a seguir)
- Tabela com pré e pós-condições
- Máquinas de estados
- Diagramas de atividades
- Pseudocódigo

### Tipos de fluxo

| Fluxo | O que descreve |
|---|---|
| **Fluxo Principal** | O fluxo básico do comportamento |
| **Fluxo Alternativo** | Os caminhos alternativos do comportamento |
| **Fluxo de Exceção** | Possíveis restrições do sistema |

## Exemplo de Fluxo de Eventos: Validar Usuário

O caso de uso "Validar Usuário" mostra, em texto informal, como esses fluxos se combinam.

### Fluxo Principal

1. O sistema solicita ao cliente seu número de identificação (ID) e uma senha de acesso.
2. O cliente digita seu ID e senha em um teclado numérico.
3. O cliente confirma as entradas, pressionando Enter.
4. O sistema verifica o ID e a senha fornecidos.
5. Se o ID for válido e a senha corresponder, o sistema reconhece o usuário e permite sua entrada, finalizando o caso de uso.

### Fluxo Alternativo: credenciais inválidas

1. O cliente fornece um ID ou senha inválidos.
2. Neste caso, o sistema reinicia o caso de uso.
3. Se o cliente fornecer credenciais erradas três vezes em sequência, o sistema cancela a transação e bloqueia o acesso do usuário por uma hora.
4. O sistema registra a tentativa de acesso em log.

O diagrama reúne o fluxo principal e este fluxo alternativo:

```mermaid
flowchart LR
    A["Sistema solicita ID e senha"] --> B["Cliente digita e pressiona Enter"]
    B --> C{"ID e senha válidos?"}
    C -->|"Sim"| D["Entrada permitida"]
    C -->|"Não"| E{"Três erros em sequência?"}
    E -->|"Não"| A
    E -->|"Sim"| F["Transação cancelada e acesso bloqueado por uma hora"]
```

### Fluxo Alternativo: cancelamento pelo cliente

1. O cliente cancela a transação a qualquer momento, pressionando um botão Cancelar, exibido na tela.
2. Não são realizadas alterações na conta do cliente.
3. O caso de uso é finalizado.

### Fluxo de Exceção

Também existe o Fluxo de Exceção, empregado para descrever possíveis restrições do sistema.

> [!exemplo] Restrição do sistema
> Não aceitar cartão com validade vencida.
