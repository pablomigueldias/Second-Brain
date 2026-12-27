---
titulo: "Funções em Python: parâmetros especiais, objetos de primeira classe e escopo"
tags: [python, fundamentos, conceitos, variaveis, linguagens-de-programacao, estudo]
data: 2026-12-22
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 23
conceitos: [Parâmetros somente por posição (/), Parâmetros somente por nome (*), Parâmetros híbridos, Funções como objetos de primeira classe, Função como argumento, Escopo local e escopo global, Palavra reservada global, Listas como argumento e referência]
---

# Funções em Python: parâmetros especiais, objetos de primeira classe e escopo

> [!resumo] Do que se trata
> A aula mostra como controlar a passagem de argumentos em Python com a barra (/) e o asterisco (*), criando parâmetros somente por posição, somente por nome ou híbridos. Em seguida, trata funções como objetos de primeira classe, que podem ser passadas como argumento, atribuídas a variáveis e retornadas por outras funções. Por fim, explica escopo local e global, o uso da palavra reservada global no exemplo do salário com bônus e o efeito da referência ao passar listas como argumento, evitado ao trabalhar em uma cópia.

## Para lembrar

- **Parâmetros antes da / só podem ser passados por posição; os que ficam depois do * só podem ser passados por nome.**
- **Parâmetros entre a / e o * aceitam as duas formas: por posição ou por nome.**
- **Deixar um parâmetro somente por posição é útil quando o nome dele pode mudar no futuro e você não quer que o usuário dependa desse nome.**
- **Funções em Python são objetos de primeira classe: com op = somar, a chamada op(1, 23) retorna 24.**
- **Para alterar dentro da função uma variável que está fora dela, como em salario += bonus, é preciso declarar global salario dentro da função.**

## O que esta nota responde

- Para que servem a barra (/) e o asterisco (*) na lista de parâmetros de uma função Python?
- Como passo uma função como argumento para outra função ou guardo ela em uma variável?
- Como altero uma variável global dentro de uma função e como evito que uma lista passada como argumento seja modificada?

## Conceitos

**Parâmetros somente por posição (/)** · **Parâmetros somente por nome (*)** · **Parâmetros híbridos** · **Funções como objetos de primeira classe** · **Função como argumento** · **Escopo local e escopo global** · **Palavra reservada global** · **Listas como argumento e referência**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Parâmetros por posição e a barra | ▪▪ |
| Asterisco, híbrido e funções como objetos | ▪▪ |
| Funções como argumento, variáveis e escopo | ▪▪ |
| Escopo local e palavra global | ▪▪ |
| Listas mutáveis, cópia e fechamento | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Parâmetros nomeados (keyword)** | São passados com o nome, no formato chave e valor. Também são chamados de parâmetros por keyword, ou seja, por chave, por palavra. |
| **Parâmetros posicionais** | São passados em sequência, sem o nome, valendo apenas a posição de cada um. |
| **Barra (/)** | Delimita os parâmetros que são somente por posição: tudo o que vem antes dela tem que ser passado somente por posição. |
| **Asterisco (*)** | Delimita os parâmetros que são somente por nome: o que vem depois dele só pode ser passado por nome (keyword). |
| **Modelo híbrido** | Combina as duas formas: um pedaço da função recebe os valores por posição e o outro recebe os valores nomeados. |
| **Objeto de primeira classe** | É um objeto que pode ser passado como argumento para uma função, ser retornado por uma função e ser atribuído a uma variável. |
| **Escopo local** | É o escopo de dentro do bloco da função. Tudo que é feito nesse escopo mais interno é restrito a ele. |
| **Escopo global** | É o que está fora de qualquer função, na raiz do programa. |
| **global** | Palavra reservada que informa ao interpretador que aquela variável não está no escopo local, e sim no escopo global. |

## Pegadinhas

- A barra (/) restringe o que vem ANTES dela (somente posição); o asterisco (*) restringe o que vem DEPOIS dele (somente nome).
- Depois da barra, nomear o parâmetro é opção, não obrigação; só passa a ser obrigatório depois do asterisco.
- Com `/, *` juntos, nenhum parâmetro é opcional; com `/, marca, *`, `marca` aceita posição ou nome.
- `somar` sem parênteses é a referência da função; são os parênteses que a executam.
- `salario += bonus` sem `global` não usa a variável de fora: dá erro, porque o Python trata `salario` como variável local ainda sem valor inicial.
- Alterações em objetos imutáveis no escopo local se perdem quando a função termina; em objetos mutáveis vindos de fora, elas continuam existindo.

## Teste-se

> [!question]- Em `modelo, ano, placa, /, marca, *, motor, combustivel`, como cada parâmetro pode ser passado?
> `modelo`, `ano` e `placa` somente por posição; `marca` por posição ou por nome; `motor` e `combustivel` somente por nome.

> [!question]- Por que usar parâmetros somente por posição?
> Para que o usuário do método não conheça ou não use o nome do parâmetro. Um dos motivos é a possibilidade de querer mudar esse nome no futuro.

> [!question]- O que um objeto precisa permitir para ser de primeira classe?
> Ser passado como argumento para uma função, ser retornado por uma função e ser atribuído a uma variável. Em Python, as funções também atendem a isso.

> [!question]- Por que se escreve `exibir_resultado(10, 10, somar)` e não `somar()`?
> Porque ali se passa apenas a referência da função, sem executá-la. A execução acontece dentro de `exibir_resultado`, com `funcao(a, b)`.

> [!question]- Por que `salario += bonus` dá erro dentro da função e como se resolve?
> A linha equivale a `salario = salario + bonus`, mas a variável local `salario` não foi declarada dentro da função. Resolve-se declarando `global salario` antes de usá-la.

> [!question]- Como evitar que uma função altere a lista recebida como argumento?
> Criando uma cópia dentro da função com `lista.copy()` e trabalhando somente nela. Sem isso, a alteração se reflete na lista original, porque a lista é um objeto mutável.

## Conteúdo

### Parâmetros especiais: controlando como os argumentos são passados

Por padrão, uma função aceita que seus argumentos sejam passados de duas maneiras: com nome ou sem nome.

- **Parâmetros nomeados**: são passados com o nome, no formato chave e valor. Também são chamados de parâmetros por *keyword*, ou seja, por chave, por palavra.
- **Parâmetros posicionais**: são passados em sequência, sem o nome, valendo apenas a posição de cada um.

O interessante é que dá para forçar esse comportamento. Uma função pode exigir que um parâmetro seja passado obrigatoriamente por posição ou obrigatoriamente por nome. Também pode ser híbrida: um pedaço dela recebe os valores por posição e o outro recebe os valores nomeados.

### A sintaxe: a barra e o asterisco

Para definir essas regras, usamos caracteres especiais na lista de parâmetros da função. A barra (`/`) delimita os que são somente por posição, e o asterisco (`*`) delimita os que são somente por nome.

| Onde o parâmetro está | Como pode ser passado |
|---|---|
| Antes da `/` | Somente por posição |
| Depois da `/` e antes do `*` | Por posição ou por nome (*keyword*) |
| Depois do `*` | Somente por nome (*keyword*) |

### Parâmetros somente por posição

Para ver a barra em ação, considere a função `criar_carro`, com a `/` logo depois de `placa`:

```python
def criar_carro(modelo, ano, placa, /, marca, motor, combustivel):
```

A barra divide os parâmetros em dois grupos:

- `modelo`, `ano` e `placa` vêm antes da barra. Por isso, somos obrigados a passá-los somente por posição, sem o nome.
- `marca`, `motor` e `combustivel` vêm depois da barra. Neles há escolha: podem ser passados com o nome ou só por posição.

#### Chamadas válidas e inválidas

Com essa definição, o resultado depende da forma como a função é chamada:

| Chamada | Resultado |
|---|---|
| Palio, 1999 e a placa por posição; `marca`, `motor` e `combustivel` nomeados | Válida |
| Todos os valores por posição, sem nenhum nome | Válida |
| Começando já com nome, como em `modelo="Palio"` | Inválida |

A primeira chamada funciona porque respeita a barra: os três primeiros valores vão por posição, e os demais podem ir nomeados sem problema.

A segunda também funciona, mesmo com todos os nomes removidos, porque nomear os parâmetros que vêm depois da barra é uma opção, e não uma obrigação.

Já a terceira não é válida, porque a barra obriga `modelo` a ser passado só por posição. Ao executá-la, ocorre um erro, cuja mensagem informa que alguns argumentos que são apenas por posição estão sendo passados como parâmetros com palavras, isto é, como *keywords*.

> [!atenção] A obrigação vale para o que vem antes da barra
> Tudo o que vem antes da `/` tem que ser passado somente por posição. O que vem depois dela pode ser passado por posição ou por nome.

### Quando usar parâmetros somente por posição

Esse recurso é interessante quando você não quer que o usuário do seu método conheça ou use o nome do parâmetro. Um dos motivos é a possibilidade de querer mudar esse nome no futuro, o que se liga à discussão sobre as vantagens e desvantagens de ter parâmetros nomeados.

> [!exemplo] A primeira versão de um método
> Imagine que você está lançando a primeira versão do seu método e vai expô-lo para o mundo. Como o nome de um parâmetro talvez mude, você o deixa disponível só por posição.

Esse é apenas um dos motivos. Pode haver qualquer outra razão que faça sentido para não querer liberar o nome do parâmetro.

Nesse caso, o parâmetro não pode ser passado por nome, e sim apenas por posição.

### Parâmetros somente por nome

A segunda variação é a dos parâmetros **somente por nome** (*nomeados*), indicada pelo asterisco (`*`). Ela serve para exigir que todos os argumentos sejam passados por nome: não é possível colocar apenas um valor sem informar a chave à qual ele pertence.

- **Exemplo válido:** todos os argumentos são passados com as suas chaves.
- **Exemplo inválido:** `modelo`, `ano` e `placa` são passados somente por posição, e o Python não aceita essa chamada.

### O modelo híbrido: posição e nome na mesma função

O modelo **híbrido** combina as duas formas. No exemplo da aula, os parâmetros se dividem assim:

| Parâmetros | Como devem ser passados |
|---|---|
| `modelo`, `ano`, `placa` | somente por posição |
| `marca`, `motor`, `combustivel` | somente por nome |

Na lista de parâmetros da função, a divisão fica desta forma:

```python
modelo, ano, placa, /, *, marca, motor, combustivel
```

- **Exemplo válido:** os três primeiros são passados por posição e os três últimos, por nome.
- **Exemplo inválido:** todos são passados por nome. A chamada falha porque os três primeiros precisam ser passados somente por posição.

#### Variação: um parâmetro que aceita as duas formas

O interessante do híbrido é que ele permite variações. É possível, por exemplo, deixar `marca` entre a barra e o asterisco:

```python
modelo, ano, placa, /, marca, *, motor, combustivel
```

Agora a forma de passar `marca` é opcional: pode ser por posição ou por nome. No teste feito na aula, a chamada funcionou com `marca` nomeada e funcionou também com `marca` passada só por posição.

Em resumo, a escolha do símbolo depende do que se quer forçar:

- para argumentos nomeados, use o asterisco (`*`);
- para argumentos por posição, use a barra (`/`);
- há cenários em que os dois aparecem juntos, e neles alguns parâmetros podem ficar opcionais, aceitando nome ou posição.

### Funções como objetos de primeira classe

Outro conceito importante da linguagem é o de objeto de primeira classe. Em Python, a função também é um deles.

> [!definicao] Objeto de primeira classe
> É um objeto que pode:
> - ser passado como argumento para uma função;
> - ser retornado por uma função;
> - ser atribuído a uma variável.

Vários objetos já estudados se encaixam nessa definição. A string, por exemplo, pode ser considerada um **objeto de primeira classe**, porque é possível passá-la como argumento, atribuí-la a uma variável e retorná-la de um método, já que ela é um retorno válido.

O interessante do Python é que tudo isso também é possível com funções.

#### Passando uma função como argumento

Para ver como isso funciona, o exemplo começa com uma função chamada `somar`. Ela recebe dois argumentos, `a` e `b`, e soma os dois valores recebidos:

```python
def somar(a, b):
    return a + b
```

Em seguida, é criada uma segunda função, `exibir_resultado`. Ela recebe os argumentos `a` e `b` e mais um terceiro, chamado `funcao`:

```python
def exibir_resultado(a, b, funcao):
```

O nome `funcao` é apenas uma escolha: poderia ser qualquer outro. Dentro de `exibir_resultado`, esse argumento é usado com a abertura e o fechamento de parênteses, `funcao()`.

A função `exibir_resultado` recebe `a`, `b` e uma função como terceiro argumento. Ao abrir e fechar parênteses depois desse parâmetro, ela executa a função recebida e lhe passa os argumentos `a` e `b`. Em seguida, armazena o valor de retorno e o exibe.

### Passando uma função como argumento

Para usar `exibir_resultado`, passamos os valores de `a` e de `b` e a função `somar`:

```python
exibir_resultado(10, 10, somar)
```

Aqui, o valor de `a` é 10 e o valor de `b` também é 10. O terceiro argumento é `somar`, escrito sem abrir e fechar parênteses, porque a função não está sendo executada nesse ponto. Passamos apenas o nome dela, ou seja, a sua **referência**.

> [!atenção] Passar a função não é executar a função
> `somar`, sem parênteses, é a referência da função. São os parênteses que a executam, e isso só acontece dentro de `exibir_resultado`.

O caminho da função é este:

```mermaid
flowchart LR
    A["somar é passada como referência"] --> B["Dentro de exibir_resultado, ela se chama funcao"]
    B --> C["funcao(a, b) é executada"]
    C --> D["O retorno é armazenado"]
    D --> E["O resultado é exibido"]
```

A função sai da chamada como `somar` e, internamente, passa a ser conhecida pelo nome do parâmetro, `funcao`. Ela funciona porque recebe os dois argumentos obrigatórios. Ao executar, o resultado mostra que 10 mais 10 é igual a 20.

Com esse mecanismo, estamos estendendo o comportamento da nossa função.

### Trocando a operação sem mudar a função que exibe

A vantagem é que outras operações podem ser criadas de maneira muito simples. Uma função de subtração, por exemplo, retorna `a - b`:

```python
def subtrair(a, b):
    return a - b
```

A função `exibir_resultado` continua a mesma. Basta mudar a função passada como terceiro argumento:

```python
exibir_resultado(10, 10, subtrair)
```

O cálculo sai correto, mas a mensagem exibida não ficava boa. Para melhorá-la, o texto passa a informar somente o resultado da operação:

```python
def exibir_resultado(a, b, funcao):
    resultado = funcao(a, b)
    print(f"O resultado da operação é = {resultado}")
```

Executando novamente, as duas chamadas ficam certas:

| Função passada | Valores | Resultado da operação |
|---|---|---|
| `somar` | 10 e 10 | 20 |
| `subtrair` | 10 e 10 | 0 |

Também é possível continuar criando funções que fazem mais coisas. Uma delas poderia receber `a` e `b` e retornar `a` vezes 2 mais `b` vezes 3:

```python
return a * 2 + b * 3
```

Essa função também pode ser passada para `exibir_resultado`, que a executa e mostra o resultado. O mecanismo é sempre o mesmo.

### Atribuindo uma função a uma variável

Para serem consideradas **objetos de primeira classe**, as funções também precisam poder ser atribuídas a variáveis. Por isso, podemos criar uma variável `op` que aponta para `somar` e chamá-la com parênteses, como se fosse a própria função:

```python
op = somar
op(1, 23)
```

O resultado é 24.

Trabalhar com funções dessa maneira é muito simples. Como tudo em Python é um objeto, a função também se comporta como um, e isso nos dá, de brinde, o poder de utilizá-la de várias formas.

### Escopo local e escopo global

Para fechar o assunto de funções, falta tratar de escopo. O Python trabalha com dois: o escopo **local** e o escopo **global**.

Já vimos onde fica o bloco da função. É dentro desse bloco que o escopo é local.

> [!definicao] Escopo local
> É o escopo de dentro do bloco da função. Tudo que é feito nesse escopo mais interno é restrito a ele.

Quando a função é finalizada, tudo o que está dentro do escopo local morre com ela. Por isso, as alterações feitas ali são perdidas assim que o método termina a sua execução.

Essa regra, porém, vale para as alterações feitas em **objetos imutáveis**. Já no caso dos **objetos mutáveis** que vieram de fora da função, as alterações continuam existindo depois que ela termina.

### A palavra reservada `global`

Para usar e alterar, dentro da função, objetos que estão fora do escopo dela, utiliza-se a palavra reservada `global`. É o caso de uma variável que não foi passada por argumento e que está declarada no **escopo global**, isto é, fora de qualquer função, na raiz do programa.

A palavra `global` informa ao interpretador que aquela variável não está no escopo local, e sim no escopo global.

> [!atenção] Evite variáveis globais ao máximo
> Usar `global` não é uma boa prática, porque torna o debug e a manutenção do código muito difíceis. Só recorra a ela quando realmente precisar utilizar uma variável global.

### Exemplo: salário com bônus

A função `salario_bonus` recebe um argumento, que é justamente o bônus, e acrescenta esse valor ao salário. A variável `salario` tem escopo global, porque está fora da função, na raiz do programa.

No exemplo, o salário é de 2.000 reais e a função é chamada com um bônus de 500 reais. O resultado esperado, portanto, é 2.500 reais.

#### A tentativa natural, que dá erro

O caminho mais intuitivo é declarar a função e usar `salario` diretamente, já que a variável existe do lado de fora e parece visível ali dentro:

```python
salario = 2000

def salario_bonus(bonus):
    salario += bonus
    return salario

salario_bonus(500)
```

O próprio VS Code já alerta que há um problema antes mesmo da execução. Ao executar, o Python informa que existe uma variável local `salario` sendo usada antes de receber um valor inicial.

À primeira vista isso parece estranho, pois `salario` já foi criada na parte de cima do programa. O motivo está na linha `salario += bonus`, que é uma versão resumida de:

```python
salario = salario + bonus
```

Ou seja, a função já tenta somar `salario` com `bonus`, mas a variável local `salario` nem existe: ela não foi declarada dentro da função. Por isso ocorre o erro.

#### A solução com `global`

Para resolver o problema, declara-se `salario` como `global` dentro da função:

```python
salario = 2000

def salario_bonus(bonus):
    global salario
    salario += bonus
    return salario

salario_bonus(500)
```

Agora o código funciona. Nada aparece na tela, porém, porque falta o `print`. Para deixar o código mais organizado, o resultado da função pode ser guardado em uma variável nova, `salario_com_bonus`:

```python
salario_com_bonus = salario_bonus(500)
```

É dessa forma, com a declaração `global`, que se trabalha com os escopos para usar dentro da função uma variável que está fora dela. Esse é o primeiro caso, e não há muito mais variação em cima dele.

### Listas como argumento: o efeito da referência

O segundo caso aparece quando a função recebe uma lista como argumento. Fora da função, criamos uma lista com o elemento 1 e a passamos na chamada:

```python
lista = [1]
```

Se a função apenas recebe a lista, sem fazer nada com ela, o `print` depois da chamada mostra o conteúdo original:

```python
print(lista)  # [1]
```

Agora, um teste: dentro da função, acrescentamos o elemento 2 com `append`.

```python
lista.append(2)
```

Ao executar de novo, o `print` feito fora da função mostra a lista com 1 e 2. Mesmo depois de a função ter encerrado, a lista foi alterada.

Isso acontece porque a lista é um **objeto mutável**. Por isso, toda operação feita nela dentro da função se reflete, por referência, no objeto que está do lado de fora.

### Como evitar a alteração: trabalhar em uma cópia

Se você não quer que a lista original mude, a dica é usar o método `copy`, já visto no curso. Dentro da função, crie uma cópia, chamada por exemplo de `lista_aux`, e trabalhe somente com ela:

```python
lista_aux = lista.copy()
lista_aux.append(2)
print(lista_aux)  # [1, 2]
```

Fora da função, continuamos exibindo a lista original:

```python
print(lista)  # [1]
```

O resultado confirma a diferença: a lista auxiliar tem 1 e 2, enquanto a original continua só com 1.

> [!atenção] Cuidado com argumentos mutáveis
> Quando a função recebe um objeto mutável, crie uma cópia dele para não alterar a referência externa. O escopo da função acaba quando ela encerra, mas a alteração já foi gravada no objeto mutável e, por isso, se propaga mesmo depois do fim da função.

### Resumindo a questão dos escopos

- **Variável global que não chega por argumento:** use a palavra reservada `global`, seguida do nome da variável que deseja utilizar.
- **Objeto mutável recebido como argumento, por referência:** crie uma cópia dele antes de modificar, para que o objeto externo não seja alterado.

### Fechamento do estudo de funções

Com isso se encerra o estudo de funções, que passou por estes pontos:

- como declarar uma função;
- argumentos nomeados e posicionais;
- valores padrão para os argumentos;
- tipos de retorno.

Para fixar o conteúdo, clone o repositório, caso ainda não tenha feito isso, ou pelo menos baixe os arquivos, e faça os testes na sua máquina. Isso é muito importante para que as dúvidas surjam, já que a aula trouxe muita coisa nova.

Na parte de funções, o Python tem recursos bem diferentes, que algumas linguagens não têm. Por isso, é normal ter entendido um recurso e ainda não se sentir totalmente seguro com ele: é tentando utilizá-lo que se fixa boa parte do conhecimento. Surgindo dúvidas, acesse a comunidade e pergunte, para receber ajuda no seu aprendizado.
