---
tema: "Resolução de Problemas Alimentada por Bots"
curso: "Criar valor com IA, automação e bots"
fonte: "gravacao"
origem: "sistema:alsa_output (gravação de aula)"
data: 2026-06-21
tags: [estudo, chatbots, amazon-lex, automacao, atendimento]
---

# Resolução de Problemas Alimentada por Bots — como criar um chatbot

> Em uma frase: chatbots automatizam conversas que não precisam de um humano — e você vai aprender como eles funcionam e a montar um do zero no Amazon Lex.

## 👋 Vamos começar

Oi, Pablo! Soa estranho dizer "conversa que não precisa de humano", né? Mas pense em quando você liga para perguntar o horário de funcionamento de um lugar: você não precisa de uma *pessoa*, precisa da *resposta*. Se um computador já tem essa resposta, ele resolve.

Este módulo segue três passos:

1. **Como chatbots funcionam por dentro:** intenções e jornadas.
2. **Quando** eles valem a pena.
3. **Como construir um** no Amazon Lex.

---

## 📖 O que um chatbot resolve (e por quê)

Um chatbot assume conversas repetitivas para que ninguém precise gastar tempo com elas.

> [!definicao] Chatbot
> Um **chatbot** é um software que automatiza conversas com usuários. É a automação aplicada a **conversas**.

> [!exemplo] O menu do telefone
> Quando você liga para um atendimento e ouve *"pressione 1 para conta nova, 2 se já tem conta"*, aquilo é um chatbot básico **filtrando a sua intenção** para mandar você ao lugar certo.
>
> Sem ele, uma pessoa teria que atender só para descobrir o que você quer e transferir a ligação, o que é mais lento e mais caro.

### E para um negócio pequeno, de uma pessoa só?

A **mesma lógica das automações** (módulo 2) vale para chatbots. Há dois sinais de que um bot ajudaria:

- você se pega **respondendo a mesma pergunta toda hora**;
- você quer **limitar o tempo no telefone**.

Nesses casos, o chatbot assume essa parte e **libera seu tempo** para o que importa.

> [!tip] 💡 Guarde isto
> Chatbot é automação aplicada a **conversas**. Vale quando a interação é **repetitiva** e a resposta é **previsível**.

---

## ⚙️ Como funcionam: intenção + jornada do usuário

Todo chatbot se apoia em duas ideias: descobrir o que a pessoa quer e conduzi-la até lá.

> [!definicao] Intenção
> A **intenção** é o que o usuário quer. O bot a identifica a partir do que ele escreve ou fala.

> [!definicao] Jornada do usuário
> A **jornada do usuário** (*user journey*) é a sequência de passos que o bot conduz até concluir a tarefa.

O mecanismo central, então, tem dois tempos:

1. O bot identifica a **intenção** do usuário.
2. Encaminha o usuário pela **jornada** correta.

> [!exemplo] Reservar uma mesa
> - **Usuário:** *"quero reservar uma mesa"* → intenção **reconhecida**.
> - **Bot:** *"para qual dia?"* → se a resposta não for reconhecida, **pergunta de novo**; se for, **avança**.
> - **Bot:** *"para que horário?"* → e assim por diante, até ter **todas as informações**.

```mermaid
flowchart LR
    A["Quero reservar uma mesa"] --> B["Intenção reconhecida"]
    B --> C["Bot faz uma pergunta"]
    C --> D{"Resposta reconhecida?"}
    D -->|"Não"| C
    D -->|"Sim"| E["Avança para a próxima pergunta"]
    E --> F["Todas as informações coletadas"]
```

### Jornada linear e jornada com ramificações

As jornadas variam em complexidade conforme as perguntas dependem, ou não, umas das outras.

| Tipo de jornada | Como é | Complexidade |
|---|---|---|
| **Linear** | Uma pergunta após a outra | Simples |
| **Com ramificações** | Opções que dependem das respostas anteriores ("se for grupo grande, perguntar sobre área reservada") | É aqui que a complexidade aparece |

### Bots modernos: linguagem natural

Os bots **modernos** vão além do menu de múltipla escolha. O usuário descreve em **linguagem natural** o que quer, e o bot entende a intenção. Por baixo, o que roda é **IA / machine learning**.

O resultado é muito melhor do que ficar clicando em listas.

---

## 🔌 Quando vale a pena: o eletricista autônomo

O caso do curso mostra, em números, quanto tempo um chatbot pode devolver.

> [!exemplo] As ligações do eletricista
> Você é **eletricista autônomo**, com o dia corrido. Cada ligação dura ~10 min; com **6 ligações/dia**, lá se vai **1 hora**.

Nessa situação, um chatbot pode:

| O que o bot faz | Na prática |
|---|---|
| **Responder perguntas frequentes** | Horário, preço de visita técnica, se atende emergência |
| **Aceitar agendamentos** | Pede data, horário, tipo de serviço e contato, e confirma |
| **Escalar para humano** | Quando o assunto for complexo demais: "vou te transferir para o eletricista" |
| **Melhorar com o tempo** | Conforme você vê que perguntas surgem, refina as respostas |

> [!tip] 💡 Guarde isto
> Um bom chatbot tem três "modos": **responder FAQ**, **executar tarefas** (agendar) e **escalar** o que não dá conta. Comece simples e evolua.

---

## 🛠️ Mãos à obra: construindo no Amazon Lex

O **[[Amazon Lex]]** é o serviço da AWS para criar chatbots e, aliás, é ele que **alimenta a Alexa**. Aqui ele serve para construir o chatbot do **restaurante**.

É bom para iniciantes e tem um **nível gratuito** generoso. Como sempre, há outras ferramentas ótimas; não fique preso a uma.

### Os dois conceitos centrais do Lex

> [!definicao] Intent (intenção)
> Uma **intent** é uma funcionalidade do bot, ligada ao que o usuário quer fazer. Ex.: "Reservar Mesa".

> [!definicao] Slot
> Um **slot** é cada informação que o bot precisa coletar para cumprir a intenção (data, horário, nº de pessoas…). Cada slot tem um **tipo de dado** (ex.: `AMAZON.Date`).

### Passo a passo no Lex

Com esses dois conceitos em mãos, a construção segue esta ordem:

```mermaid
flowchart LR
    A["Utterances"] --> B["Slots"]
    B --> C["Confirmação"]
    C --> D["Fulfillment"]
    D --> E["Closing"]
    E --> F["Build"]
    F --> G["Test"]
```

**Preparação**

1. **Criar o bot:** escolha "Create a blank bot" e preencha nome e descrição.
2. **Configurar o básico:**
   - crie uma **função (role)** com permissões básicas do Lex;
   - responda à pergunta sobre **COPPA** (lei de privacidade de crianças) conforme o público;
   - escolha o **idioma**.

**Intenção e dados**

3. **Criar a intent** "Reservar Mesa", com uma descrição.
4. **Adicionar sample utterances:** "quero reservar uma mesa", "tem mesa para amanhã?", etc.
5. **Adicionar slots:** comece por `data` (tipo `AMAZON.Date`), com um **prompt** ("Para que data você gostaria de visitar?"). Repita para **horário**, **nº de pessoas**, **alergias**, **nome** e **e-mail/contato**.

> [!definicao] Utterance
> Uma **utterance** é um exemplo de frase que o usuário diria. Esses exemplos ensinam o bot a reconhecer a intenção.

**Respostas do bot**

6. **Confirmação:** defina o prompt de confirmação ("Confirma a reserva desta mesa?") e a resposta de recusa ("Ok, sua solicitação não será enviada").
7. **Fulfillment** (atendimento): defina o que o bot diz se der certo ou errado.
8. **Closing response:** "Obrigado por reservar conosco."

> [!definicao] Fulfillment
> O **fulfillment** é a etapa em que o bot "cumpre" a tarefa, e inclui o que ele responde ao dar certo ou errado.

**Teste**

9. **Build** → **Test:** o bot abre num painel. Você diz "quero reservar uma mesa", e ele conduz a coleta dos slots e confirma.

---

## 🔗 O elo final: APIs deixam o bot *agir*

Até aqui o bot conversa e coleta dados. Mas ele realmente faz a reserva? É para isso que voltam as **[[API]]s** (lembra do garçom, módulo 1).

> [!definicao] API
> A **API** permite ao bot **agir**. Ex.: gravar a reserva num sistema externo.

Se o seu restaurante usa um **sistema de reservas com API**, você **conecta o chatbot a esse sistema**. Ao terminar a coleta, o bot **cria a reserva de verdade** no calendário do restaurante, num processo automatizado **de ponta a ponta**.

| | Sem API | Com API |
|---|---|---|
| **O que o bot faz** | Apenas **informa** | **Executa tarefas** |

> [!tip] 💡 Guarde isto
> Sem API, o bot apenas **informa**. Com API, o bot **executa tarefas**, e esse é o salto de qualidade. Vale para o Lex e para a maioria das ferramentas de chatbot.

Para o restaurante, o resultado é claro: a equipe passa menos tempo ao telefone e atende só os casos **incomuns**, enquanto o bot cuida do **comum**.

---

## 🧠 Por que isso importa pra você

Chatbot fecha o trio do curso: **automação** + **IA** + **conversa automatizada**.

Entender **intenção → jornada → slots** dá a você um molde mental que serve para qualquer ferramenta (Lex, Dialogflow, etc.).

E perceber que **APIs transformam um bot que fala num bot que faz** é o que separa uma demo bonitinha de uma solução que realmente economiza horas de trabalho.

## 📌 Resumo pra fixar

- Chatbot = automação de **conversas repetitivas e previsíveis**.
- Funciona por **intenção** (o que o usuário quer) + **jornada do usuário** (a sequência de passos).
- Bots modernos entendem **linguagem natural** (IA/ML por baixo), não só menus.
- Um bom bot **responde FAQ**, **executa tarefas** e **escala** o que não resolve.
- No **Amazon Lex**: **intents** (funcionalidades) e **slots** (dados a coletar, cada um com seu tipo).
- Fluxo: utterances → slots → confirmação → fulfillment → closing → build → test.
- **APIs** elevam o bot de "informar" para "executar" (fazer a reserva de verdade).

## 🗝️ Palavras novas (do jeito simples)

| Termo | O que é |
|---|---|
| **[[Chatbot]]** | Software que automatiza conversas com usuários |
| **[[Amazon Lex]]** | Serviço da AWS para criar chatbots; é o que move a Alexa |
| **Intent (intenção)** | Uma funcionalidade do bot, ligada ao que o usuário quer fazer |
| **Slot** | Um dado que o bot precisa coletar (data, horário, nome), com um tipo definido |
| **Utterance** | Exemplo de frase que o usuário diria; ensina o bot a reconhecer a intenção |
| **Jornada do usuário** | A sequência de passos que o bot conduz até concluir a tarefa |
| **Fulfillment** | A etapa em que o bot "cumpre" a tarefa (e o que ele responde ao dar certo/errado) |
| **[[API]]** | Permite o bot **agir** (ex.: gravar a reserva num sistema externo) |

## ✅ Teste-se (pra enraizar)

1. **P:** Que tipo de conversa um chatbot resolve bem?
   **R:** As **repetitivas e previsíveis**, em que a resposta não exige um humano.
2. **P:** Quais os dois conceitos centrais do funcionamento de um bot?
   **R:** **Intenção** (o que o usuário quer) e **jornada do usuário** (a sequência de passos).
3. **P:** O que diferencia um bot moderno de um menu "digite 1, digite 2"?
   **R:** Ele entende **linguagem natural** via IA/ML, em vez de só oferecer opções fixas.
4. **P:** No Amazon Lex, o que é uma **intent** e o que é um **slot**?
   **R:** Intent é uma funcionalidade (ex.: Reservar Mesa); slot é cada dado a coletar (data, horário…).
5. **P:** Para que servem as **utterances**?
   **R:** São frases de exemplo que ensinam o bot a reconhecer aquela intenção.
6. **P:** Quais os três "modos" de um bom chatbot?
   **R:** Responder FAQ, executar tarefas (agendar) e escalar para humano quando preciso.
7. **P:** O que muda quando você conecta o bot a uma **API**?
   **R:** Ele deixa de só informar e passa a **executar tarefas de verdade** (criar a reserva, por exemplo).
8. **P:** No caso do eletricista, quanto tempo o bot pode poupar?
   **R:** Cerca de 1 hora/dia (6 ligações de ~10 min) que iriam para o telefone.

## 🔗 Para continuar

- [[03 - Desbloquear Soluções com IA Generativa]]
- [[05 - Teste as Suas Soluções de IA]]
- [[_Índice Criar valor com IA, automação e bots]]
