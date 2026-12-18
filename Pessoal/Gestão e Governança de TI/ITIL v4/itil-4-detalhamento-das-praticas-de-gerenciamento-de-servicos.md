---
titulo: "ITIL 4 — Detalhamento das Práticas de Gerenciamento de Serviços"
tags: [conceitos, estudo, governanca, gestao-de-projetos, sistema, organizacao, atendimento]
data: 2026-09-10
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 20
conceitos: [Análise de Negócio, Gerenciamento de Catálogo de Serviço, Portfólio de Serviços, Pipeline de Serviços, Gerenciamento de Disponibilidade, Gerenciamento de Desempenho e Capacidade, Gerenciamento de Incidentes, Habilitação de Mudanças]
---

# ITIL 4 — Detalhamento das Práticas de Gerenciamento de Serviços

> [!resumo] Do que se trata
> Esta aula detalha as práticas de gerenciamento de serviços da ITIL v4, explicando seus objetivos e como se encaixam nos níveis estratégico, tático e operacional. São abordadas práticas como Análise de Negócio, Gerenciamento de Catálogo de Serviço, Gerenciamento de Nível de Serviço, e a distinção entre Gerenciamento de Disponibilidade e Capacidade. A nota também explora o Gerenciamento de Incidentes e Requisições de Serviço, Habilitação de Mudanças e seus tipos, além de Gerenciamento de Configuração e Ativos de TI.

## Para lembrar

- **Análise de Negócio define as necessidades de um negócio e recomenda soluções para criar valor para as partes interessadas.**
- **Gerenciamento de Catálogo de Serviço propicia uma única fonte de informação consistente sobre todos os serviços e ofertas, disponível para o público-alvo pertinente.**
- **Gerenciamento de Disponibilidade foca em garantir os níveis de disponibilidade acordados, enquanto Gerenciamento de Desempenho e Capacidade visa garantir os níveis de desempenho e atender à demanda futura de forma eficaz em custo.**
- **Uma requisição de serviço não é obrigatoriamente um incidente; um incidente é uma interrupção ou redução da qualidade do serviço, enquanto uma requisição pode ser um pedido de informação.**
- **Habilitação de Mudanças garante que o serviço possa ser modificado, e os tipos de mudança são Padrão (pré-aprovada), Normal (fluxo de aprovação) e Emergencial (correção rápida de erro com impacto).**

## O que esta nota responde

- Quais são as principais práticas de gerenciamento de serviços detalhadas na ITIL v4?
- Qual a distinção entre Gerenciamento de Disponibilidade e Gerenciamento de Desempenho e Capacidade?
- Quais são os tipos de mudança abordados na prática de Habilitação de Mudanças?

## Conceitos

**Análise de Negócio** · **Gerenciamento de Catálogo de Serviço** · **Portfólio de Serviços** · **Pipeline de Serviços** · **Gerenciamento de Disponibilidade** · **Gerenciamento de Desempenho e Capacidade** · **Gerenciamento de Incidentes** · **Habilitação de Mudanças**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Práticas de gerenciamento de serviços ITIL 4 | ▪▪ |
| Catálogo, design e nível de serviço | ▪▪ |
| Disponibilidade, desempenho, capacidade e incidentes | ▪▪▪ |
| Continuidade, incidentes, problemas e mudanças | ▪▪▪ |
| Validação, configuração, ativos e técnico | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Análise de Negócio** | Tem como objetivo a prática analítica de um negócio ou de algum de seus elementos que define suas necessidades e recomenda soluções para atendê-las e/ou para resolver o problema de um negócio e criar valor para as partes interessadas. |
| **Gerenciamento de Catálogo de Serviço** | Além de propiciar uma única fonte de informação consistente sobre todos os serviços e as ofertas de serviços, garante que ele esteja disponível para o público-alvo pertinente. |
| **Design de Serviço** | Tem como objetivo projetar produtos e serviços que sejam adequados ao propósito e ao uso e possam ser fornecidos pela organização e seu ecossistema. |
| **Gerenciamento de Disponibilidade** | Tem como objetivo garantir que os serviços entreguem os níveis de disponibilidade acordados para atender às necessidades de clientes ou usuários. |
| **Requisição de Serviço** | Uma solicitação proveniente de um usuário ou de um representante de um usuário ou de um representante autorizado do usuário que inicia uma ação de serviços conforme acordado, como parte normal da entrega do serviço. |
| **Gerenciamento de Incidentes** | É o processo preocupado em retornar o funcionamento normal de um respectivo serviço o mais rápido possível. |
| **Gerenciamento de Problemas** | É o processo preocupado em descobrir a causa, o que está causando aquele teu incidente ou diversos outros incidentes. Tem como objetivo reduzir a probabilidade e o impacto de incidentes por meio da identificação de suas causas reais e potenciais e do gerenciamento de soluções de contorno e erros conhecidos. |
| **Gerenciamento de Liberação** | Tem como objetivo disponibilizar serviços e características novos e modificados para uso. |
| **Gerenciamento de Mudanças Organizacionais** | Está relacionado ao negócio. É quando há uma parada rolando na organização, que estão mudando. |
| **Gerenciamento de Habilitação de Mudanças** | Tem como objetivo garantir que os riscos sejam devidamente avaliados, autoriza o prosseguimento das mudanças e gerencia o calendário de mudanças para maximizar o número de mudanças bem sucedidas. |

## Pegadinhas

- Não confunda Gerenciamento de Disponibilidade com Gerenciamento de Desempenho e Capacidade.
- Não confunda Gerenciamento de Incidentes com Gerenciamento de Problemas.
- Uma requisição de serviço não é obrigatoriamente um incidente.
- Não confunda Gerenciamento de Mudanças Organizacionais com Habilitação de Mudanças.

## Teste-se

<details><summary>Qual o objetivo principal do Gerenciamento de Nível de Serviço?</summary>

Definir metas claras e baseadas no negócio para o desempenho dos serviços, permitindo que a entrega de um serviço seja avaliada, monitorada e gerenciada com relação a essas metas.

</details>

<details><summary>Qual a diferença entre Acordo de Nível de Serviço (SLA) e Acordo de Nível Operacional (OLA) quanto à emissão?</summary>

O SLA é emitido entre um provedor externo e um cliente externo. O OLA é emitido entre um provedor de serviço interno e um cliente interno.

</details>

<details><summary>Um administrador de rede não avaliou a capacidade necessária para um concurso público, causando a queda do servidor de inscrições. Isso é um problema de qual gerenciamento?</summary>

É um problema de Gerenciamento de Desempenho e Capacidade. O administrador não avaliou previamente a demanda atual e futura do serviço.

</details>

<details><summary>Qual a principal diferença entre Gerenciamento de Incidentes e Gerenciamento de Problemas?</summary>

O Gerenciamento de Incidentes foca em restaurar a operação normal do serviço o mais rápido possível. O Gerenciamento de Problemas busca identificar a causa raiz dos incidentes para reduzir sua probabilidade e impacto.

</details>

<details><summary>Quais são os três tipos de mudança abordados na Habilitação de Mudanças?</summary>

Os três tipos são: Mudança Padrão (baixo risco, pré-aprovada), Mudança Normal (segue fluxo de registro, avaliação e aprovação) e Mudança Emergencial (reparar erro com impacto negativo rapidamente).

</details>

<details><summary>Qual o objetivo do Gerenciamento de Ativos de TI?</summary>

O objetivo é o planejamento e gerenciamento do ciclo de vida completo de todos os ativos de serviços de tecnologia da informação.

</details>

## Conteúdo

### Visão geral das práticas de gerenciamento de serviços

As **práticas de gerenciamento de serviços** da `ITIL V4` são o conjunto estudado nesta aula do professor Gabriel Pacheco, voltada para concursos. Elas dão sequência às práticas gerais de gerenciamento, vistas anteriormente.

Para entender como as práticas se encaixam, pense na organização em três níveis, nesta ordem:

```mermaid
flowchart LR
    A["Nível estratégico (negocial)"] --> B["Nível tático (gerencial)"] --> C["Nível operacional"]
```

#### Lista para decorar

É preciso memorizar as práticas abaixo. Cada uma é detalhada em seguida.

1. Análise de negócio
2. Gerenciamento de catálogo de serviços
3. Design de serviço
4. Gerenciamento de nível de serviço
5. Gerenciamento de disponibilidade
6. Gerenciamento de capacidade
7. Gerenciamento de continuidade de serviços
8. Monitoramento e gerenciamento de eventos
9. Central de serviços
10. Gerenciamento de incidentes
11. Gerenciamento de requisição de serviço
12. Gerenciamento de problemas
13. Gerenciamento de liberação
14. Habilitação de mudança
15. Validação e teste de serviço
16. Gerenciamento de configuração de serviço
17. Gerenciamento de ativos de serviço

> [!atenção] O que as provas adoram explorar
> - Misturar **Gerenciamento de Disponibilidade** e **Gerenciamento de Capacidade**, principalmente na `ITIL V3`.
> - Misturar **Gerenciamento de Incidentes** e **Gerenciamento de Problemas**. Principalmente esses dois.
> - Cobrar **Habilitação de Mudança**, prática que já foi bem cobrada em provas.

### Análise de negócio

A análise de negócio serve para entender qual é o problema do negócio e recomendar como resolvê-lo.

> [!definicao] Análise de Negócio
> Prática analítica de um negócio, ou de algum de seus elementos, que define suas necessidades e recomenda soluções para atendê-las e/ou para resolver o problema de um negócio e criar valor para as partes interessadas.

Na prática, você aplica ferramentas de análise para entender o problema do negócio e, com a entrega do serviço, consegue agregar valor ao cliente.

### Gerenciamento de catálogo de serviço

Esta prática mantém um lugar único e confiável onde se consultam os serviços oferecidos.

> [!definicao] Gerenciamento de Catálogo de Serviço
> Propicia uma única fonte de informação consistente sobre todos os serviços e as ofertas de serviços, e garante que ela esteja disponível para o público-alvo pertinente.

#### Catálogo e portfólio

O gerenciamento de catálogo de serviços tem uma relação muito forte com o **Gerenciamento de Portfólio de Serviços**. O portfólio é o todo, e o catálogo é uma parte dele.

> [!exemplo] A analogia do funil de serviços
> Imagine um tonel que filtra os serviços. O tonel inteiro representa o **Portfólio de Serviços** da organização.
>
> Dentro dele há um funil. Os serviços em desenvolvimento, ainda na visão do portfólio, podem passar por esse funil.
>
> Quando passam, ficam disponíveis para que um cliente ou uma organização consiga utilizá-los.
>
> O que está no portfólio, acima do funil, é chamado de **Pipeline de Serviços**.

Alguns serviços podem ainda ser retirados do catálogo e colocados em "outro balde": são os que você não utiliza mais, mas cuja utilização pode retomar em algum momento. Eles também compõem o portfólio.

```mermaid
flowchart LR
    A["Pipeline de serviços"] -->|"passa pelo funil"| B["Catálogo de serviços"]
    B -->|"deixa de ser utilizado"| C["Serviços descontinuados"]
    C -.->|"pode ser retomado"| B
```

As três partes do portfólio ficam assim:

| Parte do portfólio | O que contém |
| :--- | :--- |
| **Pipeline de serviços** | Serviços em desenvolvimento, acima do funil |
| **Catálogo de serviços** | Especificação de todos os serviços efetivamente disponíveis para a utilização de uma organização do seu cliente |
| **Serviços descontinuados** ou **serviços aposentados** | Serviços que não são mais utilizados, mas que podem ser retomados |

#### Para que servem os serviços descontinuados

Eles funcionam como uma reserva. Se houver outro serviço centralizado e trabalhado com aquela mesma característica, você pode buscá-lo entre os descontinuados.

### Design de serviço

O design de serviço cuida de projetar o que será entregue. A palavra *design* deve ser interpretada como **projeto**.

> [!definicao] Design de Serviço
> Tem como objetivo projetar produtos e serviços que sejam adequados ao propósito e ao uso e que possam ser fornecidos pela organização e seu ecossistema.

### Gerenciamento de nível de serviço

Esta prática estabelece as metas pelas quais um serviço será avaliado.

> [!definicao] Gerenciamento de Nível de Serviço
> Tem como objetivo definir metas claras e baseadas no negócio para o desempenho dos serviços, permitindo que a entrega de um serviço seja devidamente avaliada, monitorada e gerenciada com relação a essas metas.

#### Acordos e contrato

Três termos acompanham esta prática: **acordo de nível de serviço**, **acordo de nível operacional** e **contrato**. Suas características fundamentais são:

| Característica | Acordo de Nível de Serviço (SLA) | Acordo de Nível Operacional | Contrato |
| :--- | :--- | :--- | :--- |
| **Emissão entre** | Provedor externo e cliente externo | Provedor de serviço interno e cliente interno | Trabalhado sempre com vias legais |
| **Composição** | Pode compor o contrato | Não se aplica | Pode incorporar o SLA |
| **Características legais** | Não tem características legais | Não se aplica | Possui características legais |

### Disponibilidade versus desempenho e capacidade

Estas duas práticas são estudadas juntas porque as provas gostam de misturá-las. Uma trata de o serviço **estar disponível**; a outra, de o serviço **dar conta da demanda**.

> [!definicao] Gerenciamento de Disponibilidade
> Tem como objetivo garantir que os serviços entreguem os níveis de disponibilidade acordados para atender às necessidades de clientes ou usuários.

> [!definicao] Gerenciamento de Desempenho e Capacidade
> Tem como objetivo garantir que os serviços alcancem os níveis de desempenho acordados e previstos, atendendo à demanda atual e futura de maneira eficaz em custo.

#### Comparação

| Gerenciamento | Objetivo principal | Exemplo prático |
| :--- | :--- | :--- |
| **Disponibilidade** | Garantir que o serviço entregue os níveis de disponibilidade acordados | O serviço de telefonia da organização deve estar disponível 99,9% do tempo necessário |
| **Desempenho e Capacidade** | Garantir que os serviços alcancem os níveis de desempenho acordados e previstos, atendendo à demanda atual e futura de maneira eficaz em custo | O serviço de conexão à internet deve suportar até mil conexões simultâneas, com comunicação de dados de 500 megabits por segundo |

> [!exemplo] O mesmo serviço visto pelos dois ângulos
> A conectividade à internet ilustra bem a diferença:
>
> - **Disponibilidade:** o serviço de conectividade precisa estar disponível.
> - **Desempenho e capacidade:** a conexão precisa suportar até mil conexões simultâneas a 500 megabits por segundo.
>
> Um avalia a disponibilidade; o outro avalia a capacidade.

> [!atenção] Nunca confunda os dois
> As provas gostam de misturar disponibilidade com desempenho e capacidade. Você não pode errar esse tipo de questão.

#### Desempenho e capacidade versus incidentes

Algumas questões usam como "cheque-mate" de conteúdo a relação entre desempenho e capacidade e incidentes. O caso a seguir mostra como raciocinar.

> [!exemplo] Inscrições de um concurso público
> **Situação:** um administrador de sistema operacional ou de rede trabalha nas inscrições de um concurso público específico, por exemplo, o da Receita Federal do Brasil. Ele não conversou adequadamente com a área de negócio para saber quantos usuários simultâneos haveria.
>
> **Consequência:** a conexão caiu, e o servidor onde as pessoas faziam suas inscrições parou de funcionar.
>
> **Pergunta:** o problema é de gerenciamento de incidentes ou de desempenho e capacidade?
>
> **Resposta:** é um problema de **desempenho e capacidade**.
>
> **Motivo:** o administrador não avaliou previamente com o cliente o quanto era preciso atender inicialmente. Mais do que isso, também não avaliou o futuro, com uma projeção do que seria necessário atender naquele serviço.

Essas variáveis, a demanda inicial e a projeção futura, são frequentemente abordadas em questões de prova.

### Gerenciamento de continuidade de serviço

Esta prática prepara o serviço para situações de desastre.

> [!definicao] Gerenciamento de Continuidade de Serviço
> Tem como objetivo garantir que os níveis de disponibilidade e de desempenho do serviço sejam suficientes em caso de desastre.

### Monitoração e gerenciamento de eventos

Esta prática observa os serviços e registra o que muda neles.

> [!definicao] Monitoração e Gerenciamento de Eventos
> Tem como objetivo a observação sistemática de serviços e componentes de serviço, e o registro e relato de determinadas mudanças de estado identificadas como **eventos**.

### Central de serviço

A central de serviço é a prática que recebe as demandas.

> [!definicao] Central de Serviço
> Tem como objetivo capturar a demanda de resolução de incidentes e de requisições de serviço.

Os dois tipos de demanda que ela captura, incidentes e requisições, são os próximos assuntos.

### Gerenciamento de incidentes

O gerenciamento de incidentes existe para fazer o serviço voltar a funcionar, e rápido.

> [!definicao] Gerenciamento de Incidentes
> Tem como objetivo minimizar o impacto negativo de incidentes, restaurando a operação normal do serviço o mais rápido possível.

> [!exemplo] A luz que apaga
> A luz apagou, acende. Apagou de novo, acende de novo. Não há preocupação com o motivo pelo qual a luz está se apagando: o que importa é retornar o serviço ao nível normal o mais rápido possível.

### Gerenciamento de requisição de serviço

Esta prática trata os pedidos dos usuários que fazem parte da rotina normal do serviço.

> [!definicao] Gerenciamento de Requisição de Serviço
> Tem como objetivo suportar a qualidade acordada de um serviço por meio do tratamento de todas as requisições de serviço pré-definidas e iniciadas pelos usuários, de maneira eficaz e fácil de usar.

> [!definicao] Requisição de Serviço
> Solicitação proveniente de um usuário, ou de um representante autorizado do usuário, que inicia uma ação de serviço conforme acordado, como parte normal da entrega do serviço.

#### Requisição não é sinônimo de incidente

> [!atenção] Afirmação falsa muito comum
> É muito comum a afirmação de que uma requisição de serviço obrigatoriamente sempre será um incidente. **Isso não é verdade.**

Um incidente pode gerar uma requisição de serviço? Sim, pode. Mas uma requisição também pode existir sem incidente algum.

> [!exemplo] Como mudar a senha
> Você não sabe mudar a sua senha, então liga para a central de atendimento e pede informações sobre como fazer isso. A área de suporte apoia você na modificação.
>
> **Isso é um incidente?** Pergunte-se: há alguma incapacidade de uso de algum serviço? Não há. Você apenas pediu uma informação.
>
> Portanto, é uma **requisição de serviço**.

### Gerenciamento de problemas

Enquanto o gerenciamento de incidentes restaura o serviço, o de problemas investiga por que ele falhou.

> [!definicao] Gerenciamento de Problemas
> Tem como objetivo reduzir a probabilidade e o impacto de incidentes por meio da identificação de suas causas reais e potenciais e do gerenciamento de soluções de contorno e erros conhecidos.

Ou seja, é o processo preocupado em descobrir a causa: o que está provocando aquele incidente ou diversos outros.

#### Incidentes versus problemas

É fundamental não confundir os dois conceitos:

| Conceito | Foco principal | Objetivo |
| :--- | :--- | :--- |
| **Gerenciamento de Incidentes** | Restabelecer o serviço | Retornar o funcionamento normal o mais rápido possível |
| **Gerenciamento de Problemas** | Encontrar a causa raiz | Reduzir a probabilidade e o impacto de incidentes, identificando causas reais e potenciais |

### Gerenciamento de liberação

Esta prática cuida de como um serviço já desenvolvido é colocado em produção.

> [!definicao] Gerenciamento de Liberação
> Tem como objetivo disponibilizar serviços e características novos e modificados para uso.

### Habilitação de mudanças

A habilitação de mudanças garante que os serviços sejam modificados com risco avaliado e de forma autorizada.

> [!definicao] Habilitação de Mudanças
> Tem como objetivo maximizar o número de mudanças bem-sucedidas. Para isso, garante que os riscos sejam devidamente avaliados, autoriza o prosseguimento das mudanças e gerencia o calendário de mudanças.

#### Não confunda com mudança organizacional

> [!definicao] Gerenciamento de Mudanças Organizacionais
> Está relacionado ao negócio: ocorre quando a própria organização está mudando. Exige habilidades específicas para garantir que a mudança aconteça e fique perfeita.

Três práticas de nomes ou efeitos próximos ficam, então, separadas assim:

| Prática | Do que trata |
| :--- | :--- |
| **Gerenciamento de Liberação** | Colocar um serviço em produção |
| **Gerenciamento de Mudanças Organizacionais** | Mudança negocial ou legislativa, relacionada ao negócio |
| **Habilitação de Mudanças** | Garantir que o serviço possa ser modificado, seja por uma necessidade negocial ou legislativa |

> [!atenção] Organizacional ou habilitação?
> Não confunda **Gerenciamento de Mudanças Organizacionais** com **Habilitação de Mudanças**. Na primeira, muda a organização; na segunda, modifica-se o serviço.

#### Os três tipos de mudança

As mudanças se classificam conforme o risco, o fluxo de aprovação e a urgência:

| Tipo | Características |
| :--- | :--- |
| **Mudança padrão** | Baixo risco, pré-aprovada, com procedimentos aceitos e documentados. Ser padrão significa que ela já está autorizada |
| **Mudança normal** | Segue o fluxo normal de registro, avaliação e aprovação para execução |
| **Mudança emergencial** | Pretende reparar um erro em um serviço de tecnologia da informação que está causando impacto negativo para o cliente e precisa ser corrigido rapidamente |

O fluxo da mudança normal é:

```mermaid
flowchart LR
    A["Registro"] --> B["Avaliação"] --> C["Aprovação"] --> D["Execução"]
```

### Validação e teste de serviço

Esta prática confirma que o serviço está cumprindo o que deve fazer.

> [!definicao] Validação e Teste de Serviço
> Tem como objetivo garantir que produtos e serviços novos ou modificados atendam aos requisitos definidos.

O conceito é bem intuitivo e direcionado, e o próprio nome já o explica: validar e testar o serviço.

### Gerenciamento de configuração de serviço

Esta prática permite saber quais configurações estão em uso, principalmente nos produtos e recursos empregados para disponibilizar um serviço.

> [!definicao] Gerenciamento de Configuração de Serviço
> Tem como objetivo garantir que informações precisas e confiáveis sobre a configuração dos serviços, e sobre os **itens de configuração** que os suportam, estejam disponíveis quando e onde necessários.

### Gerenciamento de ativos de TI

Esta prática acompanha os ativos ao longo de toda a sua existência.

> [!definicao] Gerenciamento de Ativos de TI
> Tem como objetivo o planejamento e gerenciamento do ciclo de vida completo de todos os **ativos de serviços de tecnologia da informação**.

### Práticas de gerenciamento técnico

As **práticas de gerenciamento técnico** fecham o conteúdo e são três:

| Prática | Objetivo |
| :--- | :--- |
| **Gerenciamento de Implantação** | Gerenciar a implantação de hardware, software, documentação, processos ou qualquer outro componente de serviço novo ou alterado em ambientes de produção |
| **Gerenciamento de Infraestrutura e Plataforma** | Supervisionar a infraestrutura e as plataformas usadas por uma organização. Permite a monitoração das soluções de tecnologia disponíveis, incluindo as de terceiros |
| **Desenvolvimento e Gerenciamento de Software** | Garantir que os aplicativos atendam às necessidades das partes interessadas em termos de funcionalidade, confiabilidade, capacidade de manutenção, conformidade e auditabilidade |

> [!atenção] O que já caiu em prova
> A única que o professor já viu cair em prova foi a segunda, **Gerenciamento de Infraestrutura e Plataforma**. Isso não descarta a possibilidade das outras duas.

### Considerações finais

O conteúdo destas aulas de ITIL 4 é justamente o que tem sido cobrado historicamente, desde versões anteriores como ITIL v3 e ITIL v3 2011, que o professor acompanha há muito tempo.

O próximo passo é sentar e **resolver as questões**, acompanhando os comentários do professor para complementar o conhecimento e sanar possíveis falhas. Ao final, ele pede feedback e depoimento sobre a importância do curso, agradece e se despede até o próximo.

## Relacionado

- [[introducao-a-itil-4-e-gestao-de-servicos-de-ti]]
- [[itil-4-praticas-de-gerenciamento-e-suas-categorias]]
- [[itil-4-conceitos-fundamentais-e-definicoes]]
- [[itil-4-as-quatro-dimensoes-do-gerenciamento-de-servicos]]

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Aitio → ITIL`
