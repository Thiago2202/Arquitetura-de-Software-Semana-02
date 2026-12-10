# Arquitetura de Software — Semana 02

Escolhi três estilos arquiteturais para sistemas fictícios, considerando a operação e as prioridades de cada negócio.

## E-commerce — Papelaria online

A loja recebe pedidos de material escolar e espera picos de acesso em promoções. As prioridades são atender ao aumento de tráfego, manter o checkout disponível e conferir o saldo de estoque antes de confirmar a compra.

Escolhi **microsserviços** para separar catálogo, estoque, pedidos e pagamentos. Na Black Friday, a equipe pode aumentar a capacidade do catálogo e publicar suas atualizações independentemente do checkout. A vitrine pode levar alguns segundos para mostrar mudanças, e a compra só é confirmada após a reserva do estoque e a aprovação do pagamento. Essa escolha exige monitoramento dos serviços, tratamento de falhas de rede e cuidado para que uma nova tentativa de cobrança use o mesmo identificador do pedido.

## App bancário — Conta Digital

O app permite consultar o saldo e transferir dinheiro entre contas do mesmo banco. Os requisitos mais importantes são controle de acesso, consistência dos saldos e registro das movimentações para auditoria.

Escolhi um **monólito modular** com módulos de contas, transferências e auditoria. O débito, o crédito e o registro da transferência são gravados na mesma transação. Só o titular autenticado pode autorizar uma transferência, e a auditoria registra quem fez a operação. Assim, uma equipe pequena consegue manter o núcleo financeiro junto e rastrear cada movimentação. O custo é que os módulos compartilham o deploy e escalam juntos. [Transações no PostgreSQL](https://www.postgresql.org/docs/current/tutorial-transactions.html)

## Jogo multiplayer — Arena Online

O jogo reúne jogadores em partidas rápidas. As prioridades são reduzir o atraso dos comandos, sincronizar posições e placar e aplicar as mesmas regras para todos.

Escolhi **cliente-servidor**, com um servidor dedicado por partida. O matchmaking escolhe uma sala na região dos jogadores. O cliente envia comandos e o servidor valida as ações e envia o estado da partida aos participantes. Isso ajuda a manter partidas justas e responsivas. O custo é manter servidores nas regiões atendidas e lidar com perda de pacotes. [Modelo cliente-servidor em jogos multiplayer](https://dev.epicgames.com/documentation/en-us/unreal-engine/setting-up-dedicated-servers-in-unreal-engine)

![Diagrama de blocos com os jogadores, o matchmaking e o servidor de partida](diagramas/jogo-multiplayer.png)

[Diagrama editável no draw.io](diagramas/jogo-multiplayer.drawio)
