# Segurança e SSDLC

## 1. Requisitos
- **RB04 — Privacidade e exclusividade:** os dados de um casal só são visíveis para os dois parceiros.
- **RNF02 — Segurança e privacidade:** cifra em trânsito (HTTPS/TLS) e em repouso.
- Requisitos de privacidade com ID na spec: **REQ-PRV-001 a REQ-PRV-004** (bloqueio sem casal ativo, 404 para recurso de outro casal, cifra em repouso, IDs não sequenciais).

## 2. Design
- **ADR-0005:** cifra por coluna com Fernet (AES-128-CBC + HMAC-SHA256) em `resposta.valor`.
- **UUID v4** como chave primária: não revela volume nem permite enumerar recursos.
- Recurso de outro casal responde **exatamente como inexistente** (HTTP 404), para não confirmar que o ID existe.

## 3. Implementação
- Senha com hash **scrypt** (biblioteca padrão), comparação em tempo constante.
- Token **JWT HS256** com validade de 7 dias, usando o relógio real (não o relógio de negócio).
- Validação em duas camadas: **Pydantic** na entrada da API e **CHECK/UNIQUE** no banco.
- Resgate de vale com **compare-and-set** (`UPDATE … WHERE status = 'DISPONIVEL'`): dois resgates simultâneos não consomem o mesmo vale.
- No app, o token fica no **SecureStore** do aparelho.

## 4. Testes
- Usuário de outro casal recebe **404** ao pedir um quiz que não é dele.
- Usuário sem par recebe **403** (`CASAL_NAO_PAREADO`).
- O valor gravado no SQLite **não contém** o texto da resposta (cifra verificada direto no banco).
- Arquivo: `backend/tests/api/test_fluxos.py::test_privacidade_entre_casais_e_criptografia_em_repouso`.

## 5. Implantação
- Fora de `COUPLEHUB_AMBIENTE=dev`, a API **não sobe** sem `COUPLEHUB_JWT_SEGREDO` e `COUPLEHUB_CHAVE_DADOS`.
- HTTPS/TLS terminado no proxy ou na hospedagem de produção.
- Banco (`backend/data/`) e chave de desenvolvimento ficam fora do Git (`.gitignore`).
- `COUPLEHUB_AVANCAR_DIAS` (relógio de demonstração) é ignorada fora de dev.

## Pendências
| Item | Tarefa |
| :--- |:-------|
| Limite de tentativas no login e na entrada por código de convite | T29    |
| Rotação da chave de dados (MultiFernet) | -      |
| Migrações versionadas com Alembic | T28    |
