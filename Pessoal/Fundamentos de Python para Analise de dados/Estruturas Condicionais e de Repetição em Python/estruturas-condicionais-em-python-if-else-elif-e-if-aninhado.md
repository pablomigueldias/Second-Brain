---
titulo: "Estruturas Condicionais em Python: if, else, elif e if Aninhado"
tags: [python, fundamentos, algoritmos, conceitos, caso-pratico]
data: 2026-12-21
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 22
conceitos: [Estrutura condicional, Fluxo de controle, Expressão lógica, if simples, if/else, elif, if aninhado, Bloco de código]
---

# Estruturas Condicionais em Python: if, else, elif e if Aninhado

> [!resumo] Do que se trata
> A aula define estruturas condicionais como desvios no fluxo de controle de um programa Python, acionados quando uma expressão lógica é atendida. Ela apresenta o if simples, o if/else e o if/elif/else com exemplos de saque bancário e de maioridade para tirar a CNH, testados no VS Code. Por fim, mostra o if aninhado, uma condicional dentro de outra, aplicado a um banco que trata de forma diferente a conta normal (com cheque especial) e a conta universitária, e explica como lidar com o caso em que nenhuma condição é atendida usando else e elif.

## Para lembrar

- **Estrutura condicional é a que permite desviar o fluxo de controle do programa quando determinadas expressões lógicas são atendidas.**
- **O if simples tem um único desvio, o if/else tem dois e serve quando a condição só pode ser verdadeira ou falsa, e o if/elif/else atende mais de dois casos, cada um com sua expressão lógica.**
- **O else não basta quando é preciso testar mais uma condição antes de entrar em outro bloco: se o if falha, o programa entra direto no else, sem novo teste, e por isso se usa o elif.**
- **No saque, saldo igual ao valor pedido deve liberar a operação: use saldo >= saque para sacar e saldo \< saque (não \<=) para saldo insuficiente.**
- **If aninhado é uma condicional dentro de outra: dentro de um bloco if ou elif cabe um conjunto completo de if, elif e else, como o if externo que decide o tipo de conta e os internos que decidem se o saque é possível.**

## O que esta nota responde

- Qual a diferença entre if, if/else e if/elif/else em Python e quando usar cada um?
- Por que o else não resolve quando preciso testar mais uma condição, e como o elif resolve isso?
- Como funciona um if aninhado, por exemplo para tratar tipos de conta e saque com cheque especial?

## Conceitos

**Estrutura condicional** · **Fluxo de controle** · **Expressão lógica** · **if simples** · **if/else** · **elif** · **if aninhado** · **Bloco de código**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Estruturas condicionais e if simples | ▪▪ |
| Dois if, if/else e elif | ▪▪ |
| elif e exemplo CNH no VS Code | ▪▪ |
| elif na CNH e aninhamento | ▪▪ |
| If aninhado e testes do banco | ▪▪ |
| Tratar condições não atendidas com else | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Estruturas condicionais** | Estruturas que permitem um desvio do fluxo de controle do programa quando determinadas expressões lógicas são atendidas. |
| **if simples** | Forma mais simplificada de fazer um teste em Python. Cria uma estrutura condicional simples, composta por um único desvio: testa a expressão lógica e, se ela for verdadeira, executa o bloco de código do if. |
| **if / else** | Se a expressão lógica testada no if for verdadeira, o bloco de código do if é executado. Caso contrário, o bloco de código do else é executado. |
| **elif** | Forma contraída de else if ("senão se") usada no Python. É um else que testa uma outra condição: se a condição anterior falhar, o programa verifica esta antes de seguir adiante. |
| **Estruturas condicionais aninhadas** | Estruturas if, elif e else colocadas dentro do bloco de código de outras estruturas if, elif e else. |
| **If aninhado** | Uma estrutura condicional colocada dentro de outra. Dentro de um bloco if (ou elif) pode haver um novo conjunto completo de if, elif e else. |

## Pegadinhas

- O Python não usa a escrita else if; escreve-se elif.
- O else não testa nenhuma condição: se o if falha, o programa entra direto no else. Para testar outra condição antes, usa-se elif.
- Saldo insuficiente se testa com saldo \< saque, não com saldo \<= saque. Se o saldo for igual ao saque, o saque é permitido.
- Conta que não é normal não é necessariamente universitária, porque o banco pode ter outros tipos (Sênior, Black). Por isso a conta universitária é testada com elif, não com else.
- Sem else, quando nenhuma condição é atendida, o programa não exibe nada e apenas termina a execução.
- Não existe número máximo de elif. Mas cada elif a mais deixa o código mais complexo de ler.

## Teste-se

> [!question]- Quantos desvios têm o if, o if/else e o if/elif/else?
> O if tem um desvio, o if/else tem dois e o if/elif/else tem mais de dois.

> [!question]- Quando usar elif em vez de else?
> Quando, antes de entrar em outro bloco, é preciso testar mais uma condição. O else entra direto sem testar nada.

> [!question]- No teste 2 do banco (saldo 2.000, saque 2.500, cheque especial 450, conta normal), o que acontece sem o else?
> O programa não exibe nada, pois saldo mais cheque especial dá 2.450, menos que o saque, e esse caso não foi tratado. Com o else, aparece "Não foi possível realizar o saque, saldo insuficiente".

> [!question]- Que diferença a conta normal tem em relação à universitária no exemplo?
> A conta normal tem cheque especial, de 450 reais no exemplo. A universitária é mais simples: se há saldo, o saque é feito; se não há, não é feito.

> [!question]- No exemplo da CNH com idade especial 17, o que o elif exibe?
> Se a idade for igual à idade especial, exibe que a pessoa pode fazer as aulas teóricas, mas não as práticas.

> [!question]- O que vai no else final do exemplo do banco quando o tipo de conta não é reconhecido?
> Uma mensagem dizendo que o sistema não reconheceu esse tipo de conta e pedindo que o usuário entre em contato com o gerente.

## Conteúdo

## Estruturas condicionais em Python

O objetivo desta aula é entender o que são as estruturas condicionais e como utilizá-las dentro de um programa Python.

Como pré-requisito, é preciso ter o Python e o VSCode instalados e configurados na máquina.

A aula está dividida em três etapas:

| Etapa | Assunto |
|---|---|
| 1 | `if`, `if else` e `elif` |
| 2 | `if` aninhado |
| 3 | `if` ternário |

### O que são estruturas condicionais

> [!definicao] Estruturas condicionais
> Estruturas que permitem um desvio do fluxo de controle do programa quando determinadas expressões lógicas são atendidas.

As **estruturas condicionais** servem para os casos em que o programa precisa tomar uma ação dependendo de alguma condição. Quando essa situação aparece, é a estrutura condicional que permite executar ou não aquela ação.

> [!exemplo] Tirar a habilitação no Brasil
> No Brasil, para tirar a habilitação (CNH), a pessoa precisa ser maior de idade, e uma pessoa é maior de idade quando atinge 18 anos.
> Um programa que verifica se o usuário pode tirar a habilitação precisa incluir essa condição: verificar se a idade do usuário é maior ou igual a 18.
> Se a condição for atendida, o programa prossegue e deixa o usuário preencher o cadastro, tirar a carteira, fazer as aulas e assim por diante.
> Caso contrário, o programa pode mostrar uma mensagem na tela informando que ele ainda não pode tirar a habilitação e, por exemplo, calcular quanto tempo falta para que ele possa tirá-la.

### O `if` simples

O `if` simples é a forma mais simplificada de fazer um teste em Python. Ele cria uma **estrutura condicional simples**, composta por um único desvio, usando a palavra reservada `if`.

O funcionamento é o seguinte: o comando testa a expressão lógica e, em caso de retorno verdadeiro, as ações presentes no bloco de código do `if` são executadas.

```mermaid
flowchart LR
    A["Expressão lógica"] --> B{"Verdadeira?"}
    B -- "Sim" --> C["Executa o bloco do if"]
    B -- "Não" --> D["Segue o programa"]
    C --> D
```

#### Exemplo: saque bancário

Neste exemplo, o programa define um saldo de `2000` na variável `saldo` e pede ao usuário que informe o valor do saque, guardado em `saque`. Em seguida, o programa faz dois testes:

- se `saldo >= saque`, ou seja, se o saldo em conta for maior ou igual ao valor que se quer sacar, mostra a mensagem de que está realizando o saque;
- se `saldo < saque`, ou seja, se o saldo for menor que o valor do saque, mostra a mensagem de saldo insuficiente e não deixa o usuário sacar.

Quando o saldo é igual ao valor do saque, o programa entra na primeira condição e realiza o saque.

> [!atenção] O exemplo original testava saldo insuficiente com `saldo <= saque`. O ideal é usar apenas `<`: se o saldo for igual ao saque, o saque deve ser permitido, e esse caso já está coberto pela primeira condição (`saldo >= saque`).

Esse é um programa bem simples: não há lógica para efetivamente sacar o dinheiro e diminuir o valor do saldo. A intenção é apenas exemplificar a ideia do `if`.

#### Exemplo: maioridade para a habilitação

O exemplo da habilitação também pode ser escrito com `if`. Para isso, define-se uma variável, ou uma constante, com a maioridade no Brasil igual a `18`. Depois, o programa pergunta a idade do usuário e verifica se a idade é maior ou igual à constante de maioridade (`idade >= MAIOR_IDADE`).

Se a idade for maior ou igual à constante de maioridade que definimos, o programa exibe a mensagem de que o usuário pode tirar a habilitação. Logo abaixo vem uma segunda condição, o inverso da primeira: se a idade for menor que a maioridade, o programa exibe a mensagem de que ele não pode tirar a habilitação.

Esse exemplo mostra que é possível criar vários `if` em sequência. Se o programa entrar no primeiro, exibe a mensagem correspondente. Se não entrar, segue adiante, chega ao segundo `if` e entra nele. Funciona, mas existe um jeito melhor de fazer isso: a instrução `if`/`else`.

### Estrutura condicional com dois desvios: `if` e `else`

O `if`/`else` cria uma **estrutura condicional com dois desvios**. Antes havia um desvio só; agora há dois caminhos possíveis. Para isso usamos as palavras reservadas `if` e `else`.

> [!definicao] `if` / `else`
> Se a expressão lógica testada no `if` for verdadeira, o bloco de código do `if` é executado. Caso contrário, o bloco de código do `else` é executado.

O exemplo do saque, agora simplificado, mostra a diferença. A parte de cima não muda em relação ao exemplo anterior: o saldo continua igual a 2.000 e o programa pergunta ao usuário o valor do saque. O que muda é o teste. Em vez de dois `if` seguidos, há um único teste:

- se o saldo for maior ou igual ao saque, o saque é realizado;
- senão, o programa exibe a mensagem de saldo insuficiente.

```python
saldo = 2000
# saque recebe o valor informado pelo usuário
if saldo >= saque:
    # realiza o saque
else:
    print("Saldo insuficiente")
```

Se o saldo não é maior ou igual ao saque, ele só pode ser menor. Por isso não há necessidade de escrever outro `if` embaixo: basta colocar um desvio de controle para quando a condição não for atendida. Esse é justamente o caso em que devemos usar o `else`.

A condição é simples e só pode ser verdadeira ou falsa. Se for verdadeira, o programa entra no `if`. Se for falsa, entra no `else`.

### Mais de dois desvios: `elif`

Em alguns cenários queremos mais de dois desvios. Para isso existe a palavra reservada `elif`.

O `elif` traz uma nova expressão lógica, que é testada. Se o resultado for verdadeiro, o bloco de código do `elif` é executado. Não existe um número máximo de `elif` que podemos usar.

> [!atenção] Evite criar grandes estruturas condicionais, pois elas aumentam a complexidade do código.

O exemplo agora é diferente, com uma variação maior de casos: a resposta não é simplesmente verdadeiro ou falso. O programa pede ao usuário que informe uma opção:

- `1` para sacar;
- `2` para extrato.

A entrada digitada é convertida para inteiro e armazenada na variável `opcao`. Em seguida:

- se a opção for igual a 1, o usuário quer sacar: o programa pergunta a quantia e o código continua a partir dali;
- se a opção 1 não for atendida, o programa não vai direto para um "senão". Ele verifica mais uma vez, porque a opção pode ser, por exemplo, o número 2, que é o extrato. Daí o `elif opcao == 2`, que exibe o extrato;
- se não for nem a opção 1 nem a opção 2, o programa cai no desvio `else` e exibe uma mensagem.

```python
opcao = int(input())
if opcao == 1:
    # pergunta a quantia a sacar e continua o código
elif opcao == 2:
    # exibe o extrato
else:
    # exibe uma mensagem
```

```mermaid
flowchart LR
    A["Lê opcao"] --> B{"opcao == 1?"}
    B -- "sim" --> C["Sacar"]
    B -- "não" --> D{"opcao == 2?"}
    D -- "sim" --> E["Exibir extrato"]
    D -- "não" --> F["else: mensagem"]
```

### Comparação das três formas

| Forma | Desvios | Quando usar |
|---|---|---|
| `if` | um | executar um bloco só se a condição for verdadeira |
| `if` / `else` | dois | a condição é verdadeira ou falsa, sem terceira possibilidade |
| `if` / `elif` / `else` | mais de dois | há vários casos possíveis, cada um com sua expressão lógica |

E aí eu dou uma mensagem fechando o programa, informando que a opção é inválida.

### Quando o `else` não basta: o `elif`

O programa nem sempre se resume a uma decisão binária, como "é ou não é maior de idade" ou "o saldo é ou não é maior". Pode haver um desvio em que, antes de entrar em outro bloco, é preciso **testar mais uma condição**.

Nesse caso não dá para usar o `else`. Quando a condição do `if` não é atendida, o programa entra direto no `else`, sem testar mais nada. Para testar outra condição antes, usa-se o "else if", ou seja, o "senão se".

> [!definicao] elif
> Forma contraída de *else if* ("senão se") usada no Python. É um `else` que testa uma outra condição: se a condição anterior falhar, o programa verifica esta antes de seguir adiante.

O Python não usa a escrita `else if`. Em vez dela, escreve-se **`elif`**.

No exemplo do menu, se a primeira condição falha, o programa testa a seguinte: senão, se `opção` for igual a 2; senão, se for igual a 3; senão, se for igual a 4. Podem existir quantos `elif` forem necessários para testar as condições do programa. Se nenhuma delas for atendida, o fluxo cai no `else`.

```mermaid
flowchart LR
    A["if: primeira condição"] -->|"falhou"| B["elif opção == 2"]
    B -->|"verdadeiro"| C["Exibe o extrato"]
    B -->|"falhou"| D["outros elif (3, 4...)"]
    D -->|"nenhum atendido"| E["else: opção inválida"]
```

### Exemplo no VS Code: sistema de CNH

Para praticar, crie no VS Code um arquivo novo chamado "estruturas condicionais" e salve-o. O primeiro exemplo é o da maioridade: um sistema que diz se a pessoa pode tirar a CNH.

#### Primeira forma: dois `if` independentes

Os passos são estes:

- defina a variável `maioridade` com o valor 18;
- pergunte a idade ao usuário com `input` e converta a resposta para inteiro com `int`;
- teste se a idade é maior ou igual à maioridade e, se for, exiba que a pessoa pode tirar a CNH;
- teste também se a idade é menor que a maioridade e, nesse caso, exiba que ela ainda não pode tirar a CNH.

O código pode ter quantos `if` forem necessários.

```python
maioridade = 18
idade = int(input("Informe sua idade: "))
if idade >= maioridade:
    print("Maior de idade, pode tirar a CNH")
if idade < maioridade:
    print("Ainda não pode tirar a CNH")
```

Ao executar, o programa pergunta a idade. Com 28 anos, a saída é "Maior de idade, pode tirar a CNH", porque 28 é maior que a maioridade, 18. Com uma idade menor que 18, a saída é "Ainda não pode tirar a CNH".

> [!exemplo] Ligações da fonte no VS Code
> Durante o exemplo, o professor desliga no VS Code o recurso de ligações da fonte, mudando a configuração para falso. Com isso, o sinal `>=` passa a aparecer com seus dois símbolos. O recurso é visual: serve para descansar a vista, porque você não precisa enxergar dois símbolos, e faz diferença no dia a dia. O assunto não é aprofundado na aula porque é uma configuração de editor e foge do escopo do Python, mas vale saber que ele existe.

#### Segunda forma: `if` com `else`

A segunda forma usa o mesmo `if`, mas acrescenta a instrução `else`. Continua-se testando se a idade informada é maior ou igual à idade mínima, que é a maioridade, igual a 18. Se não for, o programa entra no bloco de baixo.

```python
if idade >= maioridade:
    print("Maior de idade, pode tirar a CNH")
else:
    print("Ainda não pode tirar a CNH")
```

| Forma | Como decide |
|---|---|
| Dois `if` | Cada condição é testada separadamente: `idade >= maioridade` e depois `idade < maioridade` |
| `if` com `else` | Testa só `idade >= maioridade`; se não for atendida, entra direto no `else` |

Ao executar de novo, agora com uma idade menor, o programa exibe que a pessoa não pode tirar a CNH. A mensagem aparece duas vezes, porque as duas versões do código estão no mesmo arquivo.

O programa exibe as duas mensagens de "não pode tirar", e a estrutura de cima foi mantida justamente para mostrar que o comportamento das duas é exatamente igual. Ao informar uma idade igual a 18, o programa executa conforme esperado. Esse foi o primeiro exemplo.

### A estrutura `elif`

O segundo exemplo usa o `elif`, a forma do Python para encadear uma nova condição depois do `if`.

Para praticar, o exemplo da CNH ganha uma regra a mais, baseada em uma **idade especial**. Essa regra não existe na vida real: ela serve só para ser codificada no exemplo. A idade especial começa valendo `12`.

A partir da estrutura anterior, o programa passa a perguntar:

- a idade é maior ou igual à maioridade? Então pode tirar a CNH;
- senão, a idade é igual à idade especial? Então pode fazer as aulas teóricas, mas não pode fazer as aulas práticas;
- caso contrário, não pode tirar a CNH.

```python
if idade >= maioridade:
    print("Pode tirar a CNH")
elif idade == idade_especial:
    print("Pode fazer aulas teóricas, mas não pode fazer aulas práticas")
else:
    print("Não pode tirar a CNH")
```

| Idade do usuário | Resultado |
|---|---|
| 18 anos ou mais | Pode tirar a CNH |
| Igual à idade especial | Pode fazer as aulas teóricas, mas não as práticas |
| Qualquer outra | Não pode tirar a CNH |

```mermaid
flowchart LR
    A["Idade informada"] --> B{"idade >= maioridade?"}
    B -- "sim" --> C["Pode tirar a CNH"]
    B -- "não" --> D{"idade == idade especial?"}
    D -- "sim" --> E["Só aulas teóricas"]
    D -- "não" --> F["Não pode tirar a CNH"]
```

Para a regra ficar mais realista, a idade especial passa de `12` para `17`.

> [!exemplo] Por que 17 anos
> Faltando um ano para completar 18, a pessoa já pode antecipar as aulas teóricas. Quando completar 18 anos, ela só precisa fazer a parte prática, porque a teórica ela já passou.

Ao executar o programa novamente e informar `17` direto, a saída mostra três mensagens:

- primeiro "não pode", vinda do `if` da estrutura de cima;
- depois outro "não pode", vindo do `else` dessa mesma estrutura;
- por fim, na nova estrutura, o programa entra no `elif` e exibe "pode fazer aulas teóricas, mas não pode fazer aulas práticas".

É possível ter quantos `elif` forem necessários: a quantidade não importa para o Python.

> [!atenção] O código cresce a cada novo fluxo. Cada `elif` acrescentado é mais coisa para enxergar e entender visualmente, e o programa fica cada vez mais complexo de ler.

### Estruturas condicionais aninhadas

> [!definicao] Estruturas condicionais aninhadas
> Estruturas `if`, `elif` e `else` colocadas dentro do bloco de código de outras estruturas `if`, `elif` e `else`.

Ou seja, é possível ter um `if` dentro de outro `if`. No exemplo da CNH, a condição era a idade ser maior ou igual a 18, guardado na variável da maioridade. Dentro daquele `if`, uma vez que a condição é atendida, poderia haver outro `if`.

O exemplo agora simula um banco que tem dois tipos de conta: a **conta universitária** e a **conta normal**, que é uma conta corrente comum. Uma variável indica se a conta é normal.

Se a conta for normal, o programa faz duas verificações:

- se o saldo é maior ou igual ao valor do saque, há saldo suficiente e o saque é liberado;
- senão, se o saque é menor ou igual ao saldo mais o cheque especial, o saque é realizado com sucesso usando o recurso do cheque especial.

A conta normal tem, portanto, o recurso de cheque especial. Já a conta universitária é mais simples: se há saldo, o saque é feito; se não há saldo, não é feito.

Quando a conta não é normal, o programa verifica se ela é universitária.

Não se vai direto para o `else`, porque dentro do banco pode existir outro tipo de conta. Neste exemplo são tratadas duas, a conta normal e a universitária, mas o banco poderia ter também uma conta Sênior ou uma conta Black, que é um tipo de conta específico daquele banco. Por isso a segunda condição não é um simples desvio para "qualquer conta que não seja normal": ela é específica para a conta universitária.

> [!atenção] Use `elif`, e não `else`, para testar a conta universitária
> Se a conta não é normal, isso não quer dizer que ela seja universitária: o banco pode ter outros tipos (Sênior, Black etc.). Por isso a verificação da conta universitária usa `elif`, com uma condição própria.

Dentro do `elif` da conta universitária vem uma nova verificação: se o saldo for maior ou igual ao saque, o saque é liberado; se não for, o programa informa que o saldo é insuficiente.

### O `if` aninhado

> [!definicao] If aninhado
> Uma estrutura condicional colocada dentro de outra. Dentro de um bloco `if` (ou `elif`) pode haver um novo conjunto completo de `if`, `elif` e `else`.

No exemplo do banco, o `if` de fora decide o **tipo de conta**, e os testes de dentro decidem se o **saque** pode ser feito:

```mermaid
flowchart LR
    A["Conta normal?"] -- "sim" --> B["saldo >= saque?"]
    B -- "não" --> C["saldo + cheque especial >= saque?"]
    C -- "não" --> G["Não foi possível realizar o saque"]
    A -- "não" --> D["Conta universitária?"]
    D -- "sim" --> E["saldo >= saque?"]
    E -- "sim" --> F["Saque realizado com sucesso"]
    E -- "não" --> H["Saldo insuficiente"]
```

### Testando o exemplo

Para não misturar com os exemplos anteriores, o código vai para um arquivo novo, dedicado à estrutura condicional aninhada. Antes de executar é preciso criar as variáveis. O primeiro cenário é o de uma conta normal:

```python
conta_normal = True
conta_universitaria = False
saldo = 2000
saque = 500
cheque_especial = 450
```

O cheque especial de 450 reais é o limite a mais que o banco fornece numa conta normal básica. Como a conta é normal, ela não é universitária.

**Primeiro teste.** Com saldo de 2.000, saque de 500 e cheque especial de 450, o programa exibe "Saque realizado com sucesso", porque o saldo cobre o saque.

**Segundo teste.** O saque passa para 2.500 reais e a conta continua normal. Agora o saldo é menor que o saque, então o primeiro teste falha e o programa tenta a condição do cheque especial. Ela também falha: saldo mais cheque especial dá 2.450 reais, menos que os 2.500 do saque.

Ao executar, o programa **não exibe nada**. Isso acontece porque não há nenhum tratamento para o caso em que nenhuma das condições é atendida. A correção é acrescentar um `else` com uma mensagem informando que o saque não foi possível. O saldo sozinho não bastou, e o saldo somado ao cheque especial também não:

```python
else:
    print("Não foi possível realizar o saque, saldo insuficiente")
```

Executando de novo, a mensagem aparece corretamente. Fica assim mais um exemplo de `if`, `elif` e `else` colocados dentro de uma estrutura `if`, isto é, de um `if` aninhado.

**Terceiro teste.** O exemplo é invertido para a conta universitária: `conta_normal` passa a ser `False` e `conta_universitaria` passa a ser `True`. Com saldo de 2.000 e saque de 2.500, o resultado é "Saldo insuficiente". Aqui a decisão é direta, porque a conta universitária não tem cheque especial: ou há saldo, ou o saque é negado.

**Quarto teste.** Com o saque trocado para 1.500, o saldo de 2.000 é suficiente, e o programa exibe "Saque realizado com sucesso".

| Teste | Tipo de conta | Saldo | Saque | Cheque especial | Resultado |
|---|---|---|---|---|---|
| 1 | Normal | 2.000 | 500 | 450 | Saque realizado com sucesso |
| 2 | Normal | 2.000 | 2.500 | 450 | Nada exibido sem o `else`; com ele, "Não foi possível realizar o saque, saldo insuficiente" |
| 3 | Universitária | 2.000 | 2.500 | — | Saldo insuficiente |
| 4 | Universitária | 2.000 | 1.500 | — | Saque realizado com sucesso |

### Quando nenhuma condição é atendida

O último caso a testar é aquele em que as duas condições são falsas. O programa não entra no primeiro bloco nem no segundo, por isso não exibe mensagem nenhuma: apenas termina a execução, porque essa situação não foi tratada.

### Tratando o caso com `else`

Para que o usuário não fique sem resposta, acrescenta-se um `else` ao final da estrutura. Nele vai uma mensagem informando que o sistema não reconheceu o tipo de conta e pedindo que o usuário procure o gerente:

`O sistema não reconheceu esse tipo de conta. Entre em contato com o seu gerente.`

### Estendendo a estrutura com `elif`

A estrutura também pode crescer para atender outros tipos de conta. Para isso, basta incluir um novo `elif`, por exemplo para uma conta especial, antes do `else`. Assim, cada tipo de conta reconhecido ganha o seu próprio bloco, e o `else` continua cobrindo qualquer tipo que o sistema não reconheça.

## Relacionado

- [[estruturas-condicionais-em-python-simples-compostas-e-aninhadas]]
- [[estruturas-de-controle-e-operadores-em-scilab]]
- [[estruturas-condicionais-e-operadores-logicos-em-algoritmos]]
- [[operadores-variaveis-e-estruturas-de-controle-em-algoritmos]]

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Python 3 → Python`
