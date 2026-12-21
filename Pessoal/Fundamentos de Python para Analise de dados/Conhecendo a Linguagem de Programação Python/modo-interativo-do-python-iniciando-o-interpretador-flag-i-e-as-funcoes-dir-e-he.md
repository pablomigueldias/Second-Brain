---
titulo: "Modo Interativo do Python: Iniciando o Interpretador, Flag -i e as Funções dir e help"
tags: [python, fundamentos, ferramentas, depuracao, conceitos, estudo]
data: 2026-12-20
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 13
conceitos: [Modo interativo do interpretador Python, Flag -i do interpretador, Função exit(), Função dir, Escopo local, Atributos e métodos de objetos, Função help e sistema de ajuda integrado, Módulo math]
---

# Modo Interativo do Python: Iniciando o Interpretador, Flag -i e as Funções dir e help

> [!resumo] Do que se trata
> A aula mostra o modo interativo do interpretador Python, em que cada linha executada exibe o resultado na hora, sem precisar de print, e as duas formas de iniciá-lo: chamando só `python` ou executando um script com `python -i <arquivo>`. Em seguida, apresenta a função `dir`, que sem argumento lista os nomes do escopo local e, com um objeto como argumento, lista seus atributos e métodos válidos, como em `dir(100)`. Por fim, explica a função `help`, que acessa o sistema de ajuda integrado para consultar a documentação de tipos como `int` e `float` e de módulos como `math`, funcionando como uma documentação offline que complementa o `dir`.

## Para lembrar

- **No modo interativo o resultado de cada expressão aparece na hora, sem `print`, que continua necessário para exibir informação ao usuário final do programa.**
- **`python -i <arquivo>` executa o script e, ao final, permanece no modo interativo, permitindo manipular em tempo real as variáveis do contexto desse arquivo; para sair, usa-se `exit()`.**
- **`dir()` sem argumento retorna os nomes do escopo local atual; `dir(objeto)` retorna a lista de atributos válidos daquele objeto.**
- **`dir(100)` e `dir(1)` retornam a mesma lista de métodos, porque ambos são objetos da mesma classe `int`.**
- **`dir` mostra quais métodos um objeto tem e `help` explica como usar cada um (argumentos, retorno e funcionamento), mas a qualidade do `help` depende da documentação escrita por quem implementou o objeto.**

## O que esta nota responde

- Como entro no modo interativo do Python e qual a diferença entre rodar `python` e `python -i arquivo.py`?
- Para que serve a função `dir()` com e sem argumento?
- Como uso o `help()` para ver a documentação de `int`, `float` ou do módulo `math` sem internet?

## Conceitos

**Modo interativo do interpretador Python** · **Flag -i do interpretador** · **Função exit()** · **Função dir** · **Escopo local** · **Atributos e métodos de objetos** · **Função help e sistema de ajuda integrado** · **Módulo math**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Modo interativo, flag -i e dir | ▪▪ |
| Funções dir e help no terminal | ▪▪ |
| Help, saídas e documentação offline | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Modo interativo** | Modo de execução do interpretador Python em que o desenvolvedor escreve código e vê o resultado na hora. |
| **help** | Invoca o sistema de ajuda integrado do Python. É possível fazer buscas em modo interativo ou informar como parâmetro o nome de um módulo, função, classe, método ou variável. |
| **dir** | Sem argumentos, retorna os nomes no escopo local atual; com um argumento, retorna a lista de atributos válidos para aquele objeto. |

## Pegadinhas

- dir() sem argumento retorna os nomes do escopo local; dir(objeto) retorna a lista de atributos e métodos do objeto.
- dir lista os métodos que um objeto tem; help explica quais argumentos um método recebe, o que retorna e como funciona.
- Para sair da documentação de um objeto aperta-se Q; para sair do modo help e voltar ao modo interativo aperta-se Enter.
- help() sem argumento abre o sistema de ajuda em modo interativo; help(objeto) mostra direto a documentação do objeto.
- python abre o modo interativo vazio; python -i \<arquivo> executa o script e, ao final, permanece no modo interativo.
- No modo interativo não é preciso print para ver o resultado, mas print continua necessário para exibir informação ao usuário final do programa.

## Teste-se

> [!question]- Quais são as duas formas de iniciar o modo interativo?
> Chamar só o interpretador com python, que abre o modo interativo vazio, ou executar python -i seguido do nome do arquivo, que roda o script e permanece no modo interativo.

> [!question]- Como sair do modo interativo?
> Escrevendo exit().

> [!question]- O que aparece no dir() depois de executar import math?
> O nome math passa a constar no escopo local, porque foi incluído ali pela importação.

> [!question]- Por que dir(100) mostra os métodos da classe int?
> Porque 100 é um número inteiro, e o tipo inteiro é implementado pela classe int.

> [!question]- Qual é a diferença entre apertar Q e apertar Enter no help?
> Q encerra a documentação de um objeto. Enter sai do modo help e volta ao modo interativo normal.

> [!question]- Por que help e dir funcionam como documentação offline?
> Porque permitem consultar no terminal local os métodos e a documentação de objetos como int e float, sem internet e sem abrir a documentação oficial.

## Conteúdo

## Modo interativo do interpretador Python

Esta aula tem duas partes:

- usar o **modo interativo** do interpretador Python;
- conhecer duas funções úteis dentro dele: `dir` e `help`.

### O que é o modo interativo

> [!definicao] Modo interativo
> Modo de execução do interpretador Python em que o desenvolvedor escreve código e vê o resultado na hora.

No **modo interativo**, o resultado de cada linha aparece imediatamente. Por isso não é preciso escrever comandos de exibição, como `print`, para ver o que o código produz. Esses comandos continuam necessários quando a informação precisa aparecer para o usuário final do programa.

### Como iniciar o modo interativo

Há duas formas de entrar no modo interativo:

| Forma | Comando no terminal | O que acontece |
|---|---|---|
| Chamar apenas o interpretador | `python` | Abre o modo interativo vazio |
| Executar um script com a flag `-i` | `python -i` seguido do nome do arquivo | Executa o script e, ao final, permanece no modo interativo |

Na segunda forma, o comando tem três partes: `python`, que é o nome do interpretador; a flag `-i`; e o nome do arquivo que se quer executar.

#### Primeira forma: chamar só o interpretador

No VS Code, abra o terminal pelo menu **Terminal → Novo Terminal**. Depois digite:

```bash
python
```

Ao pressionar Enter, o terminal passa a operar no modo interativo. A partir daí, basta digitar uma expressão, como uma soma, para o resultado aparecer logo abaixo:

```python
10 + 10
```

Não é preciso usar `print`. Ele continua funcionando se você quiser escrevê-lo, mas a expressão pode ser executada diretamente.

> [!exemplo] Uso no dia a dia
> O modo interativo serve para testes rápidos. Se surgir uma dúvida sobre como uma classe ou um objeto funciona, você abre o interpretador e faz ali mesmo as operações de que precisa.

Para sair do modo interativo, escreva:

```python
exit()
```

#### Segunda forma: executar um script com `-i`

Ao contrário da primeira forma, aqui o interpretador recebe um arquivo para executar:

```bash
python -i <nome_do_arquivo>
```

Na aula, o arquivo executado é o do primeiro programa. O interpretador executa o script normalmente e exibe a mensagem do programa. Depois, em vez de encerrar, ele fica parado no modo interativo, à espera de novos comandos.

Agora é possível fazer qualquer operação dentro do contexto desse arquivo. O primeiro programa tem pouco conteúdo: apenas o comando que exibe uma mensagem na tela. Mais adiante, os algoritmos serão mais complexos e terão variáveis que armazenam valores em memória. Com o modo interativo do script, esses valores podem ser manipulados em tempo real.

Por exemplo, se o script tivesse um valor armazenado em uma região de memória, você poderia exibir esse valor diretamente no modo interativo, depois que o script terminasse de rodar.

### A função `dir`

Sem argumentos, a função `dir` retorna os nomes no escopo local atual.

Suponha que você executou o script do primeiro programa com `-i` e está no interpretador. Para ver o que existe naquele escopo local, escreva:

```python
dir()
```

Sem argumentos, `dir()` traz os nomes do escopo local.

### A função `dir`

Quando recebe um argumento entre os parênteses, a função `dir` retorna a **lista de atributos válidos para aquele objeto**. Há, portanto, dois usos:

- `dir()`, sem argumento, retorna o escopo local;
- `dir(100)` retorna todos os métodos que o objeto `100` possui.

```python
dir()
dir(100)
```

O `100` é um número inteiro, e o tipo inteiro é implementado pela classe `int`. Por isso, `dir(100)` traz todos os métodos que existem dentro da classe `int`.

#### Testando no terminal

Para fazer o teste, abra o terminal e inicie o interpretador com `python`. Em seguida, execute `dir()`: o resultado é o que existe no escopo local naquele momento.

Agora importe o módulo matemático do Python, o `math`, e execute `dir()` de novo:

```python
dir()
import math
dir()
```

A diferença aparece na segunda listagem: agora o nome `math` está no escopo local, porque ele foi incluído ali pela importação. Tudo o que você vai declarando no script também passa a ser incluído nesse escopo. Não é preciso se preocupar com isso agora. A importação serve só para mostrar como o `dir` funciona.

O segundo teste é ver tudo o que existe dentro do objeto `100`, que nada mais é que um objeto inteiro. O resultado é uma lista grande de métodos disponíveis para o tipo `int`.

Isso não vale só para o `100`. O número `1` também é um `int`, implementado pela mesma classe. Por isso, ao executar `dir(1)`, o retorno é igual: os mesmos métodos e os mesmos valores.

```python
dir(100)
dir(1)
```

### A função `help`

As funções `dir` e `help` são complementares. O `dir` retorna a lista de métodos que podem ser executados em um objeto. Já o `help` vai mais a fundo: ele informa quais argumentos um método recebe, o que ele retorna e como ele funciona.

> [!definicao] help
> Invoca o sistema de ajuda integrado do Python. É possível fazer buscas em modo interativo ou informar como parâmetro o nome de um módulo, função, classe, método ou variável.

> [!exemplo] Um "Google" dentro do Python
> O `help` funciona mais ou menos como um Google, guardando as devidas proporções, porque não tem a inteligência do Google. Você consulta um módulo real e recebe a informação sobre aquela implementação.

| | `dir` | `help` |
|---|---|---|
| Sem argumento | Retorna os nomes do escopo local | Abre o sistema de ajuda em modo interativo |
| Com argumento | Retorna a lista de atributos e métodos do objeto | Explica os argumentos, o retorno e o funcionamento |

Como no caso do `dir`, há dois usos:

```python
help()
help(100)
```

Aqui também o `100` representa a classe `int`.

#### Testando no terminal

Antes do teste, limpe a tela com o atalho `Ctrl+L`. Depois execute `help()`. O interpretador mostra uma mensagem de boas-vindas ao sistema de ajuda e passa a aceitar pesquisas.

Digite `int` e pressione Enter. A ajuda exibe a documentação da classe `int`, e você pode rolar a tela para ver todos os métodos que podem ser usados nessa classe. Do mesmo jeito, ao digitar `float`, aparece a documentação do tipo `float`.

Assim, dá para navegar pela documentação de cada tipo, e também de módulos como o `math`, importado no teste anterior.

### Explorando o módulo `math` com o `help`

O mesmo vale para o módulo `math`, que importamos antes: a documentação mostra todos os métodos disponíveis dentro dele. Com eles é possível, por exemplo:

- calcular o cosseno de um número;
- arredondar números;
- calcular o fatorial.

Para cada método, a documentação informa exatamente o que ele faz e quais argumentos recebe. Com isso, você consegue usá-lo sem precisar procurar a informação em outro lugar.

### Como sair da documentação e do modo `help`

Há duas saídas diferentes, e convém não misturá-las:

| Onde você está | O que fazer | Resultado |
|---|---|---|
| Dentro da documentação de um objeto (`math`, `float`, `int`) | Apertar a tecla `Q` | A documentação é encerrada |
| No modo `help` | Apertar `Enter` | O interpretador volta ao modo interativo normal |

### A segunda forma de usar o `help`

Também é possível chamar `help(objeto)`, passando o objeto desejado entre os parênteses, e apertar `Enter`. O resultado é o mesmo: toda a documentação daquele objeto aparece no terminal. Para sair dela, aperte `Q`.

### Por que isso é útil

Esses recursos ajudam enquanto você testa a implementação de um programa maior. Com `dir` aplicado a um objeto, você vê todos os métodos que ele possui. Com `help`, você descobre como usar cada um.

O fluxo de trabalho fica assim:

```mermaid
flowchart LR
    A["Executar o script no modo interativo"] --> B["Usar dir no objeto"]
    B --> C["Encontrar o método"]
    C --> D{"Sabe como usar?"}
    D -- "Não" --> E["Chamar help"]
    D -- "Sim" --> F["Usar o método"]
    E --> F
```

Ao encontrar um método que você não sabe usar com segurança, basta chamar o `help`, que lista automaticamente as informações dele.

> [!atenção] A qualidade do `help` depende da documentação do objeto
> A função `help` se baseia em como o objeto foi implementado. Em um módulo ou objeto customizado de terceiros, o resultado depende de como o programador escreveu a documentação. Já nas classes e objetos padrão da linguagem, os do módulo built-in, o `help` funciona.

### Uma documentação offline

Na prática, `help` e `dir` funcionam como uma **documentação offline**. Se você está sem internet, ou só não quer abrir a documentação oficial para conferir se existe determinado método na classe `int`, basta usar o terminal local. Ali você encontra rapidamente todas as informações dos objetos `int`, `float` e de outros.

Por isso, esses dois utilitários são muito úteis quando usados junto com o modo interativo do interpretador.

### Referências

- O código da aula está no repositório **trilha Python Dio**, no usuário do professor, Gui Carvalho.
- O site da Python Brasil traz uma explicação sobre o modo interativo, com tudo o que foi visto nesta aula.

## Relacionado

- [[tipos-de-dados-em-python-categorias-numericos-booleanos-strings-e-modo-interativ]]
- [[instalando-sublime]]
- [[tipos-de-dados-em-python-inteiros-flutuantes-complexos-strings-e-booleanos]]

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Python 3 → Python`
