Link do Conteúdo: [UML](https://www.youtube.com/watch?v=C3xYBT3o_5k&list=PLucm8g_ezqNqCRGHGHoacCo6N1bfN7hXZ)

## O que é UML?

A UML é uma linguagem unificada que serve para modelar e documentar aplicações de software. Quem a utiliza são os profissionais de TI.

> [!definicao] UML
> **UML** (*Unified Modeling Language*, ou Linguagem de Modelagem Unificada) é uma linguagem de modelagem de propósito geral, para desenvolvimento em engenharia de software, que permite visualizar de forma padronizada o projeto (*design*) de um sistema.

Em termos de design, a UML oferece um meio de visualizar a **arquitetura de um sistema** por meio de diagramas. Entre outras coisas, eles mostram:

- as atividades;
- os componentes individuais do sistema;
- a interação entre esses componentes;
- as interfaces;
- a interação com o mundo externo.

> [!atenção] O que a UML não é
> A UML **não é um método de desenvolvimento** em si. Ela também é independente de plataforma e de linguagem.

## Termos-chave

Três termos aparecem o tempo todo quando se fala de UML: a empresa onde ela nasceu, a organização que a padronizou e o elemento com que ela trabalha.

> [!definicao] Rational Software
> Empresa que fornecia ferramentas para a prática de engenharia de software. Foi vendida para a IBM em 2003.

> [!definicao] OMG (Object Management Group)
> Consórcio internacional de padrões da indústria de computadores, sem fins lucrativos, com representantes do governo, da indústria e da academia.
>
> Fornece **especificações** para padrões, mas não implementações.
>
> Suas áreas de atuação incluem sistemas financeiros, de saúde, armazenamento de dados, blockchain, IoT, cibersegurança e astronomia.

> [!definicao] Diagrama
> Representação gráfica, geralmente parcial, de um sistema.

## Histórico

A história da UML é a passagem de um cenário com técnicas de modelagem variadas e sem padronização para uma linguagem padrão única.

### Quem criou e quem padronizou

A UML foi desenvolvida por **Grady Booch**, **Ivar Jacobson** e **James Rumbaugh**, quando trabalhavam na Rational Software, entre 1994 e 1995.

O Object Management Group (OMG) adotou a UML como linguagem padrão em 1997. Em 2005, ela foi publicada como padrão aprovado.

### Linha do tempo

| Período | O que aconteceu |
| --- | --- |
| Décadas de 70 e 80 | Análise e Projeto Estruturados de Sistemas; domínio das linguagens procedurais |
| Final dos anos 80 | Análise de Projetos de Sistemas Orientados a Objetos; técnicas de modelagem variadas; sem padronização |
| 1994 a 1995 | Booch, Jacobson e Rumbaugh desenvolvem a UML na Rational Software |
| 1997 | OMG padroniza o UML 1.0 e adota a UML como linguagem padrão |
| Novembro de 1997 | É lançado o UML 1.1 pela Rational |
| 2005 | A UML é publicada como padrão aprovado |

```mermaid
flowchart LR
    A["Décadas de 70 e 80: análise estruturada"] --> B["Final dos anos 80: orientação a objetos, sem padronização"]
    B --> C["1994 a 1995: desenvolvimento da UML"]
    C --> D["1997: UML 1.0 e UML 1.1"]
    D --> E["2005: padrão aprovado"]
```

## O que um diagrama representa?

Um diagrama mostra o modelo de um sistema a partir de um ponto de vista. Na UML, existem duas visões distintas: uma olha para a estrutura do sistema, a outra para o seu comportamento.

| Visão | Também chamada de | O que mostra | Por meio de |
| --- | --- | --- | --- |
| **Estática** | Estrutural | A estrutura estática do sistema | Objetos, operações, relações e atributos |
| **Dinâmica** | Comportamental | O comportamento dinâmico do sistema | Colaboração entre os objetos e mudanças de seus estados internos |

## Diagramas UML

Os diagramas da UML se dividem em dois grupos, que correspondem às duas visões acima: os **estruturais**, ligados à visão estática, e os **comportamentais**, ligados à visão dinâmica.

| Estruturais | Comportamentais |
| --- | --- |
| Classes | Caso de uso |
| Objetos | Sequência |
| Pacotes | Comunicação |
| Componentes | Máquina de Estados |
| Implantação | Atividade |
| Estrutura Composta | Visão Geral de Interação |
| Perfil | Temporização |
