O **Diagrama de Implantação** é o diagrama da UML que modela a arquitetura física de um sistema. Ele serve para mostrar duas coisas ao mesmo tempo:

- a configuração dos **nós de processamento** em tempo de execução (o hardware);
- os **artefatos de software** que "vivem" nesses nós.

> [!definicao] Diagrama de Implantação
> Modela a arquitetura física de um sistema: a configuração de nós de processamento em tempo de execução (hardware) e os artefatos de software que "vivem" neles.

## A pergunta que ele responde

Cada diagrama olha para o sistema de um ângulo. Os de classes e de sequência focam na lógica do software; o de implantação foca no lugar onde esse software é executado.

| Diagrama | Foco |
| --- | --- |
| Classes ou sequência | A lógica de software |
| Implantação | Onde o código roda e como as máquinas se comunicam |

Em outras palavras, ele responde à pergunta: "**Onde este código vai rodar e como essas máquinas se comunicam?**"

## Elementos-chave do diagrama

Três elementos formam a base estrutural do diagrama: o **nó**, o **artefato** e o **caminho de comunicação**. O nó é o lugar, o artefato é o que se coloca nele, e o caminho é o que liga um nó a outro.

### Nó (Node)

> [!definicao] Nó (Node)
> Representa um recurso de hardware ou ambiente de execução. Utiliza o estereótipo `<<node>>`.

> [!exemplo] Exemplos de nó
> Servidores físicos, máquinas virtuais, smartphones e roteadores.

### Artefato (Artifact)

> [!definicao] Artefato (Artifact)
> É o produto físico gerado pelo processo de desenvolvimento de software, que é implantado em um nó.

> [!exemplo] Exemplos de artefato
> Arquivos, executáveis, bibliotecas dinâmicas ou scripts.

### Caminho de Comunicação (Communication Path)

> [!definicao] Caminho de Comunicação (Communication Path)
> Representa a conexão física ou lógica entre os nós.

> [!exemplo] Exemplos de protocolo
> TCP/IP, HTTPS, Bluetooth e JDBC.

> [!atenção] Especifique o protocolo
> Em um projeto real, é vital especificar o protocolo utilizado, para avaliar a **segurança** e a **latência** da comunicação.

## Representação de cenário: Gestão Hospitalar

Este cenário reúne os três elementos em um sistema de gestão hospitalar, organizado em três partes:

| Parte | Nó | Artefato |
| --- | --- | --- |
| Rede Local do Hospital | Estação de Trabalho 1 até Estação de Trabalho N | Não indicado no diagrama |
| Camada de Aplicação | Servidor de Aplicação (Apache/Tomcat) | `SistemaGestao.war` |
| Camada de Dados | Servidor de Banco de Dados | PostgreSQL |

A comunicação segue em sequência: as estações de trabalho acessam o servidor de aplicação por **TCP/IP (HTTPS)**, e o servidor de aplicação acessa o banco de dados por **TCP/IP (JDBC)**.

```mermaid
flowchart TD
    %% Definição das Estações de Trabalho dos Usuários
    subgraph Rede_Hospitalar [Rede Local do Hospital]
        PC1[<< node >>\nEstação de Trabalho 1]
        PC2[<< node >>\nEstação de Trabalho N]
    end

    %% Definição do Servidor de Aplicação
    subgraph Servidores_App [Camada de Aplicação]
        AS[<< node >>\nServidor de Aplicação\nApache/Tomcat]
        
        %% Artefato de Software dentro do Nó
        AS_Art[[<< artifact >>\nSistemaGestao.war]]
        AS --- AS_Art
    end

    %% Definição do Servidor de Banco de Dados
    subgraph Servidores_BD [Camada de Dados]
        DB[(<< node >>\nServidor de Banco de Dados)]
        
        %% Artefato de Software dentro do Nó
        DB_Art[[<< artifact >>\nPostgreSQL]]
        DB --- DB_Art
    end

    %% Conexões Físicas / Protocolos de Comunicação
    PC1 -- "TCP/IP (HTTPS)" --> AS
    PC2 -- "TCP/IP (HTTPS)" --> AS
    AS -- "TCP/IP (JDBC)" --> DB

    classDef nodeStyle fill:#f9f9f9,stroke:#333,stroke-width:2px;
    classDef artifactStyle fill:#e1f5fe,stroke:#0288d1,stroke-width:1px;
    
    class PC1,PC2,AS,DB nodeStyle;
    class AS_Art,DB_Art artifactStyle;
```

## Aplicação em projetos web full-stack modernos

A mesma divisão em estações, aplicação e dados aparece nos projetos web atuais. O que muda é o conteúdo de cada nó:

| Nó | O que roda nele | Exemplo |
| --- | --- | --- |
| Estação de trabalho | Frequentemente, apenas o navegador; o artefato seria o bundle do front | React |
| Servidor de aplicação | A API hospedada | FastAPI |
| Servidor de banco | O gerenciamento dos dados | PostgreSQL |

> [!atenção] Ponto de Atenção Arquitetural
> Ao desenhar a arquitetura desses projetos, lembre que as "estações de trabalho" frequentemente rodam apenas o navegador. Nesse caso, o artefato seria o bundle do front, e não um programa instalado na máquina.
