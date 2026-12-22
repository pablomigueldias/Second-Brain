---
titulo: "Strings de Múltiplas Linhas em Python: Aspas Triplas, Recuos e Montagem de Menus"
tags: [python, fundamentos, linguagens-de-programacao, variaveis, estudo]
data: 2026-12-22
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 5
conceitos: [String de múltiplas linhas, String tripla, Aspas triplas simples e duplas, Preservação de espaços e recuos, Interpolação com f-string, Concatenação de strings, Quebra de linha com \n, Montagem de menus]
---

# Strings de Múltiplas Linhas em Python: Aspas Triplas, Recuos e Montagem de Menus

> [!resumo] Do que se trata
> A aula ensina a criar strings de múltiplas linhas (ou strings triplas) em Python com três aspas duplas ou simples, combinadas com f-string e com espaços e recuos preservados na exibição. Mostra quando usá-las, em menus e mensagens grandes, e compara a montagem de um menu direto no print com a alternativa trabalhosa de concatenar linha por linha com quebras de linha. Fecha com os materiais de apoio, que são o repositório de código e a documentação em português, e com orientações para praticar os exemplos.

## Para lembrar

- **String de múltiplas linhas (ou string tripla) é definida com três aspas na atribuição e pode ocupar várias linhas do código.**
- **Todos os espaços em branco e recuos escritos dentro da string tripla são incluídos na string final e aparecem na exibição.**
- **Três aspas simples e três aspas duplas têm comportamento exatamente igual em strings de múltiplas linhas.**
- **Colocar f antes das três aspas permite interpolar variáveis dentro do texto de várias linhas.**
- **Para menus e mensagens grandes, a string tripla define o texto todo de uma vez, sem concatenar linha por linha nem repetir vários \n.**

## O que esta nota responde

- Como escrevo um texto de várias linhas em Python sem ficar repetindo \n?
- Tem diferença entre usar três aspas simples e três aspas duplas em uma string?
- Por que o menu que montei com string tripla aparece com recuo quando dou print?

## Conceitos

**String de múltiplas linhas** · **String tripla** · **Aspas triplas simples e duplas** · **Preservação de espaços e recuos** · **Interpolação com f-string** · **Concatenação de strings** · **Quebra de linha com \n** · **Montagem de menus**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Strings triplas: definição, recuos e menus | ▪▪ |
| Vantagem prática, materiais e prática | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **String de múltiplas linhas (ou string tripla)** | String definida informando três aspas, simples ou duplas, durante a atribuição. Ela pode ocupar várias linhas do código, e todos os espaços em branco são incluídos na string final. |

## Pegadinhas

- String de múltiplas linhas e string tripla não são coisas diferentes: são dois nomes para a mesma coisa.
- Três aspas simples e três aspas duplas se comportam exatamente igual; o que muda o recuo no resultado são os espaços escritos dentro da string, não o tipo de aspas.
- Quem coloca o valor de `nome` no texto não são as três aspas, é o `f` no começo da string, que indica a interpolação das f-strings.
- Na string tripla escrita dentro do `print`, o recuo que vem da posição do texto no código também aparece na exibição; no menu concatenado linha por linha, esse recuo não está lá.
- Na concatenação é preciso escrever `\n` para pular de linha; na string tripla, não é preciso repetir vários `\n`.

## Teste-se

> [!question]- Como se define uma string de múltiplas linhas em Python?
> Informando três aspas, simples ou duplas, durante a atribuição. O texto fica entre as aspas de abertura e as de fechamento.

> [!question]- O que acontece com os espaços em branco e recuos dentro da string tripla?
> São todos incluídos na string final. Ao exibir, a formatação e os recuos são preservados.

> [!question]- Há diferença entre usar três aspas simples e três aspas duplas?
> Não. O comportamento é exatamente igual.

> [!question]- Em quais duas situações a string tripla é útil?
> Quando você quer montar um menu e quando quer mostrar uma mensagem grande ao usuário.

> [!question]- Como seria montar o menu sem a string tripla?
> Seria preciso definir uma string inicial, usar `\n` para pular de linha e ir somando cada parte à variável `menu`. Dá muito trabalho, por isso é melhor definir tudo de uma vez com a string tripla.

> [!question]- É obrigatório guardar a string tripla em uma variável antes de exibi-la?
> Não. Ela pode ser escrita diretamente dentro do `print`, e todo o recuo é mantido na exibição.

## Conteúdo

### Strings de múltiplas linhas

A **string de múltiplas linhas** é um texto que pode ocupar várias linhas do código. Ela serve para escrever de uma só vez mensagens grandes ou menus, sem concatenar linha por linha.

> [!definicao] String de múltiplas linhas (ou string tripla)
> String definida informando três aspas, simples ou duplas, durante a atribuição. Ela pode ocupar várias linhas do código, e todos os espaços em branco são incluídos na string final.

Na literatura, também aparece o nome **string tripla**. Os dois termos falam da mesma coisa.

### Exemplo com três aspas duplas

O primeiro exemplo parte de uma variável `nome`, também do tipo string, cujo valor entra no meio da string tripla. As três aspas duplas aparecem na primeira linha e de novo no final, com a mensagem entre elas:

```python
mensagem = f"""
Olá, meu nome é {nome}
Eu estou aprendendo
"""
print(mensagem)
```

O `f` no começo da string indica a técnica de interpolação das f-strings, que coloca o valor de `nome` dentro do texto.

Ao executar, a formatação da string é preservada, inclusive os espaços em branco.

### Exemplo com três aspas simples e recuos diferentes

O segundo exemplo deixa mais clara a preservação dos espaços e da indentação dentro da string. Ele usa a mesma mensagem, agora com aspas simples, espaçamentos diferentes e uma linha a mais no final:

```python
mensagem = f'''
Olá, meu nome é {nome}
    Eu estou aprendendo
        Essa mensagem tem diferentes recuos
'''
print(mensagem)
```

O resultado mantém esses recuos. O comportamento é exatamente igual com aspas simples ou duplas: não há diferença entre elas.

### Quando usar

As strings de múltiplas linhas são úteis em duas situações:

- quando você quer montar um menu;
- quando você quer mostrar uma mensagem grande ao usuário.

Em vez de concatenar várias strings, uma linha por vez, você define uma string tripla, coloca toda a mensagem ali e já formata o texto.

### Exercício: montando um menu

A string tripla também pode ser escrita diretamente dentro do `print`, sem passar por uma variável. No exercício, ela contém o título do menu, as opções e, no final, uma mensagem com uma formatação diferente.

Na exibição, todo o recuo é mantido, inclusive o que vem da posição do texto dentro do `print`. Isso é interessante para deixar um menu bonito.

#### A alternativa trabalhosa: concatenar linha por linha

Sem a string tripla, seria preciso definir uma string inicial, usar `\n` para pular de linha e ir somando cada parte à variável `menu`:

```python
menu = "Menu\n"
menu = menu + "\n"
menu = menu + "Depositar"
print(menu)
```

Cada linha tem um papel:

- a primeira define o título e usa `\n` para pular de linha;
- a segunda acrescenta mais um `\n`, que corresponde à linha em branco do menu;
- a terceira coloca a opção de depositar, e o menu continua sendo montado da mesma forma.

Ao exibir esse menu, o recuo que aparecia na string tripla já não está lá. Continuando a montagem, o resultado ficaria igual, mas isso dá muito trabalho. Por isso, é muito melhor usar a string tripla e definir tudo de uma vez só.

A grande vantagem de definir o texto todo de uma vez só, como no exemplo do menu, aparece na prática: conseguimos montar um texto de várias linhas sem ter que repetir vários `\n` ao longo da string.

### Materiais para continuar o estudo

O conteúdo de strings é um pouco mais extenso, por isso foi visto parte a parte durante a própria aula, em vez de ficar todo para o final. Para revisar e se aprofundar, há três links de apoio:

| Material | O que contém |
|---|---|
| Repositório de código | Os quatro arquivos da aula, com todos os exemplos escritos |
| Documentação de strings | A parte específica de strings, em um texto um pouco mais leve |
| Documentação dos tipos de dados | A explicação sobre o tipo texto, incluindo toda a parte de formatação |

Os dois links da documentação são muito importantes e estão em português, pois essa parte já foi traduzida. São um bom material de leitura complementar.

### Como praticar

Quem não escreveu os exemplos durante a aula pode partir dos arquivos prontos:

- baixe os arquivos do repositório;
- execute os exemplos no seu computador;
- altere o que for necessário e faça as suas próprias modificações;
- monte também os seus próprios exemplos;
- se restar alguma dúvida, ou se você travar em algum erro, leve a questão ao Discord, onde é possível receber ajuda.

Com isso, fecha-se o conjunto de recursos de strings apresentado nesta aula.

## Relacionado

- [[metodos-de-string-em-python-upper-lower-title-strip-center-e-join]]
- [[interpolacao-de-variaveis-em-strings-em-python-format-e-f-string]]
- [[tipos-de-dados-em-python-categorias-numericos-booleanos-strings-e-modo-interativ]]
- [[conversao-de-tipos-em-python-construtores-int-float-e-str-divisao-com-e-e-f-stri]]
