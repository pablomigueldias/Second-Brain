---
titulo: "Engenharia de Prompts — aplicações práticas: planejamento de metas pessoais e simulação de entrevista no Copilot"
tags: [prompt, ia, caso-pratico, ferramentas, estudo]
data: 2026-12-20
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 14
conceitos: [Engenharia de prompt no dia a dia, Linguagem natural, Template de prompt, Planejamento de metas pessoais, Iteração sobre a resposta do modelo, Contexto da conversa, Simulação de entrevista de emprego, Metodologia STAR]
---

# Engenharia de Prompts — aplicações práticas: planejamento de metas pessoais e simulação de entrevista no Copilot

> [!resumo] Do que se trata
> A aula mostra como a engenharia de prompt se aplica ao cotidiano graças à linguagem natural, apresentando os exemplos e categorias de prompts sugeridos pelo Microsoft Copilot. Em seguida, usa um template de planejamento de metas pessoais, preenchido com o exemplo de escultura em biscuit, para gerar um plano e refiná-lo com novas perguntas, como pedir o cronograma semanal em tabela. Por fim, aplica um template de preparação para entrevistas de emprego, preenchido para um cargo de arquiteto, em que o modelo simula a entrevista com uma pergunta por vez e devolve feedback detalhado a cada resposta.

## Para lembrar

- **O uso de modelos de linguagem se expandiu para áreas como setor financeiro, recursos humanos e marketing porque é possível se comunicar com eles em linguagem natural.**
- **No Copilot, a opção Exibir prompts mostra exemplos filtráveis pelas categorias Aprender, Criar, Perguntar, Codificar e Acompanhar.**
- **O template de metas pessoais pede foco, objetivos específicos, limitações de tempo e recursos financeiros, e cada seção do plano se apoia num desses dados (ex.: limitações de tempo → cronograma semanal).**
- **O plano gerado é um ponto de partida: o Copilot guarda o contexto da conversa, então as perguntas seguintes podem refiná-lo sem repetir tudo (ex.: 'Retorne o meu cronograma semanal no formato de tabela').**
- **Na simulação de entrevista, o modelo faz uma pergunta por vez e a cada resposta devolve o que foi bom, o que pode melhorar, um exemplo de resposta e dicas — entre elas, estruturar experiências pela metodologia STAR (Situação, Tarefa, Ação e Resultado).**

## O que esta nota responde

- Como montar um prompt para o Copilot criar um plano de desenvolvimento para uma meta pessoal?
- Como usar a IA para simular uma entrevista de emprego e receber feedback das minhas respostas?
- Depois que o modelo gera uma resposta, como continuo a conversa para ajustar o resultado?

## Conceitos

**Engenharia de prompt no dia a dia** · **Linguagem natural** · **Template de prompt** · **Planejamento de metas pessoais** · **Iteração sobre a resposta do modelo** · **Contexto da conversa** · **Simulação de entrevista de emprego** · **Metodologia STAR**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Aplicações práticas e template de metas | ▪▪ |
| Plano gerado, iteração e template entrevista | ▪ |
| Passos da simulação e feedback | ▪▪ |
| Ciclo de feedback e projeto desafiador | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Template** | O prompt completo, com áreas em branco para você preencher. |
| **Exemplo** | O mesmo prompt com as áreas já preenchidas, mostrando uma aplicação possível. |
| **Metodologia STAR** | Forma estruturada de falar sobre suas experiências: Situação, Tarefa, Ação e Resultado. |

## Pegadinhas

- Template é o prompt com áreas em branco; Exemplo é o mesmo prompt já preenchido, e não o contrário.
- No campo empresa do prompt de entrevista não é necessário informar o nome; basta descrever o tipo de empresa.
- Na mesma conversa o Copilot guarda o contexto e as novas perguntas não precisam repetir tudo; para um contexto diferente abre-se um novo chat, para que o contexto anterior não interfira.
- No passo 2 quem responde à pergunta é você, não o modelo; o modelo pergunta no passo 1 e dá o feedback no passo 3.
- No passo 4 o modelo faz uma pergunta por vez, com feedback a cada resposta, e não todas as perguntas de uma vez.

## Teste-se

> [!question]- Quais categorias filtram os exemplos na opção Exibir prompts do Copilot?
> Aprender, Criar, Perguntar, Codificar e Acompanhar.

> [!question]- Quais dados o prompt de planejamento de metas pede ao usuário?
> Foco, objetivos específicos, limitações de tempo e recursos financeiros, além do período de tempo do plano.

> [!question]- Como o Copilot distribuiu as cinco horas semanais no plano de biscuit?
> Uma hora de estudo teórico e duas sessões de duas horas de prática, separadas por dia da semana.

> [!question]- Por que abrir um novo chat antes do exemplo da entrevista?
> Porque o contexto é diferente, e assim o contexto da meta anterior não interfere na nova conversa.

> [!question]- O que o feedback do passo 3 da simulação de entrevista deve conter?
> O que foi bom, o que pode ser melhorado, sugestões para aprimorar a resposta com exemplos contextualizados e dicas para melhorar a performance na entrevista.

> [!question]- O que significa a sigla STAR sugerida pelo Copilot?
> Situação, Tarefa, Ação e Resultado, uma metodologia para falar das experiências de forma estruturada.

## Conteúdo

### Aplicações práticas da engenharia de prompt

Esta etapa explora as aplicações práticas da engenharia de prompt por meio de exemplos de uso da inteligência artificial generativa no cotidiano.

A engenharia de prompt no dia a dia está ligada à possibilidade de usar a **linguagem natural** para se comunicar com os modelos. Essa facilidade fez o uso desses modelos se expandir para outras áreas, como:

- setor financeiro;
- recursos humanos;
- marketing.

Diversas áreas já adotam modelos de linguagem na rotina. Por isso, desenvolver a habilidade de engenharia de prompt se torna ainda mais importante, já que ela potencializa o uso desses modelos.

### Exemplos de prompt no Copilot

O Copilot se apresenta como um complemento de IA para o dia a dia. Na tela inicial, ele sugere alguns exemplos de prompt para tarefas cotidianas, como:

- aperfeiçoar a escrita;
- ficar por dentro das novidades sobre inteligência artificial;
- ajudar a tomar decisões informadas.

A opção **Exibir prompts** mostra muitos outros exemplos, que podem ser filtrados pelas categorias:

- Aprender;
- Criar;
- Perguntar;
- Codificar;
- Acompanhar.

### Template e exemplo

O material da aula traz dois exemplos simples de prompts que podem ser usados tanto na vida pessoal quanto na profissional. Cada um aparece em duas versões:

| Versão | Conteúdo |
|---|---|
| Template | O prompt completo, com áreas em branco para você preencher |
| Exemplo | O mesmo prompt com as áreas já preenchidas, mostrando uma aplicação possível |

### Primeiro exemplo: planejamento de metas pessoais

Este prompt pede ao modelo que crie um plano de desenvolvimento detalhado para uma meta pessoal, adaptado às condições de quem o usa.

#### Dados que você informa

O prompt pede um plano detalhado de desenvolvimento para os próximos *[período de tempo]*, considerando as seguintes características:

- **Foco:** a sua área de interesse ou hobby;
- **Objetivos específicos:** o que você quer alcançar;
- **Limitações de tempo:** quanto tempo você tem para se dedicar à meta;
- **Recursos financeiros:** o orçamento disponível para a meta.

#### Estrutura que o plano deve seguir

Em seguida, o prompt pede ao modelo que estruture o plano da seguinte forma:

- **Metas específicas e mensuráveis:** quebrar a meta maior em partes menores, para facilitar o desenvolvimento;
- **Recursos de aprendizado dentro do orçamento disponível:** respeitar o valor informado em recursos financeiros;
- **Cronograma semanal adaptado à disponibilidade:** respeitar o que foi informado em limitações de tempo;
- **Métricas de acompanhamento** para medir o progresso;
- **Identificação de possíveis obstáculos e estratégias de superação.**

Cada seção do plano se apoia em um dado de entrada:

```mermaid
flowchart LR
    A["Objetivos específicos"] --> B["Metas mensuráveis"]
    C["Recursos financeiros"] --> D["Recursos de aprendizado"]
    E["Limitações de tempo"] --> F["Cronograma semanal"]
```

#### Preenchendo o template

> [!exemplo] Aprender escultura em biscuit
> - **Foco:** escultura em biscuit;
> - **Objetivos específicos:** aprender a modelar figuras básicas e aprimorar técnicas de acabamento;
> - **Limitações de tempo:** cinco horas semanais disponíveis;
> - **Recursos financeiros:** um valor hipotético, só para ver como o modelo monta o plano.

Com o template preenchido, basta colar o prompt no Copilot, ajustando cada campo de acordo com o seu caso.

Preencha o prompt de acordo com a sua realidade e com a meta que você deseja alcançar. Ao enviá-lo, o Copilot começa a gerar o plano.

### O plano gerado pelo Copilot

O plano chega organizado em partes, cada uma atendendo a um item pedido no prompt.

**Metas específicas por mês.** O Copilot divide o aprendizado em etapas progressivas. No primeiro mês, a meta é aprender a modelar figuras básicas. No segundo, a meta é modelar figuras mais complexas.

**Recursos de aprendizado.** O plano lista materiais que podem ser comprados, como massas, ferramentas básicas de modelagem e tinta. Também sugere opções gratuitas.

**Cronograma semanal.** As cinco horas semanais são distribuídas em uma hora de estudo teórico e duas sessões de duas horas de prática. O Copilot também separa essas sessões por dia da semana.

**Métricas de acompanhamento.** Para medir a evolução, o plano propõe:

- **diário de progresso**: um modelo de diário em que você anota o que aprendeu e praticou;
- **fotos de antes e depois**: registros feitos ao longo do tempo para comparar a evolução das peças;
- **feedback**: compartilhar as criações em grupos online para receber críticas construtivas.

**Obstáculos e estratégias de superação.** O prompt pedia a identificação de possíveis obstáculos, e o Copilot respondeu com uma estratégia para cada um:

| Possível obstáculo | Estratégia de superação |
|---|---|
| Falta de motivação | Estabelecer pequenas recompensas ao atingir as metas semanais |
| Dificuldade com técnicas | Revisar tutoriais e buscar ajuda em fóruns |
| Limitações de tempo | Se não for possível cumprir o cronograma semanal, ajustar para sessões menores e mais frequentes |

Com isso, o Copilot já entrega uma base para começar a trabalhar na meta.

### Iterando sobre o plano

O plano gerado é um ponto de partida. A partir dele, você pode continuar a conversa e enviar outras perguntas para refiná-lo. O Copilot guarda o contexto da meta, que neste caso é aprimorar o desenvolvimento de esculturas em biscuit. Por isso, as novas perguntas não precisam repetir tudo.

```mermaid
flowchart LR
    A["Preencher o prompt"] --> B["Enviar ao Copilot"]
    B --> C["Plano gerado"]
    C --> D["Novas perguntas"]
    D --> E["Plano ajustado"]
    E --> D
```

O próprio Copilot sugere perguntas de continuação, como:

- quais ferramentas são essenciais;
- como encontrar cursos online;
- dicas para melhorar a pintura em biscuit.

Também é possível fazer pedidos próprios. Por exemplo, para ver o cronograma semanal organizado por dias e horários:

```text
Retorne o meu cronograma semanal no formato de tabela
```

O Copilot devolveu o cronograma assim:

| Dia | Atividade |
|---|---|
| Segunda-feira | Estudo teórico com vídeos e tutoriais |
| Quarta-feira | Prática de modelagem de figuras básicas |
| Sexta-feira | Prática de aprimoramento |

Nessa troca de perguntas e ajustes, o modelo passa a ajudar na organização e no planejamento das suas metas pessoais.

### Segundo exemplo: preparação para entrevistas de emprego

Como o próximo exemplo tem um contexto diferente, o primeiro passo é abrir um **novo chat** no Copilot. Assim, o contexto da meta anterior não interfere na nova conversa. O material com os prompts ficará disponível nos materiais de apoio.

Este exemplo usa um prompt para **simular entrevistas de emprego**. Além de conduzir a simulação, o Copilot devolve feedbacks sobre as respostas. O template começa com "Simule uma entrevista de emprego para o cargo de…" e pede que você preencha os seguintes campos:

- **cargo**: o cargo que você deseja;
- **perfil**: o seu perfil profissional;
- **descrição da vaga**: a vaga para a qual você está simulando a entrevista;
- **empresa**: a empresa da vaga.

Quanto à **empresa**, não é necessário informar o nome: basta descrever o tipo de empresa, como o exemplo mais adiante mostra. O template pede ainda o **nível de senioridade** e, em seguida, as instruções sobre o que o modelo deve fazer.

### As etapas pedidas ao modelo

O prompt organiza a simulação em passos. Cada um define uma parte do comportamento esperado do modelo:

| Passo | O que acontece |
|---|---|
| Passo 1 | O modelo faz a pergunta inicial, a mais provável de aparecer na entrevista. |
| Passo 2 | Você responde à pergunta feita pelo modelo. |
| Passo 3 | Após cada resposta, o modelo dá um feedback detalhado: o que foi bom, o que pode ser melhorado, sugestões para aprimorar a resposta com exemplos contextualizados e dicas para melhorar ainda mais a performance na entrevista. |
| Passo 4 | O modelo continua o processo, fazendo uma pergunta por vez e oferecendo feedback a cada resposta. |

Na prática, o passo 4 transforma a simulação num ciclo que se repete até o fim da entrevista:

```mermaid
flowchart LR
    A["Pergunta do modelo"] --> B["Sua resposta"]
    B --> C["Feedback detalhado"]
    C --> D["Próxima pergunta"]
    D --> B
```

### Exemplo preenchido: cargo de arquiteto

Para testar o template, os campos foram preenchidos com os dados de um cargo de arquiteto:

- um perfil profissional;
- uma descrição de vaga hipotética;
- a empresa, descrita como um escritório de arquitetura com foco em design inovador e funcional, que trabalha com clientes de médio e grande porte no setor residencial e comercial;
- o nível de senioridade.

Com o prompt preenchido, basta copiá-lo, colá-lo no Copilot e enviar.

### A simulação no Copilot

O Copilot abre a entrevista com a pergunta: "Pode me contar um pouco sobre a sua experiência profissional e como ela se alinha com os requisitos da vaga?". Ele também sugere começos de resposta, como "Trabalhei em vários projetos" e "Minha experiência inclui".

A partir da sugestão "Minha experiência inclui", a resposta foi completada assim: "projetos residenciais de pequeno e médio porte, desenvolvimento de modelagem 3D e uso de ferramentas BIM". É uma resposta propositalmente simples, para observar o feedback do modelo.

#### O feedback recebido

O retorno do Copilot seguiu as categorias pedidas no prompt:

| Categoria | O que o Copilot apontou |
|---|---|
| O que foi bom | A menção à experiência em projetos residenciais e ao uso de ferramentas, relevante para a vaga descrita. A resposta também foi direta e objetiva. |
| O que pode ser melhorado | Ser mais específico sobre os tipos de projeto e as responsabilidades assumidas, já que a resposta foi superficial. Destacar como as habilidades e experiências se alinham diretamente com os requisitos da vaga. |
| Sugestão de resposta aprimorada | Um exemplo de como a resposta poderia ser reescrita (ver caixa abaixo). |
| Dicas para a entrevista | Preparar exemplos específicos e praticar uma estrutura de fala (detalhados a seguir). |

> [!exemplo] Resposta aprimorada sugerida pelo Copilot
> "Nos últimos cinco anos, trabalhei em diversos projetos residenciais e comerciais, incluindo a coordenação de equipes e a gestão de prazos e custos. Utilizei ferramentas como AutoCAD, Revit e SketchUp para desenvolver modelagens 3D detalhadas e soluções bem eficientes. Um dos projetos mais significativos foi a reforma de um edifício comercial, onde implementei soluções criativas que resultaram em uma economia de 15% no orçamento inicial."

Para melhorar ainda mais a performance na entrevista, o Copilot deu duas dicas:

- preparar exemplos específicos de projetos que você liderou ou dos quais participou, destacando os desafios enfrentados e as soluções implementadas;
- praticar falar sobre suas experiências de forma estruturada, usando a metodologia STAR: **S**ituação, **T**arefa, **A**ção e **R**esultado.

Por fim, como o passo 4 pediu, o Copilot continua com as perguntas. A cada nova pergunta, o ciclo de resposta e feedback se repete.

### O retorno a cada pergunta da simulação

No passo 4, a ferramenta continua fazendo as perguntas da entrevista, como foi pedido. A cada pergunta respondida, ela devolve um retorno com:

- o que foi bom na resposta;
- o que pode ser melhorado;
- um exemplo de resposta que poderia ter sido dada naquele contexto;
- dicas para melhorar.

```mermaid
flowchart LR
    A["Pergunta da IA"] --> B["Sua resposta"]
    B --> C["Feedback: o que foi bom e o que melhorar"]
    C --> D["Exemplo de resposta e dicas"]
    D --> A
```

### Exemplo: o projeto desafiador

Na sequência da simulação, a ferramenta pergunta: *"Pode me dar um exemplo de um projeto desafiador que você coordenou e como você lidou com os desafios?"*

A resposta dada foi propositalmente superficial: o projeto foi um edifício comercial em um terreno com 16% de inclinação.

O feedback devolvido separa os pontos fortes do que falta:

| O que foi bom | O que pode ser melhorado |
|---|---|
| Destacou um projeto específico. | Detalhar mais como lidou com o desafio. |
| Mencionou um desafio técnico relevante. | Explicar as soluções implementadas e os resultados obtidos. |

> [!atenção] Detalhar como o desafio foi enfrentado, quais soluções foram implementadas e quais resultados foram obtidos é um ponto muito importante da resposta.

Em seguida, a ferramenta sugere uma resposta para essa pergunta. Ela leva em conta a experiência informada no perfil e a resposta dada anteriormente:

> [!exemplo] Resposta sugerida pela ferramenta
> "Um dos projetos mais desafiadores que coordenei foi a construção de um edifício comercial em um terreno [...]. Para lidar com essa dificuldade, desenvolvi um plano de terraplanagem detalhado e utilizei técnicas de construção [...]."

### Por que usar a simulação

Com esse recurso, você treina e simula a entrevista e, ao mesmo tempo, recebe feedback para melhorar as respostas. Há também muitos outros exemplos que podem ser testados para facilitar ainda mais o uso dessas ferramentas e o seu dia a dia.

Com isso se encerram as aplicações da engenharia de prompts no dia a dia. A próxima aula trata dos cuidados que devemos ter ao usar essas ferramentas.

## Relacionado

- [[engenharia-de-prompts-pre-requisitos-ferramentas-e-conteudo-do-curso]]
- [[desbloquear-soluções-com-ia-generativa__2026-06-21-1708]]
- [[03 - Desbloquear Soluções com IA Generativa]]
- [[engenharia-de-prompts-o-que-e-e-por-que-importa]]
