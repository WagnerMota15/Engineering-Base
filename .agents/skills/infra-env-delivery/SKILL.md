---
name: infra-env-delivery
description: >-
  Padrões de ambiente local reproduzível (Docker Compose), variáveis de ambiente (.env.example), segurança em
  migrações de banco de dados e organização de pipelines CI/CD. Consulte ao configurar ambiente local,
  migrações ou automação de entrega.
---

# Skill: Infraestrutura Local, Ambiente, Migrações e CI/CD

Esta skill define práticas reutilizáveis para manter ambientes locais reproduzíveis, banco de dados seguro e pipelines organizados.

---

## 1. Ambiente Local Reproduzível (Condicional: Projetos com Docker)

- Prover `docker-compose.yml` na raiz para dependências de infraestrutura (banco de dados, emulador de storage S3/MinIO, cache/fila quando aplicável).
- Configurar **healthchecks** nos serviços críticos (ex.: `pg_isready` para PostgreSQL) e volumes persistentes para dados de desenvolvimento.
- Serviços opcionais ou simuladores devem usar `profiles` no Docker Compose para não sobrecarregar o fluxo padrão.

---

## 2. Gestão de Variáveis de Ambiente

- Manter um `.env.example` versionado na raiz (ou por serviço, em repositórios multi-serviço como `backend/`, `frontend/`).
- `.env` real deve estar obrigatoriamente listado no `.gitignore` e **nunca** ser commitado.
- Ao introduzir uma nova variável de ambiente no código, atualizar imediatamente o `.env.example` correspondente com placeholder seguro.

---

## 3. Migrações e Integridade de Banco de Dados

> **Gate Obrigatório (`AGENTS.md`):** Sempre solicitar autorização explícita do usuário antes de criar, aplicar ou reverter migrações de banco de dados.

- Toda alteração de schema deve ser versionada por migração com caminho de ida e volta (`up`/`down` ou `upgrade`/`downgrade`) testável.
- **Constraints no banco são obrigatórias:** não delegue integridade crítica apenas à aplicação; garanta `UNIQUE`, `NOT NULL`, chaves estrangeiras e índices diretamente na migração (ex.: prevenção de duplicidade e chaves de idempotência).
- Evite alterações destrutivas silenciosas (drop de colunas/tabelas com dados) sem confirmação explícita.

---

## 4. Pipelines de CI/CD

- Em repositórios com múltiplos serviços ou camadas independentes (`backend/`, `frontend/`, workers), separar workflows por escopo de diretório (`paths`) para evitar builds e deploys desnecessários.
- Todo pipeline de entrega deve executar verificações mínimas antes do deploy:
  - **Back-end:** lint/formatação + testes automatizados.
  - **Front-end:** typecheck + lint + build (+ testes E2E quando configurados).
- Nunca embutir segredos diretamente nos arquivos de workflow; usar secrets do provedor de CI.
