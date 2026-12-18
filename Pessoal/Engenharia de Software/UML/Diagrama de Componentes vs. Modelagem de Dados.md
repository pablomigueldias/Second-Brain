## O propósito do Diagrama de Componentes

O **Diagrama de Componentes** mostra como um sistema se divide em módulos de software e como esses módulos conversam entre si.

> [!definicao] Diagrama de Componentes
> Diagrama **estrutural** da UML focado em mostrar como o sistema é subdividido em **módulos de software substituíveis e reutilizáveis** e como eles se comunicam através de **interfaces**.

Ele encapsula a complexidade interna: em vez de olhar para dados brutos, olha para blocos de código ou serviços.

### O que ele representa

Um componente pode ser:

- uma biblioteca (DDL, JARs);
- uma API;
- um microsserviço;
- um pacote de software;
- um módulo funcional independente.

### Conceito-chave: as interfaces

Se os componentes escondem o que têm por dentro, é pelas interfaces que eles se comunicam. Elas são de dois tipos:

| Tipo de interface | O que expressa |
| --- | --- |
| **Interface Fornecida** | O que o componente oferece |
| **Interface Requerida** | O que o componente precisa de terceiros para funcionar |

> [!exemplo] Backend e frontend como componentes
> Imagine um sistema em que uma API backend em FastAPI atua como um componente independente. Ela **fornece** serviços de dados para um componente frontend construído em React, e os dois se comunicam via REST.

### O exemplo em diagrama

O diagrama abaixo mostra três componentes ligados por duas interfaces. Para fazer a leitura:

- **retângulos** são componentes;
- **círculos** são interfaces;
- **linha contínua** liga o provedor à interface que ele fornece;
- **linha pontilhada** parte do consumidor e aponta para a interface que ele requer.

```mermaid
flowchart LR
    %% Definição dos Componentes (Retângulos)
    UI["[Componente] Frontend UI (React)"]
    API["[Componente] Gestor de Orçamento (FastAPI)"]
    DB["[Componente] Motor de Banco de Dados"]

    %% Definição de Interfaces (Círculos)
    RestAPI(("API REST (JSON)"))
    SQLConn(("Conexão JDBC/SQL"))

    %% Relacionamentos: O provedor se liga à interface (linha contínua) 
    %% e o consumidor aponta para a interface (linha pontilhada)
    API -- Fornece --- RestAPI
    UI -. Requer .-> RestAPI

    DB -- Fornece --- SQLConn
    API -. Requer .-> SQLConn

    %% Estilização visual para diferenciar componentes de interfaces
    classDef compStyle fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef intStyle fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    
    class UI,API,DB compStyle;
    class RestAPI,SQLConn intStyle;
```

Cada interface une quem fornece a quem requer:

| Interface | Quem fornece | Quem requer |
| --- | --- | --- |
| API REST (JSON) | Gestor de Orçamento (FastAPI) | Frontend UI (React) |
| Conexão JDBC/SQL | Motor de Banco de Dados | Gestor de Orçamento (FastAPI) |

Repare que o Gestor de Orçamento cumpre os dois papéis: fornece a API REST ao frontend e requer a conexão SQL do banco.

## Como os dados persistentes são realmente representados

A **modelagem de dados** documenta os dados persistentes: as tabelas do banco de dados (como no PostgreSQL) e seus relacionamentos (chave primária e chave estrangeira).

> [!atenção] Não é papel do Diagrama de Componentes
> O Diagrama de Componentes olha para blocos de código ou serviços, não para dados brutos. Se o objetivo do projeto é documentar tabelas e relacionamentos, a abordagem correta é uma das duas a seguir.

| Abordagem | O que se utiliza |
| --- | --- |
| **Padrão do mercado** (fora da UML) | Modelagem de Dados Tradicional, especificamente o **Diagrama Entidade-Relacionamento (DER)** |
| **Dentro da UML** | **Diagrama de Classes**, adaptado para o modelo físico do banco |

### O Diagrama de Classes adaptado

Para representar um modelo físico de banco de dados, o Diagrama de Classes é adaptado com **perfis e estereótipos específicos**, que marcam o papel de cada elemento.

> [!exemplo] Estereótipos em uma classe
> - A classe é marcada com `<<table>>`.
> - Seus atributos são marcados com `<<column>>`, `<<PL>>` e `<<FK>>`.

### Qual diagrama escolher

A escolha depende do que se quer documentar:

```mermaid
flowchart LR
    A["O que documentar?"]
    B["Módulos e interfaces"]
    C["Dados persistentes"]
    D["Diagrama de Componentes"]
    E["DER (fora da UML)"]
    F["Diagrama de Classes (dentro da UML)"]

    A --> B
    A --> C
    B --> D
    C --> E
    C --> F
```
