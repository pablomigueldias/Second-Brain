---
titulo: "IA restrita: aprendizado por reforço, veículos autônomos e aplicações na saúde e na agricultura"
tags: [ia, machine-learning, redes-neurais-artificiais, conceitos, caso-pratico, veiculos-autonomos]
data: 2026-12-29
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 14
conceitos: [Inteligência artificial restrita, Aprendizado por reforço, Recompensa positiva e negativa, Redes neurais, Veículos autônomos, Detecção do mosquito da dengue por sensor, Cão-guia robótico, Sensoriamento em veículos]
---

# IA restrita: aprendizado por reforço, veículos autônomos e aplicações na saúde e na agricultura

> [!resumo] Do que se trata
> A aula apresenta a inteligência artificial restrita, sua inspiração na inteligência natural, o aprendizado por reforço baseado em recompensas e o papel dos neurônios e redes neurais. Em seguida mostra aplicações em veículos autônomos, como o carro Carina, o caminhão e os tratores agrícolas, incluindo o acidente com a Ana Maria Braga. Por fim, aborda a detecção do mosquito da dengue, o laser no lugar de pesticida na agricultura, o cão-guia robótico e o sensoriamento em veículos.

## Para lembrar

- **No aprendizado por reforço, o comportamento desejado é premiado e o indesejado recebe uma resposta negativa; na IA, a recompensa é apenas um valor, como +1 ou -1.**
- **As redes de reconhecimento de imagens foram baseadas no comportamento cerebral de um gato, e não no de um humano.**
- **Tratores autônomos protegem a saúde do tratorista, que passaria o dia todo aplicando pesticida.**
- **A armadilha da dengue atrai o mosquito com dióxido de carbono, puxa-o com um fluxo de ar e o analisa por um sensor que verifica o batimento das asas.**
- **Um cão-guia real leva cerca de 4 anos para ser treinado, custa em torno de R 50 mil e trabalha de 3 a 4 anos, enquanto a proposta do cão robótico era custar em torno de R 2.000.**

## O que esta nota responde

- Como funciona a recompensa no aprendizado por reforço em uma IA?
- Para que servem os veículos autônomos em carros, caminhões e tratores?
- Quais problemas do cão-guia real o cão-guia robótico tenta resolver?

## Conceitos

**Inteligência artificial restrita** · **Aprendizado por reforço** · **Recompensa positiva e negativa** · **Redes neurais** · **Veículos autônomos** · **Detecção do mosquito da dengue por sensor** · **Cão-guia robótico** · **Sensoriamento em veículos**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Aprendizado por reforço e redes neurais | ▪▪ |
| Veículos autônomos e detecção da dengue | ▪ |
| IA na saúde, agricultura e acessibilidade | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Aprendizado por reforço** | Aquele em que se aprende a partir de uma recompensa: o comportamento desejado é premiado, e o indesejado recebe uma resposta negativa. |
| **Recompensa na IA** | Um valor, positivo (+1) ou negativo (-1), e nada além disso. |
| **Redes neurais** | São a base dos sistemas inteligentes; a ideia é aplicar o comportamento cerebral a algoritmos que se comportam da mesma maneira, só que de forma matemática. |
| **Carina** | Carro robótico inteligente de navegação autônoma, com a capacidade de andar sem motorista; foi o primeiro projeto de carro autônomo da América Latina. |
| **Cão-guia robótico** | Robô criado para ajudar deficientes visuais, dando suporte a pessoas que não têm condições de comprar um cão-guia real. |

## Pegadinhas

- As redes de reconhecimento de imagens foram baseadas no comportamento cerebral de um gato, não no de um humano; já as técnicas de aprendizado são muito próximas do que acontece com a gente.
- No aprendizado por reforço, a IA não ganha um prêmio concreto como o biscoito do cachorro: ela recebe só um valor, +1 ou -1.
- O carro do acidente com a Ana Maria Braga não era o Carina, e sim o projeto de outra equipe; o adesivo da USP estava lá porque a universidade dava consultoria.
- No acidente com a Ana Maria Braga, o carro desceu a rampa quando o piloto automático foi desligado, não enquanto estava ligado; o freio de mão estava solto.
- O dióxido de carbono atrai o mosquito, o fluxo de ar o puxa para a armadilha e o sensor o identifica pelo batimento das asas.
- Quem transmite zika, dengue e chikungunya são as fêmeas do mosquito, não os machos.

## Teste-se

> [!question]- Como funciona a recompensa no aprendizado por reforço aplicado à IA?
> A IA recebe um valor: +1 quando faz o que se esperava e -1 quando faz o que não se queria.

> [!question]- Como o trabalho se divide entre motorista e caminhão autônomo em uma viagem longa?
> Durante a viagem, o motorista dorme no banco de trás e o caminhão segue sozinho. Na chegada ao local de descarga, o motorista assume o controle para as manobras mais delicadas e estaciona.

> [!question]- O que o sensor da armadilha consegue diferenciar pelo batimento das asas?
> Se é um mosquito da dengue ou outro mosquito, e se é fêmea ou macho. Isso importa porque são as fêmeas que transmitem as doenças.

> [!question]- Qual é a vantagem de usar laser no lugar de pesticida?
> Não é preciso aplicar veneno e, por isso, o alimento não é contaminado. O laser queima a praga detectada.

> [!question]- Por que o cão-guia robótico precisa reconhecer entradas de cadeira de rodas?
> Porque ele se move sobre rodas e precisa usar essa entrada para subir. As rodas são a deficiência do projeto, principalmente em lugares irregulares.

> [!question]- Que sensores são usados para reconhecer o ambiente em veículos?
> Câmeras, radares a laser e radares magnéticos.

## Conteúdo

### Inteligência artificial restrita

O objetivo desta aula é trabalhar com a **inteligência artificial restrita**, usando alguns exemplos para entender melhor o envolvimento da inteligência artificial com a tecnologia no mundo atual.

A aula passada tratou de aprendizado. Como não basta falar de aprendizado sem mostrar como ele acontece, o ponto de partida aqui é um exemplo muito utilizado na inteligência artificial: o aprendizado por reforço.

### A inspiração na inteligência natural

Tudo o que acontece atualmente na inteligência artificial foi baseado na nossa inteligência ou na de algum outro animal.

As redes de reconhecimento de imagens, usadas para reconhecer faces, por exemplo, foram baseadas no comportamento cerebral de um gato, e não no de um humano. Já as técnicas de aprendizado são muito próximas do que acontece com a gente.

### Aprendizado por reforço

O **aprendizado por reforço** é aquele em que se aprende a partir de uma recompensa: o comportamento desejado é premiado, e o indesejado recebe uma resposta negativa.

> [!exemplo] O treinamento do cachorro
> Para ensinar um cachorro a dar a patinha, rolar, sentar ou buscar uma bolinha, você o treina com base no reforço:
> - se ele faz o que você quer, ganha um biscoito;
> - se ele faz o que você não quer, leva um sermão: você chama a atenção dele para que não faça mais isso;
> - se ele não faz nada, você também não faz nada.
>
> É assim que o animal entende o que você está querendo. Ele percebe que, se busca a bolinha, ganha um biscoito; se dá a patinha, também ganha um biscoito.

Essa é a base do aprendizado por reforço, e ela também vale para pessoas.

> [!exemplo] A promessa dos pais
> Muita gente já aprendeu por reforço graças a uma promessa dos pais: "se você passar de ano, ganha sua bicicleta" ou "se você passar de ano, ganha seu videogame".
>
> Você se esforçava para aprender porque sabia que não podia repetir de ano; caso contrário, o seu sonho ia por água abaixo.

#### Como a recompensa funciona na IA

Na inteligência artificial, a recompensa também está muito presente, mas não é tão divertida: a IA não ganha videogame, bicicleta nem biscoito. Ela ganha um **valor**, positivo ou negativo, e não há nada além disso.

| Comportamento | Resposta para o cachorro | Resposta para a IA |
|---|---|---|
| Fez o que se esperava | Biscoito | Valor 1 positivo (`+1`) |
| Fez o que não se queria | Sermão | Valor 1 negativo (`-1`) |

### Neurônios e redes neurais

A inteligência artificial é baseada em neurônios. Como visto na trilha de machine learning, as **redes neurais** são a base dos sistemas inteligentes.

A ideia é aplicar o comportamento cerebral a algoritmos que se comportam da mesma maneira, só que de forma matemática. Por meio do treinamento, esses neurônios têm um comportamento capaz de gerar inteligência.

### Aplicação em veículos autônomos

Os veículos autônomos, área de atuação do professor, são um exemplo de aplicação da inteligência artificial. Entre as várias aplicações atuais, ela permite:

- fazer um veículo andar sem motorista;
- detectar obstáculos;
- ajudar um motorista.

> [!exemplo] O projeto Carina
> O Carina, projeto do qual o professor faz parte, foi o primeiro projeto de carro autônomo da América Latina. O nome significa "carro robótico inteligente de navegação".

O nome **Carina** significa carro robótico inteligente de navegação autônoma, e esse carro tem a capacidade de andar sem motorista.

### Para que serve um carro sem motorista

Um carro autônomo atende, antes de tudo, quem não tem a capacidade de dirigir, como um deficiente visual.

Ele também pode ser usado em serviços como o Uber. É natural questionar essa utilidade, já que o Uber tem motorista. Mas quem garante que ele é um bom motorista? Para trabalhar no serviço, ele precisa ter carteira de motorista e recebe avaliações, mas nada disso impede que exerça a função de forma insegura. Por isso, a própria Uber tenta solucionar o problema por meio de sistemas de suporte autônomo.

### O acidente com a Ana Maria Braga

Uma pergunta frequente é se o Carina foi o carro autônomo que atropelou a Ana Maria Braga. Não foi: era o projeto de outra equipe. O carro tinha um adesivo da USP porque, na época, a universidade dava consultoria para aquele projeto.

> [!exemplo] O que aconteceu de fato
> Não foi bem um atropelamento. A sequência foi esta:
> - o carro estava em uma rampa, e o professor que o apresentava deixou o freio de mão solto;
> - como o piloto automático estava ligado, o carro não desceu;
> - o professor entrou no carro e desligou o piloto automático;
> - o carro então desceu a rampa com a porta aberta, e a porta bateu na Ana Maria Braga.

### Veículos autônomos na área agrícola

Também foram desenvolvidos projetos para a área agrícola, como tratores autônomos e drones. Um desses tratores navega o dia todo na plantação sem tratorista.

Pode parecer que isso apenas tira o trabalho do tratorista, mas o motivo é a saúde: a pessoa passaria o dia todo aplicando pesticida, o que gera impacto para ela. Por isso, o sistema autônomo é mais seguro.

### O caminhão autônomo

O projeto em que o professor trabalhou mais diretamente foi o do caminhão, o primeiro caminhão autônomo não só do Brasil, mas da América Latina. Ele permite que o motorista vá para o banco de trás e durma durante a viagem.

Isso traz mais segurança. Há motoristas que tomam medicamentos ou drogas para se manter acordados ao volante. Quando o efeito acaba, o motorista dorme dirigindo e provoca um acidente.

Já com o sistema autônomo, em uma viagem de 40 horas, por exemplo, o trabalho se divide assim:

- **Durante a viagem:** o motorista dorme no banco de trás e o caminhão segue sozinho.
- **Na chegada ao local de descarga:** o motorista assume o controle para as manobras mais delicadas, como subir uma rampa, e estaciona o caminhão.

> [!exemplo] A analogia do piloto automático de avião
> O sistema do caminhão segue a mesma ideia do piloto automático de um avião. O piloto precisa estar ali, mas também precisa descansar. Em viagens muito longas, ele dorme enquanto o avião segue no piloto automático.

### Detecção do mosquito da dengue

Outro projeto desenvolvido na USP, na época do doutorado do professor, foi o do professor Gustavo Batista: um sistema que usa sensores para detectar focos do mosquito da dengue.

Atualmente, as equipes de busca procuram os focos visitando todas as casas. Isso é ineficiente, porque, enquanto a equipe está em um lugar, o foco está em outro. Com o sistema, o sensor detecta onde há mosquito da dengue e informa a localização dos focos no celular dessas pessoas.

A captura do mosquito acontece em etapas: ele é atraído pelo dióxido de carbono para uma espécie de gaiolinha e, depois, é puxado por um fluxo de ar, como o de um cooler.

```mermaid
flowchart LR
    A["Dióxido de carbono atrai o mosquito"] --> B["Mosquito chega à gaiolinha"]
    B --> C["Fluxo de ar puxa o mosquito"]
    C --> D["Sensor detecta o mosquito"]
    D --> E["Celular da equipe recebe o local do foco"]
```

Depois de atraído pelo dióxido de carbono, o mosquito é puxado para dentro da armadilha por um fluxo de ar, como o de um cooler de computador. Ali, um sensor verifica o **batimento das asas** e, a partir dele, consegue diferenciar:

- se é um mosquito da dengue ou outro mosquito;
- se é fêmea ou macho.

Essa segunda distinção é importante porque são as fêmeas que transmitem doenças como a zika, a dengue e a chikungunya. É, portanto, um tipo de IA ajudando na área da saúde.

```mermaid
flowchart LR
    A["Dióxido de carbono atrai o mosquito"] --> B["Fluxo de ar puxa o mosquito"]
    B --> C["Sensor verifica o batimento das asas"]
    C --> D["Identifica se é o mosquito da dengue e se é fêmea ou macho"]
    D --> E["Informa os focos no celular das pessoas"]
```

### IA na agricultura: laser no lugar de pesticida

Outra aplicação é um robô da Alemanha, da Carbon Robots, voltado ao combate de pragas. Em vez de aplicar pesticidas, o sistema detecta onde está a praga e a queima com laser.

A vantagem é que não é preciso aplicar veneno e, por isso, o alimento não é contaminado: o laser queima a praga e o problema está resolvido.

### Cão-guia robótico

O cão-guia robótico é um robô criado para ajudar deficientes visuais. O professor o desenvolveu com seu aluno Marcelo, em um projeto junto com a Red Bull. O objetivo é dar suporte a pessoas que não têm condições de comprar um cão-guia real.

#### Os problemas do cão-guia real

O cão-guia real tem limitações de treinamento, de preço e de tempo de trabalho:

- **Treinamento demorado:** leva cerca de 4 anos.
- **Baixo aproveitamento:** a maioria dos cães não fica boa para a tarefa, pela questão da obediência. Se o cachorro vê um gato, por exemplo, pode sair correndo e arrastar o deficiente visual.
- **Preço alto:** um cão-guia custa em torno de R$ 50 mil, enquanto a proposta do cão robótico era custar em torno de R$ 2.000.
- **Tempo de trabalho curto:** ele trabalha de 3 a 4 anos. Depois disso, começa a ficar velho, perde olfato, audição e visão, e não consegue mais ajudar o deficiente.

Há também o problema da quantidade. Na época em que o professor pesquisou, havia no Brasil cerca de 8 milhões de deficientes visuais com cegueira completa, segundo ele se recorda, e apenas 30 cães-guia. É muito pouco, e por isso essa é uma área que merece a ajuda da tecnologia.

#### Como o robô funciona

O cão robótico foi desenvolvido com uma IA para reconhecer objetos, como:

- cães;
- entradas de cadeira de rodas;
- orelhões.

O reconhecimento da entrada de cadeira de rodas tem um motivo específico: o robô se move sobre rodas e, por isso, precisa usar essa entrada para subir.

> [!atenção] A limitação do robô com rodas
> As rodas são a deficiência do projeto: trazem vários problemas, principalmente para andar em lugares irregulares. Em um projeto futuro, o robô precisa ter patas para subir escadas e guias.

### Sensoriamento em veículos

Na área de veículos, a inteligência artificial permite reconhecer o que existe no ambiente. Para isso, o sensoriamento utilizado envolve:

- câmeras;
- radares a laser;
- radares magnéticos.

### Fechamento da aula

Esta aula apresentou aplicações de inteligência artificial no dia a dia. A próxima trata das aplicações industriais da inteligência artificial.

---

## Revisão da transcrição

> [!quote]- 1 frase(s) descartadas como ruído de vídeo (inscrição, saudação, despedida)
> - Um abraço.
