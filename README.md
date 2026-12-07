# Carteira Digital - Projeto Final Docker

Aplicação (Java Spring Boot + PostgreSQL + frontend nginx) executada com Docker Compose.

## Como executar
1. Abra o Docker Desktop
2. Na pasta do docker-compose.yml: `docker compose up -d`
3. Aguarde cerca de 1 minuto e acesse http://localhost
4. Para desligar: `docker compose down` (não use `-v`, apaga os dados)

Requer as portas 80 e 8080 livres.

## Imagens no Docker Hub
- joaoastle/carteira-frontend:1.0
- joaoastle/carteira-backend:1.0
- joaoastle/carteira-database:1.0

## Créditos
Aplicação original desenvolvida pelo grupo de Banco de Dados: (nomes).
