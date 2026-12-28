---
titulo: "Encapsulamento em POO: acesso público, privado e a classe Conta"
tags: [programacao-orientada-a-objetos, python, conceitos, fundamentos, engenharia-de-software]
data: 2026-12-27
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 10
conceitos: [Encapsulamento, Acesso público, Acesso privado, Proteção dos dados de um objeto, Redução de escopo, Visibilidade no diagrama de classes, Diagrama de caso de uso, Validação em métodos]
---

# Encapsulamento em POO: acesso público, privado e a classe Conta

> [!resumo] Do que se trata
> A aula define encapsulamento como o agrupamento, em uma unidade, dos dados e dos métodos que os manipulam, e diferencia acesso público de acesso privado com a analogia da praça e da festa com convite. Mostra os benefícios de restringir o acesso, como a redução do escopo na busca por erros, usando o bug no cadastro de produtos de uma loja virtual e a classe Conta em diagramas de classes e de caso de uso. Explica por que o saldo deve ser privado e alterado só pelos métodos sacar e depositar, que concentram as validações, e compara esse controle com um banco físico, em que atores diferentes têm acessos diferentes.

## Para lembrar

- **Encapsulamento é agrupar, em uma unidade, os dados e os métodos que manipulam esses dados, restringindo o acesso direto e evitando modificações acidentais.**
- **No acesso público qualquer um pode usar o recurso; no acesso privado existe um contrato e só quem está autorizado acessa.**
- **Um atributo público pode ser alterado em qualquer parte do código; ao encapsulá-lo, a busca por um erro cai, no exemplo da aula, de 30 arquivos para dois métodos.**
- **Na classe Conta, o atributo saldo é privado e os métodos depositar e sacar são públicos, recebendo o parâmetro valor do tipo float.**
- **As validações do saque ficam no método sacar: com acesso direto ao saldo, o cliente poderia retirar o dinheiro sem decrementar o valor.**

## O que esta nota responde

- O que é encapsulamento e para que ele serve na orientação a objetos?
- Qual é a diferença entre acesso público e acesso privado?
- Por que o saldo de uma conta deve ser alterado só pelos métodos sacar e depositar?

## Conceitos

**Encapsulamento** · **Acesso público** · **Acesso privado** · **Proteção dos dados de um objeto** · **Redução de escopo** · **Visibilidade no diagrama de classes** · **Diagrama de caso de uso** · **Validação em métodos**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Conceito de encapsulamento e tipos de acesso | ▪▪ |
| Benefícios, classe Conta e saldo protegido | ▪▪ |
| Validações, atores e recapitulação | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Encapsulamento** | Ideia de agrupar, em uma unidade, os dados e os métodos que manipulam esses dados. Isso impõe restrições ao acesso direto a variáveis e métodos e pode evitar a modificação acidental de dados. |
| **Acesso público** | Qualquer um pode acessar e usufruir. |
| **Acesso privado** | Nem todo mundo pode acessar: existe um contrato para isso. |
| **Propriedades** | Uma forma de ter propriedades computadas, ou seja, variáveis computadas, dentro das classes e dos objetos Python. |

## Pegadinhas

- Encapsular não é proibir o acesso ao dado: é restringi-lo a métodos, um que lê e um que escreve o valor.
- Na classe Conta, o privado é o atributo saldo; os métodos depositar e sacar são públicos.
- No diagrama de classes, o sinal de menos (-) indica atributo privado, não operação de subtração nem valor negativo.
- Nem todo atributo precisa ser encapsulado: há cenários em que ele pode ser público sem problema.
- O depósito apenas adiciona dinheiro à conta, mas também precisa de validação: sem ela, o usuário poderia informar um valor negativo.
- Não ter saldo não impede sempre o saque: o método também verifica se há limite disponível de cheque especial.

## Teste-se

> [!question]- Para que serve o encapsulamento?
> Serve para proteger os dados de um objeto. Ele restringe o acesso direto a variáveis e métodos e pode evitar a modificação acidental de dados.

> [!question]- Qual é a diferença entre acesso público e acesso privado?
> No público, qualquer um pode acessar, como em uma praça. No privado, só acessa quem está autorizado, conforme um contrato, como em uma festa com convite.

> [!question]- Como o encapsulamento facilita achar o bug no preço do produto?
> Com o valor de venda público, seria preciso verificar cada um dos 30 arquivos. Com o dado encapsulado, basta olhar os dois métodos da classe que leem e escrevem o valor.

> [!question]- Quais recursos a classe Conta tem e qual é a visibilidade de cada um?
> Tem o atributo saldo, do tipo float, que é privado. Tem também os métodos depositar e sacar, que são públicos e recebem o parâmetro valor, do tipo float.

> [!question]- O que poderia acontecer no saque se o saldo tivesse acesso direto?
> O cliente poderia sacar seus R$ 100,00 e não decrementar a variável saldo. Assim, continuaria com o saldo mesmo já tendo sacado o dinheiro.

> [!question]- O que o método sacar verifica?
> Verifica se o cliente tem saldo para cobrir o valor do saque e se já não atingiu algum tipo de limite. Para quem não tem saldo, verifica se há limite disponível, como o de cheque especial.

## Conteúdo

### Objetivo e roteiro da aula

O objetivo é entender o que é o conceito de encapsulamento dentro da orientação a objetos e como utilizá-lo com a linguagem Python.

O pré-requisito é o conhecimento básico em Python: é preciso estar confortável com toda a parte fundamental da linguagem.

O conteúdo está dividido em três etapas:

- **Etapa 1: o que é encapsulamento.** Apresenta os conceitos envolvidos com orientação a objetos e encapsulamento, ainda sem falar de encapsulamento em Python.
- **Etapa 2: recursos públicos e privados.** Mostra o que são e como encaixá-los na prática, já com implementação em código Python.
- **Etapa 3: propriedades.** São uma forma de ter propriedades computadas, ou seja, variáveis computadas, dentro das classes e dos objetos Python.

### O que é encapsulamento

O **encapsulamento** é um dos conceitos fundamentais da programação orientada a objetos e serve para proteger os dados de um objeto.

> [!definicao] Encapsulamento
> Ideia de agrupar, em uma unidade, os dados e os métodos que manipulam esses dados.
> Isso impõe restrições ao acesso direto a variáveis e métodos e pode evitar a modificação acidental de dados.

Para evitar essas alterações acidentais, a variável de um objeto só pode ser alterada por meio de um método.

Por isso, falar de encapsulamento é falar de proteção aos dados de um objeto. Em vários cenários, não queremos que as variáveis sejam externalizadas, isto é, que o acesso a elas seja público.

### Acesso público e acesso privado

A diferença entre os dois tipos de acesso está em quem pode usar o recurso. No **acesso público**, qualquer um pode acessar e usufruir. Já no **acesso privado**, nem todo mundo pode acessar: existe um contrato para isso.

> [!exemplo] A praça pública e a festa com convite
> Uma praça pública pode ser usada por qualquer cidadão. Ele pode fazer uma caminhada e, se a praça tiver um parquinho, levar as crianças para brincar lá.
>
> Uma festa, ao contrário, exige convite. Provavelmente haverá um segurança na porta verificando: essa pessoa está autorizada a acessar o salão e entrar na festa? Sim ou não?

| Aspecto | Acesso público | Acesso privado |
|---|---|---|
| Quem pode acessar | Qualquer um | Só quem está autorizado |
| Condição para o acesso | Nenhuma | Existe um contrato |
| Exemplo no mundo real | Praça pública | Festa com convite e segurança na porta |

### Por que isso é interessante no seu programa

Restringir o acesso é útil porque um dado público pode ser alterado em qualquer parte do código. Um bug no cadastro de produtos de uma loja virtual ajuda a enxergar o problema.

> [!exemplo] O bug no cadastro de produtos
> Imagine uma loja virtual com cadastro de produtos. Você preenche o formulário e informa o valor do produto, mas, por algum motivo, ele é cadastrado com R$ 10 a menos:
>
> - um produto informado com o valor de R$ 20 é cadastrado com R$ 10;
> - um produto informado com o valor de R$ 30 passa a custar R$ 20.
>
> Obviamente, há um bug nesse fluxo de cadastro.

Trazendo a situação para os objetos, provavelmente existe uma classe produto e, dentro dela, o atributo valor de venda. Se esse atributo for público, ele pode ser alterado em qualquer parte do código.

Agora imagine que o código tenha uns 30 arquivos: um mexe com o carrinho de compra, outro faz o cadastro do produto, e assim por diante. Com o valor de venda público, qualquer um desses arquivos pode alterá-lo.

Com o valor de venda público, seria preciso verificar cada um desses 30 arquivos (o do carrinho de compra, o do cadastro de produto, o que lista os produtos na homepage) para ver se algum deles não está manipulando a variável de maneira incorreta.

Quando o dado é **encapsulado**, o acesso à variável de valor de venda fica restrito a métodos:

- um método que **lê** o valor da variável;
- um método que **escreve** o valor nessa variável.

Isso torna a verificação muito mais simples. Se há um problema na gestão de preço do produto, em vez de verificar os 30 arquivos que manipulam diretamente a variável, e em que pode estar acontecendo algum erro, basta olhar esses dois métodos dentro da classe.

### Benefícios do encapsulamento

O encapsulamento traz vários benefícios para o código:

- **Redução de escopo:** a busca por um erro cai de 30 arquivos para dois métodos. Só isso já valeria a pena.
- **Agrupamento semântico:** a classe gerencia, dentro dela, os dados que pertencem a ela.
- **Proteção:** o dado não fica exposto à manipulação direta.

### A classe Conta no diagrama de classes

Para visualizar a ideia, considere um diagrama de classes com uma classe só. Ele é um trecho de um diagrama maior, do qual foi extraída apenas a classe `Conta`, em versão simplificada, com um único atributo e dois métodos.

| Recurso | Tipo de recurso | Detalhe | Visibilidade |
|---|---|---|---|
| `saldo` | atributo | do tipo `float` | privado |
| `depositar` | método | recebe o parâmetro `valor`, do tipo `float` | público |
| `sacar` | método | recebe o parâmetro `valor`, do tipo `float` | público |

No diagrama de classes, a visibilidade é indicada por um caractere na frente do recurso. O que identifica o atributo privado é o sinal de menos (`-`). Os métodos públicos também têm um sinal próprio que os indica.

O que esse diagrama mostra é o encapsulamento: o acesso direto à variável `saldo` está restrito, e o seu valor só pode ser manipulado por meio de dois métodos:

- `depositar`, que soma valor ao saldo;
- `sacar`, que decrementa o valor do saldo.

### O mesmo cenário no diagrama de caso de uso

O diagrama de caso de uso deixa mais claro como isso funciona no mundo real. Nele há um ator, que é o dono da conta bancária, ou seja, o cliente do banco.

Esse cliente pode fazer a operação de saque e também a de depósito. O que ele não pode é acessar o saldo diretamente, sem passar por esses métodos.

```mermaid
flowchart LR
    A["Cliente do banco"] --> B["depositar"]
    A --> C["sacar"]
    B -->|"soma"| D["saldo (privado)"]
    C -->|"decrementa"| D
```

### Por que não liberar o acesso direto ao saldo

Se o acesso direto ao saldo fosse liberado, um usuário mal-intencionado poderia colocar um valor ali sem nenhuma pré-validação. O exemplo do saque mostra por que essas pré-validações são importantes.

> [!exemplo] O saque sem decremento
> O cliente quer sacar dinheiro e tem só R$ 100,00 de saldo.
>
> Como ele pode manipular o saldo diretamente, poderia sacar esses R$ 100,00 e não decrementar o valor da variável `saldo`.
>
> Resultado: ele continuaria com o saldo, mesmo já tendo sacado o dinheiro.

Por isso, todas as validações do saque são colocadas no escopo do método `sacar`. É ele que faz as diversas verificações, entre elas a de saber se o cliente tem o saldo que está querendo sacar.

O método de saque verifica se o cliente tem saldo total para cobrir o valor do saque e se já não atingiu algum tipo de limite. Verifica também o caso de quem não tem saldo, mas tem limite disponível de cheque especial, por exemplo, para fazer o saque.

### Por que o depósito também precisa de validação

Com o depósito acontece a mesma coisa: sem verificação, o usuário poderia informar um valor negativo para depositar.

> [!exemplo] O depósito com valor negativo
> Suponha uma conta com saldo de zero reais. O usuário faz um depósito de -100 e, depois, outro de -300.
> No exemplo da aula, o saldo passa a ser positivo, de +400.

Por isso, toda a lógica de acesso ao dado fica encapsulada nestes dois métodos: sacar e depositar. Embora o depósito apenas adicione dinheiro à conta, ele também tem verificações, um conjunto de operações que precisa ser feito.

### A comparação com um banco físico

Em um banco real, o cliente pode ir ao caixa e depositar um envelope com dinheiro. O valor não é aceito sem conferência: o banco precisa abrir o envelope, processá-lo e validar o que foi informado na tela do caixa. O valor eletrônico deve corresponder às cédulas que estão dentro do envelope.

```mermaid
flowchart LR
    A["Cliente informa o valor na tela"] --> B["Deposita o envelope"]
    B --> C["Banco abre o envelope"]
    C --> D["Processa e valida o valor"]
    D --> E["Valor eletrônico corresponde às cédulas"]
```

### Atores diferentes, acessos diferentes

O ator dessa interação não precisa ser o cliente. Ele também poderia ser o gerente do banco ou o operador do caixa físico, dentro da agência.

Nesse caso, o acesso às operações de sacar e depositar dinheiro em uma conta é diferente, porque esse ator não é o titular da conta.

### O que o encapsulamento traz para o código

O **encapsulamento** deixa o código muito mais dinâmico e seguro, porque os dados dos atributos não ficam expostos diretamente, de forma aberta.

> [!atenção] Nem todo atributo precisa ser encapsulado
> Existem cenários em que os atributos podem ser públicos sem problema. Neles, não é preciso implementar toda uma camada para proteger os dados, porque isso simplesmente não faz sentido.

### Recapitulação

A aula tratou destes pontos:

- o conceito de encapsulamento e o seu papel dentro da orientação a objetos;
- a representação, na UML, de atributos privados e públicos dentro de uma classe;
- a representação do acesso ou da restrição de atores a casos de uso, trazendo a ideia do encapsulamento.

Os dois últimos pontos foram mostrados em dois diagramas, no final da aula. A próxima aula, na etapa 2, trata de recursos públicos e privados.
