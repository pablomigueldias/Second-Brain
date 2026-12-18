Link do conteúdo: [Exemplo Diagrama Sequencial](https://www.youtube.com/watch?v=LeV6RO-6Tn4&list=PLucm8g_ezqNqCRGHGHoacCo6N1bfN7hXZ&index=9)

## Como criar um Diagrama de Sequência

> [!definicao] Diagrama de Sequência
> O **diagrama de sequência** mostra os atores e objetos que participam de um caso de uso e as mensagens que eles trocam entre si, na ordem em que elas acontecem.

A criação parte de um caso de uso já escolhido e avança, passo a passo, até o desenho. Os passos recomendados são:

1. **Selecionar um caso de uso** no diagrama de casos de uso.
2. **Escrever uma descrição detalhada** do que o caso de uso faz, ou seja, a sua **narrativa**.
3. **Identificar os atores e objetos** que interagem.
4. **Identificar as mensagens** que os objetos trocam entre si.
5. **Determinar a sequência** das mensagens.
6. **Determinar condições especiais** (loops, fluxos, alternativos, etc.).
7. **Desenhar o diagrama.**

```mermaid
flowchart LR
    A["1. Selecionar caso de uso"] --> B["2. Escrever a narrativa"]
    B --> C["3. Identificar atores e objetos"]
    C --> D["4. Identificar mensagens"]
    D --> E["5. Determinar a sequência"]
    E --> F["6. Determinar condições especiais"]
    F --> G["7. Desenhar o diagrama"]
```

Repare que o desenho é o último passo: tudo o que vem antes serve para reunir o que será desenhado. O exemplo a seguir aplica essa ideia a um sistema de biblioteca.

## Exemplo: Sistema de Biblioteca

O `Sistema de Biblioteca` é o exemplo de diagrama de casos de uso que serve de ponto de partida para o diagrama de sequência.

### O que o sistema faz

- Permite cadastrar novos usuários (público geral e operadores do sistema).
- Permite realizar empréstimo de livros.
- Calcula multa por atraso na devolução dos livros.
- Permite cadastrar novos títulos no acervo.

### Diagrama de casos de uso (fragmento)

Essas funcionalidades são representadas pelo diagrama de casos de uso a seguir:

![[Pasted image 20260105162324.png]]

## Identificar objetos e atores envolvidos

Esta etapa define quem participa da interação, isto é, quem envia e quem recebe as mensagens do diagrama. No exemplo, há três participantes:

- **Operador do sistema** (bibliotecário)
- **Sistema de Gerenciamento da Biblioteca**
- **Banco de dados do sistema**

![[Pasted image 20260105162555.png]]

## Descrição detalhada do caso de uso

A descrição detalhada conta, em ordem, o que acontece no caso de uso. É dela que saem as mensagens do diagrama e a sua sequência.

> [!exemplo] Narrativa: criação de um novo usuário
> 1. O operador requisita ao sistema a criação de um novo usuário.
> 2. O operador seleciona o tipo de conta de usuário.
> 3. O operador fornece os dados do usuário.
> 4. O sistema verifica os dados no banco de dados.
> 5. A nova conta de usuário é criada e gravada no banco de dados (BD).
> 6. O sistema confirma a criação da conta.

Com os participantes identificados e a narrativa em ordem, chega-se ao diagrama:

![[EXEMPLO2.png]]
