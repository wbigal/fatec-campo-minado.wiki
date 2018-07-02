# Sistemas Distribuídos - FATEC-SP

Esta é uma aplicação desenvolvida para a disciplina de Sistemas Distribuídos da FATEC-SP. O objetivo era desenvolver uma aplicação distribuída que fosse capaz de tratar eventos como acesso e alteração de recursos compartilhados.

Para resolver o problema utilizamos uma aplicação web, um banco de dados relacional e um noSQL para pub/sub referente ao websocket.

## Campo Minado

O jogo é uma versão multiplayer do antigo Campo Minado. Como tem a característica de multiplayer, a arquitetura da aplicação deveria ser capaz de resolver problemas como concorrência e sincronização dos clientes.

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