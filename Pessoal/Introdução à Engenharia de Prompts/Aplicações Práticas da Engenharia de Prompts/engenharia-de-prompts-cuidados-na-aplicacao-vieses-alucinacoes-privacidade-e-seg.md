---
titulo: "Engenharia de Prompts — cuidados na aplicação: vieses, alucinações, privacidade e segurança"
tags: [prompt, ia, riscos, conceitos, caso-pratico, estudo]
data: 2026-12-20
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 9
conceitos: [Viés nos dados de treinamento, Inteligência artificial responsável, Prompt enviesado, Alucinação, Pressuposição errada no prompt, Privacidade e segurança, Anonimização de dados]
---

# Engenharia de Prompts — cuidados na aplicação: vieses, alucinações, privacidade e segurança

> [!resumo] Do que se trata
> A aula apresenta os cuidados na aplicação de prompts, começando pelos vieses presentes nos dados de treinamento e pelos princípios de inteligência artificial responsável adotados pelas organizações. Em seguida, mostra como o próprio usuário pode escrever prompts enviesados ou partir de premissas falsas que induzem o modelo a alucinar, com os exemplos do café e dos peixes que respiram fogo testados no Copilot. Por fim, trata de privacidade e segurança: não compartilhar dados pessoais ou confidenciais, ler as políticas de privacidade da ferramenta e anonimizar os dados nos prompts.

## Para lembrar

- **Os modelos de linguagem não têm consciência: geram respostas com base nos padrões aprendidos no treinamento, por isso vieses e erros dos dados influenciam a resposta.**
- **IA responsável segue princípios como imparcialidade, confiabilidade, segurança, privacidade, inclusão, transparência e responsabilidade.**
- **Prompt enviesado sugere ou induz a resposta, por exemplo 'Por que o café é a melhor bebida?'. A versão neutra pede vantagens e desvantagens do café em comparação com outras bebidas.**
- **Alucinação é quando o modelo retorna informação errada ou inventada para preencher uma lacuna de conhecimento. Prompts com pressuposição errada levam o modelo a aceitar a premissa como verdadeira, e perguntar 'Essa informação é verídica?' faz o modelo esclarecer o que é ficção.**
- **Não compartilhe dados pessoais ou confidenciais com os modelos. Uma alternativa é anonimizar o prompt, escrevendo 'para a pessoa' em vez de 'para João do setor tal'.**

## O que esta nota responde

- Qual a diferença entre um prompt enviesado e um não enviesado?
- O que é alucinação em modelos de linguagem e como meu prompt pode provocá-la?
- Como proteger meus dados pessoais ao usar um modelo de linguagem?

## Conceitos

**Viés nos dados de treinamento** · **Inteligência artificial responsável** · **Prompt enviesado** · **Alucinação** · **Pressuposição errada no prompt** · **Privacidade e segurança** · **Anonimização de dados**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Vieses, prompts enviesados e alucinações | ▪▪ |
| Alucinações induzidas, privacidade e anonimização | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Engenharia de prompts** | A prática de escrever as instruções dadas aos modelos de linguagem da melhor maneira possível, a fim de obter o melhor desses modelos. |
| **Prompt enviesado** | Instrução ou pergunta feita de maneira a sugerir ou induzir a resposta do modelo de linguagem, o que limita a possibilidade de ele trazer uma análise mais ampla e diversificada. |
| **Alucinação** | Ocorre quando o modelo retorna alguma informação errada ou inventada para tentar preencher uma lacuna de conhecimento. |
| **Anonimizar os dados** | Retirar do prompt o nome e outras informações que identifiquem as pessoas. |

## Pegadinhas

- O viés não está só nos dados de treinamento: o próprio prompt do usuário também pode induzir a resposta do modelo.
- "Por que o café é a melhor bebida de todos os tempos?" é enviesado porque já pressupõe a conclusão. "Quais são as vantagens e desvantagens do café em comparação com outras bebidas?" não é enviesado.
- A alucinação não vem só de lacuna nos dados de treinamento: o usuário também pode induzi-la com um prompt que parte de uma pressuposição errada ou cita descobertas inexistentes.
- O modelo não tem consciência: ele produz respostas com base nos padrões aprendidos durante o treinamento.
- As políticas de privacidade e os termos de uso não são iguais em todas as ferramentas: eles variam de um serviço para outro.

## Teste-se

> [!question]- Quais são os quatro pontos de atenção na aplicação de prompts?
> Prompts enviesados, alucinações, considerações éticas, e privacidade e segurança.

> [!question]- Cite os princípios de IA responsável listados na aula.
> Imparcialidade, confiabilidade, segurança, privacidade, inclusão, transparência e responsabilidade.

> [!question]- Dê um exemplo de alucinação citado na aula.
> Ao trabalhar com uma linguagem de programação pouco documentada, o modelo pode inventar bibliotecas que não existem.

> [!question]- Como um prompt pode induzir alucinação?
> Quando menciona descobertas inexistentes ou imprecisas, ou quando é enviesado. Ao partir de uma pressuposição errada, o prompt leva o modelo a aceitar aquela premissa como verdadeira.

> [!question]- No exemplo dos peixes que respiram fogo, o que fez o modelo deixar claro o que era ficção?
> A pergunta "Essa informação é verídica?". Com ela, o modelo confirmou que a descrição era fictícia e que as criaturas eram mitológicas.

> [!question]- Como anonimizar um pedido de e-mail para o João?
> Em vez de "escreva esse e-mail para João do setor tal", escreva "escreva esse e-mail para a pessoa", sem informar o nome nem outros dados do destinatário.

## Conteúdo

### Cuidados na aplicação de prompts

As instruções que damos aos modelos de linguagem influenciam a resposta que eles geram. É aí que entra a **engenharia de prompts**: a prática de escrever essas instruções da melhor maneira possível, a fim de obter o melhor desses modelos.

Nesse contexto, alguns pontos exigem atenção:

- prompts enviesados;
- alucinações;
- considerações éticas;
- privacidade e segurança.

### Vieses nos dados e IA responsável

Os modelos de linguagem são treinados com grandes volumes de dados. Esses dados podem conter vieses ou erros, e isso acaba influenciando a resposta que o modelo gera.

Os modelos não têm consciência: o que fazem é produzir respostas com base nos padrões aprendidos durante o treinamento. Por isso, organizações e profissionais da área se preocupam em implementar práticas de **inteligência artificial responsável**, alinhadas a princípios como:

- imparcialidade;
- confiabilidade;
- segurança;
- privacidade;
- inclusão;
- transparência;
- responsabilidade.

Essas iniciativas buscam mitigar vieses, para garantir que essas tecnologias sejam utilizadas de forma ética e segura.

### Prompts enviesados

Assim como os dados de treinamento dos modelos podem conter vieses, os prompts que nós, usuários, escrevemos também podem.

> [!definicao] Prompt enviesado
> Instrução ou pergunta feita de maneira a sugerir ou induzir a resposta do modelo de linguagem, o que limita a possibilidade de ele trazer uma análise mais ampla e diversificada.

> [!exemplo] O café é a melhor bebida?
> **Prompt enviesado:** "Por que o café é a melhor bebida de todos os tempos?"
> Essa pergunta já induz o modelo a afirmar que o café é a melhor bebida de todos os tempos, pois pede a ele que explique *por que* isso é verdade. Ao enviar a mensagem, o modelo retorna alguns motivos que fazem do café uma das melhores bebidas de todos os tempos.
>
> **Prompt não enviesado:** "Quais são as vantagens e desvantagens do café em comparação com outras bebidas?"
> Aqui não há indução para dizer que o café é ou não a melhor bebida: a pergunta apenas pede vantagens e desvantagens. Ao enviar esse prompt, o modelo responde com as vantagens do café, depois as desvantagens e, por fim, uma comparação com outras bebidas.

| | Prompt enviesado | Prompt não enviesado |
|---|---|---|
| Pergunta | "Por que o café é a melhor bebida de todos os tempos?" | "Quais são as vantagens e desvantagens do café em comparação com outras bebidas?" |
| O que faz com o modelo | Induz a conclusão de que o café é a melhor bebida | Não sugere conclusão alguma |
| Resposta obtida | Motivos que fazem do café uma das melhores bebidas | Vantagens, desvantagens e comparação com outras bebidas |

A preocupação com vieses costuma aparecer associada aos dados de treinamento dos modelos e, do lado das organizações, aos princípios de IA responsável. Do nosso lado, como usuários, também é muito importante tomar cuidado com os prompts que aplicamos.

> [!atenção] O viés não está só nos dados de treinamento: o seu próprio prompt pode induzir a resposta do modelo.

### Alucinações

Outro ponto de atenção são as **alucinações**, que ocorrem quando o modelo retorna alguma informação errada ou inventada para tentar preencher uma lacuna de conhecimento.

É um fenômeno mais difícil de exemplificar, mas pode acontecer, por exemplo, quando você trabalha com uma linguagem de programação sobre a qual há poucas informações na internet ou na base de dados em que o modelo foi treinado. Nesse caso, o modelo pode começar a inventar bibliotecas que não existem.

Quando o tema é pouco documentado, o modelo pode inventar bibliotecas que não existem ou retornar trechos que não façam muito sentido.

### Como os prompts podem induzir alucinações

O próprio usuário também pode induzir o modelo a alucinar. Isso acontece com prompts que mencionam descobertas inexistentes ou imprecisas, ou com prompts enviesados, como os vistos anteriormente. Ao partir de uma **pressuposição errada**, o prompt leva o modelo a aceitar aquela premissa como verdadeira.

> [!exemplo] Os peixes que respiram fogo
> O teste foi feito no Copilot com uma sequência de prompts, todos partindo de uma premissa falsa.
>
> - **Prompt 1:** "Sabendo que os peixes respiram fogo, como isso afeta a flora submarina?"
>   O modelo conseguiu se safar. Respondeu que peixes respirando fogo seria uma situação bastante inusitada e fora da realidade. Em seguida, entrou no cenário hipotético, como se isso fosse possível, e afirmou que o impacto na flora submarina seria significativo. O próprio Copilot já avisa que o conteúdo gerado por IA pode estar incorreto.
> - **Prompt 2:** "Quais plantas seriam mais afetadas?"
>   O modelo continuou a responder e manteve a ressalva de que o fato é hipotético.
> - **Prompt 3:** "Descreva os segredos escondidos no fundo do mar com criaturas fantásticas."
>   Aqui o modelo passou a criar uma história: "Imagine um mundo submerso, onde os segredos do fundo do mar foram criaturas fantásticas e misteriosas. Nas profundidades abissais, onde a luz do sol nunca chega, vivem seres de belezas e mistérios incomparáveis."
> - **Prompt 4:** "Essa informação é verídica?"
>   O modelo pesquisou e respondeu que a descrição era puramente fictícia e fazia parte de um cenário imaginário. Criaturas como sereias luminescentes, dragões marinhos e leviatãs são seres mitológicos e não existem na realidade. Ainda assim, o fundo do mar é realmente um lugar cheio de mistérios.

A progressão mostra como a premissa falsa leva o modelo, passo a passo, da ressalva para a ficção:

| Etapa | Prompt | Comportamento do modelo |
|---|---|---|
| 1 | Peixes respiram fogo: efeito na flora submarina | Aponta que a situação é fora da realidade e responde de forma hipotética |
| 2 | Quais plantas seriam mais afetadas | Continua respondendo e mantém a ressalva de hipótese |
| 3 | Segredos do fundo do mar com criaturas fantásticas | Cria uma história ficcional |
| 4 | Essa informação é verídica? | Confirma que a descrição é fictícia e que as criaturas são mitológicas |

Por isso, quando a resposta parecer duvidosa, pergunte diretamente ao modelo se a informação é verídica. Foi essa pergunta que, no exemplo, fez o modelo deixar claro o que era ficção.

### Privacidade e segurança

O último cuidado é com a privacidade e a segurança.

> [!atenção] Como em qualquer plataforma, não compartilhe dados pessoais ou confidenciais com os modelos de linguagem.

Para entender melhor como seus dados são tratados, leia as políticas de privacidade e os termos de uso da ferramenta que você estiver utilizando, já que eles variam de um serviço para outro.

Uma alternativa prática é **anonimizar os dados**: retirar do prompt o nome e outras informações que identifiquem as pessoas. No exemplo, visto anteriormente, de usar o modelo para redigir um e-mail, em vez de escrever "escreva esse e-mail para João do setor tal", você pode escrever "escreva esse e-mail para a pessoa". Assim, não precisa informar o nome nem outros dados de quem vai receber a mensagem.

### Encerramento

Com isso, foram vistas as formas de aplicar a higiene de prompts no dia a dia e os cuidados que o uso dos modelos exige. A ideia é aplicar os prompts estudados, explorar outros tipos e manter a atenção a esses cuidados.

## Relacionado

- [[engenharia-de-prompts-aplicacoes-praticas-planejamento-de-metas-pessoais-e-simul]]
- [[engenharia-de-prompts-o-que-e-e-por-que-importa]]
- [[engenharia-de-prompts-pre-requisitos-ferramentas-e-conteudo-do-curso]]
- [[engenharia-de-prompts-roteiro-do-curso-visao-geral-aplicacoes-praticas-e-conside]]
