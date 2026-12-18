Link do Conteúdo: [Exemplos Diagrama de Caso de Uso](https://www.youtube.com/watch?v=tezLX9quOVc&list=PLucm8g_ezqNqCRGHGHoacCo6N1bfN7hXZ&index=6)

## Exemplo de Diagrama de Casos de Uso: Sistema Bancário

Este exemplo mostra como sair da descrição de um sistema e chegar ao seu diagrama de casos de uso. O caminho tem duas etapas: primeiro identificar os atores, depois identificar os casos de uso.

```mermaid
flowchart LR
    A["Descrição do sistema"] --> B["1. Identificar os atores"]
    B --> C["2. Identificar os casos de uso"]
    C --> D["Diagrama de casos de uso"]
```

### O cenário

O ponto de partida é a descrição do que o sistema faz e de quem o utiliza.

> [!exemplo] Sistema Bancário
> **O que o sistema permite:**
> - abertura e encerramento de contas;
> - consultas de saldo e movimentação;
> - realização de saques, depósitos e transferências.
>
> **Tipos de conta:** Corrente ou Poupança.
>
> **Quem interage com o sistema:**
> - Cliente, Pessoa Física ou Jurídica;
> - Funcionários, como caixas e gerentes do banco.

## 1. Identificar os atores

> [!definicao] Ator
> Quem interage com o sistema.

Na descrição, a frase "Interagem com o sistema" já aponta os atores. São dois, e cada um se divide em tipos mais específicos:

| Ator | Pode ser |
|---|---|
| **Cliente** | Pessoa Física ou Pessoa Jurídica |
| **Funcionário** | Caixa ou Gerente |

## 2. Identificar os casos de uso

> [!definicao] Caso de uso
> Aquilo que o sistema permite fazer.

Com os atores definidos, o passo seguinte é listar as ações presentes na descrição. A coluna "Situação" traz a marcação de conferência feita na nota:

| Caso de uso | Situação |
|---|---|
| Tirar Extrato | sem marcação |
| Abrir Conta Corrente | ok |
| Abrir Conta Poupança | ok |
| Realizar Saque | ok |
| Fazer Depósito | ok |
| Encerrar Conta | ok |
| Tirar Saldo | ok |
| Registrar Transação | ok |

Repare que a abertura de contas gera dois casos de uso, um para cada tipo de conta: Corrente e Poupança.

## O diagrama completo

O diagrama reúne os atores e os casos de uso identificados nas duas etapas:

![[ExemploContaBancaria.drawio.png]]

Link: [Google Drive](https://drive.google.com/file/d/1YKPKMVcl6oTkZtK1S0Ye6ScCX0IEQQi6/view?usp=drive_link)
