---
titulo: "Leitura e escrita de arquivos em Python com open"
tags: [python, dados, fundamentos, linguagens-de-programacao, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 11
conceitos: [Dados externos, Função open, "Modos de abertura (r, w, a)", Estrutura with, Método write, Método read, Leitura linha por linha com for, Limpeza de texto com strip]
---

# Leitura e escrita de arquivos em Python com open

> [!resumo] Do que se trata
> A aula apresenta o conceito de dados externos e mostra como a função open conecta o programa a um arquivo, usando os modos de leitura (r), escrita (w) e adição (a). Em seguida, cria um arquivo de teste com with e write e lê o conteúdo de uma vez com read ou linha por linha com for, limpando o texto com strip. Por fim, grava um relatório de vendas com o modo w, acrescenta conteúdo com o modo a, confere o resultado e retoma as três operações com arquivos.

## Para lembrar

- **A função open cria a conexão entre o programa e um arquivo do computador, recebendo o caminho do arquivo e o modo de abertura: open("dados.txt", "r").**
- **O modo w cria o arquivo se ele não existir; se já existir, apaga todo o conteúdo anterior antes da nova escrita.**
- **O modo a mantém o conteúdo existente e acrescenta as novas informações no final do arquivo.**
- **O método read lê o arquivo inteiro de uma vez, enquanto um laço for sobre o arquivo lê automaticamente uma linha por vez.**
- **No modo r o programa só lê o que já está armazenado: não é possível modificar nem adicionar informações.**

## O que esta nota responde

- Qual é a diferença entre os modos r, w e a na função open?
- Como eu leio um arquivo linha por linha em Python?
- Como adiciono conteúdo a um arquivo sem apagar o que já estava nele?

## Conceitos

**Dados externos** · **Função open** · **Modos de abertura (r, w, a)** · **Estrutura with** · **Método write** · **Método read** · **Leitura linha por linha com for** · **Limpeza de texto com strip**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Dados externos, open e modos | ▪▪ |
| Criação de arquivo com with e write | ▪▪ |
| Leitura com read, for e strip | ▪▪ |
| Escrita com w, adição com a | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Dados externos** | Informações que não precisamos colocar diretamente no código. Ficam salvas em um arquivo, e o programa em Python as processa a partir dali. |
| **open** | Função responsável por criar uma conexão entre o programa e um arquivo que está no nosso computador. |
| **Modo r (read)** | Abre o arquivo para leitura: permite acessar o conteúdo sem modificá-lo. |
| **Modo w (write)** | Modo de escrita, usado para gravar informações no arquivo. Se o arquivo já tiver conteúdo, ele é apagado antes da nova escrita. |
| **Modo a (append)** | Modo de abertura que permite adicionar informações a um arquivo. O a vem de append, que significa acrescentar ou adicionar. |
| **Estrutura with** | Construção muito usada em Python para trabalhar com arquivos, porque gerencia automaticamente a abertura e o fechamento do arquivo. |
| **Método write** | Responsável por gravar texto dentro do arquivo. |
| **read** | Lê o arquivo completo, de uma vez só. |
| **strip** | Função utilizada para remover espaços extras no início ou no final do texto. Na leitura de arquivos, também remove a quebra de linha. |

## Pegadinhas

- O modo w apaga o conteúdo anterior antes de gravar; o modo a mantém o que existe e acrescenta no final
- O modo w não serve só para arquivo que já existe: se o arquivo não existe, o Python o cria automaticamente
- O modo r só permite ler: não dá para modificar nem adicionar informações
- read lê o arquivo inteiro de uma vez; o for sobre o arquivo lê uma linha por vez
- Em arquivo curto, read e for podem exibir a mesma mensagem; o que muda é a forma de ler, não o conteúdo
- strip não remove só espaços extras no início ou no final: na leitura de arquivos, remove também a quebra de linha

## Teste-se

> [!question]- Quais duas coisas informamos ao Python ao usar open?
> Qual arquivo queremos acessar e de que forma pretendemos utilizá-lo, ou seja, o caminho do arquivo e o modo de abertura.

> [!question]- O que o modo w faz se o arquivo não existe? E se já existe?
> Se não existe, o Python cria o arquivo automaticamente. Se já existe, o conteúdo anterior é apagado e substituído pelo novo.

> [!question]- Qual modo usar para acrescentar dados sem perder o conteúdo atual?
> O modo a, de append. Ele mantém o conteúdo existente e coloca o novo no final do arquivo.

> [!question]- Qual é a vantagem de abrir arquivos com with?
> O with gerencia automaticamente a abertura e o fechamento. O arquivo é fechado quando o bloco termina, o que evita arquivos abertos sem necessidade.

> [!question]- Quando preferir o for sobre o arquivo em vez de read?
> Quando se quer analisar ou manipular os dados linha por linha, como em arquivos grandes ou representados por tabela. O read serve para visualizar todo o conteúdo de uma vez.

> [!question]- O que a strip remove na leitura de um arquivo?
> Espaços extras no início ou no final do texto e também a quebra de linha que normalmente aparece no final de cada linha.

## Conteúdo

### Dados externos

**Dados externos** são informações que não precisamos colocar diretamente no código. Elas ficam salvas em um arquivo, e o programa em Python as processa a partir dali. Esse é o conceito mais importante desta aula; as diferenças entre os principais tipos de arquivo aparecem ao longo dela.

> [!exemplo] O cadastro de alunos de uma escola
> Imagine ter a idade e o endereço de todos os alunos cadastrados em uma escola. Colocar tudo isso no código seria informação demais.
> Se, em vez disso, um arquivo guarda essas informações, o nosso arquivo Python consegue processá-las sem que a gente precise ir diretamente até ele.

O objetivo, portanto, é conseguir pegar um arquivo como esse e processar o que há nele: ler e editar as informações. O Python tem recursos próprios para isso, e o primeiro deles é a função `open`.

### A função `open`

A função **`open`** é responsável por criar uma conexão entre o programa e um arquivo que está no nosso computador. Ao utilizá-la, dizemos ao Python duas coisas:

- qual arquivo queremos acessar;
- de que forma pretendemos utilizá-lo.

Depois que o arquivo está aberto, o programa pode ler informações, gravar novos dados etc.

A estrutura básica recebe o caminho do arquivo e o modo de abertura:

```python
open("dados.txt", "r")
```

Aqui, estamos abrindo um arquivo chamado `dados.txt` no modo *read*, que em português significa leitura. Nesse modo, só é possível visualizar o conteúdo.

### Os modos de abertura

O `open` não serve apenas para leitura. O que muda de um uso para outro é a letra que indica o modo:

| Modo | Significado | O que o programa pode fazer | O que acontece com o conteúdo existente |
|---|---|---|---|
| `r` | Leitura (*read*) | Ler o que já está armazenado | Permanece como está: não é possível modificar nem adicionar informações |
| `w` | Escrita (*write*) | Gravar informações no arquivo | É apagado antes da nova escrita |
| `a` | Adicionar conteúdo | Acrescentar novas informações | É mantido, e o novo conteúdo entra no final do arquivo |

#### Leitura: `r`

O modo `r` é um dos mais comuns. Quando abrimos um arquivo nesse modo, o programa lê o conteúdo que já está armazenado nele, mas não pode modificar nem adicionar informações.

#### Escrita: `w`

É para gravar informações no arquivo que existe o modo `w`. Ele tem, porém, um detalhe importante: se o arquivo já tiver conteúdo, esse conteúdo será apagado antes da nova escrita.

> [!atenção] Cuidado ao usar o modo `w`
> O modo escrita pode substituir completamente o conteúdo anterior do arquivo.

#### Adição: `a`

O modo `a` é parecido com o de escrita, mas com uma diferença: em vez de apagar todo o conteúdo existente, o programa adiciona as novas informações no final do arquivo. Ou seja, ele não substitui, apenas acrescenta. Por isso, é muito importante quando queremos registrar novas informações.

### O primeiro passo para trabalhar com arquivos

Sempre que quisermos trabalhar com arquivos em Python, o primeiro passo é utilizar a função `open`. Como digitar todos os dados externos no código seria muito custoso, é ela que faz a ligação entre o programa e o arquivo.

Em vez de digitar no código dados externos, o que seria muito custoso, podemos trabalhar diretamente com os arquivos usando o Python. Os tipos mais comuns são `txt`, `csv`, `json` e banco de dados, e a linguagem oferece funções próprias para modificar esses arquivos. Falta ver como isso funciona na prática.

### Leitura de arquivos: o modo `r`

O ponto de partida é a leitura. Para ler um arquivo, utilizamos o **modo `r`**, de *read* (ler), que permite acessar o conteúdo do arquivo sem modificá-lo.

Antes de ler, porém, é preciso ter um arquivo. Há dois caminhos:

- usar um arquivo no formato `txt`, ou seja, um arquivo textual, que já exista no seu computador;
- criar um arquivo de teste pelo próprio código.

Aqui seguimos o segundo caminho, porque não há nenhum arquivo `.txt` no ambiente usado na aula, o Google Colab com o Google Drive. Por isso, a criação do arquivo vem antes de tudo.

### Criando um arquivo de teste

Para criar o arquivo, usamos a função `open`, agora dentro de uma estrutura um pouco diferente, construída com a palavra `with`:

```python
with open("dados.txt", "w") as arquivo:
    arquivo.write("Estamos aprendendo arquivos")
```

#### A estrutura `with`

> [!definicao] Estrutura `with`
> Construção muito usada em Python para trabalhar com arquivos, porque gerencia automaticamente a abertura e o fechamento do arquivo.

O arquivo é aberto no início do bloco e fechado automaticamente quando o bloco termina. Isso evita arquivos que ficam abertos sem necessidade.

#### O nome do arquivo e o modo `w`

Dentro do `open`, informamos `dados.txt` e `w`. Com isso, dizemos ao Python para abrir um arquivo chamado `dados.txt` no modo de escrita. O **modo `w`**, de *write* (escrever), permite gravar informações no arquivo.

O resultado depende de o arquivo já existir ou não:

| Situação | O que o modo `w` faz |
|---|---|
| O arquivo não existe | O Python cria o arquivo automaticamente |
| O arquivo já existe | O conteúdo anterior é apagado e substituído pelo novo |

No exemplo, o arquivo `dados.txt` ainda não existe no ambiente do Colab. Por isso, ao usar o `w`, o Python o cria.

> [!atenção] O modo `w` apaga o conteúdo anterior
> Se o arquivo já existir, tudo o que estava nele é apagado e substituído pelo novo conteúdo.

#### A variável `arquivo`

Dentro do código, o arquivo aberto é representado por uma variável chamada `arquivo`. Ela funciona como uma referência para o arquivo e permite realizar operações nele, como escrever dados.

#### O método `write`

Depois da variável, vem a operação que queremos realizar: o **método `write`**, responsável por gravar texto dentro do arquivo. Cada vez que chamamos `write`, o texto informado é colocado dentro do arquivo.

Entre os parênteses fica o conteúdo que queremos gravar. Na aula, os textos falam de uma linguagem poderosa e de que estamos aprendendo arquivos.

Aqui, o arquivo de teste foi criado com o modo write, que serve para escrita. Para ler o que foi gravado, o modo é outro.

### Leitura de arquivos: o modo `r`

O **modo read**, indicado pela letra `r`, abre o arquivo para leitura. Ele é o par do modo write: enquanto o write serve para escrever, o `r` indica que o arquivo será acessado apenas para leitura, sem alterar o conteúdo já armazenado nele.

A operação começa como na escrita, com a estrutura `with open`. Desta vez, ela recebe o nome do arquivo, `dados.txt`, e o modo `r`:

```python
with open("dados.txt", "r") as arquivo:
    print(arquivo.read())
```

O código funciona assim:

- `with open("dados.txt", "r")` abre o arquivo `dados.txt` no modo leitura;
- `as arquivo` cria uma variável chamada `arquivo`, que representa o arquivo aberto dentro do programa. É por meio dela que se acessa o conteúdo;
- `read` lê o arquivo completo;
- `print` mostra na tela o que foi gravado dentro do arquivo.

### Leitura linha por linha com `for`

A função `read` lê todo o arquivo de uma vez só. Mas também é possível ler o conteúdo linha por linha, o que é importante porque muitas vezes não queremos simplesmente imprimir tudo, e sim ler de uma forma mais organizada.

Para isso, usa-se o arquivo dentro de um laço `for`. A primeira linha do código se repete, com o arquivo aberto no modo leitura; o que muda é a parte do `for`:

```python
with open("dados.txt", "r") as arquivo:
    for linha in arquivo:
        print(linha.strip())
```

Em Python, quando o arquivo é usado dentro de um `for`, o programa lê automaticamente uma linha por vez. A cada repetição do laço, a variável `linha` recebe o conteúdo de uma nova linha do arquivo. Por isso, o programa não lê o arquivo inteiro de uma vez, como no exemplo anterior, mas processa cada linha individualmente.

No exemplo da aula, o resultado exibido é a mesma mensagem nos dois casos, porque o arquivo é curto: ele contém somente as linhas gravadas antes com `arquivo.write`, para fins de aprendizado. A diferença está na forma de ler:

| Forma de leitura | Como funciona | Quando usar |
|---|---|---|
| `read` | Lê o arquivo completo, de uma vez só | Quando se quer visualizar todo o conteúdo |
| `for` sobre o arquivo | Lê uma linha por vez, e a variável `linha` recebe cada uma delas | Quando se quer analisar ou manipular os dados linha por linha |

Essa segunda forma parece boba, mas é muito útil para analisar ou manipular dados linha por linha, como acontece em arquivos grandes ou em arquivos representados por tabela.

### Limpeza do texto com `strip`

Dentro do laço aparece uma função nova, a `strip`.

> [!definicao] `strip`
> Função utilizada para remover espaços extras no início ou no final do texto.

Na leitura de arquivos, a `strip` também remove a **quebra de linha**, que normalmente aparece no final de cada linha.

A última função é a `write`, bastante intuitiva: ela serve para **gravar informações em um arquivo**. Para isso, o arquivo é aberto em um modo diferente, o modo `w`.

### Escrevendo um arquivo com o modo `w`

O **modo `w`** é o modo de escrita, usado para gravar informações. No exemplo da aula, o objetivo é criar um arquivo novo, chamado `relatório.txt`, para depois acrescentar informações a ele.

O primeiro passo é pedir ao Python que abra esse arquivo no modo de escrita:

```python
open("relatório.txt", "w")
```

Com o arquivo aberto nesse modo, a função `write` grava o conteúdo inicial: o título "Relatório de vendas" e o total de 1.500.

### Adicionando conteúdo com o modo `a`

Depois de criar o arquivo, é possível adicionar conteúdo a ele. Para isso existe o modo `a`.

> [!definicao] Modo `a` (append)
> Modo de abertura que permite adicionar informações a um arquivo. O `a` vem de *append*, que significa basicamente acrescentar ou adicionar.

O arquivo `relatório.txt` é então aberto no modo de adicionar:

```python
open("relatório.txt", "a")
```

Em seguida, escreve-se o que se quer acrescentar, e esse conteúdo entra **no final do arquivo**. No exemplo, a nova informação é o texto "Novo registro adicionado".

### Conferindo o resultado

Para finalizar, vale ver como o arquivo ficou e confirmar se a adição funcionou. Na criação, ele tinha apenas o relatório de vendas e o total de 1.500; depois, recebeu o novo registro. O conteúdo final reúne as duas partes:

```text
Relatório de vendas
Total 1.500
Novo registro adicionado
```

A adição funcionou: o conteúdo original continua no arquivo, e a nova informação aparece no final.

### As três operações com arquivos

| Operação | O que faz |
|---|---|
| `read` | Lê o conteúdo do arquivo |
| `write` | Grava informações no arquivo (modo `w`) |
| `append` | Adiciona informações no final do arquivo (modo `a`) |

> [!atenção] Parece trivial, mas não é
> Essa parte é simples, mas muito importante: é preciso começar de algum lugar, e `append`, `write` e `read` serão sempre utilizados.
