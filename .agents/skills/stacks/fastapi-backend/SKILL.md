---
name: stack-fastapi-backend
description: >-
  [Pack Tecnológico] Padrões para back-end Python 3.12 + FastAPI + Pydantic v2 + SQLAlchemy 2.0 async + Alembic +
  OpenAPI/Swagger. Copie para .agents/skills/ apenas em projetos que utilizam FastAPI.
---

# Pack Tecnológico: FastAPI + Pydantic v2 + SQLAlchemy 2.0 Async

Complementa as Skills Core (`software-architecture`, `api-contracts-typing`, `infra-env-delivery`) com convenções específicas de back-end FastAPI.

---

## 1. Estrutura de Diretórios Recomendada (`backend/app/`)

```text
backend/
├── alembic/
├── app/
│   ├── core/            # config.py (BaseSettings), database.py, security.py, exceptions.py
│   ├── models/          # Modelos ORM SQLAlchemy 2.0 (por agregado)
│   ├── schemas/         # Contratos Pydantic v2 (common.py + módulos de domínio)
│   ├── repositories/    # Acesso a dados async (BaseRepository + repositórios por domínio)
│   ├── services/        # Regras de negócio puras e orquestração
│   ├── integrations/    # Clientes externos (S3/R2, OAuth, APIs terceiras)
│   ├── workers/         # Tarefas agendadas/assíncronas (quando aplicável)
│   └── api/
│       └── v1/
│           ├── dependencies.py
│           └── routers/
└── tests/
    ├── unit/
    └── integration/
```

---

## 2. Routers, Services, Repositories e Exceções

- **Routers (`api/v1/routers/`):** Nunca importam `AsyncSession` para rodar queries diretas. Validam entrada via Pydantic, injetam Services via `Depends()` e retornam `ApiResponse[...]`.
- **Repositories (`repositories/`):** Queries SQLAlchemy 2.0 tipadas usando `selectinload` (ou estratégia explícita de eager loading) para prevenir N+1 queries.
- **Exceções de Domínio (`core/exceptions.py`):** Services nunca levantam `HTTPException`; levantam subclasses de `DomainException(code, message, status_code, details)` convertidas por um `ExceptionHandler` global no `FastAPI` para o envelope `{"error": {"code", "message", "details"}}`.

---

## 3. Schemas Pydantic v2 (`app/schemas/common.py`)

- Criar `BaseSchema(BaseModel)` com `ConfigDict(alias_generator=to_camel, populate_by_name=True, from_attributes=True)` para manter atributos Python em `snake_case` e JSON em `camelCase`.
- Padronizar `ApiResponse(BaseSchema, Generic[T])` e `ApiErrorResponseSchema`.
- Campos de data/hora devem usar `datetime` timezone-aware em UTC (ISO-8601).

---

## 4. Documentação OpenAPI / Swagger (`/docs`)

- Configurar na instância `FastAPI`: `title`, `version`, `description`, `openapi_tags` por domínio e `swagger_ui_parameters={"persistAuthorization": True}`.
- Todo decorator de rota (`@router.get`, `@router.post`, etc.) deve informar:
  - `summary` (frase curta no infinitivo);
  - `description` (comportamento, papéis/RBAC exigidos e regras relevantes);
  - `response_model` tipado com `ApiResponse[...]`;
  - `responses` mapeando códigos de erro possíveis (`401`, `403`, `404`, `409`, `422`, etc.) com `ApiErrorResponseSchema`.
- Campos não triviais em schemas devem declarar `Field(..., description="...")` (e `examples=[...]` quando útil).

---

## 5. Verificações e Testes

- Lint rápido: `ruff check` (e formatador configurado no projeto).
- Testes unitários (`tests/unit/`): `pytest` + `pytest-asyncio` + `AsyncMock` isolando Services.
- Testes de integração (`tests/integration/`): `pytest` + `httpx.AsyncClient` contra PostgreSQL de teste com transações isoladas.
- Migrações Alembic: sempre pedir permissão explícita antes de gerar, aplicar (`alembic upgrade`) ou reverter (`alembic downgrade`).
