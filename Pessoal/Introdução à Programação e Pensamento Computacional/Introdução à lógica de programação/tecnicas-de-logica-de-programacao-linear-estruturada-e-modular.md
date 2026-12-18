---
titulo: "Técnicas de Lógica de Programação: Linear, Estruturada e Modular"
tags: [pensamento-computacional, fundamentos, conceitos, raciocinio-logico, estudo]
data: 2026-08-19
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 8
conceitos: [Técnica linear, Técnica estruturada, Técnica modular, Decomposição de problemas, Manutenção de software, Fluxo de processamento de dados]
---

# Técnicas de Lógica de Programação: Linear, Estruturada e Modular

> [!resumo] Do que se trata
> A aula apresenta os diferentes modelos de raciocínio e estruturação lógica aplicados à resolução de problemas na programação de computadores. São exploradas a técnica linear, caracterizada por operações sequenciais em uma única dimensão, e a técnica estruturada, que adiciona hierarquia e desvios condicionais para facilitar a escrita e manutenção do código. Por fim, detalha-se a técnica modular, demonstrando como a decomposição em módulos independentes com entradas, transformações e saídas simplifica algoritmos e isola alterações.

## Para lembrar

- **A técnica linear caracteriza-se pela execução sequenciada de operações em uma única dimensão e com recursos limitados, onde as ações possuem dependência direta entre si.**
- **A técnica estruturada introduz hierarquias e condições com múltiplas opções de fluxo, atuando como facilitadora na validação e manutenção de sistemas.**
- **A técnica modular divide o problema em partes independentes controladas por regras próprias, seguindo o fluxo padrão de dados de entrada, processo de transformação e dados de saída.**
- **A modularização permite decompor problemas complexos em partes menores e realizar verificações e alterações isoladas em módulos específicos, evitando inconsistências no restante do código.**

## O que esta nota responde

- Qual é a diferença fundamental entre uma abordagem linear e uma estruturada na programação?
- Quais são as principais vantagens de utilizar a técnica modular no desenvolvimento de algoritmos?
- Como funciona a estrutura padrão de processamento de dados dentro de um módulo independente?

## Conceitos

**Técnica linear** · **Técnica estruturada** · **Técnica modular** · **Decomposição de problemas** · **Manutenção de software** · **Fluxo de processamento de dados**

## Conteúdo

As **técnicas de lógica de programação** são formas de organizar instruções para chegar a um objetivo. Antes de conhecê-las, vale ver como essa lógica já aparece em uma situação próxima da nossa realidade.

### A lógica em um projeto: a construção de um prédio

Suponha que estamos analisando um projeto de planejamento de construção de um prédio. Nesse cenário, temos:

1. **O arquiteto**, que vai terminar a planta baixa. Ele abstrai qual é o tipo de construção: um prédio, uma casa etc.
2. **A planta baixa**, associada a esse projeto de planejamento.
3. **O projeto da construção** (da edificação), realizado em seguida pelo engenheiro.
4. **O planejamento da área responsável**, que posteriormente determinará a viabilidade do projeto.

Cada profissional tem um objetivo próprio, que parte do que o anterior entregou:

| Quem | Objetivo | A partir de |
|---|---|---|
| Arquiteto | Preparar a planta baixa | Abstração do tipo de construção |
| Engenheiro | Preparar o projeto | Planta baixa fornecida |
| Planejamento | Definir as estratégias | Projeto fornecido pelo engenheiro |

```mermaid
flowchart LR
    A["Arquiteto"] --> B["Planta baixa"]
    B --> C["Engenheiro"]
    C --> D["Projeto"]
    D --> E["Planejamento"]
    E --> F["Estratégias e viabilidade"]
```

Todos esses profissionais **seguem uma lógica e determinam instruções** a fim de conseguir o objetivo. Na programação acontece o mesmo, e é aí que entram as técnicas.

Nós temos duas técnicas. A primeira delas é a técnica linear.

### Técnica Linear

A técnica linear serve para resolver problemas executando uma série de operações em sequência, uma após a outra.

> [!definicao] Técnica linear
> **Técnica linear** é a execução sequenciada de uma série de operações, a ordenação de elementos, em uma única propriedade. Ocorre quando temos recursos limitados e uma única dimensão.

Ela pode ser entendida como um modelo de desenvolvimento e resolução de problemas, com estas características:

- vem do modelo tradicional;
- não tem vínculo e possui uma estrutura hierárquica;
- é bastante utilizada na programação de computadores;
- é muito associada à matemática, pela sua característica linear.

> [!exemplo] O vetor da busca binária
> Lembre do vetor da busca binária. Ele reúne o que caracteriza a técnica linear:
> - uma única dimensão;
> - recursos limitados;
> - execução sequenciada.

A mesma ideia aparece no dia a dia.

> [!exemplo] O cafezinho da manhã
> Todo mundo, ou pelo menos a grande maioria, acorda e toma seu cafezinho, ainda mais quando está cansado. A sequência é esta:
> 1. Levanto.
> 2. Desço as escadas, ou simplesmente ando pelo corredor.
> 3. Chego na cozinha.
> 4. Preparo o café na cafeteira.
> 5. Sento, leio o jornal e tomo o café.

```mermaid
flowchart LR
    A["Levantar"] --> B["Descer as escadas ou andar pelo corredor"]
    B --> C["Chegar na cozinha"]
    C --> D["Preparar o café"]
    D --> E["Sentar, ler o jornal e tomar o café"]
```

O exemplo é linear porque tem uma execução sequenciada e uma única dimensão: as ações são executadas de maneira ordenada e possuem **dependência entre si**.

### Técnica Estruturada

A técnica estruturada serve para organizar programas em que o caminho não é único, porque pode haver condições e escolhas.

> [!definicao] Técnica estruturada
> **Técnica estruturada** é a organização, disposição e ordem dos elementos essenciais que compõem o corpo concreto ou abstrato.

Na prática, dado o processamento de dados, o objetivo dessa técnica é a escrita de programas, **entendendo, validando e mantendo** o sistema. Na manutenção, por exemplo, ela é caracterizada como facilitador.

O que a distingue é a possibilidade de ter alguma condição. A estruturação define uma hierarquia na qual pode existir mais de uma opção; por isso, ela não é linear.

> [!exemplo] Café ou suco?
> Eu acordo, faço meu café **ou** faço o suco, para quem não toma café, e depois disso tomo café da manhã.

```mermaid
flowchart LR
    A["Acordar"] --> B{"Toma café?"}
    B -->|"Sim"| C["Fazer o café"]
    B -->|"Não"| D["Fazer o suco"]
    C --> E["Tomar café da manhã"]
    D --> E
```

Na técnica linear, esse tipo de escolha não existiria:

| Aspecto | Técnica linear | Técnica estruturada |
|---|---|---|
| Caminho | Único e sequenciado | Pode ter mais de uma opção |
| Condição | Não há escolha | Pode haver alguma condição |
| No exemplo | Ou seria suco, ou seria café | Café ou suco, conforme a pessoa |

> [!atenção] Mais complexidade, mais vantagens
> A técnica estruturada adiciona um pouco mais de complexidade, mas isso acarreta uma série de vantagens.

### Técnica Modular

A técnica modular serve para dividir a solução em partes independentes, cada uma com suas próprias regras.

> [!definicao] Técnica modular
> Na **técnica modular**, definimos partes independentes que são controladas por um conjunto de regras. Cada parte é um **`módulo`**, e cada `módulo` tem o seu conjunto de regras específico.

O modelo padrão de uma técnica modular tem três elementos:

1. os dados de entrada;
2. o processo de transformação;
3. os dados de saída.

```mermaid
flowchart LR
    A["Dados de entrada"] --> B["Processo de transformação"]
    B --> C["Dados de saída"]
```

#### Vantagens da modularidade

O ganho central é a **simplificação do algoritmo e da resolução do problema**. Ela aparece de três formas:

- **Decomposição:** o problema pode ser dividido em problemas menores.
- **Verificação por `módulo`:** não é preciso verificar todo o código.
- **Alterações concentradas:** a mudança fica dentro do `módulo` específico que se quer modificar.

> [!atenção] O risco que a modularidade evita
> Mexer em uma parte do código pode alterar outra e acarretar erros de inconsistência. Com módulos, as alterações ficam concentradas naquele que se quer modificar.

#### Exemplo prático: o café da manhã

Seguindo com o exemplo do café da manhã, podemos identificar vários módulos, cada um com suas regras e ações.

> [!exemplo] Módulo Preparar para Acordar
> Este módulo tem suas regras definidas. Para acordar, eu preciso:
> 1. tirar o descansa-olho;
> 2. levantar da minha cama;
> 3. sentar na minha cama;
> 4. levantar e ir em direção à escada, ao corredor.

> [!exemplo] Módulo Preparar Bebida
> Reúne as regras associadas a cada tipo de bebida. Ele pode receber por `argumento` ou por `parâmetro` se a bebida é quente ou fria, e executa as ações e as regras a partir de determinado `argumento`.

> [!exemplo] Módulo Tomar Café da Manhã
> É o último `módulo`, com as regras e as ações relacionadas ao processo de tomar café da manhã.

```mermaid
flowchart LR
    A["Preparar para Acordar"] --> B["Preparar Bebida"]
    B --> C["Tomar Café da Manhã"]
    P["Argumento: quente ou fria"] --> B
```

### Conclusão das técnicas

Essas são as técnicas existentes: linear, estruturada e modular.

| Técnica | Ideia central | No café da manhã |
|---|---|---|
| **Linear** | Execução sequenciada, em uma única dimensão | Levantar, ir à cozinha, preparar e tomar o café |
| **Estruturada** | Hierarquia com mais de uma opção | Escolher entre café e suco |
| **Modular** | Partes independentes, cada uma com suas regras | Módulos para acordar, preparar a bebida e tomar café da manhã |

Elas serão utilizadas de maneira muito intuitiva quando chegarmos ao fundamento de algoritmo.

## Relacionado

- [[conceitos-fundamentais-de-logica-e-logica-de-programacao]]
- [[visao-geral-da-carreira-em-ti-da-rede-a-ciencia-de-dados-e-programacao]]
- [[raciocinio-logico-inducao-deducao-e-abducao]]
- [[fundamentos-de-algoritmos-conceito-estruturacao-e-formas-de-representacao]]

---

## Revisão da transcrição

<details><summary>1 frase(s) descartadas como ruído de vídeo (inscrição, saudação, despedida)</summary>

- Então, até a próxima etapa.

</details>
