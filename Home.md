# Sistemas Distribuídos - FATEC-SP

Esta é uma aplicação desenvolvida para a disciplina de Sistemas Distribuídos da FATEC-SP. O objetivo era desenvolver uma aplicação distribuída que fosse capaz de tratar eventos como acesso e alteração de recursos compartilhados.

Para resolver o problema utilizamos uma aplicação web, um banco de dados relacional e um noSQL para pub/sub referente ao websocket.

## Campo Minado

O jogo é uma versão multiplayer do antigo Campo Minado. Como tem a característica de multiplayer, a arquitetura da aplicação deveria ser capaz de resolver problemas como concorrência e sincronização dos clientes.

### Regras
Todos jogam no mesmo tabuleiro, existe apenas uma rodada ativa por vez. A matriz é composta por 25 elementos (5x5), sendo 1  bandeira, 5 bombas e o restante de campo livre.

As rodadas são criadas pelos próprios jogadores. Esta opção esta disponível quando a última rodada esta encerrada.

Apenas um jogador pode ter acesso ao elemento da matriz do jogo, se for descoberta uma bandeira o jogo é encerrado.

Não existe vencedor, o objetivo é acumular pontos.

### Recursos críticos
Por se tratar de um jogo multiplayer e que todos os jogadores interagem no mesmo ambiente, alguns problemas de concorrência precisaram ser resolvidos.

 1. **Criação da rodada**: todos os jogadores podem criar uma rodada quando esta opção estiver disponível. Porém pode existir apenas uma rodada ativa por vez. Este problema foi resolvido com uma **transação no banco de dados**, que assegura que apenas uma thread conseguirá ter acesso ao recurso para manipulá-lo.
 2. **Ter acesso a um elemento do campo**: Dezenas de jogadores pode escolher o elemento [0,0] da matriz, mas apenas um poderá ser registrado como quem acesso este elemento. Este problema foi resolvido com uma **transação no banco de dados**, que assegura que apenas uma thread conseguirá ter acesso ao recurso para manipulá-lo.
 3. **Calculo da pontuação do jogador**: O jogador pode realizar rapidamente uma sequência de jogadas, mas o calculo da sua pontuação deverá ser consistente e de acordo com todas as jogadas realizadas. Este problema foi resolvido com uma **transação no banco de dados**, que assegura que apenas uma thread conseguirá ter acesso ao recurso para manipulá-lo.

Por que todos os tratamentos de concorrência foram feitos no banco de dados ao invés de utilizar semáforos ou mutex no web server?

A resposta é que o recurso onde a concorrência ocorre possui um sólido tratamento para estes problemas, no caso o banco de dados relacional e seus mecanismos de transação. Se dois servidores em load balance forem utilizados para o web server, o tratamento de mutex na aplicação seria mais complexo e exigira um recurso externo compartilhado para garantir a sincronia entre todas as threads, de todos os servidores.

### Fluxo para registrar uma jogada

Quando o jogador efetua uma jogada válida, o seguinte fluxo ocorre na aplicação:

```mermaid
graph LR
A(Navegador) -- 1: Requisição --> B(Web Server)
B -- 4: Resposta --> A
B -- 2: Transação --> C(Banco de Dados)
C -- 3: Sucesso --> B
B -- 5: pub --> D((Fila))
D -- 6: Notifica subs --> E(Websocket)
E -- 7: Broadcasting --> A
```

Quando a jogada é inválida pelo motivo de outro jogador ter feito a mesma jogada antes, o seguinte fluxo acontece:

```mermaid
graph LR
A(Navegador) -- 1: Requisição --> B(Web Server)
B -- 2: Transação --> C(Banco de Dados)
C -- 3: Falha --> B
B -- 4: Resposta --> A
```

## Arquitetura

O jogo foi desenvolvido para rodar no navegador do jogador. Para isso as seguintes tecnologias foram utilizadas:

 1. Linguagem e framework: **Ruby on Rails**
 2. Web server: **PUMA**
 3. PaaS: **Heroku**
 4. Banco de dados relacional: **Postgres**
 5. Fila pub/sub: **REDIS**
