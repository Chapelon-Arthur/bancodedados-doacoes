Markdown
# 🗄️ Nome do Projeto - Banco de Dados

> Breve descrição sobre o propósito deste banco de dados e qual sistema/aplicação ele atende.

---

## 🛠️ Tecnologias Utilizadas

* **SGBD:** PostgreSQL 16 (ou MySQL, SQL Server, MongoDB, etc.)
* **Ferramenta de Migrations:** Flyway / Liquibase / Prisma / Knex / Alembic
* **Modelagem:** dbdiagram.io / DBeaver / pgAdmin / MySQL Workbench
* **Containerização:** Docker & Docker Compose

---

## 📐 Arquitetura e Modelagem (DER)

Abaixo está o Diagrama Entidade-Relacionamento (DER) da base de dados:

![Diagrama Entidade-Relacionamento](./docs/der-diagrama.png)

> *Dica: Caso utilize o [dbdiagram.io](https://dbdiagram.io/), você pode manter o arquivo `.dbml` versionado na pasta `/docs`.*

---

## 📖 Dicionário de Dados

### Tabela: `usuarios`
Armazena os dados cadastrais e de autenticação dos usuários do sistema.

| Coluna | Tipo | Nulo | Padrão | Descrição |
| :--- | :--- | :---: | :---: | :--- |
| `id` | `UUID` | Não | `gen_random_uuid()` | Chave primária (PK). |
| `nome` | `VARCHAR(150)` | Não | - | Nome completo do usuário. |
| `email` | `VARCHAR(255)` | Não | - | E-mail único para login (`UNIQUE`). |
| `senha_hash` | `VARCHAR(255)` | Não | - | Senha criptografada (bcrypt/argon2). |
| `ativo` | `BOOLEAN` | Não | `true` | Indica se o usuário está ativo. |
| `criado_em` | `TIMESTAMP` | Não | `NOW()` | Data e hora de criação do registro. |
| `atualizado_em` | `TIMESTAMP` | Não | `NOW()` | Data e hora da última atualização. |

---

### Tabela: `pedidos`
Registra os pedidos realizados pelos usuários.

| Coluna | Tipo | Nulo | Padrão | Descrição |
| :--- | :--- | :---: | :---: | :--- |
| `id` | `SERIAL` | Não | Auto | Chave primária (PK). |
| `usuario_id` | `UUID` | Não | - | Chave estrangeira (FK) referenciando `usuarios(id)`. |
| `valor_total` | `DECIMAL(10,2)`| Não | `0.00` | Valor total do pedido. |
| `status` | `VARCHAR(30)` | Não | `'PENDENTE'` | Status (`PENDENTE`, `PAGO`, `CANCELADO`). |
| `criado_em` | `TIMESTAMP` | Não | `NOW()` | Data e hora do pedido. |

---

## 🚀 Como Executar Localmente

### Pré-requisitos
* Docker e Docker Compose instalados
* Cliente SQL (DBeaver, Beekeeper Studio, pgAdmin ou CLI)

### 1. Subindo o container do banco
```bash
docker-compose up -d
2. Variáveis de Ambiente
Crie um arquivo .env na raiz do projeto baseado no .env.example:

Snippet de código
DB_HOST=localhost
DB_PORT=5432
DB_NAME=nome_do_banco
DB_USER=postgres
DB_PASSWORD=senha_segura
🔄 Migrations e Seeds
Executar Migrations
Para criar ou atualizar a estrutura das tabelas até a versão mais recente:

Bash
# Exemplo com Prisma / Knex / Flyway
npm run migrate:latest
Reverter última Migration
Bash
npm run migrate:rollback
Popular Banco (Seeds)
Para inserir dados iniciais de teste/desenvolvimento:

Bash
npm run seed:run
💾 Backup e Restore
Gerar Backup (Dump)
Bash
pg_dump -h localhost -U postgres -d nome_do_banco -F c -f backup_$(date +%Y%m%d).dump
Restaurar Backup
Bash
pg_restore -h localhost -U postgres -d nome_do_banco -v backup_20260101.dump
📏 Convenções e Boas Práticas
Nomenclatura: Utilizar snake_case para nomes de tabelas, colunas, índices e constraints.

Tabelas: Sempre no plural (ex: usuarios, itens_pedido).

Chaves:

Chaves Primárias: id

Chaves Estrangeiras: <tabela_singular>_id (ex: usuario_id)

Índices: idx_<tabela>_<coluna>

Exclusão Lógica (Soft Delete): Utilizar a coluna deletado_em (TIMESTAMP NULL) em tabelas críticas em vez de DELETE físico.

Versionamento: Nunca altere uma migration já aplicada em produção; crie uma nova migration corretiva.

📂 Estrutura de Pastas
Plaintext
├── docs/
│   ├── der-diagrama.png
│   └── schema.dbml
├── migrations/
│   ├── 001_create_usuarios.sql
│   └── 002_create_pedidos.sql
├── seeds/
│   └── 001_seed_usuarios.sql
├── docker-compose.yml
├── .env.example
└── README.md

Basta clicar no botão de copiar no canto superior direito do bloco acima e colar no seu `READ