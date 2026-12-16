# Base Reutilizável de Engenharia de Software

Fundação modular de instruções (`AGENTS.md`) e Skills reutilizáveis (`.agents/skills/`) consolidada a partir de projetos desenvolvidos.

## O que esta base contém

- **[`AGENTS.md`](AGENTS.md):** guia central para agentes de IA (princípios, hierarquia de fontes de verdade, permissões Human-in-the-Loop, índice de Skills, fluxo de trabalho e QA final interativo).
- **`.agents/skills/` (7 Skills Core agnósticas):**
  1. `software-architecture` — Camadas, SRP, modularidade, exceções de domínio e anti-over-engineering.
  2. `api-contracts-typing` — Contratos back↔front, tipagem estrita, envelopes de resposta/erro e datas UTC.
  3. `frontend-ui-standards` — Referência visual (PDF/protótipo ou telas existentes), Design System por tokens, reuso, estados, padrões de interação (busca, senha, spinner), Mobile-First e acessibilidade.
  4. `security-privacy` — LGPD/PII, validação e autorização autoritativas no back-end, segredos e isolamento multi-tenant.
  5. `testing-and-qa` — Pirâmide de testes, seletores semânticos Playwright, validação no navegador e **QA final interativo em contexto limpo**.
  6. `code-hygiene` — Revisão `unslop` (anti-AI-slop) e política `no-comments` pragmática.
  7. `infra-env-delivery` — Docker local, `.env.example`, migrações seguras com constraints e CI/CD.
- **`.agents/skills/stacks/` (3 Packs Tecnológicos opcionais):**
  - `react-ts-tailwind`
  - `fastapi-backend`
  - `laravel-inertia`
- **Skill externa recomendada:** `frontend-design` (Anthropic), instalada por projeto com front-end conforme o guia de uso.
- **Documentação da Base:**
  - [`arquitetura-da-base.md`](arquitetura-da-base.md) — Responsabilidades sem sobreposição e extensibilidade.
  - [`guia-de-uso.md`](guia-de-uso.md) — Como adotar e adaptar a base em um projeto novo (full-stack, só front-end ou só back-end).
  - [`CONTRIBUTING.md`](CONTRIBUTING.md) — Orientações caso deseje colaborar com melhorias ou novos packs tecnológicos.

## Como usar em um novo projeto

Siga o passo a passo completo em [`guia-de-uso.md`](guia-de-uso.md).
