# Revisão multidimensional


| Dimensão | Achado | Ação | Status | Referência |
| :--- | :--- | :--- | :--- | :--- |
| Arquitetura | O hub WebSocket fica em memória e só funciona com um processo do uvicorn. | A interface `publicar(casal_id, evento)` está isolada em `app/realtime/hub.py`, pronta para trocar por Redis Pub/Sub. | planejado | ADR-0006 |
| Arquitetura | Uma leitura de ranking ou de créditos pode gravar o fechamento da semana (fechamento sob demanda). | Fechamento idempotente: `UNIQUE (casal, tipo, referência)` no ranking e `rollback` quando duas requisições fecham ao mesmo tempo. | feito | ADR-0004, `ranking_service.py` |
| Performance | O SQLite serializa as escritas. | Modo WAL e índices compostos por casal e semana (`ix_lancamento_casal_semana`, `ix_quiz_casal_status`…). | feito | ADR-0002 |
| Performance | Respostas cifradas não podem ser filtradas nem comparadas em SQL. | A correção é feita em Python; o volume por casal é pequeno. | aceito | ADR-0005 |
| Segurança | Não há limite de tentativas no login nem na entrada por código de convite (força bruta do código de 6 caracteres). | Rate limit nas duas rotas. | planejado | T29 |
| Segurança | CORS aberto (`*`) em desenvolvimento. | `COUPLEHUB_CORS` restringe as origens em produção. | feito | `core/config.py` |
| Observabilidade | Não há métrica de disponibilidade para o RNF03 (99 % de uptime). | Monitoramento externo do endpoint `/saude`. | planejado | T32 |
| Observabilidade | Erros de regra seriam difíceis de rastrear no app. | Todo erro de domínio sai como JSON com código estável, ex.: `{"erro": "SEM_CREDITO", "mensagem": "…"}`. | feito | `main.py`, spec §1.2 |
