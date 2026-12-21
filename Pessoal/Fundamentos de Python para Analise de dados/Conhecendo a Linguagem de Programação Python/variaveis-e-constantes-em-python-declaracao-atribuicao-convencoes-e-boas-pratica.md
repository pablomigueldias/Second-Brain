---
titulo: "Variáveis e Constantes em Python: Declaração, Atribuição, Convenções e Boas Práticas de Nomenclatura"
tags: [python, variaveis, fundamentos, conceitos, linguagens-de-programacao]
data: 2026-12-21
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 21
conceitos: [Variável, Constante, Atribuição de valor, Tipagem automática, Convenção, Mutável × imutável, Snake case, Nomes sugestivos]
---

# Variáveis e Constantes em Python: Declaração, Atribuição, Convenções e Boas Práticas de Nomenclatura

> [!resumo] Do que se trata
> A aula define variáveis como valores que podem mudar durante a execução do programa, usando o exemplo do saldo de um caixa eletrônico, e mostra como declará-las em Python, inclusive várias na mesma linha, e como alterar seu valor por nova atribuição. Explica que o Python define o tipo automaticamente a partir do valor atribuído e que não tem palavra reservada para constantes, que são indicadas por convenção escrevendo o nome todo em maiúsculo. Também apresenta boas práticas de nomenclatura, como usar snake case e nomes sugestivos em vez de nomes curtos ou abreviados, com demonstração no VS Code.

## Para lembrar

- **Em Python não se declara o tipo da variável: o interpretador o define a partir do valor atribuído, por isso não é possível criar uma variável sem atribuir um valor.**
- **Várias variáveis podem ser declaradas na mesma linha separando nomes e valores por vírgula: age, name = 23, "Guilherme".**
- **Python não tem palavra reservada para constantes; por convenção, um nome todo em maiúsculo indica uma constante, cujo valor não deve ser alterado.**
- **Em Python, use snake case para nomes de variáveis, como limite_saque_diario = 1000.**
- **Nomes curtos e abreviados como A, lin ou di dificultam a leitura; nomes sugestivos dizem por si só o que a variável guarda.**

## O que esta nota responde

- Como declarar uma constante em Python se a linguagem não tem palavra reservada para isso?
- Por que em Python não dá para criar uma variável sem atribuir um valor?
- Qual padrão de nomenclatura devo usar para nomes de variáveis em Python?

## Conceitos

**Variável** · **Constante** · **Atribuição de valor** · **Tipagem automática** · **Convenção** · **Mutável × imutável** · **Snake case** · **Nomes sugestivos**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Definição e declaração de variáveis | ▪▪ |
| Mutabilidade e constantes em Python | ▪▪ |
| Convenção de constantes e snake case | ▪▪ |
| Nomes sugestivos, constantes e prática | ▪▪ |
| Abreviações, constantes não impostas, atribuição múltipla | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Variável** | Valor que pode sofrer alterações no decorrer da execução do programa. Ele nasce com um valor e não precisa permanecer com o mesmo durante a execução. |
| **Constante** | Nasce com um valor e permanece com ele até o final da execução do programa. O seu valor é imutável. |
| **Mutabilidade** | O registro pode ser alterado, ou seja, o valor muda durante a execução. |
| **Convenção** | Um combinado, um acordo popular entre programadores. Não é imposto pela linguagem, mas todo mundo conhece e segue. |
| **Snake Case** | Padrão de nomes em que todo espaço em branco entre as palavras é substituído por underline (_). O nome vem de snake (cobra), porque o underline lembra uma cobrinha deitada. |
| **Manutenibilidade** | Facilidade de dar manutenção no código. Nomes sugestivos aumentam a manutenibilidade. |

## Pegadinhas

- Escrever o nome em maiúsculo não torna o valor imutável: o interpretador trata a constante como variável comum e permite alterá-la sem erro.
- Python não tem palavra reservada para constantes, ao contrário de Java (final) e de outras linguagens (const).
- Em Python não se declara o tipo da variável, porque o interpretador o define pelo valor atribuído. Por isso não é possível criar uma variável sem atribuir valor.
- O padrão de nomes em Python é snake case (taxa_juros), não taxaJuros, que é outro padrão usado em outras linguagens.
- Nomes curtos e abreviados (lin, di) não deixam o código mais legível; na prática acontece o contrário. A exceção é quando faz sentido de fato usar x ou a.
- Definir e sobrescrever usam a mesma sintaxe: na primeira vez é declaração, nas seguintes o valor é substituído.

## Teste-se

> [!question]- Qual a diferença entre variável e constante?
> A variável pode mudar de valor durante a execução, ou seja, é mutável. A constante nasce com um valor e termina a execução com ele, ou seja, é imutável.

> [!question]- Como se indica uma constante em Python?
> Por convenção, escrevendo o nome todo em maiúsculo, em snake case, como ABS_PATH ou DEBUG. A linguagem não tem palavra reservada para isso.

> [!question]- O interpretador impede a alteração de uma constante em Python?
> Não. Ele a trata como variável comum, a alteração é uma sintaxe válida e o código executa normalmente.

> [!question]- Como o Python determina o tipo de uma variável?
> No momento da atribuição, o interpretador examina o valor atribuído e define o tipo a partir dele. Por exemplo, age = 23 referencia um objeto do tipo inteiro.

> [!question]- Como ficaria "total da compra" em snake case?
> total_da_compra, com cada espaço substituído por underline.

> [!question]- Por que usar nomes sugestivos como limite_diario_saque em vez de A?
> Porque quem lê entende na hora o que a variável guarda, sem precisar estudar a lógica. Isso aumenta a manutenibilidade do código, inclusive para o próprio autor no futuro.

## Conteúdo

## Variáveis e constantes em Python

Esta aula apresenta o que são variáveis e constantes e como usá-las em Python.

### Pré-requisitos

- Python instalado;
- VS Code.

### O que são variáveis

Em uma linguagem de programação, alguns valores podem mudar enquanto o programa executa. Esses valores se chamam **variáveis**: começam com um valor, mas não precisam manter esse mesmo valor até o fim da execução.

> [!definicao] Variável
> Valor que pode sofrer alterações no decorrer da execução do programa. Ele nasce com um valor e não precisa permanecer com o mesmo durante a execução.

Imagine um código que armazena o valor `10`. Mais abaixo, por algum motivo, esse valor precisa mudar: deixa de ser `10` e passa a ser `20`, `15` ou `30`. O caixa eletrônico abaixo torna essa ideia mais concreta.

> [!exemplo] O caixa eletrônico
> Considere um programa para um caixa eletrônico:
> - o usuário chega e identifica a conta bancária, informando senha, número da conta e agência;
> - quando o programa começa, o saldo desse usuário é de 1.000 reais;
> - o usuário informa quanto quer sacar, por exemplo 100 reais;
> - o programa processa a operação de saque, conta as cédulas e as entrega ao usuário;
> - ao final, o saldo exibido na tela já não é 1.000, e sim 900 reais.
>
> O saldo é uma informação variável. Quando o usuário entrou no sistema, valia 1.000. Depois de uma operação, passou a valer 900.

Quando uma operação altera um valor dessa forma, o valor fica guardado em uma variável.

### Declarando variáveis em Python

No exemplo abaixo há duas variáveis: `age`, com o valor `23`, e `name`, com o valor `Guilherme`.

```python
age = 23
name = "Guilherme"
```

Python também permite declarar várias variáveis em uma única linha. Basta separá-las por vírgula. O código abaixo tem o mesmo efeito do anterior:

```python
age, name = 23, "Guilherme"
```

### Tipo de dado e atribuição obrigatória

Em Python não é preciso declarar o tipo de dado da variável, porque a linguagem o define automaticamente. Por isso, também não é possível criar uma variável sem atribuir um valor a ela.

No exemplo, `age` é do tipo inteiro. Quem lê o código percebe isso porque `23` é um número inteiro. O interpretador chega à mesma conclusão no momento da atribuição: ele examina o valor atribuído à variável e, a partir desse valor, determina o tipo.

### Alterando o valor de uma variável

Para mudar o valor de uma variável, basta atribuir a ela um novo valor. É o que acontece no caixa eletrônico: o usuário começa com um saldo, saca um valor, esse valor é debitado do total e o saldo passa a ter um novo valor.

Ele vai questionar qual é esse valor: é um inteiro, um float, um boolean? Ou seja, qual é o tipo dele? No caso de `age`, o valor é do tipo inteiro. O interpretador registra, então, que `age` referencia um objeto do tipo inteiro.

Com `name` acontece o mesmo processo, mas o objeto referenciado é do tipo string.

### Alterando o valor de uma variável

Para alterar o valor de uma variável, basta atribuir um novo valor a ela.

No exemplo, `age` começa com `28` e `name` com `"Guilherme"`. Mais adiante no algoritmo, depois de exibir essas informações, `age` recebe `27` e `name` recebe `"Giovanna"`:

```python
age = 28
name = "Guilherme"
print(age, name)
age = 27
name = "Giovanna"
print(age, name)
```

Na segunda exibição, o programa mostra os novos valores de `name` e de `age`. É assim que funciona a modificação de valores dentro das variáveis.

### Constantes

Assim como as variáveis, as constantes servem para armazenar valores e têm as mesmas características. A diferença está no que acontece com esse valor ao longo da execução.

> [!definicao] Constante
> Uma constante nasce com um valor e permanece com ele até o final da execução do programa. O seu valor é imutável.

### Mutável × imutável

Para entender o que significa "imutável", volte ao exemplo de `age` e `name`. Essas variáveis são **mutáveis**, porque seus valores mudam durante a execução. `age` começou com `28`, mas depois do `print` recebeu um novo valor e passou a valer `27`. Da mesma forma, `name` deixou de ser `"Guilherme"` e passou a ser `"Giovanna"`. Isso é **mutabilidade**: o registro pode ser alterado.

Se `age` fosse uma constante, não seria possível alterar seu valor. Uma vez que `age` vale `28`, o programa termina a execução com `28`, e a linguagem não permitiria a nova atribuição. Com `name` seria igual: `"Guilherme"` terminaria como `"Guilherme"`, sem permitir outro valor.

Por isso se diz que uma constante não é variável. Ela é constante, ou seja, **imutável**, já que imutável é o contrário de mutável.

| | Variável | Constante |
|---|---|---|
| Armazena valores | Sim | Sim |
| Aceita nova atribuição | Sim | Não |
| Valor ao fim da execução | Pode ser diferente do inicial | O mesmo com que nasceu |
| Característica | Mutável | Imutável |

### Python não tem constantes

Python não tem constantes. Isso significa que não existe uma palavra reservada para declará-las, ao contrário do que acontece em Java.

Em Java, é possível declarar `age` como `final`. Se o programador tentar atribuir outro valor a essa variável, o próprio compilador acusa erro e avisa que `age` é uma variável `final`, que não pode ser alterada:

```java
final int age = 28;
age = 27;
```

A segunda linha não compila. Outras linguagens também têm uma palavra reservada para isso, a `const`.

> [!atenção] Em Python, nem o tipo da variável é declarado ao interpretador: não se diz que uma variável é inteira ou string. Da mesma forma, não existe palavra reservada para dizer que ela é uma constante.

Mesmo assim, é preciso de uma forma de indicar que algo é constante em Python, porque dentro de um programa faz sentido que alguns valores realmente não sejam alterados.

Nesses casos, não queremos alterar o valor da variável: queremos que ela seja imutável. Se o valor começa com 28, ele deve terminar o programa com 28. Para isso, o Python usa uma **convenção**: escrever o nome todo em maiúsculo.

### Constantes por convenção

> [!definicao] Convenção
> Um combinado, um acordo popular entre programadores. Não é imposto pela linguagem, mas todo mundo conhece e segue.

Todo programador Python sabe que, se uma variável foi definida com o nome todo em maiúsculo, ela não é uma variável: é uma **constante**. Por ser constante, seu valor não deve ser alterado. Ela é declarada no início do programa e permanece igual até o fim.

#### Exemplos de constantes

A aula traz quatro exemplos:

- `ABS_PATH`: o caminho absoluto para algum lugar;
- `DEBUG`: uma flag que indica se o programa roda em modo de debug;
- `STATES`: uma lista de estados;
- `AMOUNT`: um valor qualquer.

Cada um deles é constante por um motivo:

| Constante | O que guarda | Por que não deve mudar |
|---|---|---|
| `ABS_PATH` | Caminho para uma pasta | Depois que o programa começou, o caminho não muda, e o programa não é responsável por alterá-lo. Mudar esse caminho durante a execução não faz sentido. |
| `DEBUG` | Modo de execução | Se o programa começa em modo de debug, deve terminar em modo de debug. Se começa no modo não debug, isto é, no modo produtivo, deve permanecer nesse estado. |
| `STATES` | Lista de estados | É um conjunto de valores que não queremos mudar. |
| `AMOUNT` | Um valor qualquer | É um valor que não queremos mudar. |

### Boas práticas para escrever código em Python

#### Nomes em Snake Case

A primeira boa prática é muito importante: o padrão de nomes em Python deve ser o **Snake Case**.

> [!definicao] Snake Case
> Padrão de nomes em que todo espaço em branco entre as palavras é substituído por underline (`_`). O nome vem de *snake* (cobra): o underline lembra uma cobrinha deitada.

Quando um nome tem palavras separadas por espaço, como "total de produtos no estoque", cada espaço é substituído por underline. Alguns exemplos:

- "total de produtos no estoque" → `total_de_produtos_no_estoque`
- "total da compra" → `total_da_compra`
- "valor total" → `valor_total`
- "taxa juros" → `taxa_juros`

Existem diversos outros padrões. Com o mesmo `taxa_juros`, por exemplo, outro padrão escreve "taxa" todo em minúsculo, o "J" em maiúsculo e o resto em minúsculo, o que resulta em `taxaJuros`. Em Python, porém, o padrão usado é o Snake Case.

#### Nomes sugestivos

A segunda boa prática, também muito importante, é escolher nomes sugestivos.

> [!exemplo] O sistema bancário
> Imagine um código que implementa um algoritmo bancário: calcula saque e depósito, consulta e exibe o extrato para o usuário e implementa o cheque especial. Existem vários métodos, e cada método tem uma lógica. Dentro do saque, por exemplo, é preciso verificar se há saldo para sacar e em que horário o saque está sendo feito.

pode sacar a quantidade que está pedindo, se o valor não excede o limite de saque da pessoa e qual é o tipo da conta. Uma simples operação de saque bancário reúne todas essas regras.

### Nomes sugestivos para variáveis

Dar **nome sugestivo** a uma variável significa escolher um nome que diga, por si só, o que ela guarda. Essa é uma boa prática da programação em geral, não só de Python.

> [!exemplo] A variável `A`
> Imagine que o limite diário de saque é R$ 500 e você guarda esse valor numa variável chamada `A`. Quem for ler o código vai encontrar `A` e não vai associar facilmente que ela representa o limite diário de saque. Essa pessoa terá de ler o código e entender a lógica para descobrir, e isso consome um tempo considerável do dia do programador.
>
> Se a mesma variável se chamar `limite_diario_saque`, quem lê entende na hora que se trata do limite diário de saque e já passa para a próxima linha. Assim o código é compreendido muito mais facilmente.

Por isso se diz que nomes sugestivos aumentam a **manutenibilidade** do código, ou seja, tornam muito mais fácil dar manutenção nele.

### Mesmo que só você mexa no código

Alguém pode pensar que, se só ele trabalha naquele código e só ele vai dar manutenção, isso não importa. Ainda assim vale fazer o exercício de lembrar do que você mesmo escreveu ao longo do tempo:

| Tempo desde que o código foi escrito | Dificuldade para lembrar dele |
|---|---|
| Algumas horas | Muito fácil, porque você acabou de fazer daquele jeito |
| Um dia | Um pouco mais difícil |
| Uma semana | Mais difícil |
| Um mês | Bem difícil |
| Mais de um mês | Praticamente impossível, se você não tiver contato diário com aquele código |

A ideia é sair do curso fazendo grandes códigos, trabalhando em grandes bases de código e construindo seus próprios produtos em Python. Por isso é importante levar essa regra para a vida: **sempre dê nomes sugestivos às suas variáveis**.

### Constantes em maiúsculo

Por fim, mas não menos importante, o nome das constantes vai todo em maiúsculo. Além de seguir o snake case, uma constante tem o nome escrito inteiro em letras maiúsculas.

> [!atenção] O Python não tem como declarar que algo é constante, isto é, uma variável cujo valor não pode mudar. Nele só existem variáveis. O nome em maiúsculo é uma convenção para contornar esse "problema".

### Na prática, no VS Code

Para ver as boas práticas e o funcionamento do código, cria-se um novo arquivo chamado `variaveis_e_constantes`. O nome do arquivo também segue o snake case.

Primeiro, define-se um nome e uma idade e imprime-se os dois:

```python
nome = "Guilherme"
idade = 28
print(nome, idade)
```

Ao executar, a saída mostra `Guilherme 28`. Em seguida, atribui-se um novo valor a `nome`, como já foi feito antes, e ao executar novamente o valor impresso aparece alterado. Isso mostra que o valor de uma variável pode ser alterado.

Retomando o exemplo do banco, cria-se a variável do limite de saque com o valor de mil reais, ou seja, só é possível sacar mil reais:

```python
limite_saque_diario = 1000
```

Esse nome segue o snake case, comentado antes. Existem outros padrões de nomenclatura, muito utilizados em outras linguagens, mas que não se usam em Python. Por isso, prefira sempre o snake case.

Outro ponto já discutido são os nomes sugestivos: evite nomes curtos e abreviados. Existe uma falsa impressão de que nomes curtos

Existe uma falsa impressão de que nomes curtos vão ajudar, porque o código ficaria mais legível. Na prática, acontece o contrário.

> [!exemplo] Os nomes `lin`, `saque` e `di`
> Ao escrever nomes como `lin`, `saque` e `di`, você pode pensar agora: "está na cara que `lin` é limite, que `saque` é saque e que `di` é diário. Não tem como esquecer isso." Mas tem, e muito. Quem volta ao código depois, inclusive você mesmo, não sabe mais o que essas abreviações significavam. Por isso, esses são nomes muito ruins.

A exceção é quando faz sentido de fato chamar uma variável de `x` ou de `a`. Nesse caso, use o nome curto. Fora isso, dê sempre um nome mais sugestivo, que diga o que a variável guarda.

### Constantes

**Constantes** são valores que o programa não deve alterar durante a execução. Um exemplo é uma lista de dados fixa, como a dos estados: São Paulo, Rio de Janeiro, Santa Catarina, Rio Grande do Sul e todos os outros.

Assim como as variáveis, as constantes seguem o padrão snake case. A diferença está na convenção de escrever o nome sempre **todo em maiúsculo**. Ao executar o código com a lista de estados, o conteúdo da constante é exibido normalmente.

> [!atenção] Escrever o nome em maiúsculo não torna o valor imutável
> O interpretador Python trata uma constante como uma variável comum e permite alterá-la sem nenhum problema. A alteração é uma sintaxe válida e o código executa normalmente. O nome em maiúsculo é apenas uma convenção entre programadores, e o interpretador não a impõe.

### Definindo várias variáveis na mesma linha

Também é possível definir várias variáveis na mesma linha, como `idade` e outras. A mesma sintaxe serve tanto para definir quanto para sobrescrever valores, porque as duas operações são equivalentes. A olho humano, alterar um valor e definir um valor são realmente a mesma coisa. Na primeira vez acontece a declaração. Nas vezes seguintes, o valor é substituído.

O material em PDF mostra essa atribuição com abre e fecha parênteses, mas eles são opcionais:

- com parênteses, o código executa e exibe `Giovana 27`;
- sem parênteses, depois de limpar a tela e executar novamente, o resultado é o mesmo.

### Resumo da aula

Nesta aula foram vistos:

- como declarar variáveis;
- como alterar o valor de uma variável;
- como definir constantes;
- as convenções e boas práticas para escrever constantes e variáveis em Python.

Como prática, faça esses testes localmente na sua máquina. Defina variáveis e constantes, observe como funcionam e fixe bem o padrão snake case.

## Relacionado

- [[tipos-de-dados-em-python-inteiros-flutuantes-complexos-strings-e-booleanos]]
- [[fundamentos-de-algoritmos-variaveis-tipos-de-dados-e-estruturas-de-controle]]
- [[tipos-de-dados-em-python-categorias-numericos-booleanos-strings-e-modo-interativ]]

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Python 3 → Python`
