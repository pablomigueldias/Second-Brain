---
titulo: "Testes em Python para análise de dados: assert e PyTest"
tags: [python, testes, automacao, dados, ferramentas, fundamentos]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 6
conceitos: [Testes de código, Teste unitário, Comando assert, PyTest, Teste automatizado, Convenção de nome das funções de teste, Validação de funcionalidades, Confiabilidade em análise de dados]
---

# Testes em Python para análise de dados: assert e PyTest

> [!resumo] Do que se trata
> A aula explica por que testar o código é fundamental em análise de dados, área em que um pequeno erro em transformações, cálculos ou regras de negócio pode gerar análises incorretas e impactar decisões. Mostra o que os testes trazem ao projeto (evitar e corrigir erros, validar funcionalidades e facilitar a manutenção) e apresenta o teste unitário com `assert`, usando a função `soma` como exemplo. Por fim, ensina a automatizar os testes com PyTest, incluindo a convenção de nome das funções de teste e a diferença em relação ao `assert` simples.

## Para lembrar

- **Testes são validações, automáticas ou manuais, que verificam se os resultados do código estão corretos.**
- **Em projetos de dados, os testes ajudam a garantir que novos dados, regras e ajustes não quebrem o que já estava funcionando.**
- **Teste unitário é o teste de uma pequena unidade do código, como uma única função, verificada de forma isolada.**
- **Em `assert soma(2, 3) == 5`, se o resultado estiver correto nada acontece e o código continua; se estiver errado, o Python gera um erro.**
- **No PyTest, o `assert` fica dentro de uma função cujo nome começa com o prefixo de teste seguido de underline e do que se quer testar, padrão usado para identificar quais funções são testes.**

## O que esta nota responde

- Por que preciso testar o código em projetos de análise de dados?
- Como faço um teste unitário com assert em Python e o que acontece quando ele falha?
- Qual é a diferença entre usar assert simples e usar PyTest, e como devo nomear as funções de teste?

## Conceitos

**Testes de código** · **Teste unitário** · **Comando assert** · **PyTest** · **Teste automatizado** · **Convenção de nome das funções de teste** · **Validação de funcionalidades** · **Confiabilidade em análise de dados**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Importância e tipos de testes | ▪▪ |
| Teste unitário com assert e PyTest | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Testes** | Validações, automáticas ou manuais, que verificam se os resultados do código estão corretos. |
| **Teste unitário** | Teste de uma pequena unidade do código. No exemplo da aula, a unidade testada é a função soma. |
| **PyTest** | Biblioteca usada para automatizar testes: criamos um arquivo de teste, e o PyTest executa tudo automaticamente. |
| **Teste automatizado** | Sempre que se cria uma nova função ou se altera a lógica, dá para verificar se tudo continua funcionando como deveria. |

## Pegadinhas

- Quando o resultado está correto, o assert não faz nada visível: o código continua normalmente. O Python só gera um erro quando o resultado está errado.
- O assert simples é um teste isolado; no PyTest, o assert continua sendo usado, mas dentro de uma função de teste, como teste_soma, que faz parte de uma estrutura organizada.
- A função de teste não pode ter qualquer nome: segundo a aula, deve começar com test ou teste, seguido de underline e do que se quer testar, pois é por esse padrão que o PyTest a identifica.
- No exemplo do câncer de mama, os dois erros são problema, mas o mais preocupante é dizer que a pessoa não tem câncer quando ela tem, porque ela perde tempo para iniciar o tratamento.
- Teste não é uma etapa opcional: é fundamental, pois é uma forma de dar segurança ao projeto.

## Teste-se

> [!question]- O que acontece quando o resultado de um assert está correto? E quando está errado?
> Se está correto, nada acontece e o código continua funcionando normalmente. Se está errado, o Python gera um erro.

> [!question]- O que é um teste unitário?
> É o teste de uma pequena unidade do código. No exemplo da aula, a unidade testada é a função soma.

> [!question]- Em quais três frentes os testes contribuem para o projeto?
> Evitar e corrigir erros, validar funcionalidades e facilitar a manutenção.

> [!question]- Como deve ser o nome de uma função de teste e por quê?
> Deve começar com test ou teste, seguido de underline e do que se quer testar, como em teste_soma. O PyTest usa esse padrão para identificar quais funções são testes.

> [!question]- O que muda do assert simples para o PyTest?
> O teste passa a fazer parte de uma estrutura organizada. Podemos ter vários testes, em vários arquivos, e o PyTest executa todos eles.

> [!question]- O que os testes unitários permitem verificar em análise de dados?
> Se uma função de cálculo retorna o valor correto, se uma transformação está sendo feita corretamente e se um filtro está sendo aplicado corretamente.

## Conteúdo

### Por que testar o código

Depois de escrever o código, resta uma pergunta: como saber se tudo está funcionando? É aí que entram os **testes**, que servem para garantir que o código funciona corretamente.

> [!definicao] Testes
> Validações, automáticas ou manuais, que verificam se os resultados do código estão corretos.

Não basta confiar apenas na execução manual: é preciso criar essas validações.

A parte de testes foi uma das primeiras experiências profissionais da professora, e uma de que ela gosta muito. Ela se divertia testando para ver se tudo ficava funcionando, e se frustrava quando não funcionava.

### A importância dos testes em análise de dados

Em análise de dados, testar é de suma importância, porque o trabalho envolve transformações, cálculos e regras de negócio. Um pequeno erro em qualquer um desses pontos pode gerar análises incorretas e impactar a decisão.

> [!exemplo] Quando um simples erro é gravíssimo
> **Câncer de mama:** existe um dataset público sobre câncer de mama que pode ser utilizado em análises. Nele, um simples erro pode dizer que uma pessoa não tem câncer quando, na verdade, ela tem.
>
> Apontar que a pessoa tem câncer quando ela não tem já é um problema. Mas o caso contrário é ainda mais preocupante: se o algoritmo retorna incorretamente que ela não tem a doença, porque não foi testado direito, essa pessoa perde tempo para iniciar o tratamento.
>
> **Veículos autônomos:** nessa área, em que a professora trabalha, um simples erro pode matar ou ferir pessoas e destruir o meio ambiente.

Por isso, na área de dados e em ciência de dados, os testes são tão importantes quanto os bons resultados: são eles que garantem que esses resultados são, de fato, confiáveis.

### O que os testes trazem ao projeto

Os testes contribuem em três frentes:

- **Evitar e corrigir erros:** é possível testar se uma função de cálculo retorna o valor esperado, ou se uma etapa de limpeza de dados realmente remove os dados ruidosos ou inválidos.
- **Validar funcionalidades:** sempre que se cria uma nova função ou se altera a lógica, dá para verificar se tudo continua funcionando como deveria. É o que se chama de **teste automatizado**.
- **Facilitar a manutenção:** em projetos de dados, o código evolui com o tempo. Novos dados chegam, as regras mudam e as análises precisam ser ajustadas. Os testes ajudam a garantir que essas mudanças não quebrem o que já estava funcionando, e essa é a magia dos testes automatizados.

> [!atenção] Teste não é uma etapa opcional
> Na prática, testar não é algo que se escolhe fazer ou não: é fundamental, pois é uma forma de dar segurança ao projeto.

Com os testes, o projeto pode evoluir mesmo sabendo que erros podem surgir, porque há um aviso quando eles acontecem.

### Tipos de teste: testes unitários

Entre os tipos de teste com que se pode trabalhar estão os **testes unitários**, que ajudam a testar na prática esse tipo de problema. Um exemplo simples deixa a ideia mais clara.

Primeiro, define-se uma função `soma`, que retorna `a` mais `b`:

```python
def soma(a, b):
    return a + b
```

Em seguida, escreve-se um teste simples com `assert`, para verificar se a soma de 2 e 3 é igual a 5:

```python
assert soma(2, 3) == 5
```

### Teste unitário com `assert`

O exemplo `assert soma(2, 3) == 5` é um **teste unitário**: ele verifica se a função `soma`, que recebe dois valores e retorna o resultado da soma, está funcionando corretamente.

```python
assert soma(2, 3) == 5
```

O comando `assert` executa a função com os valores 2 e 3 e compara o retorno com o resultado esperado, 5. A partir dessa comparação, há dois desfechos possíveis:

- **resultado correto**: nada acontece, e o código continua funcionando normalmente;
- **resultado errado**: o Python gera um erro.

```mermaid
flowchart LR
    A["Executa soma(2, 3)"] --> B{"Resultado é igual a 5?"}
    B -->|"Sim"| C["O código continua normalmente"]
    B -->|"Não"| D["O Python gera um erro"]
```

> [!definicao] Teste unitário
> Teste de uma pequena unidade do código. Neste caso, a unidade testada é a função `soma`.

#### Por que isso importa em análise de dados

Em análise de dados, esse tipo de teste é muito importante, porque permite verificar se:

- uma função de cálculo está retornando o valor correto;
- uma transformação está sendo feita corretamente;
- um filtro está sendo aplicado corretamente.

A ideia é garantir que cada parte do código funcione corretamente de forma isolada. Isso aumenta a confiança no pipeline e evita que erros passem despercebidos durante a análise.

### Automatizando os testes com PyTest

O **PyTest** é uma biblioteca usada para automatizar testes. Em vez de executar os testes manualmente, criamos um arquivo de teste, e o PyTest executa tudo automaticamente.

Para utilizá-lo, o código anterior evolui um pouco: o `assert` passa a ficar dentro de uma função de teste, chamada `teste_soma`.

```python
def teste_soma():
    assert soma(2, 2) == 4
```

Dentro dessa função, o `assert` verifica se `soma(2, 2)` é igual a 4, ou seja, valida se a função `soma` está retornando o valor correto.

> [!atenção] Convenção de nome das funções de teste
> Toda função de teste deve começar com a palavra "teste", seja em inglês (`test`), seja em português (`teste`). Depois dela vem o underline e, em seguida, o que se quer testar, como em `teste_soma`.
> O PyTest usa esse padrão para identificar quais funções são, de fato, testes.

#### O que muda em relação ao `assert` simples

A diferença em relação ao `assert` simples é que agora o teste faz parte de uma estrutura organizada. Podemos ter vários testes, em vários arquivos, e o PyTest executa todos eles.

Em análise de dados, isso é muito útil porque permite testar as funções do projeto e garantir que tudo continua correto após mudanças no código. É o caso das funções de:

- transformação;
- cálculo de métrica;
- limpeza.

Assim, o PyTest permite transformar testes isolados em um sistema de validação automatizado, o que ajuda a aumentar a confiabilidade e a garantir a qualidade do projeto.
