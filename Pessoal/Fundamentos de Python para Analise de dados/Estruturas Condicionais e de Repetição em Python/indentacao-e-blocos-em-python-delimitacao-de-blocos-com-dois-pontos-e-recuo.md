---
titulo: "Indentação e Blocos em Python: Delimitação de Blocos com Dois-Pontos e Recuo"
tags: [python, fundamentos, linguagens-de-programacao, conceitos, depuracao, estudo]
data: 2026-12-21
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 16
conceitos: [Indentação, Bloco de comandos, Delimitação de blocos por chaves em Java e C, Dois-pontos como abertura de bloco em Python, Recuo de 4 espaços, Blocos aninhados, Erro de indentação, Legibilidade e manutenibilidade do código]
---

# Indentação e Blocos em Python: Delimitação de Blocos com Dois-Pontos e Recuo

> [!resumo] Do que se trata
> A aula mostra que, em Python, a indentação deixa de ser só estética e vira regra: é por meio dela que o interpretador define onde cada bloco de comandos começa e termina. Ela compara Java, que delimita blocos com chaves e aceita código sem indentação, com Python, em que os dois-pontos abrem o bloco e o recuo de 4 espaços indica o que está dentro e onde ele termina, usando como exemplo o método sacar com um if aninhado. Por fim, o método depositar escrito sem indentação mostra o erro apontado pelo VS Code e pelo interpretador, que espera um bloco indentado depois dos dois-pontos.

## Para lembrar

- **Em Python a indentação é obrigatória: é ela que diz ao interpretador onde um bloco começa e termina, e sem ela o código nem funciona.**
- **Em Java e C os blocos são delimitados por chaves { }, e a indentação é só estética; código Java sem indentação funciona, mas fica difícil de ler e manter.**
- **Em Python os dois-pontos (:) abrem o bloco; as linhas que pertencem a ele avançam 4 espaços, e voltar 4 espaços marca o fim do bloco, sem nenhum caractere de fechamento.**
- **Blocos aninhados somam recuo: o corpo do método fica a 4 espaços e o corpo de um if dentro do método fica a 8 espaços.**
- **Uma função escrita sem o corpo indentado depois do def gera erro de indentação: o interpretador espera um bloco indentado após os dois-pontos.**

## O que esta nota responde

- Como o Python sabe onde um bloco de código começa e onde termina?
- Qual a diferença entre a indentação em Java e em Python?
- Por que dá erro de indentação quando escrevo o corpo de uma função sem recuo depois do def?

## Conceitos

**Indentação** · **Bloco de comandos** · **Delimitação de blocos por chaves em Java e C** · **Dois-pontos como abertura de bloco em Python** · **Recuo de 4 espaços** · **Blocos aninhados** · **Erro de indentação** · **Legibilidade e manutenibilidade do código**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Indentação como regra e chaves | ▪▪ |
| Delimitação de blocos: Java versus Python | ▪▪ |
| Níveis de indentação no método sacar | ▪▪ |
| Execução, erros de indentação e balanço | ▪▪ |
| Encerramento da aula | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Indentação** | Recuo que se dá no início da linha: a partir da posição do cursor, avança-se um número de espaços e só então se começa a digitar o texto. |
| **Nível de indentação em Python** | A cada novo bloco, adicionam-se 4 novos espaços em branco no início das linhas que pertencem a ele. |
| **Bloco em Python** | É pela indentação que o Python sabe onde um bloco começa e onde termina. Uma linha pertence a um bloco enquanto estiver indentada dentro dele e sai do bloco quando perde essa indentação. |

## Pegadinhas

- Em Python, o bloco é aberto pelos dois-pontos (:), mas não há caractere de fechamento. Não existe chave, outros dois-pontos nem 'end': o fim do bloco é o recuo da indentação.
- Em Java, C e C#, a indentação é estética e opcional, e o código sem indentação funciona. Em Python, ela é regra obrigatória, e o código sem indentação não funciona.
- Em Java, o bloco começa com '{' e termina com '}'. Em Python, começa com ':' e termina com o recuo de 4 espaços.
- O print a 8 espaços pertence ao if e só roda se saldo >= valor. O print a 4 espaços pertence ao método e roda sempre que o método é chamado.
- No exemplo do saque maior que o saldo, o valor 1000 não representa R$ 1.000: é apenas o número inteiro mil.
- O erro 'saldo não foi definido' aparece mesmo com saldo escrito logo acima. A linha que perdeu a indentação saiu do método, e fora dele saldo não existe.

## Teste-se

> [!question]- Qual caractere abre um bloco em Python?
> Os dois-pontos (:), colocados no fim da linha, por exemplo na declaração do método ou do if.

> [!question]- Quantos espaços a convenção do Python indica por nível de indentação?
> 4 espaços em branco a cada novo bloco.

> [!question]- No método sacar, a quantos espaços fica o corpo do if?
> A 8 espaços: 4 em relação ao próprio if e 8 em relação ao método.

> [!question]- O que acontece com código Java e com código Python escritos sem indentação?
> Em Java, o código continua válido e funciona, mas fica difícil de ler e manter. Em Python, ele não funciona.

> [!question]- Se o saque for maior que o saldo, qual mensagem aparece e por quê?
> Aparece só a mensagem de agradecimento. Ela pertence ao bloco do método e roda sempre, enquanto a mensagem de saque pertence ao bloco do if e só roda se a condição for atendida.

> [!question]- O que o interpretador espera depois de uma linha terminada em dois-pontos?
> Ele espera um bloco indentado. Sem isso, gera erro de indentação.

## Conteúdo

## Indentação e blocos em Python

O objetivo desta aula é entender como o interpretador Python usa a indentação do código para delimitar os blocos de comandos. Os pré-requisitos são o Python e o VS Code instalados.

### Indentação: estética e regra

Em qualquer linguagem, a indentação mantém o código-fonte mais legível e mais fácil de manter. Em Python, porém, ela tem um segundo papel: é por meio dela que o interpretador determina onde um bloco de comandos começa e onde termina.

> [!definicao] Indentação
> Recuo que se dá no início da linha: a partir da posição do cursor, avança-se um número de espaços e só então se começa a digitar o texto.

A **indentação** segue a mesma ideia do recuo de parágrafo num texto comum. Na leitura tradicional, o recuo mais à direita mostra exatamente onde algo novo começa: aquilo é um novo parágrafo. Nas linguagens de programação, o recuo cumpre a mesma função de mostrar visualmente onde cada trecho começa.

A diferença está em como cada linguagem trata esse recuo:

- **Linguagens que usam a indentação como estética:** deixam o programador livre, porque não precisam do recuo para saber onde um bloco começa ou termina. Fazem isso por meio de caracteres. Cabe ao programador indentar para melhorar a legibilidade e a manutenção.
- **Python:** é mais intrusivo e usa a indentação como regra. Existe até um caractere que marca a abertura de um bloco, mas o fechamento é delimitado pela indentação.

> [!atenção] Em Python, indentar é obrigatório: sem a indentação correta, o código nem funciona.

Pode ser chato uma linguagem obrigar o programador a fazer alguma coisa, mas nesse ponto a exigência do Python cai bem e conta a favor da linguagem. Ela aumenta de forma considerável a legibilidade e a manutenibilidade do código, porque a estrutura de cada bloco fica muito mais fácil de identificar.

### Como as linguagens delimitam blocos

Para marcar o início e o fim de um bloco, as linguagens de programação costumam usar caracteres ou palavras reservadas. Em Java ou em C, por exemplo, usam-se chaves. Em Python, a indentação faz esse papel.

| Linguagem | Início do bloco | Fim do bloco | Papel da indentação |
|---|---|---|---|
| Java, C | abertura de chaves `{` | fechamento de chaves `}` | estética, fica a critério do programador |
| Python | um caractere de abertura | a própria indentação | regra obrigatória |

> [!exemplo] O método `sacar` em Java
> O exemplo é um trecho de código Java com um método chamado `sacar`, que não retorna nada e recebe um parâmetro `valor` do tipo `double`. Dentro dele há uma verificação que valida se o saldo é maior ou igual ao valor. Esse valor poderia ser, por exemplo, o valor de um saque.
>
> A lógica da verificação não é o foco aqui. O que importa são os pares de chaves. A abertura de chaves `{` inicia um bloco. No caso da primeira chave, ela inicia o bloco do método `sacar`.

### Os blocos aninhados no método `sacar`

Nesse caso, a chave aberta inicia o bloco do método `sacar`. Logo abaixo dele aparece a instrução `if`, que abre mais uma chave e, com ela, o bloco do `if`.

Todo bloco aberto precisa ser fechado. A chave de fechamento indica onde o `if` termina. Assim, o compilador do Java entende que o `if` começa na linha da chave de abertura e termina na linha da chave de fechamento. Tudo o que está entre essas duas linhas é o código do `if`.

Na linha mais abaixo, outra chave fecha o método `sacar`. Por isso, tudo o que está entre a abertura e o fechamento dessas chaves faz parte do método. Dentro do `sacar` há outro bloco, o do `if`. Dentro do `if` poderia haver mais um bloco, como outro `if` ou uma estrutura de repetição, e assim por diante.

### Código sem indentação em Java

Se o programador escrever esse código com as chaves, mas sem **indentar**, ou seja, sem colocar espaços para recuar os blocos internos, o código ainda funciona em Java. Ele é totalmente válido.

O problema é a leitura. Um código assim é muito difícil de ler, e a manutenção fica prejudicada. O exemplo tem apenas cinco linhas. Em uma base de código com, por exemplo, 5 mil linhas, a dificuldade seria muito maior.

### Indentação em Python

Em Python existe uma convenção que define as boas práticas para escrever código na linguagem. Esse documento indica usar 4 espaços em branco por nível de indentação.

> [!definicao] Nível de indentação em Python
> A cada novo bloco, adicionam-se 4 novos espaços em branco no início das linhas que pertencem a ele.

#### O método `sacar` em Python

O mesmo exemplo em Python também tem um método chamado `sacar`. Ele recebe um parâmetro `valor`, do tipo `float`, e não retorna nada.

O Python tem um caractere para iniciar um bloco: os dois-pontos (`:`). No fim da linha que declara o método, os dois-pontos iniciam o bloco de `sacar`.

Ao contrário do Java, não existe nada para fechar o bloco. Não há chave de fechamento, não há outros dois-pontos e não há uma palavra como `end`. O fim do bloco simplesmente fica vazio. Os comentários estão no mesmo lugar do exemplo em Java, mas aqui há apenas três linhas de código de fato. Mesmo assim, o interpretador sabe onde cada bloco começa e termina.

#### Como o interpretador lê os blocos

O processo de escrever o código mostra como funciona:

- escreve-se `if saldo >= valor:`, e os dois-pontos abrem um novo bloco, o do `if`;
- a linha seguinte recebe 4 espaços a mais. Com esse recuo, ela está dentro do `if`;
- como não há mais linhas dentro do `if`, o cursor volta 4 espaços. Esse recuo marca o fim do bloco do `if`;
- não há mais comandos no método, então o cursor recua mais 4 espaços. Esse recuo marca o fim do bloco do método.

```mermaid
flowchart LR
    A["Dois-pontos: abre o bloco"] --> B["Avança 4 espaços: dentro do bloco"]
    B --> C["Recua 4 espaços: fim do bloco"]
```

### Java × Python: como cada linguagem delimita blocos

| Aspecto | Java | Python |
|---|---|---|
| Início do bloco | Abertura de chaves `{` | Dois-pontos `:` |
| Fim do bloco | Fechamento de chaves `}` | Recuo de 4 espaços, sem nenhum caractere |
| Código sem indentação | Funciona, mas é difícil de ler e manter | Não funciona |

> [!atenção] Se o código Python for escrito como o exemplo em Java sem indentação, com tudo no mesmo nível, ele simplesmente não funciona. Em Python, a indentação faz parte da sintaxe.

Comparando as duas versões, fica a pergunta: qual delas é mais fácil de ler?

Em Java, você não é obrigado a escrever o código indentado. O Python, porém, tira essa possibilidade. E não só o Java: em C e em C# tudo funciona de modo muito semelhante, ou seja, nessas linguagens indentar é opcional. Em Python, você nunca vai conseguir escrever um código sem indentação, e por isso a forma indentada é a única que você sempre vai encontrar. Essa forma é, logicamente, muito mais fácil de ler e de manter.

> [!atenção] Em Java, C e C# a indentação é opcional; em Python ela é obrigatória. Código Python sem indentação não funciona.

### Um exemplo prático: o método `sacar`

Para ver os blocos em ação, vamos usar o exemplo de um método chamado `sacar`, que recebe um valor e só realiza o saque se houver saldo suficiente.

- O parâmetro `valor` foi marcado como `float`. Em Python essa marcação de tipo também é opcional: seria possível escrever apenas `valor`, sem o tipo.
- Como a variável `saldo` ainda não existe, ela é declarada dentro do próprio método, apenas para o exemplo, com o valor inteiro `500`. A ideia é que ele represente R$ 500,00, já que saldo remete a dinheiro.
- A condição verifica se o saldo é maior ou igual ao valor que se quer sacar. Se for, o programa informa que o valor foi sacado.

```python
def sacar(valor: float):
    saldo = 500
    if saldo >= valor:
        print("Valor sacado")
```

Esse é um exemplo válido em Python. Ao chamar a função `sacar`, a saída obtida é `Valor sacado`.

O objetivo aqui não é entender como funcionam funções, nem os detalhes do `if` ou dos argumentos. O que importa neste momento é **como funciona um bloco em Python**.

### Como o Python sabe onde um bloco começa e termina

A abertura de bloco é marcada pelos dois pontos (`:`). A partir daí, tudo o que estiver quatro espaços para dentro faz parte do método `sacar`. Quando o código volta à indentação original do arquivo, isso significa que o método acabou.

A mesma regra vale para o `if`. Ele já está a quatro espaços, dentro do método, e também abre um bloco com dois pontos. Por isso, tudo o que faz parte do `if` precisa estar oito espaços para dentro: quatro em relação ao próprio `if` e oito em relação ao método.

| Linha | Indentação | A que bloco pertence |
|---|---|---|
| `def sacar(valor: float):` | 0 espaços | Nível original do arquivo |
| `saldo = 500` e `if saldo >= valor:` | 4 espaços | Corpo do método `sacar` |
| `print("Valor sacado")` | 8 espaços | Corpo do `if` |

### Comandos dentro e fora do `if`

Dentro do `if` é possível colocar outros comandos. Ao acrescentar um segundo `print` também a oito espaços, o Python sabe que os dois `print` estão dentro do `if`, justamente porque ambos estão no mesmo nível de indentação. Essas duas mensagens só aparecem se o saque der certo, pois para executá-las o programa precisa passar pela condição. É assim que funciona o `if`.

Já um `print` colocado mais abaixo, de volta aos quatro espaços, como uma mensagem exibida depois do saque, não faz mais parte do `if`, e sim do método. Por isso essa mensagem sempre será executada: uma vez que o método for invocado, ela roda, independentemente de a condição ser verdadeira ou não.

> [!exemplo] Onde cada mensagem do `sacar` aparece
> - Os `print` a oito espaços pertencem ao `if`: só aparecem se `saldo >= valor`.
> - O `print` a quatro espaços pertence ao método: aparece sempre que `sacar` for chamado.

Ao executar o programa com um valor que cabe no saldo, as duas mensagens aparecem: primeiro a do bloco do `if`, depois a do método.

```
Valor sacado. Retira o seu dinheiro na boca do caixa
Obrigado por ser nosso cliente, tenha um bom dia
```

### O que acontece quando o saque é maior que o saldo

Agora o valor informado é maior que o saldo, por exemplo `1000`. Não se trata de R$ 1.000: o valor é apenas o número inteiro mil. Com esse valor, o programa mostra uma única mensagem:

```
Obrigado por ser nosso cliente, tenha um bom dia
```

A mensagem de saque não aparece porque o código que a exibe faz parte do bloco do `if`. Ele só é executado quando a condição do `if` é atendida. Já a mensagem de agradecimento faz parte do bloco do método. Por isso ela sempre é exibida quando o método é invocado, qualquer que seja o resultado do `if`.

```mermaid
flowchart LR
    A["Método invocado"] --> B{"Valor maior que o saldo?"}
    B -- "Não" --> C["Bloco do if: mensagem de saque"]
    C --> D["Bloco do método: mensagem de agradecimento"]
    B -- "Sim" --> D
```

É assim que os blocos funcionam em Python.

### Segundo exemplo: o método `depositar`

O segundo exemplo é um método chamado `depositar`. Ele também recebe um valor, mas faz outra coisa: define o saldo como 500 e depois faz o saldo receber ele mesmo mais o valor informado.

Primeiro, o código foi escrito **sem indentação** dentro do método:

```python
def depositar(valor):
saldo = 500
saldo = saldo + valor
```

Ao salvar o arquivo, o VS Code já acusa um erro de indentação: ele aponta que falta o bloco indentado depois da função, na linha 10. Esse é só um aviso do editor, mas já mostra que o código não está válido.

O interpretador confirma o problema quando a função é executada. Ele gera um erro e explica a causa: espera um bloco indentado depois da linha 11. Essa exigência vem dos **dois pontos** (`:`) no fim da linha do `def`. O interpretador reconhece esse sinal e, a partir dele, espera que as linhas seguintes estejam indentadas.

> [!atenção] Dois pontos exigem indentação
> Toda linha terminada em `:` precisa ser seguida de um bloco indentado. Sem isso, o Python gera erro de indentação.

Com a indentação, o código fica correto:

```python
def depositar(valor):
    saldo = 500
    saldo = saldo + valor
```

### Indentação define onde o bloco termina

Se os espaços de uma linha forem removidos, ela sai do método. Na versão abaixo, o editor já formata o código de acordo com essa leitura: a primeira linha de `saldo` pertence a `depositar`, e a segunda já é outro trecho, fora do método.

```python
def depositar(valor):
    saldo = 500
saldo = saldo + valor
```

O editor então acusa que `saldo` não foi definido. À primeira vista, isso parece errado, porque `saldo` aparece logo acima. Só que essa definição faz parte do método `depositar`. A linha cujos espaços foram removidos deixou de pertencer ao método e, fora dele, `saldo` não existe.

> [!definicao] Bloco em Python
> É pela indentação que o Python sabe onde um bloco começa e onde termina. Uma linha pertence a um bloco enquanto estiver indentada dentro dele e sai do bloco quando perde essa indentação.

### Pontos positivo e negativo

A indentação obrigatória tem dois lados:

| Aspecto | Efeito |
|---|---|
| Positivo | O código continua muito organizado mesmo quando o método cresce. Como a linguagem obriga a indentar, você nunca vai encontrar um código em Python sem indentação. |
| Negativo | A linguagem é mais intrusiva. Ela impõe regras de forma: não é possível colocar tudo na mesma linha, como foi feito no exemplo em Java, porque isso não é válido em Python. |

### Material complementar

O código da aula estará no repositório do curso. Baixe-o, execute-o localmente, faça testes e modificações para entender bem como o Python trabalha com blocos. As dúvidas podem ser levadas ao Discord.

Até a próxima aula.

## Relacionado

- [[operadores-de-identidade-em-python-is-e-is-not]]
- [[modo-interativo-do-python-iniciando-o-interpretador-flag-i-e-as-funcoes-dir-e-he]]
- [[instalando-sublime]]
- [[python-para-machine-learning-paradigmas-ecossistema-e-ambientes-de-execucao]]

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Python 3 → Python`
