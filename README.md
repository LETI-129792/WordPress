# WordPress - CV Rafael Assunção (129792)

- Porta: 80 (http://localhost)
- Utilizador wp-admin: rafael
- Password wp-admin: t!2jnLZ!n^q^8iMfJp
- PhpMyAdmin: http://localhost:8081

## Como executar localmente

O ficheiro `.env` não está incluído no repositório por segurança (encontra-se no `.gitignore`). Antes de iniciar os contentores:

1. Copie `.env.example` para `.env` (`cp .env.example .env` no Linux/macOS/Git Bash, ou `copy .env.example .env` no Prompt de Comandos do Windows).
2. Edite o `.env` e defina as passwords pretendidas para `MYSQL_ROOT_PASSWORD`, `MYSQL_USER` e `MYSQL_PASSWORD`.
3. Inicie os serviços na raiz do repositório executando `docker compose up -d`.
