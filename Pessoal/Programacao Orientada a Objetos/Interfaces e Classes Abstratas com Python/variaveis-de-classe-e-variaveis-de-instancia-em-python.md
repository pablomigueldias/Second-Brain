---
titulo: "Variáveis de classe e variáveis de instância em Python"
tags: [python, programacao-orientada-a-objetos, variaveis, conceitos, fundamentos, estudo]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 7
conceitos: [Variável de classe, Variável de instância, Construtor __init__, self, Método __str__, Escopo dos atributos, Acesso pelo objeto ou pela classe]
---

# Variáveis de classe e variáveis de instância em Python

> [!resumo] Do que se trata
> A aula explica a diferença entre variáveis de classe, compartilhadas por todos os objetos, e variáveis de instância, das quais cada objeto tem a sua própria cópia. Com a classe Estudante, mostra como identificar cada tipo no código pelo local da declaração e pelo uso do self, e testa o que acontece ao alterar a matrícula de um aluno e a escola na classe. Também compara o acesso a escola pelo objeto e pela classe, o efeito sobre objetos criados depois da mudança e o caso de Estudante.nome, que não influencia os nomes dos alunos.

## Para lembrar

- **Variável declarada direto no corpo da classe é de classe; variável definida com self no construtor é de instância.**
- **O atributo de classe precisa ser declarado já com um valor atribuído; sem isso, o código dá erro.**
- **Alterar um atributo de instância, como aluno_1.matricula = 3, afeta só aquele objeto e não muda os demais.**
- **Alterar a variável pela classe, como Estudante.escola = "Python", muda o valor nas instâncias já criadas e nas que forem criadas depois.**
- **aluno_1.escola altera a escola apenas do aluno 1, enquanto Estudante.escola altera para todos; já usar Estudante.nome não influencia os nomes dos alunos.**

## O que esta nota responde

- Qual é a diferença entre variável de classe e variável de instância em Python?
- Como eu sei, olhando o código, se um atributo é de classe ou de instância?
- O que acontece com os objetos já criados quando eu altero uma variável pela classe em vez de pelo objeto?

## Conceitos

**Variável de classe** · **Variável de instância** · **Construtor __init__** · **self** · **Método __str__** · **Escopo dos atributos** · **Acesso pelo objeto ou pela classe**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Conceitos, identificação e exemplo da classe | ▪▪ |
| Efeito de alterar instância e classe | ▪▪ |
| Resumo e encerramento da aula | ▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Atributo de instância** | É diferente para cada objeto, pois cada objeto tem a sua própria cópia. |
| **Atributo de classe** | É compartilhado entre os objetos: pertence à classe e é único para todos eles. |
| **self** | É a instância passada para o construtor; o que é definido com self pertence ao objeto. |

## Pegadinhas

- `aluno_1.escola = ...` altera apenas o aluno 1; `Estudante.escola = ...` altera para todos os objetos.
- Ler `aluno_1.escola` funciona normalmente, mas alterar por esse caminho não muda a variável para os outros alunos.
- Alterar `Estudante.nome` não influencia os nomes dos alunos, porque `nome` é variável de instância, não de classe.
- Variável de classe é declarada direto no corpo da classe; variável de instância é a definida com `self` no construtor.
- Alterar a variável de classe não vale só para objetos novos: as instâncias já criadas também passam a refletir o novo valor.
- O atributo de classe precisa ser declarado já com um valor, senão o código dá erro; declarar sem atribuir só é possível com o módulo `typing`.

## Teste-se

> [!question]- Na classe `Estudante`, quais atributos são de classe e quais são de instância?
> `escola` é atributo de classe. `nome` e `matricula` (chamado de `numero` no primeiro exemplo) são atributos de instância, declarados no construtor.

> [!question]- O que acontece com o aluno 2 quando se faz `aluno_1.matricula = 3`?
> Nada. A matrícula é variável de instância, então só o aluno 1 muda.

> [!question]- O que acontece com os alunos já criados ao executar `Estudante.escola = "Python"`?
> A escola muda para todos eles, porque foi alterada a variável de classe, que é única para todos os objetos.

> [!question]- Com que escola nasce o aluno 3, criado depois da alteração na classe?
> Nasce diretamente com Python. Já os alunos 1 e 2 nasceram com DIO e passaram para Python depois da alteração.

> [!question]- Por que alterar `Estudante.nome` não muda os nomes dos alunos?
> Porque `nome` não foi declarado no corpo da classe, e sim como variável de instância, ligada ao `self`.

> [!question]- Por que o atributo de classe precisa receber um valor na declaração?
> Porque o Python é dinamicamente tipado e exige a declaração junto com a atribuição. Sem isso, o código dá um erro.

## Conteúdo

### Variáveis de classe e variáveis de instância

O objetivo desta aula é entender a diferença entre **variáveis de classe** e **variáveis de instância** e como utilizar cada uma em Python. O único requisito são os conhecimentos básicos da linguagem. O percurso tem uma etapa só: o conceito é apresentado e já trabalhado no código.

### Atributos do objeto

Todos os objetos nascem com o mesmo número de atributos, de classe e de instância. O que muda é a forma como cada tipo se relaciona com os objetos.

> [!definicao] Atributo de instância e atributo de classe
> **Atributo de instância**: é diferente para cada objeto, pois cada objeto tem a sua própria cópia.
> **Atributo de classe**: é compartilhado entre os objetos.

### Como identificar cada tipo no código

O exemplo da aula é uma classe `Estudante`, composta por:

- um atributo `escola`;
- um atributo `nome`;
- um atributo `numero`;
- um construtor, o `__init__`, onde são declarados os atributos `nome` e `numero`;
- um método `__str__`, que faz a representação do objeto.

Depois da classe, são instanciados dois estudantes, cada um com os seus atributos.

Para saber o que é de classe e o que é de instância, observe onde a variável é declarada. Toda variável de classe aparece logo após a definição da classe, isto é, depois da palavra reservada `class` e do nome dela, neste caso `Estudante`. Ali vem a lista de atributos, cada um com seu nome e já com a atribuição de um valor.

Por isso, `escola` é um atributo de classe, compartilhado entre os objetos guardados nas duas variáveis que armazenam as instâncias de `Estudante`. Já `nome` e `numero`, declarados no construtor, são atributos de instância.

> [!atenção] O atributo de classe precisa receber um valor
> Como o Python é dinamicamente tipado, é preciso fazer a declaração junto com a atribuição. Sem isso, o código não funciona e dá um erro.
> Com o módulo `typing`, que será visto mais para frente, é possível declarar sem fazer uma atribuição. Por enquanto, a regra é sempre atribuir.

### Criando o exemplo na prática

O exemplo é criado na pasta de número 7, em um arquivo sobre atributos de classe e instância. A construção segue estes passos:

- definir a classe `Estudante`;
- definir o atributo de classe `escola`, já com um valor;
- definir o construtor, que recebe `nome` e `matricula` (nome usado aqui no lugar de `numero`);
- definir um `__str__` bem simples, só para verificar os dados, com o nome seguido por matrícula e escola.

Neste exemplo não há preocupação em encapsular os dados, então todos os atributos ficam públicos.

No código abaixo, `"..."` marca o lugar do valor dado a `escola`:

```python
class Estudante:
    escola = "..."

    def __init__(self, nome, matricula):
        self.nome = nome
        self.matricula = matricula

    def __str__(self):
        return f"{self.nome} {self.matricula} {self.escola}"
```

Com a classe pronta, são instanciados dois alunos: Guilherme, com a matrícula 1, e Giovana, com a matrícula 2. Em seguida, os dados de ambos são exibidos:

```python
aluno_1 = Estudante("Guilherme", 1)
aluno_2 = Estudante("Giovana", 2)

print(aluno_1)
print(aluno_2)
```

Ao executar o arquivo, os valores corretos aparecem para cada aluno.

### A diferença na prática: alterando um atributo de instância

O atributo de instância é único para cada objeto, ou seja, para cada instância. Isso significa que alterar o número de matrícula do aluno 1 não deve influenciar o número de matrícula do aluno 2.

Para comprovar que o atributo de instância é único para cada objeto, altera-se o número de matrícula do aluno 1 e verifica-se se o aluno 2 é afetado.

### Testando a variável de instância

Para facilitar a exibição, vale criar uma função `mostrar_valores`, que recebe os objetos e imprime cada um deles. Assim, basta passar todos os alunos em uma única chamada.

O teste segue estes passos:

- instanciar os dois estudantes: o primeiro, Guilherme, com matrícula 1, e a segunda, Giovanna, com matrícula 2;
- exibir os valores;
- trocar a matrícula do aluno 1 para 3;
- exibir os valores de novo e comparar.

```python
mostrar_valores(aluno_1, aluno_2)

aluno_1.matricula = 3
mostrar_valores(aluno_1, aluno_2)
```

O resultado confirma a regra: Guilherme estava com a matrícula 1 e passou para a 3, enquanto a matrícula do aluno 2 não sofreu nenhuma influência. É a questão do escopo funcionando: as variáveis de instância pertencem a cada instância.

### Alterando a variável de classe

O comportamento muda quando a alteração é feita na própria classe. A variável `escola` está definida na classe `Estudante`, e seu valor pode ser trocado por meio dela:

```python
Estudante.escola = "Python"
mostrar_valores(aluno_1, aluno_2)
```

Agora a escola muda para os dois alunos, inclusive para Giovanna, que é outro objeto. Isso acontece porque foi alterada a variável de classe, e não mais a de instância. Por isso, todas as instâncias já criadas passam a refletir a nova escola.

#### O efeito sobre objetos criados depois

A alteração também vale para os objetos criados depois dela. Se, após a troca, for criado um aluno 3, também da classe `Estudante` e com matrícula 3, ele já nasce com a escola nova.

> [!exemplo] A escola antes e depois da alteração
> Os alunos 1 e 2 nasceram com a escola DIO e, depois da alteração na classe, passaram para Python. Já o aluno 3, criado após a mudança, nasceu diretamente com Python.

### Variável de instância × variável de classe

A diferença está em quem guarda o valor. Na **variável de instância**, cada objeto tem a sua própria cópia. Já a **variável de classe** pertence à classe e é única para todos os objetos.

| Aspecto | Variável de instância | Variável de classe |
| --- | --- | --- |
| A quem pertence | A cada objeto | À classe |
| Cópias | Uma por objeto | Uma única para todos os objetos |
| Efeito da alteração | Só no objeto alterado | Em todas as instâncias, já criadas ou novas |
| Exemplo na aula | `nome` e `matricula` | `escola` |

### Acessando `escola` pelo objeto ou pela classe

Também é possível acessar a escola a partir de um objeto, com `aluno_1.escola`: a variável é encontrada normalmente. Porém, ao fazer a alteração por esse caminho, só o aluno 1 muda, porque se está falando de um objeto e, portanto, da instância.

Para alterar o valor de todos, é preciso usar o nome da classe, com `Estudante.escola`.

> [!atenção] O que vem antes do ponto define o alcance da alteração
> `aluno_1.escola` altera apenas o aluno 1. `Estudante.escola` altera para todo mundo.

### E se a alteração for em `Estudante.nome`?

Resta uma dúvida natural: o que acontece ao usar o nome da classe com um atributo que é de instância, como em `Estudante.nome`?

Ao executar, os nomes dos alunos não são influenciados. O motivo é que `nome` não foi declarado no corpo da classe, como variável de classe, e sim como variável de instância.

Para reconhecer uma variável de instância, basta observar o `self`: ele é a instância passada para o construtor. Por isso, o que é definido com `self` pertence ao objeto, enquanto o que é declarado na parte de cima, direto na classe, é variável de classe.

É assim que se trabalha com as **variáveis de classe** e as **variáveis de instância** em Python: a variável de classe é declarada no corpo da classe, e a de instância é ligada ao `self`, que é a própria instância passada ao construtor.

### Retomando a aula

O objetivo desta aula curta era apresentar esse conceito. Foram vistos:

- o que são as variáveis de classe e as variáveis de instância;
- quando utilizar cada uma delas;
- na prática, como cada uma se comporta.

O código desenvolvido nesta aula está disponível no repositório da trilha, para ser baixado.
