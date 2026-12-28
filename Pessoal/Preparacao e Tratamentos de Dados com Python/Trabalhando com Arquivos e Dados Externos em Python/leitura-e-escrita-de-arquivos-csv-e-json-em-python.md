---
titulo: "Leitura e escrita de arquivos CSV e JSON em Python"
tags: [python, dados, estruturas-de-dados, fundamentos, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 8
conceitos: [Formato CSV, Módulo csv, Lista de listas como tabela, Objeto writer, Modos de abertura de arquivo (r e w), Parâmetro newline, Formato JSON, Função json.dump]
---

# Leitura e escrita de arquivos CSV e JSON em Python

> [!resumo] Do que se trata
> A aula mostra como criar e ler arquivos CSV em Python com o módulo csv, organizando os dados em uma lista de listas e gravando-os com o objeto writer. Em seguida, apresenta o JSON como formato para armazenar e transmitir dados entre sistemas e usa json.dump para gravar um dicionário Python em arquivo. Por fim, explica as vantagens de salvar em JSON e faz a leitura do arquivo para conferir se a gravação funcionou.

## Para lembrar

- **Em uma lista de listas para CSV, cada lista interna representa uma linha da tabela, e a primeira é o cabeçalho com os títulos das colunas.**
- **Abrir um arquivo no modo "w" cria o arquivo se ele não existir e substitui o conteúdo se ele já existir.**
- **O parâmetro newline="" no open evita linhas em branco extras ao gravar um arquivo CSV.**
- **json.dump converte um dicionário Python para JSON e grava o resultado no arquivo, sem precisar montar o formato à mão.**
- **Um arquivo JSON pode ser lido facilmente por outros programas, aplicações web e APIs, o que permite compartilhar dados entre sistemas.**

## O que esta nota responde

- Como eu crio e leio um arquivo CSV em Python?
- Para que serve o newline="" na hora de abrir um arquivo CSV?
- Como eu salvo um dicionário Python em um arquivo JSON e confiro se deu certo?

## Conceitos

**Formato CSV** · **Módulo csv** · **Lista de listas como tabela** · **Objeto writer** · **Modos de abertura de arquivo (r e w)** · **Parâmetro newline** · **Formato JSON** · **Função json.dump**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Criação e escrita de arquivos CSV | ▪▪ |
| Leitura de CSV e introdução JSON | ▪▪ |
| Gravação e leitura de arquivos JSON | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **CSV** | Formato que representa dados em linhas e colunas, como uma planilha. Cada linha do arquivo corresponde a uma linha da tabela, e os valores dentro dessa linha são separados por ponto e vírgula. |
| **Módulo csv** | Módulo pronto do Python que facilita o trabalho com arquivos que representam tabelas, porque permite utilizar e explorar essas informações de forma mais simples. |
| **Cabeçalho** | Primeira linha da tabela, com os títulos das colunas; indica também o tipo de dado que vai aparecer em cada coluna. |
| **newline** | Parâmetro que evita que linhas em branco extras apareçam no arquivo quando trabalhamos com CSV e garante que cada linha da tabela seja gravada corretamente. |
| **writer** | Objeto responsável por escrever os dados no formato CSV dentro do arquivo. Sabe organizar os valores em colunas e separá-los corretamente. |
| **writer.writerows(dados)** | Comando que escreve de uma só vez, no arquivo CSV, todas as linhas da lista dados. Cada lista interna se torna uma linha da tabela. |
| **JSON** | Formato muito utilizado para armazenar e transmitir dados entre sistemas. Seu objetivo é representar dados de forma organizada e fácil de entender, tanto por humanos quanto pelos programas. |
| **json.dump** | Comando responsável por pegar os dados que estão na variável, convertê-los para o formato JSON e, em seguida, gravar esse conteúdo diretamente no arquivo aberto. |

## Pegadinhas

- O modo "w" não acrescenta ao arquivo existente: ele substitui o conteúdo; se o arquivo não existir, ele é criado.
- "r" (read) é para ler o arquivo; "w" (write) é para escrever nele.
- Apesar de o nome conter "JavaScript", o JSON não é exclusivo dessa linguagem: também é utilizado em outras, como o Python.
- No json.dump, a ordem é primeiro os dados e depois o arquivo: json.dump(dados, arquivo).
- No exemplo de CSV, dados é uma lista de listas; no exemplo de JSON, dados é um dicionário com pares de chave e valor.
- O módulo csv já vem pronto no Python, mas ainda precisa ser importado: sem import csv, aparece o erro name 'csv' is not defined.

## Teste-se

> [!question]- O que acontece ao abrir um arquivo no modo "w"?
> Se o arquivo não existir, ele é criado. Se já existir, o conteúdo é substituído.

> [!question]- Para que serve o parâmetro newline ao gravar um CSV?
> Ele evita que linhas em branco extras apareçam no arquivo, garantindo que cada linha da tabela seja gravada corretamente.

> [!question]- O que faz writer.writerows(dados)?
> Escreve de uma só vez, no arquivo CSV, todas as linhas da lista dados. Cada lista interna se torna uma linha da tabela.

> [!question]- Quais são os dois tipos principais em que se baseia a estrutura do JSON?
> Pares de chave e valor e lista de elementos.

> [!question]- Quais informações o json.dump recebe, e em que ordem?
> Primeiro os dados que queremos salvar e depois o arquivo onde eles vão ser gravados.

> [!question]- O que acontece com o dicionário Python na gravação e na leitura do JSON?
> Na gravação, ele é convertido automaticamente em uma estrutura JSON válida. Na leitura, volta a ser um dicionário Python.

## Conteúdo

### Arquivos CSV

O **CSV** é um formato de arquivo que representa dados organizados em linhas e colunas, de maneira muito semelhante a uma planilha. É um passo um pouco mais avançado que o TXT: embora o TXT seja famosíssimo, o professor prefere o CSV e o considera ainda mais utilizado, já que ele aparece em muitos contextos diferentes.

> [!definicao] CSV
> Formato que representa dados em linhas e colunas, como uma planilha. Cada linha do arquivo corresponde a uma linha da tabela, e os valores dentro dessa linha são separados por ponto e vírgula.

Para praticar, dá para usar um arquivo CSV que você já tenha salvo no computador. Aqui, porém, o caminho é criar um arquivo mais simples, com poucas informações, para facilitar a análise.

O processo segue estas etapas:

```mermaid
flowchart LR
    A["Importar o módulo csv"] --> B["Organizar os dados em listas"]
    B --> C["Abrir pessoas.csv no modo escrita"]
    C --> D["Criar o objeto writer"]
    D --> E["Usar writer.writerows"]
```

### Importar o módulo `csv`

O Python já tem um módulo pronto para esse formato, que não precisamos implementar. O **módulo `csv`** facilita muito o trabalho com arquivos que representam tabelas, porque permite utilizar e explorar essas informações de forma mais simples.

Tudo começa pela importação:

```python
import csv
```

Com ela, passamos a ter acesso às funções e às ferramentas que o Python oferece para manipular arquivos nesse formato.

> [!atenção] Não esqueça a importação
> Sem o `import csv`, o Python retorna o erro `name 'csv' is not defined`. Foi o que aconteceu na aula: o código foi executado antes de o módulo ser importado.

### Organizar os dados em uma lista de listas

Em seguida, criamos uma estrutura de dados, chamada `dados`. Ela é uma lista que contém várias outras listas, e cada uma dessas listas internas representa uma linha da tabela que será armazenada no arquivo CSV.

```python
dados = [
    ["nome", "idade", "cidade"],
    ["Ana", 25, "São Paulo"],
    ["Carlos", 30, "Rio de Janeiro"]
]
```

A primeira linha traz os títulos das colunas: nome, idade e cidade. Ela é o **cabeçalho** da tabela e indica também o tipo de dado que vai aparecer em cada coluna.

Depois do cabeçalho vêm as informações de cada pessoa, e outras linhas podem seguir o mesmo padrão. Vista como tabela, a estrutura fica assim:

| nome | idade | cidade |
|---|---|---|
| Ana | 25 | São Paulo |
| Carlos | 30 | Rio de Janeiro |

### Abrir o arquivo no modo escrita

Com os dados organizados, utilizamos novamente o `open`, agora com um arquivo um pouco diferente, o `pessoas.csv`:

```python
with open("pessoas.csv", "w", newline="") as arquivo:
    writer = csv.writer(arquivo)
```

O `"w"` indica que o arquivo será aberto no modo escrita. O resultado depende de ele já existir ou não:

- se o arquivo não existir, ele será criado;
- se já existir, o conteúdo será substituído.

A novidade é o parâmetro **`newline`**. Ele evita que linhas em branco extras apareçam no arquivo quando trabalhamos com CSV e, por isso, garante que cada linha da tabela seja gravada corretamente.

### Escrever os dados com o `writer`

Dentro do bloco, criamos um objeto chamado `writer`, usando a função `csv.writer(arquivo)`. O **`writer`** é o objeto responsável por escrever os dados no formato CSV dentro do arquivo. Ele sabe como organizar os valores em colunas e também como separá-los corretamente.

Por fim, utilizamos também o `writer.writerows`.

O comando `writer.writerows(dados)` escreve de uma só vez, no arquivo CSV, todas as linhas da lista `dados`. Cada lista interna se torna uma linha da tabela dentro do arquivo.

```python
writer.writerows(dados)
```

Quando o programa termina de executar, o arquivo CSV está criado e contém uma tabela com quatro linhas:

- a primeira linha traz o nome das colunas;
- as outras três trazem as informações.

No Google Colab, dá para conferir o resultado na área de arquivos, onde aparece o `pessoas.csv` recém-criado.

### Leitura do arquivo CSV

Com o arquivo criado, o passo seguinte é a leitura, que confirma se os dados foram realmente gravados. O que muda é o modo de abertura do arquivo:

| Modo | Significado | Para que serve |
|---|---|---|
| `r` | *read* | ler o arquivo |
| `w` | *write* | escrever no arquivo |

Por isso, desta vez o modo usado é o `r`, e o programa mostra as informações contidas no arquivo.

O arquivo do exemplo é pequeno, mas a vantagem aparece mesmo com um arquivo gigantesco: não é preciso abri-lo, basta rodar um código como esse, que lê tudo o que há lá dentro. Isso evita muito trabalho.

### O módulo JSON

Assim como o TXT e o CSV, o JSON é um formato muito utilizado e muito importante no mundo da programação.

> [!definicao] JSON
> Formato muito utilizado para armazenar e transmitir dados entre sistemas. Seu objetivo é representar dados de forma organizada e fácil de entender, tanto por humanos quanto pelos programas.

Apesar de o nome conter "JavaScript", o **JSON** também é utilizado em outras linguagens, como o próprio Python.

A estrutura do JSON se baseia em dois tipos principais:

- pares de chave e valor;
- lista de elementos.

A ideia pode parecer confusa à primeira vista, mas fica clara na prática.

### Importando o módulo `json`

Assim como foi feito com o TXT e o CSV, cria-se um arquivo também para o JSON. E, da mesma forma que existe um módulo para CSV, existe um módulo para JSON. Basta importá-lo para usar o que vem dentro dele:

```python
import json
```

Depois do `import json`, o programa passa a ter acesso às funções que permitem, entre outras coisas:

- converter dados em Python para o formato JSON;
- ler arquivos nesse formato.

### Criando os dados e o arquivo JSON

O primeiro passo para criar o arquivo é definir uma variável chamada `dados`. Neste exemplo, ela é um dicionário Python com três pares de chave e valor:

```python
dados = {
    "nome": "Ana",
    "idade": 25,
    "cidade": "São Paulo"
}
```

| Chave | Valor |
|---|---|
| `nome` | Ana |
| `idade` | 25 |
| `cidade` | São Paulo |

Essa estrutura é muito semelhante à forma como os dados são representados no JSON, o que facilita a conversão.

Depois disso, utiliza-se a estrutura `with open` com o arquivo `usuario.json` em modo de escrita (*write*), o mesmo modo já visto nos exemplos anteriores.

O próximo ponto importante é a função `json.dump`.

### Gravando dados com `json.dump`

O `json.dump` é o comando que salva os dados do programa em um arquivo JSON. Ele recebe duas informações, nesta ordem:

- os **dados** que queremos salvar;
- o **arquivo** onde esses dados vão ser gravados.

```python
json.dump(dados, arquivo)
```

> [!definicao] `json.dump`
> Comando responsável por pegar os dados que estão na variável, convertê-los para o formato JSON e, em seguida, gravar esse conteúdo diretamente no arquivo aberto.

A conversão é automática: o dicionário Python é transformado em uma estrutura JSON válida, sem que precisemos montar esse formato à mão.

```mermaid
flowchart LR
    A["Dicionário Python"] --> B["json.dump"]
    B --> C["Conversão para JSON"]
    C --> D["Gravação em usuário.json"]
```

Por isso, quando o código é executado, o arquivo `usuário.json` é criado já com as informações organizadas nesse formato.

### Por que salvar em JSON

O formato JSON facilita a nossa vida por dois motivos:

- o arquivo pode ser lido facilmente por outros programas, aplicações web e APIs;
- os dados podem ser compartilhados entre diferentes sistemas.

### Lendo o arquivo para conferir o resultado

Para verificar se a gravação funcionou, fazemos o caminho inverso: a leitura do arquivo. A estrutura é a mesma usada na gravação, agora em modo de leitura (*read*). Com ela, confirmamos que o arquivo foi, de fato, criado.

Depois da leitura, exibimos o conteúdo da variável:

```python
print(dados)
```

A saída é um dicionário com as informações que estavam no JSON criado anteriormente:

| Campo | Valor |
|---|---|
| Nome | Ana |
| Idade | 25 |
| Cidade | São Paulo |

### O que esse processo mostra

O Python consegue recuperar os dados armazenados em arquivos JSON e também transformá-los novamente em estruturas de dados da própria linguagem. Ou seja, o dicionário que virou JSON na gravação volta a ser dicionário na leitura.

A partir desse momento, o programa pode:

- acessar cada informação individualmente;
- realizar cálculos;
- modificar valores;
- utilizar esses dados em outras partes da aplicação.
