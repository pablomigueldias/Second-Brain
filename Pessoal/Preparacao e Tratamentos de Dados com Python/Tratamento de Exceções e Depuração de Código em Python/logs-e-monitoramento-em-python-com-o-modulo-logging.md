---
titulo: "Logs e monitoramento em Python com o módulo logging"
tags: [python, depuracao, tratamento-de-excecoes, fundamentos, estudo, logging]
data: 2026-12-28
fonte: "gravação (sistema)"
tipo: transcricao
duracao_min: 5
conceitos: [Logs, Módulo logging, Configuração com basicConfig, Níveis de log, Diferença entre print e logs, "Diferença entre warning, error e critical", Configuração prévia do logging no ambiente, Monitoramento de aplicações]
---

# Logs e monitoramento em Python com o módulo logging

> [!resumo] Do que se trata
> A aula apresenta os logs como registros de eventos da execução do programa e mostra por que eles superam o print em aplicações maiores. Ensina a configurar o módulo logging com basicConfig, a registrar mensagens e a diferenciar os níveis DEBUG, INFO, WARNING, ERROR e CRITICAL. Também explica por que, em alguns ambientes, só as mensagens de warning e error aparecem, e como os níveis ajudam a controlar o volume de informações e a monitorar aplicações reais.

## Para lembrar

- **Logs são registros de eventos da execução que podem ser consultados mesmo depois que o programa termina, enquanto o print só mostra a informação temporariamente na tela.**
- **logging.basicConfig(level=logging.INFO) faz o programa registrar mensagens a partir do nível INFO; com level=logging.DEBUG, registra a partir do nível mais detalhado.**
- **Os níveis de log classificam a importância da mensagem: DEBUG (informações detalhadas), INFO (gerais), WARNING (possíveis problemas), ERROR (erro ocorrido) e CRITICAL (erro grave).**
- **WARNING alerta para um problema potencial, ERROR indica que uma operação falhou embora o programa possa continuar, e CRITICAL indica falha séria que pode impedir o funcionamento correto do sistema.**
- **Se a configuração do logging já foi definida antes no ambiente de execução, chamar basicConfig pode não ter efeito, e por isso só warning e error apareceram no exemplo.**

## O que esta nota responde

- Qual é a diferença entre usar print e usar logs em Python?
- O que significa cada nível de log e quando devo usar DEBUG, INFO, WARNING, ERROR e CRITICAL?
- Por que minhas mensagens de debug e info não aparecem mesmo com basicConfig no nível DEBUG?

## Conceitos

**Logs** · **Módulo logging** · **Configuração com basicConfig** · **Níveis de log** · **Diferença entre print e logs** · **Diferença entre warning, error e critical** · **Configuração prévia do logging no ambiente** · **Monitoramento de aplicações**

## Mapa da aula

| Assunto | Prova |
|---|---|
| Conceito de logs, logging e níveis | ▪▪ |
| Níveis graves, basicConfig e uso real | ▪▪ |

> [!nota] `▪▪▪` a aula disse que cai · `▪▪` dá para cobrar · `▪` contexto

## Quadro de definições

| Termo | Como a aula definiu |
|---|---|
| **Logs** | Registros de eventos que acontecem durante a execução do programa. |
| **logging** | Módulo do Python que permite registrar mensagens de diferentes níveis de importância, organizar esses registros e direcioná-los para diferentes destinos. |
| **Níveis de log** | Servem para classificar a importância da mensagem; cada nível representa um tipo de informação sobre o sistema. |
| **DEBUG** | Nível usado para informações muito detalhadas, úteis durante o desenvolvimento e na investigação de problemas, porque mostram detalhes do funcionamento interno do programa. |
| **INFO** | Nível normalmente usado para registrar informações gerais sobre o funcionamento do programa. |
| **WARNING** | Indica que um problema inesperado ocorreu. Não é necessariamente um problema, mas um aviso de que um problema pode ocorrer. |
| **ERROR** | Nível usado quando um erro afeta uma parte do sistema. O programa pode até continuar executando, mas alguma operação falhou e precisa de atenção. |
| **CRITICAL** | Representa erros bem graves; indica falhas sérias, que podem impedir o funcionamento correto do sistema. |

## Pegadinhas

- O print mostra a informação na tela apenas temporariamente; os logs podem ser consultados mesmo depois que o programa termina.
- WARNING não é necessariamente um problema: é um aviso de que um problema pode ocorrer. ERROR indica que uma operação de fato falhou.
- ERROR não significa que o programa parou: ele afeta uma parte do sistema e o programa pode continuar executando. CRITICAL é a falha séria que pode impedir o funcionamento correto do sistema.
- DEBUG é o nível mais detalhado, não o mais grave; o erro grave é o CRITICAL.
- Chamar basicConfig(level=logging.DEBUG) não garante que todas as mensagens apareçam: se o logging já foi configurado antes no ambiente, a chamada pode não ter efeito.

## Teste-se

> [!question]- Qual é a vantagem dos logs sobre o print?
> O print mostra as informações na tela apenas temporariamente. Os logs ficam registrados e podem ser consultados depois que o programa termina, para entender o histórico do sistema.

> [!question]- O que faz logging.basicConfig(level=logging.INFO)?
> Configura o sistema de logs e define que o programa deve registrar mensagens a partir do nível INFO.

> [!question]- Quais são os cinco níveis de log e o que cada um representa?
> DEBUG: informações detalhadas; INFO: informações gerais; WARNING: possíveis problemas; ERROR: erro ocorrido; CRITICAL: erro grave.

> [!question]- Qual é a diferença entre error e critical?
> O error afeta uma parte do sistema, e o programa pode até continuar executando. O critical indica falhas sérias, que podem impedir o funcionamento correto do sistema.

> [!question]- Por que só as mensagens de warning e error apareceram no exemplo, mesmo com o nível DEBUG?
> Porque a configuração do logging já tinha sido definida antes no ambiente de execução. Nesse caso, a chamada do basicConfig pode não alterar o comportamento do sistema.

> [!question]- Para que servem os níveis de log em aplicações reais?
> Eles ajudam a organizar as informações registradas e permitem controlar o volume de informações exibidas. Também facilitam o monitoramento e a identificação dos problemas do software.

## Conteúdo

### Logs e monitoramento

Depois de aprender a identificar erros e depurar programas, outra prática muito importante no desenvolvimento é o uso de logs. Eles ajudam a acompanhar o funcionamento da aplicação, a identificar problemas e a entender o que aconteceu durante a execução.

> [!definicao] Logs
> Registros de eventos que acontecem durante a execução do programa.

O `print` mostra as informações na tela apenas temporariamente. Já os sistemas mais profissionais registram essas informações também em **logs**.

Os logs podem registrar diversos tipos de eventos, por exemplo:

- quando o programa inicia;
- quando o usuário realiza uma ação;
- quando um processo é concluído;
- quando ocorre um erro.

Dessa forma, mesmo depois que o programa termina de executar, é possível consultar esses registros para entender o histórico do sistema.

### O módulo `logging`

Para facilitar esse trabalho, o Python tem um módulo chamado **`logging`**. Ele permite:

- registrar mensagens de diferentes níveis de importância;
- organizar esses registros;
- direcioná-los para diferentes destinos.

### Primeiro exemplo: registrar o início do programa

O exemplo a seguir configura o sistema de logs e registra uma mensagem informando que o programa foi iniciado:

```python
import logging

logging.basicConfig(level=logging.INFO)

logging.info("Programa iniciado")
```

O código funciona em três passos:

- **Importação:** `import logging` traz o módulo para o programa.
- **Configuração:** `logging.basicConfig(level=logging.INFO)` configura o sistema de logs e define que o programa deve registrar mensagens a partir do nível `INFO`.
- **Registro:** `logging.info("Programa iniciado")` registra a mensagem informando que o programa foi iniciado.

Os **níveis de log** servem para classificar a importância da mensagem. O nível `INFO` normalmente é usado para registrar informações gerais sobre o funcionamento do programa.

Quando o código é executado, a mensagem registrada aparece na saída.

### Por que usar logs em aplicações maiores

Os logs são especialmente úteis em aplicações maiores. Em vez de depender apenas de prints temporários, eles permitem:

- acompanhar o comportamento do sistema ao longo do tempo;
- identificar falhas;
- monitorar o funcionamento da aplicação.

É a partir daí que o desenvolvimento começa a ficar mais profissional.

### Os níveis de log

Cada nível representa um tipo de informação sobre o sistema. Por isso, é importante conhecer os diferentes níveis: são eles que permitem classificar a importância das mensagens registradas pelo programa.

| Nível | O que representa |
|---|---|
| `DEBUG` | Informações detalhadas |
| `INFO` | Informações gerais |
| `WARNING` | Possíveis problemas |
| `ERROR` | Erro ocorrido |
| `CRITICAL` | Erro grave |

Para registrar também as mensagens mais detalhadas, a configuração passa a usar o nível `DEBUG`:

```python
import logging

logging.basicConfig(level=logging.DEBUG)

logging.debug("Mensagem de debug")
```

Os outros níveis seguem a mesma forma, cada um com sua própria função: `logging.info`, `logging.warning` e `logging.error`. O nível crítico também existe, mas não é necessário neste exemplo. Ao executar o programa, as mensagens registradas aparecem na saída.

#### O nível `DEBUG`

O nível **`DEBUG`** é usado para informações muito detalhadas. Normalmente, essas mensagens são úteis durante o desenvolvimento e na investigação de problemas, porque mostram detalhes do funcionamento interno do programa.

O nível **warning** indica que um problema inesperado ocorreu. Ele geralmente serve de alerta para um problema potencial: não é necessariamente um problema, mas um aviso de que um problema pode ocorrer.

Diante de um warning, existem dois tipos de pessoas:

- as que pensam "se não é um problema, não me importo com o warning";
- as que pensam "se apareceu um warning, é porque há um problema" e vão corrigi-lo.

A decisão depende de você: dá para deixar o warning quieto e resolver no futuro, ou talvez nunca precisar resolver.

Já o nível **error** é usado quando um erro afeta uma parte do sistema. O programa pode até continuar executando, mas alguma operação falhou e, por isso, precisa de atenção.

O nível **critical**, por sua vez, representa erros bem graves. Esse tipo de mensagem indica falhas sérias, que podem impedir o funcionamento correto do sistema.

| Nível | O que indica | Efeito no programa |
|---|---|---|
| `warning` | Algo inesperado ocorreu; alerta de problema potencial | Não é necessariamente um problema |
| `error` | Uma operação falhou e precisa de atenção | Afeta uma parte do sistema, embora o programa possa continuar executando |
| `critical` | Erro bem grave, falha séria | Pode impedir o funcionamento correto do sistema |

### Registrando mensagens de diferentes níveis

Para usar os níveis na prática, o programa começa importando `logging` e configurando o sistema de registro com `basicConfig`:

```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

Essa configuração indica que o programa deve registrar mensagens a partir do nível `DEBUG`, que é o mais detalhado.

Em seguida, o programa registra uma mensagem de cada tipo: debug, info, warning e error.

#### Por que só duas mensagens aparecem

No resultado, aparecem apenas duas mensagens: a de warning, que é o aviso, e a de error.

Isso acontece porque, em alguns ambientes de execução, a configuração do `logging` já pode ter sido definida anteriormente, e foi esse o caso no exemplo.

> [!atenção] O `basicConfig` pode não ter efeito
> Quando a configuração do `logging` já foi definida antes no ambiente de execução, a chamada do `basicConfig` feita no programa pode não alterar o comportamento do sistema.

### Para que servem os níveis em aplicações reais

Os níveis ajudam a organizar as informações registradas no sistema. Em aplicações reais, maiores e mais sofisticadas, eles permitem controlar o volume de informações exibidas e facilitam muito o monitoramento e a identificação dos problemas do software.

O uso dos logs, portanto, não se limita ao nível de sistema. Eles podem ajudar a:

- identificar erros;
- entender o funcionamento do sistema;
- monitorar scripts automatizados, entre outros usos.
