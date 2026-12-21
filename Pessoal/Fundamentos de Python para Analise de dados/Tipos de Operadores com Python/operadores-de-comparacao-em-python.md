---
titulo: "Operadores de Comparação em Python"
tags: [python, operadores, fundamentos, variaveis, conceitos]
data: 2026-12-21
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 7
conceitos: [Operadores de comparação, Valor booleano (True/False), Igualdade (==) e diferença (!=), Maior (>) e maior ou igual (>=), Menor (<) e menor ou igual (<=), Tomada de decisão no código, Prática no VS Code]
---

# Operadores de Comparação em Python

> [!resumo] Do que se trata
> A aula apresenta os operadores de comparação em Python, que comparam dois valores e sempre retornam um booleano (True ou False). Usando as variáveis saldo e saque, testa igualdade, diferença, maior, maior ou igual, menor e menor ou igual, mostrando como os resultados mudam quando os valores são iguais, com prática no VS Code. Por fim, mostra a importância desses operadores para a tomada de decisões em sistemas reais, com o exemplo de um sistema bancário que só permite saque se saldo >= saque.

## Para lembrar

- **O resultado de um operador de comparação é sempre um valor booleano: True quando a condição é atendida, False quando não é.**
- **Os operadores de comparação em Python são ==, !=, >, >=, \< e \<=.**
- **Com valores iguais, > e \< retornam False, mas >= e \<= retornam True, porque a igualdade basta para atender a condição.**
- **Com saldo = 450 e saque = 200: == é False, != é True, > e >= são True, \< e \<= são False.**
- **Em um sistema bancário, o saque só deve ser permitido se saldo >= saque; se a comparação der False, a operação é bloqueada.**

## O que esta nota responde

- Quais são os operadores de comparação em Python e o que cada um retorna?
- Qual a diferença entre > e >= quando os dois valores são iguais?
- Como usar operadores de comparação para decidir se um saque é permitido em um sistema bancário?

## Conceitos

**Operadores de comparação** · **Valor booleano (True/False)** · **Igualdade (==) e diferença (!=)** · **Maior (>) e maior ou igual (>=)** · **Menor (<) e menor ou igual (<=)** · **Tomada de decisão no código** · **Prática no VS Code**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Operadores de comparação: conceito e prática | ▪▪ |
| Menor-igual e uso em sistema bancário | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Operadores de comparação** | Operadores usados para comparar dois valores. Dado um valor A e um valor B, eles respondem se A é maior, igual, menor ou diferente de B. |

## Pegadinhas

- Com valores iguais (saldo = 200, saque = 200), saldo > saque é False, mas saldo >= saque é True: a igualdade basta para o maior ou igual.
- Com valores iguais, saldo \< saque é False, mas saldo \<= saque é True.
- == testa igualdade e != testa diferença: com 450 e 200, == dá False e != dá True; com 200 e 200, os resultados se invertem.
- Com saldo = 450 e saque = 200, tanto \< quanto \<= retornam False, porque o saldo é maior.

## Teste-se

> [!question]- Que tipo de valor uma comparação sempre retorna?
> Sempre um valor booleano: True quando a condição é atendida e False quando não é.

> [!question]- Com saldo = 450 e saque = 200, quanto vale saldo != saque?
> True, porque 450 e 200 são diferentes.

> [!question]- Com saldo e saque valendo 200, quanto valem saldo > saque e saldo >= saque?
> saldo > saque é False, porque nenhum valor é maior. saldo >= saque é True, porque os valores são iguais.

> [!question]- Com saldo = 450 e saque = 200, quanto vale saldo \<= saque?
> False, porque o saldo é maior que o saque.

> [!question]- No exemplo do sistema bancário, que comparação decide se o saque é permitido?
> saldo >= saque. Se o resultado for True, o saque é permitido. Se for False, a operação é bloqueada.

## Conteúdo

## Operadores de comparação em Python

Esta aula mostra o que são os operadores de comparação, para que servem e como usá-los. Para acompanhar, é preciso ter o **Python** e o **VS Code** instalados.

### O que são os operadores de comparação

> [!definicao] Operadores de comparação
> Operadores usados para comparar dois valores. Dado um valor A e um valor B, eles respondem se A é maior, igual, menor ou diferente de B.

O resultado de uma comparação é sempre um **valor booleano**:

- `True` (verdadeiro), quando a condição é atendida;
- `False` (falso), quando a condição não é atendida.

É um conceito simples, mas muito usado em programação.

### Os operadores, um a um

Os exemplos a seguir usam duas variáveis: `saldo`, com valor 450, e `saque`, com valor 200.

#### Igualdade e diferença

O teste de **igualdade** pergunta se os dois valores são iguais. Como 450 é diferente de 200, a comparação retorna `False`.

O teste de **diferença** troca apenas o operador e pergunta se `saldo` é diferente de `saque`. Agora a resposta é `True`, porque 450 e 200 de fato são diferentes.

```python
saldo = 450
saque = 200
print(saldo == saque)
print(saldo != saque)
```

#### Maior e maior ou igual

Com os mesmos valores, as duas comparações retornam `True`: `saldo` é maior que `saque` e, por isso, também é maior ou igual a ele.

```python
print(saldo > saque)
print(saldo >= saque)
```

O resultado muda se `saldo` também valer 200. Nesse caso, `saldo > saque` retorna `False`, porque os valores são iguais e nenhum é maior. Já `saldo >= saque` retorna `True`, porque a igualdade basta para atender a condição.

#### Menor e menor ou igual

O menor ou igual funciona como o maior ou igual, só que no sentido oposto. Com `saldo` valendo 450 e `saque` valendo 200, as duas comparações retornam `False`, porque o saldo é maior que o saque.

```python
print(saldo < saque)
print(saldo <= saque)
```

Se `saldo` valesse 200, pelo menos uma das expressões retornaria `True`: `saldo <= saque`, porque os valores seriam iguais.

#### Resumo dos resultados

| Comparação | `saldo = 450`, `saque = 200` | `saldo = 200`, `saque = 200` |
|---|---|---|
| `saldo == saque` | `False` | `True` |
| `saldo != saque` | `True` | `False` |
| `saldo > saque` | `True` | `False` |
| `saldo >= saque` | `True` | `True` |
| `saldo < saque` | `False` | `False` |
| `saldo <= saque` | `False` | `True` |

### Prática no VS Code

No VS Code, crie um arquivo chamado *operadores de comparação* e declare `saldo` e `saque`, ambos com valor 200. Depois, teste cada comparação: salve o arquivo e execute-o a cada nova linha.

```python
saldo = 200
saque = 200
print(saldo == saque)
print(saldo != saque)
print(saldo > saque)
print(saldo >= saque)
print(saldo < saque)
print(saldo <= saque)
```

Os resultados obtidos são estes:

- `saldo == saque` retorna `True`, porque os dois valores são iguais;
- `saldo != saque` retorna `False`, pelo mesmo motivo;
- `saldo > saque` retorna `False`, porque os dois têm o mesmo valor e, portanto, o saldo não é maior;
- `saldo >= saque` retorna `True`: o saldo não é maior, mas é igual;
- `saldo < saque` retorna `False`, porque o saldo não é menor que o saque;
- `saldo <= saque` retorna `True`, porque o saldo é igual ao saque.

Ao executar o programa novamente com os operadores `<` e `<=`, o resultado é `False` na primeira comparação e `True` na segunda: o saldo não é menor que o saque, mas é menor ou igual, porque os dois valores são iguais.

### Por que os operadores de comparação importam

Os operadores de comparação vão ser usados com muita frequência. Ao programar, atribuímos valores às variáveis, e a partir desses valores o programa precisa tomar decisões.

> [!exemplo] O sistema bancário
> Imagine um sistema bancário, seguindo a linha de `saldo` e `saque`. O usuário digita o valor que quer sacar, por exemplo R$ 200,00. O sistema também conhece o saldo desse usuário; suponha que ele seja de R$ 200,00, igual ao valor definido no exemplo anterior.
>
> Em um sistema em produção, faz sentido permitir que a pessoa saque apenas o valor que tem em conta. Para isso, o código precisa fazer uma comparação: o saldo da pessoa é maior ou igual ao saque que ela quer fazer? Se o resultado for `False`, a operação não pode ser permitida.

```mermaid
flowchart LR
    A["Usuário informa o valor do saque"] --> B["saldo >= saque?"]
    B -- "True" --> C["Permite o saque"]
    B -- "False" --> D["Bloqueia a operação"]
```

Por isso, apesar de ser simples de explicar, esse conceito está presente em praticamente todo o tempo de quem desenvolve sistemas reais e corporativos.

### Praticando

O arquivo da aula está disponível para download. Baixe-o, execute-o localmente, faça alterações e teste com outras variáveis e com seus próprios exemplos. Se surgir alguma dúvida, leve-a para a comunidade do curso.

## Relacionado

- [[estruturas-de-controle-e-operadores-em-scilab]]
- [[operadores-logicos-e-comparacao-de-dados-em-r]]
- [[operadores-aritmeticos-e-precedencia-de-operadores-em-python]]
- [[estruturas-condicionais-e-operadores-logicos-em-algoritmos]]

---

## Revisão da transcrição

Termos que o Whisper errou e o glossário corrigiu — confira se algum ficou errado e ajuste `data/glossario.json`:

- `Python 3 → Python`
