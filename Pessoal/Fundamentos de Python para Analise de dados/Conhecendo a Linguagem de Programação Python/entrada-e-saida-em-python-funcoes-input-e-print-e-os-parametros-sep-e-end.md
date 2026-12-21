---
titulo: "Entrada e Saída em Python: Funções input e print e os Parâmetros sep e end"
tags: [python, fundamentos, variaveis, conceitos, estudo]
data: 2026-12-21
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 11
conceitos: [Função input, Função print, Funções built-in, Entrada e saída padrão, Parâmetro end, Parâmetro sep, Caractere de newline (\n), Programas interativos]
---

# Entrada e Saída em Python: Funções input e print e os Parâmetros sep e end

> [!resumo] Do que se trata
> A aula apresenta as funções built-in input e print, usadas para ler dados do teclado e exibir dados na tela. Mostra que input exibe uma mensagem, espera o usuário digitar e apertar Enter e retorna sempre uma string, e que print converte os objetos para string, separa-os com sep e termina com end. Na prática, explora a leitura de mais de um valor, a troca do end e do separador e como combinar input e print para criar programas interativos.

## Para lembrar

- **A função input retorna sempre uma string, mesmo que o usuário digite um número.**
- **Sem um print, o valor lido por input e atribuído a uma variável não aparece na tela: o programa termina sem erro e sem exibir nada.**
- **print(nome, sobrenome) exibe os valores separados por um espaço, que é o separador padrão (sep).**
- **O end padrão do print é a quebra de linha \n; com end=" " o próximo print continua na mesma linha.**
- **print aceita um argumento obrigatório de varargs de objetos e quatro opcionais: sep, end, file e flush.**

## O que esta nota responde

- Qual é o tipo de dado que a função input retorna?
- Para que servem os parâmetros sep e end da função print e quais são os valores padrão?
- Por que o programa não mostra nada depois de ler um valor com input?

## Conceitos

**Função input** · **Função print** · **Funções built-in** · **Entrada e saída padrão** · **Parâmetro end** · **Parâmetro sep** · **Caractere de newline (\n)** · **Programas interativos**

## Mapa da aula

| Assunto | Prova |
|---|---|
| input e print: definições e exemplos | ▪▪ |
| Prática no VS Code: end e sep | ▪▪ |
| Combinação sep/end, programas interativos, material | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Função built-in** | Função que já existe no Python e não exige a instalação de nada, porque faz parte da biblioteca padrão da linguagem. |
| **Função input** | Função built-in usada para ler dados da entrada padrão (teclado). Recebe um argumento do tipo string, que é exibido para o usuário na saída padrão (tela). A função lê a entrada, converte para string e retorna o valor. |
| **Função print** | Função built-in usada para exibir dados na saída padrão (tela). Recebe um argumento obrigatório do tipo varargs de objetos e quatro argumentos opcionais: sep, end, file e flush. Todos os objetos são convertidos para string, separados por sep e terminados por end. A string final é exibida para o usuário. |

## Pegadinhas

- O input retorna sempre string, mesmo que o usuário digite um número.
- O sep define o separador ENTRE os valores; o end define como a saída TERMINA.
- O sep padrão é o espaço em branco; o end padrão é o \n (quebra de linha).
- Chamar input sem atribuir nem exibir o retorno não dá erro: o valor é lido e retornado, mas nada aparece na tela.
- Atribuir o retorno do input a uma variável também não mostra nada; para ver o valor é preciso usar print.
- Trocar o end por um espaço faz o próximo print sair na mesma linha, porque a quebra de linha deixa de existir.

## Teste-se

> [!question]- Qual é a entrada padrão lida pelo input e a saída padrão usada pelo print?
> A entrada padrão é o teclado e a saída padrão é a tela.

> [!question]- Que tipo de dado o input retorna?
> Sempre string, seja o valor digitado um número ou um texto.

> [!question]- Quais são os quatro argumentos opcionais do print?
> sep, end, file e flush.

> [!question]- Quais são os valores padrão de sep e end?
> O sep padrão é um espaço em branco e o end padrão é o \n, a quebra de linha.

> [!question]- O que exibe print(nome, sobrenome, sep="#") com nome Guilherme e sobrenome Carvalho?
> Exibe Guilherme#Carvalho, com a cerquilha no lugar do espaço entre os valores.

> [!question]- Por que se diz que input e print são funções built-in?
> Porque já existem no Python, sem precisar instalar nada: fazem parte da biblioteca padrão da linguagem.

## Conteúdo

## Funções de entrada e saída: `input` e `print`

O objetivo desta aula é **receber e exibir informações para o usuário**, usando as funções de entrada e saída do Python (*input* e *output*). Para acompanhar, é preciso ter o Python e o editor de código corretamente instalados na máquina.

O percurso tem duas etapas:

- ler valores com a função `input`;
- exibir os valores coletados com a função `print`.

### Lendo valores com a função `input`

A função `input` serve para ler dados da entrada padrão, que é o teclado.

Ela já existe no Python e não exige a instalação de nada. Por isso é chamada de função **built-in**: ela faz parte da biblioteca padrão da linguagem.

> [!definicao] Função `input`
> Função built-in usada para ler dados da entrada padrão (teclado). Recebe um argumento do tipo string, que é exibido para o usuário na saída padrão (tela). A função lê a entrada, converte para string e retorna o valor.

O funcionamento é o seguinte. Você passa um texto para a função, e esse texto aparece na tela do usuário. O usuário então informa um valor pelo teclado e aperta Enter. A função retorna esse valor, e o tipo de dado retornado é **sempre string**, seja o valor digitado um número ou um texto.

#### Exemplo

```python
nome = input("Seu nome: ")
```

Essa linha exibe para o usuário a mensagem `Seu nome: `, com dois pontos e um espaço no final. Depois da mensagem, o cursor fica piscando à espera de uma entrada. Quando o usuário digita o nome e aperta Enter, o retorno da função `input` é atribuído à variável `nome`.

Em sequência, a linha faz o seguinte:

```mermaid
flowchart LR
    A["Exibe a mensagem"] --> B["Espera a entrada"]
    B --> C["Usuário digita e aperta Enter"]
    C --> D["Converte o valor para string"]
    D --> E["Atribui à variável nome"]
```

### Exibindo valores com a função `print`

A função `print` faz o caminho inverso da `input`: ela serve para exibir dados na saída padrão, que é a tela. Ela também é uma função built-in.

> [!definicao] Função `print`
> Função built-in usada para exibir dados na saída padrão (tela). Recebe um argumento obrigatório do tipo *varargs* de objetos e quatro argumentos opcionais: `sep`, `end`, `file` e `flush`. Todos os objetos são convertidos para string, separados por `sep` e terminados por `end`. A string final é exibida para o usuário.

#### Exemplos

Considere duas variáveis: `nome`, com o valor `Guilherme`, e `sobrenome`, com o valor `Carvalho`.

```python
nome = "Guilherme"
sobrenome = "Carvalho"
```

A função `print` pode ser usada de três formas.

A **primeira forma** passa as duas variáveis separadas por vírgula:

```python
print(nome, sobrenome)
```

Quando você passa `variável 1, variável 2`, a função `print` exibe os valores colocando um espaço entre eles. O resultado é `Guilherme Carvalho`.

A **segunda forma** acrescenta o parâmetro `end`, que define como a saída termina:

```python
print(nome, sobrenome, end="...\n")
```

Nesse caso, a saída termina em três pontos seguidos de uma quebra de linha. A quebra de linha é representada pelo caractere de *newline*, `\n`.

A **terceira forma** usa o parâmetro `sep`, que define o separador entre os valores. Por padrão o separador é um espaço, mas é possível trocá-lo por outro, passando `sep` na chamada de `print` junto com `nome` e `sobrenome`.

| Forma | Chamada | O que muda |
|---|---|---|
| Primeira | `print(nome, sobrenome)` | Usa o padrão: valores separados por um espaço |
| Segunda | `print(nome, sobrenome, end="...\n")` | Termina a saída com três pontos e quebra de linha |
| Terceira | `print(nome, sobrenome, sep=...)` | Troca o separador, que por padrão é um espaço |

Nesse caso, o separador passado em `sep` é o jogo da velha (a hashtag, `#`, como você preferir chamar). Por isso, em vez do espaço, é ele que aparece entre os valores, e a saída fica `Guilherme#Carvalho`.

### As funções `input` e `print` na prática

Para ver as duas funções funcionando, a aula usa o VS Code com um arquivo já preparado chamado `printInput`.

> [!definicao] `input`
> Função que lê uma string da entrada padrão.

#### Lendo um valor com `input`

O primeiro passo é chamar o **`input`** com uma mensagem para o usuário:

```python
input("Informe o seu nome")
```

Ao executar, o terminal mostra `Informe o seu nome` e o cursor fica parado esperando a digitação. Depois de digitar um valor e apertar Enter, nada mais acontece. Não há erro: tudo funcionou como esperado. O `input` pegou o valor e o retornou, mas o programa não faz nada com esse valor e termina, porque não há mais nenhuma instrução.

Guardar o retorno em uma variável `nome` também não basta, porque a atribuição acontece sem nada aparecer na tela. Para ver o valor, é preciso exibi-lo com `print`:

```python
nome = input("Informe o seu nome")
print(nome)
```

Ao executar de novo (com o terminal limpo) e digitar `Python`, o programa exibe `Python` logo abaixo.

#### Lendo mais de um valor

A partir daí dá para explorar as variações do `print`. O exemplo ganha uma segunda variável, a idade, e o `print` passa a exibir as duas:

```python
nome = input("Informe o seu nome")
idade = input("Informe a sua idade")
print(nome, idade)
```

Ao executar e informar o nome `Python` e a idade `30`, a saída é `Python 30`. Essa é a primeira forma, com o `print` usando tudo no padrão.

### Trocando o `end`

A segunda forma é trocar o `end`. Aqui ele recebe três pontinhos seguidos de `\n`:

```python
print(nome, idade)
print(nome, idade, end="...\n")
```

Ao executar, o primeiro `print` sai normal, como esperado. Quando você não informa nem o separador nem o `end`, os dois ficam no padrão:

- o `end` padrão é só o `\n`, e é por isso que a linha quebra antes do segundo `print`;
- o separador padrão é o espaço em branco, como visto antes.

O segundo `print` mostra os mesmos valores, agora terminados em três pontinhos.

#### Provando que o `end` padrão é `\n`

Para ver com mais facilidade que é o `\n` que dá a quebra de linha, a aula acrescenta mais um `print` com qualquer texto entre os dois:

```python
print(nome, idade)
print("teste")
print(nome, idade, end="...\n")
```

Esse `print("teste")` não tem nenhum `end` informado. Por isso ele usa o padrão e quebra a linha depois de `teste`.

Agora o `end` desse `print` é trocado por um espaço:

```python
print(nome, idade)
print("teste", end=" ")
print(nome, idade, end="...\n")
```

> [!exemplo] O efeito de trocar o `end` para espaço
> Com o nome `Guilherme` e a idade `28`, o programa exibe `Guilherme 28` e quebra a linha. Em seguida mostra `teste`, coloca um espaço em branco no lugar da quebra de linha e imprime, na mesma linha, a outra mensagem: `Guilherme 28...`. Depois dos três pontinhos vem a quebra de linha, e nada mais aparece porque não há mais nada para ser exibido.

### Trocando o separador (`sep`)

Antes da última variação, o exemplo volta ao que era. Essa variação usa o `sep`, e o separador escolhido é a cerquilha, a hashtag:

```python
print(nome, idade)
print(nome, idade, end="...\n")
print(nome, idade, sep="#")
```

Ao executar de novo, o último `print` mostra o nome e a idade separados por `#` em vez de espaço.

As três formas ficam assim:

| Variação | `sep` | `end` | Efeito |
|---|---|---|---|
| `print(nome, idade)` | padrão (espaço) | padrão (`\n`) | valores separados por espaço, quebra de linha no fim |
| `print(nome, idade, end="...\n")` | padrão (espaço) | `"...\n"` | valores separados por espaço, três pontinhos e quebra de linha no fim |
| `print(nome, idade, sep="#")` | `"#"` | padrão (`\n`) | valores separados por `#`, quebra de linha no fim |

Também é possível trocar o `sep` e o `end` no mesmo `print`, sem problema nenhum. O próximo passo do exemplo é trocar também o `end`.

Com o `end` trocado, as variações da função `print` ficam completas: quando o programa é executado, todas aparecem na tela, uma abaixo da outra, e é possível comparar o efeito de cada parâmetro.

| Variação | Separador (`sep`) | Final de linha (`end`) |
|---|---|---|
| Normal | padrão | padrão |
| Só com `end` | padrão | modificado |
| Só com separador | modificado | padrão |
| Separador e `end` | modificado | modificado |

### Programas interativos com `input` e `print`

Juntas, as funções `input` e `print` permitem criar programas que interagem com o usuário. O programa faz perguntas e recebe, pela tela e pelo teclado, as entradas de quem o usa. Em seguida, realiza as operações necessárias com esses dados e devolve o resultado com a função `print`, que dá o retorno ao usuário. Com esse ciclo, já é possível escrever programas completos.

```mermaid
flowchart LR
    A["Pergunta ao usuário"] --> B["Entrada via teclado com input"]
    B --> C["Operações no programa"]
    C --> D["Retorno na tela com print"]
```

### Material de apoio

A aula indica três links:

- o **repositório de código** da trilha, que reúne todos os códigos do curso, incluindo o desta aula;
- a documentação padrão do Python 3 sobre a função `input`;
- a documentação padrão do Python 3 sobre a função `print`.

A aula apresentou de forma resumida tudo o que consta na documentação. A leitura da documentação oficial, porém, mostra todos os atributos das duas funções com mais detalhe.

Para praticar, baixe o arquivo do repositório, execute-o localmente e faça alterações nele para observar o comportamento das duas funções. Se surgirem dúvidas, leve-as para a comunidade.

## Relacionado

- [[tipos-de-dados-em-python-categorias-numericos-booleanos-strings-e-modo-interativ]]
- [[modo-interativo-do-python-iniciando-o-interpretador-flag-i-e-as-funcoes-dir-e-he]]
- [[tipos-de-dados-em-python-inteiros-flutuantes-complexos-strings-e-booleanos]]
- [[instalando-sublime]]

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Python 3 → Python`

> [!quote]- 1 frase(s) descartadas como ruído de vídeo (inscrição, saudação, despedida)
> - Até a próxima e valeu!
