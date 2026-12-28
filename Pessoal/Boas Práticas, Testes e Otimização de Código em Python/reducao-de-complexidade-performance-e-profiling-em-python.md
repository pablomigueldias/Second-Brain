---
titulo: "Redução de complexidade, performance e profiling em Python"
tags: [python, otimizacao, dados, pandas, caso-pratico, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 5
conceitos: [Redução de complexidade, Divisão do código em partes menores, Performance, Profiling, Módulo time, Gargalos em pipelines de dados, Funções nativas, Operações vetorizadas]
---

# Redução de complexidade, performance e profiling em Python

> [!resumo] Do que se trata
> A aula mostra como reduzir a complexidade do código dividindo a lógica em partes menores, como separar a filtragem da transformação dos dados. Em seguida, trata de performance e profiling, usando o módulo time para medir a duração das operações e localizar gargalos em pipelines de dados, e recomenda funções nativas, operações vetorizadas do NumPy e métodos do Pandas no lugar de loops tradicionais. Por fim, reúne os conceitos em um projeto com a função calcular_total_vendas, um exemplo de código claro, reutilizável e fácil de testar.

## Para lembrar

- **Separar a filtragem e a transformação em etapas distintas deixa o código mais legível, testável e fácil de modificar: se a regra muda, altera-se só a parte afetada.**
- **Em análise de dados, a clareza é mais importante do que o código ser compacto: funcionar em uma linha não significa ser o mais adequado.**
- **Profiling é medir o desempenho do código para saber quanto tempo uma operação leva e identificar possíveis gargalos.**
- **Para medir o tempo com o módulo time, registra-se o tempo inicial, executa-se o bloco de código, registra-se o tempo final e calcula-se quanto a operação levou.**
- **Funções nativas como sum, operações vetorizadas do NumPy e métodos do Pandas tendem a ser mais otimizados do que loops tradicionais.**

## O que esta nota responde

- Como medir quanto tempo um trecho de código Python leva para rodar?
- Por que dividir uma função que filtra e transforma dados em partes menores?
- O que usar no lugar de loops tradicionais para deixar a análise de dados mais rápida?

## Conceitos

**Redução de complexidade** · **Divisão do código em partes menores** · **Performance** · **Profiling** · **Módulo time** · **Gargalos em pipelines de dados** · **Funções nativas** · **Operações vetorizadas**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Redução de complexidade, performance e profiling | ▪▪ |
| Ferramentas otimizadas e projeto final | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Profiling** | Medir o desempenho do código para entender quanto tempo uma operação leva e identificar possíveis gargalos. |
| **Performance** | Está relacionada à velocidade e à eficiência do código. |

## Pegadinhas

- O problema da função `processar` não é a sintaxe, é a concentração de lógica (filtrar e multiplicar) em um único lugar.
- Funcionar em uma linha não significa ser o código mais adequado: em análise de dados, a clareza é mais importante do que ser compacto.
- Código correto e conciso não é sinônimo de código simples: ele ainda pode ser difícil de entender, dependendo do contexto.
- Não basta o resultado da análise ser bom: é preciso saber se, quando aplicado, o sistema consegue ser escalável e rápido.
- Implementar a lógica por conta própria não é mais rápido: as funções nativas, que a linguagem já traz prontas, é que são.

## Teste-se

> [!question]- Quais são as duas coisas que a função `processar` faz ao mesmo tempo?
> Ela filtra os valores maiores que 10 e multiplica esses valores por 2.

> [!question]- Que vantagens traz dividir o código em partes menores?
> O código fica mais legível, mais fácil de testar e mais fácil de modificar. Se a regra mudar, altera-se apenas a parte que mudou, sem afetar o restante do pipeline.

> [!question]- Qual é a sequência para medir o tempo de uma operação com o módulo `time`?
> Registrar o tempo inicial, executar o bloco de código, registrar o tempo final e calcular quanto tempo a operação levou.

> [!question]- Quais recursos tendem a ser mais otimizados do que os loops tradicionais?
> As funções nativas, as operações vetorizadas no NumPy e os métodos do Pandas.

> [!question]- Por que o projeto final usa `sum(vendas)` em `calcular_total_vendas`?
> Porque `sum` é uma função nativa e otimizada. Seu uso mostra preocupação com a performance, pois evita loops desnecessários.

> [!question]- O que o exemplo do drone ilustra?
> Que um bom resultado de análise não basta. Em um sistema embarcado, não faz sentido esperar dois dias por uma decisão, então a solução também precisa ser rápida.

## Conteúdo

### Redução de complexidade

A **redução de complexidade** é uma prática importante também em análise de dados. Mesmo um código correto, e até conciso, pode se tornar difícil de entender, dependendo do contexto.

Veja esta função, que processa uma lista:

```python
def processar(lista):
    return [x * 2 for x in lista if x > 10]
```

Ela faz duas coisas ao mesmo tempo:

- filtra os valores maiores que 10;
- multiplica esses valores por 2.

O problema aqui não é a sintaxe, mas a concentração de lógica em um único lugar, ponto que já apareceu anteriormente. Quando tudo fica junto, o código tende a ser mais difícil de ler e também mais difícil de manter.

#### Dividir em partes menores

Uma boa prática é dividir o código em partes menores: uma etapa para filtrar os dados e outra para transformar os valores.

```mermaid
flowchart LR
    A["Lista de dados"] --> B["Filtrar: valores maiores que 10"]
    B --> C["Transformar: multiplicar por 2"]
    C --> D["Resultado"]
```

Essa separação torna o código mais legível, mais fácil de testar e mais fácil de modificar. Se a regra mudar, altera-se apenas a parte que mudou, sem afetar o restante do pipeline.

> [!atenção] Funcionar em uma linha não basta
> O fato de o código funcionar em uma linha não significa que ele seja o mais adequado. Em análise de dados, a clareza é mais importante do que ser compacto.

### Performance

A **performance** está relacionada à velocidade e à eficiência do código. Em projetos pequenos, isso pode até não fazer muita diferença. Já em análise de dados, em que se trabalha com grandes volumes, um código lento pode impactar o tempo de processamento.

Por isso, além de escrever um código limpo, bonito e correto, com a melhor estrutura de dados, também é preciso pensar em eficiência.

### Profiling: medir o desempenho do código

É nesse ponto que entra o conceito de **profiling**.

> [!definicao] Profiling
> Medir o desempenho do código para entender quanto tempo uma operação leva e identificar possíveis gargalos.

#### Medindo o tempo com o módulo `time`

Uma forma de fazer essa medição é usar uma biblioteca muito conhecida, a `time`. O processo segue esta sequência:

```mermaid
flowchart LR
    A["Registrar o tempo inicial"] --> B["Executar o bloco de código"]
    B --> C["Registrar o tempo final"]
    C --> D["Calcular quanto tempo a operação levou"]
```

No exemplo da aula, o bloco de código executado é um loop. Com os tempos inicial e final registrados, calcula-se quanto tempo aquela operação levou para ser executada.

#### Utilidade em pipelines de dados

Essa medição é muito útil em pipelines de dados, porque permite saber quanto tempo leva para:

- carregar um dataset;
- aplicar algumas transformações;
- gerar um relatório.

Ela também ajuda a avaliar se a solução faz sentido na prática. Não basta saber se o resultado é bom: é preciso saber se, quando aplicado, o sistema consegue ser escalável e rápido.

> [!exemplo] O sistema embarcado em um drone
> Imagine que a análise de dados teve um bom resultado e o sistema ficou maravilhoso. Na prática, porém, ele será aplicado em um sistema embarcado, como um drone. Faz sentido esperar dois dias por uma decisão, ou é melhor que ele decida mais rápido?

Com o módulo `time`, portanto, é possível identificar as partes mais lentas do código e tentar otimizá-las.

No exemplo com listas, somamos um milhão de números usando uma função nativa do Python. Esse é o ponto importante: as funções nativas, que a linguagem já traz prontas, são mais rápidas do que implementar a mesma lógica por conta própria.

Em análise de dados, isso faz toda a diferença, porque trabalhamos com grandes volumes de dados. Por isso, pequenas decisões de implementação podem impactar o tempo de execução.

### Prefira ferramentas já otimizadas

Alguns recursos tendem a ser mais otimizados do que os loops tradicionais:

- as funções nativas;
- as operações vetorizadas no NumPy;
- os métodos do Pandas.

> [!atenção] Evite reinventar a moda
> Sempre que possível, utilize as funções e as ferramentas já otimizadas.

### Projeto final: juntando os conceitos

O projeto final segue o que já foi feito em todas as aulas e sumariza o conteúdo visto, reunindo todos os conceitos em um único código.

O primeiro elemento é a função `calcular_total_vendas`. O nome já é descritivo e comunica claramente o que está sendo calculado, o que segue o princípio de código limpo e boas práticas.

Dentro da função, utilizamos `sum(vendas)`:

```python
def calcular_total_vendas(vendas):
    return sum(vendas)
```

A `sum` é uma função nativa e também otimizada. Seu uso mostra uma preocupação com a performance, pois evita loops desnecessários.

Depois da função vêm os dados, que representam um conjunto de vendas. Em um cenário real, eles poderiam vir de uma API ou de um banco de dados.

Por fim, o código exibe o resultado: mil, que representa a soma das vendas.

### O que esse exemplo ensina

Mesmo sendo um exemplo simples, ele reflete um padrão que podemos utilizar em análise de dados: uma função clara, reutilizável e fácil de testar.

Esse é exatamente o objetivo:

- escrever um código organizado e performático;
- mantê-lo alinhado com a lógica de análise;
- garantir que o pipeline seja confiável e fácil de evoluir.

Com isso, o curso é finalizado, e a próxima aula traz o projeto final.
