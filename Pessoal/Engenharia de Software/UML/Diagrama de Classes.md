Link do conteúdo: [Classes](https://www.youtube.com/watch?v=JQSsqMCVi1k&list=PLucm8g_ezqNqCRGHGHoacCo6N1bfN7hXZ&index=2)

## Diagramas de Classes UML

> [!definicao] Diagrama de classes
> Um **diagrama de classes** descreve a estrutura estática das classes no sistema, permitindo representar os atributos, as operações (métodos) e os relacionamentos entre elas.

Por apresentar uma visão estática da organização das classes, ele define a sua estrutura lógica. Basicamente, descreve **o que deve estar presente** no sistema modelado.

É um dos diagramas mais populares da UML e serve como base para a construção de outros diagramas UML.

## Classes, Atributos e Métodos

A classe é o elemento central do diagrama: é ela que traz para o sistema um item do mundo real.

> [!definicao] Classe
> Uma **classe** é a representação de um item do mundo real, físico ou abstrato, na forma de um tipo de dados personalizado.

Toda classe possui estruturas internas, chamadas de atributos e de métodos:

| Estrutura | Para que serve |
| --- | --- |
| **Atributos** | Armazenar os dados dos objetos de uma classe |
| **Métodos** | Definir as operações, ou funções, que a instância de classe pode executar |

> [!definicao] Objeto
> Um **objeto** é uma instância de classe.

### Exemplo: da classe ao objeto

A classe diz quais dados e operações existem; o objeto preenche esses dados com valores próprios.

> [!exemplo] Classe Pessoa
> - **Classe:** Pessoa
> - **Atributos:** Altura, Nome, Idade, Peso
> - **Métodos:** Andar, Comer, Falar, Estudar, Dormir, Trabalhar

> [!exemplo] Objeto da classe Pessoa (instância)
> Cada atributo recebe um valor:
>
> | Atributo | Valor |
> | --- | --- |
> | Nome | Pablo |
> | Altura | 1,82 |
> | Idade | 28 |
> | Peso | 86 kg |

## Representação de uma Classe

Para desenhar uma classe, usamos um diagrama dividido em três compartimentos, cada um com um tipo de informação:

| Compartimento | O que contém | Formato |
| --- | --- | --- |
| **Nome** | O nome e o estereótipo da classe (informação sobre a classe) | — |
| **Atributos** | Lista de atributos da classe | `nome:tipo` ou `nome:tipo=valor` |
| **Operações** | Lista de métodos da classe | `método(parâmetro):tipo_retorno` |

### Visibilidade dos membros (atributos e métodos)

A **visibilidade** dos atributos e das operações é representada no diagrama pelos modificadores de acesso a seguir:

| Símbolo | Visibilidade |
| :---: | --- |
| `+` | Público |
| `#` | Protegido |
| `-` | Privado |
| `~` | Pacote |
| `/` | Derivado |

### Exemplo: a classe Pessoa no diagrama

> [!exemplo] Representando a classe Pessoa
> A classe contém os atributos `nome`, `sobrenome` e `dataNasc`, além do método `calculaIdade`:
>
> ![[Pasted image 20260101210047.png]]

## Relacionamento entre Classes

Além de representar cada classe isoladamente, o diagrama mostra como elas se conectam.

> [!definicao] Relacionamento
> Um **relacionamento** é uma conexão entre itens.

Existem vários tipos de relacionamento possíveis entre classes:

- Dependência
- Associação
- Agregação
- Composição
- Generalização

Cada um desses relacionamentos possui uma representação gráfica específica.
