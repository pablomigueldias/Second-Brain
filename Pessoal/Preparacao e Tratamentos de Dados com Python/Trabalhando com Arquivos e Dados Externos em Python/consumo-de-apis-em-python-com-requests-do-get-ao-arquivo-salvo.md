---
titulo: "Consumo de APIs em Python com Requests: do GET ao arquivo salvo"
tags: [python, dados, estudo, fundamentos, caso-pratico, api]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 12
conceitos: [API (Application Programming Interface), Protocolo HTTP, Requisição GET, Biblioteca Requests, Parâmetros de URL, Código de status, Conversão de JSON para dicionário Python, Salvamento de dados da API em arquivo]
---

# Consumo de APIs em Python com Requests: do GET ao arquivo salvo

> [!resumo] Do que se trata
> A aula explica o que é uma API, como ela intermedeia a troca de dados entre sistemas e como o protocolo HTTP usa requisições como o GET para buscar informações. Em seguida, mostra como consultar uma API em Python com a biblioteca Requests, usando a Agify para estimar idades a partir de nomes e interpretando o código de status da resposta. Por fim, ensina a converter o JSON recebido em dicionário Python, acessar cada informação individualmente e salvar os dados em um arquivo.

## Para lembrar

- **API é uma interface que permite que diferentes sistemas se comuniquem: o programa faz a solicitação, e a API busca os dados e devolve a resposta.**
- **GET é o tipo mais comum de requisição HTTP e serve para buscar dados em um servidor.**
- **Na API Agify, o parâmetro `name` da URL define o nome cuja idade será estimada; para consultar outro nome, basta trocar esse valor.**
- **O código de status 200 indica que a requisição foi realizada com sucesso e que o servidor respondeu corretamente.**
- **A resposta da API geralmente vem em JSON e, depois de convertida para dicionário Python, cada informação é acessada como em qualquer outro dicionário.**

## O que esta nota responde

- Como faço para consultar uma API em Python com a biblioteca Requests?
- O que significa o código de status 200 na resposta de uma API?
- Como transformo o JSON que a API devolve em um dicionário Python e acesso cada informação?

## Conceitos

**API (Application Programming Interface)** · **Protocolo HTTP** · **Requisição GET** · **Biblioteca Requests** · **Parâmetros de URL** · **Código de status** · **Conversão de JSON para dicionário Python** · **Salvamento de dados da API em arquivo**

## Mapa da aula

| Assunto | Prova |
|---|---|
| APIs, HTTP e requisição GET | ▪▪ |
| Requests, GET/POST e exemplo Agify | ▪▪ |
| requests.get, status e JSON para dicionário | ▪▪ |
| Etapas, acesso por chaves e salvamento | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **API (Application Programming Interface)** | Interface que permite que diferentes sistemas se comuniquem entre si; é uma plataforma padronizada para que programas solicitem informações de outros sistemas. |
| **Protocolo HTTP** | Protocolo utilizado para a comunicação na internet. |
| **Requisição HTTP** | Mensagem enviada para um servidor pedindo algum tipo de informação ou ação. |
| **GET** | O tipo mais comum de requisição HTTP, usado para buscar dados em um servidor. |
| **Requests** | Biblioteca de Python que facilita o processo de enviar requisições e de receber as informações de volta. |
| **Código de status** | Número que acompanha a resposta e informa o que aconteceu com a requisição. |
| **Status 200** | Indica que a requisição foi realizada com sucesso e que o servidor respondeu corretamente, ou seja, conseguiu encontrar e retornar o que foi pedido. |
| **count** | O número de registros, ou seja, quantas ocorrências do nome foram utilizadas para calcular a estimativa de idade. |

## Pegadinhas

- GET busca informações; POST envia informações.
- resposta.status_code mostra o número que indica como a requisição terminou; resposta.text mostra o conteúdo que o servidor retornou.
- 200 significa que a requisição teve sucesso; 202 significa que a requisição foi aceita.
- A idade da Agify é uma estimativa com base no nome, não a idade real: para Isadora a API respondeu 56, e o correto seria 28.
- count não é a idade: é o número de registros do nome usados no cálculo; a idade estimada fica em age.
- A resposta pode vir como texto em formato JSON, não como dicionário: é preciso converter para acessar os dados pelas chaves.

## Teste-se

> [!question]- Qual a diferença entre GET e POST?
> GET serve para buscar informações. POST serve para enviar informações.

> [!question]- O que indica o código de status 200?
> Que a requisição foi realizada com sucesso e que o servidor respondeu corretamente, retornando o que foi pedido.

> [!question]- O que mostram resposta.status_code e resposta.text?
> resposta.status_code mostra o número que indica como a requisição terminou. resposta.text mostra o conteúdo que o servidor retornou.

> [!question]- Quais são as três etapas da consulta a uma API?
> O programa faz a requisição HTTP para o serviço online, recebe a resposta no formato JSON e converte o JSON para um dicionário Python.

> [!question]- Quais são as três chaves principais da resposta da Agify?
> name, o nome consultado; age, a idade estimada; e count, o número de registros usados para calcular a estimativa.

> [!question]- Como os dados da API são salvos em arquivo?
> O retorno da consulta fica na variável resposta e é salvo em dados. O conteúdo de dados vai para o arquivo dados_api.json com a função write.

## Conteúdo

### APIs: dados que vêm da internet

Depois de aprender a trabalhar com arquivos locais, como o TXT, o CSV e o JSON, o próximo passo é um pouco mais sofisticado. Muitos programas também utilizam dados que não estão armazenados diretamente no nosso computador: em muitos casos, as informações vêm de serviços disponíveis na internet. É nesse contexto que surgem as APIs.

> [!definicao] API (Application Programming Interface)
> Interface que permite que diferentes sistemas se comuniquem entre si. No fim das contas, é uma plataforma padronizada para que programas solicitem informações de outros sistemas.

Existem muitas APIs famosas disponíveis, que podem ser usadas para começar a praticar o que foi aprendido.

### Como uma API funciona

Em vez de acessar diretamente um banco de dados ou um arquivo específico, o programa faz uma solicitação a um serviço online. Esse serviço recebe o pedido, processa a requisição e retorna os dados solicitados. Dessa forma, os sistemas conseguem trocar informações de maneira mais organizada e segura.

> [!exemplo] A API como intermediária
> Podemos imaginar a API como uma espécie de intermediária entre dois sistemas. Um programa faz a pergunta; a API entende a solicitação, busca os dados necessários e devolve uma resposta. O programa então utiliza essas informações dentro da própria aplicação.

```mermaid
flowchart LR
    A["Programa faz a solicitação"] --> B["API entende o pedido"]
    B --> C["API busca os dados"]
    C --> D["API devolve a resposta"]
    D --> E["Programa usa os dados na aplicação"]
```

Esse tipo de comunicação é extremamente comum em aplicações modernas, e muitos serviços utilizam essa forma de requisição.

### O protocolo HTTP e as requisições

Já sabemos que a API permite que sistemas troquem informações. Falta entender como o programa realmente solicita esses dados. É aí que entra o **protocolo HTTP**, utilizado para a comunicação na internet.

Sempre que acessamos um site, enviamos uma solicitação para um servidor e recebemos uma resposta. O mesmo princípio vale para um programa que se comunica por meio de uma API.

> [!definicao] Requisição HTTP
> Mensagem enviada para um servidor pedindo algum tipo de informação ou ação.

A API recebe essa mensagem, processa o pedido e envia a resposta de volta para o programa que fez a solicitação.

### A requisição GET

Existem vários tipos de requisições HTTP, cada um com um objetivo específico. O mais comum é o **GET**, usado para buscar dados em um servidor.

Quando um programa faz uma requisição `GET` para uma API, ele está basicamente pedindo informações. O servidor processa esse pedido e retorna os dados solicitados.

Esses dados geralmente vêm em um formato que já conhecemos: o JSON. Por isso, depois de recebidos, eles podem ser interpretados e utilizados dentro do programa.

### Requisições em Python

Para realizar esse tipo de comunicação em Python, frequentemente utilizamos uma biblioteca. Essa é uma das grandes vantagens da linguagem: sempre há uma biblioteca ou um módulo que facilita o trabalho.

Em Python, sempre há uma biblioteca ou um módulo para facilitar o trabalho, e por isso a linguagem acaba nos desafiando a focar mais na lógica.

### A biblioteca Requests

A **Requests** é a biblioteca de Python que facilita o processo de enviar requisições e de receber as informações de volta. Com ela, o programa consegue:

- enviar uma solicitação para uma API;
- receber os dados retornados pelo serviço;
- trabalhar com essas informações dentro do código.

```mermaid
flowchart LR
    A["Programa em Python"] --> B["Requests envia a solicitação"]
    B --> C["API"]
    C --> D["Dados retornados"]
    D --> E["Uso dos dados no código"]
```

Isso permite que as aplicações acessem dados atualizados disponíveis na internet, como:

- informações do clima;
- preços de produtos;
- dados financeiros;
- qualquer outro serviço que ofereça uma API.

Ou seja, os dados não precisam estar em um arquivo no computador: eles estão online, e o programa os busca por meio de requisições.

### GET e POST

Dois tipos de requisição aparecem nesse processo, e a diferença está no sentido da informação:

| Requisição | Para que serve |
|---|---|
| `GET` | Buscar informações |
| `POST` | Enviar informações |

### Como consultar uma API na prática

#### Passo 1: importar a biblioteca

O primeiro passo é importar a Requests, com a instrução `import`. É ela que envia requisições para servidores e recebe as respostas de uma forma mais simples.

```python
import requests
```

#### Passo 2: definir a URL da API

Em seguida, criamos uma variável chamada `url`, que guarda o endereço da API que queremos acessar, ou seja, o lugar de onde virão as informações.

Existem diversas APIs na internet, e vale testar diferentes delas: a do Google Maps, a da Uber Eats, uma de criptomoedas ou a que você achar mais interessante.

### Exemplo: estimando idades com a Agify

A API usada neste exemplo é a **Agify**, que tenta estimar a idade de uma pessoa com base no nome informado.

No endereço da URL aparece o parâmetro `name`, preenchido com o nome Ana. É por meio desse **parâmetro** que dizemos à API o que queremos: nesse caso, uma estimativa de idade para o nome Ana.

Ao executar o código, aparece o número `200` e, junto dele, os dados retornados: o nome Ana, a idade (`age`) estimada em 54 e um campo `count`.

#### Testando outros nomes

Para consultar outro nome, basta trocar o valor do parâmetro `name`. Estes foram os resultados obtidos:

| Nome | Idade estimada | Observação |
|---|---|---|
| Ana | 54 | Nome do exemplo inicial |
| Isadora | 56 | A estimativa errou: a professora Isadora tem 28 anos |
| Bruno | 59 | Idade mais alta do que se esperava |
| Enzo | 61 | Surpreende, por ser considerado um nome recente |
| Isabelle | 37 | Também parece alta, pois o nome escrito dessa forma soa bem novo |

> [!atenção] O resultado é uma estimativa
> A Agify apenas tenta estimar a idade com base no nome. Por isso, o valor retornado pode ficar bem distante da idade real, como aconteceu com Isadora: a API respondeu 56, e o correto seria 28.

### Para praticar

A Agify é uma API divertida, boa para os primeiros testes. Teste o seu próprio nome e depois experimente APIs mais complexas. Quando o código estiver pronto, a sugestão da professora é compartilhá-lo no LinkedIn e marcá-la na publicação, porque ela gosta de ver os resultados.

### Enviando a requisição com `requests.get`

Neste exemplo, estamos estimando a idade da Isabelle, e para isso utilizamos a função `requests.get`, que recebe a URL. Esse comando envia uma **requisição do tipo GET** para o endereço especificado.

Como visto anteriormente, o método GET é utilizado para buscar dados no servidor. O resultado dessa busca é armazenado em uma variável, aqui chamada de `resposta`:

```python
resposta = requests.get(url)
print(resposta.status_code)
print(resposta.text)
```

Cada `print` mostra uma parte do que voltou do servidor:

- `resposta.status_code` mostra o número que indica como a requisição terminou. No exemplo, o valor foi `200`.
- `resposta.text` mostra o conteúdo que o servidor retornou, ou seja, as informações pedidas.

### O que significa o código de status

O **código de status** é o número que acompanha a resposta e informa o que aconteceu com a requisição. Existem muitos códigos, e cada número representa uma coisa diferente: uma requisição pode retornar um 200, outra pode retornar um 300, e assim por diante. Por isso, é comum encontrar um código e não saber o que ele significa.

> [!definicao] Status 200
> Indica que a requisição foi realizada com sucesso e que o servidor respondeu corretamente, ou seja, ele conseguiu encontrar e retornar o que foi pedido.

Também dá para testar a API com um nome bem diferente, como "Isabex". Nesse caso, ela não conseguiu estimar a idade.

#### Onde consultar os outros códigos

Para saber quais outros códigos existem, basta buscar na internet. Uma opção divertida é o site **Status Code Cats**, que explica com gatinhos o que significa cada um dos códigos de status.

Ele reúne os vários códigos, como o 101 e o 102, além destes:

| Código | Significado |
|---|---|
| 200 | OK: a requisição teve sucesso |
| 202 | A requisição foi aceita |
| 214 | A transformação foi aplicada |

Apesar da brincadeira, o site é bem informativo. Ao clicar em um código, aparecem a explicação e a fonte principal, além de outras fontes recomendadas para leitura e referência. Existem várias formas de aprender, e essa é uma das mais divertidas.

### Lendo os dados recebidos da API

Depois de fazer a requisição, o próximo passo é entender como utilizar os dados que chegam como resposta. A maioria das APIs retorna os dados no formato **JSON**, e foi o que aconteceu no exemplo.

O JSON já é um formato conveniente, porque representa as informações de forma estruturada e organizada. Mas é possível ir além e converter esses dados em algo que o programa consiga manipular diretamente.

#### Do texto JSON ao dicionário Python

Ao fazer uma requisição para uma API com a biblioteca `requests`, a resposta pode vir como texto. Esse texto está no formato JSON, mas pode ser convertido para uma estrutura de dados em Python: o **dicionário**.

```mermaid
flowchart LR
    A["Requisição à API com requests"] --> B["Resposta em texto, no formato JSON"]
    B --> C["Conversão para dicionário Python"]
    C --> D["Acesso aos dados pelas chaves"]
```

Com a conversão feita, cada informação representada pela API pode ser acessada por meio das chaves do dicionário. Isso permite que o programa trabalhe com os dados de forma estruturada, exatamente como em qualquer outro dicionário.

> [!exemplo] Campos que viram chaves
> Se a resposta da API contiver informações como nome, idade e quantidade de registros, esses campos se tornam chaves do dicionário.

Com os dados em um dicionário, o programa pode acessar cada valor individualmente, realizar cálculos, exibir informações e utilizar esses dados em outras partes da aplicação.

### As etapas da consulta a uma API

Quando um programa consulta uma API, o processo geralmente segue três etapas:

- o programa faz a requisição HTTP para o serviço online;
- ele recebe a resposta no formato JSON;
- o JSON é convertido para um dicionário Python, que pode ser manipulado.

```mermaid
flowchart LR
    A["Requisição HTTP ao serviço online"] --> B["Resposta em formato JSON"]
    B --> C["Conversão para dicionário Python"]
    C --> D["Dados prontos para manipular"]
```

### Acessando cada informação da resposta

Depois de converter a resposta da API para um dicionário, podemos acessar cada informação individualmente. Isso funciona da mesma forma que acessar valores de qualquer outro dicionário.

No exemplo anterior, a variável `dados` continha os resultados retornados pela API, já convertidos para um dicionário. Aqui, repetimos a consulta com o nome Ana. A diferença está na leitura: em vez de exibir o dicionário inteiro, buscamos cada valor pela sua chave, o que deixa o resultado em um formato mais apropriado.

Dentro desse dicionário existem três chaves principais:

| Chave | O que representa |
|---|---|
| `name` | O nome consultado, que a API retornou (no exemplo, Ana) |
| `age` | A idade estimada |
| `count` | O número de registros, ou seja, quantas ocorrências desse nome foram utilizadas para calcular a estimativa de idade |

Para exibir os valores, usamos um `print` para cada chave:

```python
print("Nome:", dados["name"])
print("Idade estimada:", dados["age"])
print("Número de registros:", dados["count"])
```

O primeiro comando imprime o nome, isto é, o valor associado à chave `name` do dicionário. O segundo mostra a idade e, por fim, o terceiro mostra o número de registros, que já conhecíamos como `count`.

Quando o programa é executado, cada uma dessas informações é exibida separadamente, de uma forma bem mais legível.

### Salvando os dados da API em um arquivo

Depois de coletar os dados da API, também queremos salvá-los em um arquivo. Assim, eles ficam disponíveis no nosso computador e podem ser usados, por exemplo, para criar relatórios.

O código para isso usa um recurso já conhecido, a função `write`. O processo é o seguinte:

- informamos o que queremos consultar e buscamos essas informações, guardando o retorno na variável `resposta`;
- salvamos o que ela retornar em uma nova variável, chamada `dados`;
- colocamos o conteúdo de `dados` dentro de um arquivo chamado `dados_api.json`, usando a função `write`, já bastante trabalhada anteriormente.
