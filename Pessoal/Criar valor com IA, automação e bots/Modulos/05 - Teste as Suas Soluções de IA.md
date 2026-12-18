---
tema: "Teste as Suas Soluções de IA"
curso: "Criar valor com IA, automação e bots"
fonte: "gravacao"
origem: "sistema:alsa_output (gravação de aula)"
data: 2026-06-21
tags: [estudo, testes, ia, qualidade, alucinacoes]
---

# Teste as Suas Soluções de IA — por que (e como) testar antes de publicar

> Em uma frase: construir é só metade do trabalho; sem **testar**, sua solução de IA pode dar respostas erradas com cara de certas — e isso custa caro.

## 👋 Vamos começar

Este módulo é sobre **testar**: verificar se a sua solução de IA faz o que deveria antes que outras pessoas dependam dela. Uma história real mostra por que isso importa, Pablo.

> [!exemplo] O Google e a pedrinha por dia
> Em 2024, o Google lançou os "AI Overviews" no topo da busca. A ideia era boa, mas o recurso às vezes inventava coisas, como recomendar que a pessoa **comesse uma pedrinha por dia** para ficar saudável.

Quando o erro é óbvio, ele é engraçado. O problema é quando o erro **não** é óbvio.

> [!atenção] Quando o erro não é óbvio
> Imagine alguém com alergia perguntando *"esta receita leva nozes?"* e recebendo um "não" errado.

---

## 📖 Entendendo passo a passo

### Alucinações: o erro com cara de verdade

A alucinação é o tipo de erro mais traiçoeiro da IA, e entendê-la é o ponto de partida para saber o que testar.

> [!definicao] Alucinação
> Uma **[[Alucinação (IA)]]** acontece quando um modelo de IA retorna algo **falso como se fosse verdadeiro**.

É um problema sério porque a IA é **vendida como confiável**, e por isso as pessoas tendem a **acreditar** na resposta.

> [!atenção] Guarde isto
> O perigo da alucinação não é a IA errar, é ela errar **com confiança**, num contexto em que o usuário foi levado a confiar. É isso que trava empresas de adotarem IA sem cuidado.

Pode-se argumentar que a pessoa deveria checar por conta própria. Mas a realidade é que esses recursos são **projetados e vendidos para serem confiáveis**; logo, as pessoas vão tomar a resposta como verdade.

A responsabilidade de testar, portanto, é **sua**, de quem constrói.

### Quanto mais variáveis, mais teste

Se testar é responsabilidade sua, a pergunta seguinte é: quanto testar? A quantidade de teste necessária cresce com a **complexidade** da solução.

> [!exemplo] Um site que coleta e-mails para uma newsletter
> Aqui você precisa testar basicamente duas coisas:
> 1. O campo aceita **apenas e-mails válidos**.
> 2. O e-mail realmente **vai parar na lista**.
>
> Testou isso, pode publicar.

Conforme você adiciona variáveis, porém, **mais coisas podem dar errado**, e mais tempo de teste é necessário.

#### Dependência de terceiros

Uma dessas variáveis está fora do seu controle: os serviços externos que a sua solução usa.

> [!TIP] Na prática
> Teste também a **dependência de terceiros**: se a sua automação usa um serviço externo e ele muda, a sua solução **não pode quebrar**. Pense no que acontece se a API de fora se comportar diferente.

#### Vale a pena, mesmo sendo chato

Sim, testar é chato. Mas é **muito menos chato** do que descobrir o erro depois, em produção, e ter que voltar para juntar os cacos. Isso pesa ainda mais se a solução é **pública** e o erro arranha a sua **reputação**.

### Como testar: depende do que você construiu

O jeito de testar muda conforme o tipo de solução:

| O que você construiu | Como testar | O que serve de referência |
|---|---|---|
| **Modelo de IA** | Fazer perguntas ao modelo e conferir os acertos | Dados de teste separados, com resposta já conhecida |
| **Automação ou chatbot** | Usar a solução como cliente e tentar "furar" | Lista de requisitos |

### Como testar um **modelo de IA**

Testar um modelo é fazer a ele perguntas cuja resposta você já conhece, para medir se ele acerta.

> [!exemplo] O modelo que reconhece dígitos (módulo 1)
> O dataset dos 50 mil exemplos de treino vinha com **mais 10 mil imagens separadas para teste**. Como **já sabemos** qual número está em cada uma, podemos perguntar ao modelo e **conferir se ele acerta**.

Essas imagens separadas formam o **conjunto de teste**, e é nele que está a regra principal:

> [!definicao] A regra de ouro de testar IA
> **Separar dados de teste** dos dados de treino e usá-los como um gabarito. É "fazer uma pergunta cuja resposta você já sabe, só para ver se o modelo está mentindo".

> [!atenção] Teste reduz risco, não o zera
> Mesmo assim, como o caso do Google mostra, **alguns erros escapam**.

### Como testar **automações e chatbots**

Aqui, testar é verificar se cada parte da solução cumpre o que foi prometido. Em programação, isso pode ser automatizado.

> [!definicao] Teste de Unidade
> O **[[Teste de Unidade]]** (*unit test*) é código que testa automaticamente cada parte contra uma lista de requisitos.

É um ótimo recurso, mas em ferramentas **no-code/low-code** ele nem sempre está disponível. Nesse caso, o conselho do curso é **manual e direto**:

1. Faça uma **lista de requisitos** da sua solução (o que ela *deve* fazer).
2. **Use a solução como se você fosse o cliente** e tente **"furar"** (achar o jeito de quebrar).

> [!TIP] Na prática
> A aula recomenda o livro **[[The Mom Test]]**, sobre conversar com usuários e construir produtos melhores. Vale para entender de verdade o que sua solução precisa entregar.

E uma palavra de leveza: **erros acontecem**. Se algo passou, você **não falhou**. Conserte rápido e siga em frente.

### O processo de 5 passos para corrigir um problema

Quando um teste revela que algo não funciona, este processo leva você do problema à correção registrada, em ordem.

```mermaid
flowchart LR
    A["1. Identificar o impacto"] --> B["2. Identificar a causa-raiz"]
    B --> C["3. Resolver"]
    C --> D["4. Testar de novo"]
    D --> E["5. Documentar a correção"]
```

1. **Identificar o impacto** do problema. Faça isso **primeiro**: ajuda a achar a raiz mais rápido.
2. **Identificar a causa-raiz**, a origem real do problema, e não só o sintoma.
3. **Resolver** o problema.
4. **Testar de novo**, várias vezes, com exemplos diferentes.
5. **Documentar a correção**: registre qual era o problema e como você resolveu.

> [!atenção] O passo que as pessoas pulam
> **Documentar a correção** é o passo mais pulado, e é o que te salva quando o mesmo problema voltar daqui a três meses. Escreva o que era e como consertou.

---

## 🧠 Por que isso importa pra você

Você vai construir automações e bots que **outras pessoas** vão usar. Testar é o que separa um protótipo divertido de uma solução **confiável**.

Entender **alucinações** te deixa cético na medida certa: você passa a usar IA sabendo que ela pode errar com confiança, e a **desenhar verificações** em vez de confiar cegamente.

O processo de 5 passos, por fim, é um hábito que serve para depurar qualquer coisa, não só IA.

## 📌 Resumo pra fixar

- **Alucinação** = IA retorna algo falso como se fosse verdade; perigoso porque parece confiável.
- A quantidade de teste cresce com o **número de variáveis** da solução.
- Teste também o que depende de **terceiros** (se o serviço externo muda, não pode quebrar).
- Testar **modelo de IA**: use um **conjunto de teste separado** (gabarito conhecido).
- Testar **automação/chatbot**: faça uma **lista de requisitos** e **use como cliente**, tentando furar.
- **Unit tests** automatizam isso em código, mas nem sempre cabem em no-code.
- Bug encontrado → siga os **5 passos**: impacto → causa-raiz → resolver → re-testar → **documentar**.

## 🗝️ Palavras novas (do jeito simples)

| Termo | O que significa |
|---|---|
| **[[Alucinação (IA)]]** | Quando o modelo gera informação falsa com aparência de verdadeira. |
| **Falso positivo** | Uma resposta apresentada como correta que, na verdade, está errada. |
| **Conjunto de teste** | Dados separados, com resposta conhecida, usados para avaliar o modelo. |
| **[[Teste de Unidade]]** | Código que testa automaticamente partes de uma solução contra requisitos. |
| **Causa-raiz** | A origem real de um problema (não só o sintoma). |
| **[[The Mom Test]]** | Livro sobre conversar com usuários e construir produtos melhores. |

## ✅ Teste-se (pra enraizar)

1. **P:** O que é uma alucinação de IA?
   **R:** Quando o modelo retorna algo falso como se fosse verdadeiro.
2. **P:** Por que alucinações são tão perigosas?
   **R:** Porque a IA é vendida como confiável, então as pessoas acreditam na resposta errada.
3. **P:** Do que depende a quantidade de teste necessária?
   **R:** Da **complexidade**/número de variáveis da solução: mais variáveis, mais teste.
4. **P:** Como se testa um modelo de IA de classificação?
   **R:** Usando um conjunto de **teste separado**, com respostas conhecidas, e conferindo os acertos.
5. **P:** Como testar uma automação no-code, se não dá para usar unit test?
   **R:** Listando os requisitos e usando a solução como cliente, tentando quebrá-la.
6. **P:** Qual o primeiro passo ao encontrar um bug, e por quê?
   **R:** Identificar o **impacto**, porque ajuda a chegar à causa-raiz mais rápido.
7. **P:** Qual passo do processo as pessoas mais pulam?
   **R:** **Documentar a correção**: registrar o problema e a solução para não sofrer de novo.
8. **P:** Por que testar a dependência de terceiros?
   **R:** Porque se o serviço externo mudar, sua solução não pode falhar junto.

## 🔗 Para continuar

- [[04 - Resolução de Problemas Alimentada por Bots]]
- [[06 - Guardar Dados na Era da IA]]
- [[_Índice Criar valor com IA, automação e bots]]
