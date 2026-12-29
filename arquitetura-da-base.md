# Arquitetura da Base Reutilizável de Engenharia de Software

Este documento apresenta a arquitetura proposta para a base reutilizável da **Altaris Engenharia de Software**, projetada para ser **modular, agnóstica de ferramenta, extensível e livre de duplicações**.

---

## 1. Princípios de Design da Base

1. **Coesão por responsabilidade:** cada Skill cobre uma única disciplina de engenharia, pequena o suficiente para não inflar o contexto do agente.
2. **Separação em camadas (Core vs. Stacks vs. Projeto):**
   - **Core (`.agents/skills/`):** regras agnósticas de linguagem/framework que refletem seus padrões universais de engenharia.
   - **Packs Tecnológicos (`.agents/skills/stacks/`):** convenções específicas de stack, copiadas para o projeto **somente** quando aplicáveis.
   - **Camada do Projeto:** `AGENTS.md` customizado com domínio, fontes de verdade, stack e regras específicas (que sempre prevalecem sobre a base genérica em conflitos justificados).
3. **Zero referências circulares:** o fluxo de referência é estritamente acíclico (`AGENTS.md` → Skills Core → Packs Tecnológicos opcionais; Skills nunca dependem ciclicamente umas das outras).
4. **Independência de ferramenta:** a estrutura `.agents/skills/<nome>/SKILL.md` + `AGENTS.md` funciona nativamente no **Antigravity** e **Codex**, e adapta-se trivialmente para **Cursor** (`.cursor/rules/`) e **Claude Code** (`CLAUDE.md`).

---

## 2. Estrutura de Diretórios

```text
engineering-base/
├── AGENTS.md                                # Guia central do agente (orquestração, hierarquia, permissões, QA)
├── README.md                                # Visão rápida e ponto de entrada do repositório
├── arquitetura-da-base.md                   # Este documento
├── guia-de-uso.md                           # Passo a passo para adotar a base em um projeto novo
└── .agents/
    └── skills/
        ├── design-alignment/                # [Core] Alinhamento e design antes do plano (1 pergunta/vez + alternativas)
        │   └── SKILL.md
        ├── software-architecture/           # [Core] Camadas, SRP, modularidade, exceções, anti-over-engineering
        │   └── SKILL.md
        ├── api-contracts-typing/            # [Core] Tipagem ponta a ponta, contratos, envelopes e erros
        │   └── SKILL.md
        ├── frontend-ui-standards/           # [Core] Referência visual, tokens, reuso, mobile-first, estados, a11y
        │   └── SKILL.md
        ├── security-privacy/                # [Core] LGPD/PII, auth/validação backend, segredos, multi-tenant
        │   └── SKILL.md
        ├── testing-and-qa/                  # [Core] Pirâmide de testes, Playwright, browser QA e QA final interativo
        │   └── SKILL.md
        ├── code-hygiene/                    # [Core] /unslop (anti-AI-slop) e /no-comments pragmático
        │   └── SKILL.md
        ├── infra-env-delivery/              # [Core] Docker local, .env.example, migrações seguras e CI/CD
        │   └── SKILL.md
        └── stacks/                          # [Packs Opcionais — copiar só o que o projeto utilizar]
            ├── react-ts-tailwind/
            │   └── SKILL.md
            ├── fastapi-backend/
            │   └── SKILL.md
            └── laravel-inertia/
                └── SKILL.md
```

---

## 3. Mapa de Responsabilidades (Sem Sobreposição)

| Skill | Escopo Exclusivo | O que NÃO entra aqui |
| :--- | :--- | :--- |
| `design-alignment` | Alinhamento de requisitos, entrevista enxuta (1 pergunta/vez com recomendação), alternativas com prós/contras e aprovação antes do plano/código. | Desenho de camadas/SRP (vai em `software-architecture`), ajustes pontuais já especificados. |
| `software-architecture` | Camadas, SRP, modularidade, exceções de domínio, decisões arquiteturais e anti-over-engineering. | Sintaxe de framework (vai em `stacks/`), estilo de código/comentários (vai em `code-hygiene`). |
| `api-contracts-typing` | Contratos back↔front, tipagem estrita, envelopes de resposta/erro, datas UTC e consistência de serialização. | Regras de negócio específicas ou código de UI. |
| `frontend-ui-standards` | Referência visual (PDF/protótipo ou telas existentes), tokens, hierarquia `ui/` vs `domain/`, estados de tela, padrões de interação (busca, senha, spinner), responsividade e acessibilidade. | Regras de React/Tailwind/Inertia (vão em `stacks/`). |
| `security-privacy` | Proteção de PII/LGPD, auth/validação no back-end, segredos/env, isolamento multi-tenant, dados fictícios em testes. | Regras de negócio de moderação de um produto específico. |
| `testing-and-qa` | Pirâmide de testes, integridade de assertions, seletores semânticos, cadência de execução, browser QA e **QA final interativo em contexto limpo**, com simulação de uso em telas importantes. | Setup de Docker/CI (vai em `infra-env-delivery`). |
| `code-hygiene` | Revisão *unslop* (remoção de código morto, abstrações artificiais, casts/checks redundantes) e política *no-comments* pragmática. | Arquitetura de camadas (vai em `software-architecture`). |
| `infra-env-delivery` | Ambiente local reproduzível, `.env.example`, segurança de migrações de banco, constraints de integridade e pipelines CI/CD. | Código de aplicação ou regras de domínio. |

---

## 4. Grafo de Dependência (Acíclico)

```mermaid
flowchart TD
    A["AGENTS.md (Guia Central)"] --> I["design-alignment"]
    A --> B["software-architecture"]
    A --> C["api-contracts-typing"]
    A --> D["frontend-ui-standards"]
    A --> E["security-privacy"]
    A --> F["testing-and-qa"]
    A --> G["code-hygiene"]
    A --> H["infra-env-delivery"]

    B -.->|opcional| S1["stacks/fastapi-backend"]
    B -.->|opcional| S2["stacks/laravel-inertia"]
    D -.->|opcional| S3["stacks/react-ts-tailwind"]
    C -.->|opcional| S1
    C -.->|opcional| S2
```

---

## 5. Extensibilidade Futura

> **Skills externas** (ex.: `frontend-design` da Anthropic e `security-audit` da Cloudflare) não são copiadas para esta base: são instaladas em cada projeto conforme o [`guia-de-uso.md`](guia-de-uso.md). Elas complementam a base (sem substituir regras preventivas como `security-privacy`) e têm a menor precedência na hierarquia do `AGENTS.md`.

Para adicionar novas tecnologias (ex.: `stacks/nextjs-prisma`, `stacks/go-gin`, `stacks/mobile-flutter`) ou novas disciplinas transversais (ex.: `observability-logging`):
1. Crie um novo diretório em `.agents/skills/<nome>/SKILL.md` (Core) ou `.agents/skills/stacks/<nome>/SKILL.md` (Pack Tecnológico).
2. Adicione uma única linha no índice de Skills do `AGENTS.md` com o gatilho de quando consultá-la.
3. Nenhuma Skill existente precisa ser reestruturada.
