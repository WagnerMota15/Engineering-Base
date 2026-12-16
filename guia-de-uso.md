# Guia de Uso em um Projeto Novo

Este guia explica como adotar e adaptar a **Base Reutilizável de Engenharia de Software** ao iniciar um novo projeto, mantendo o contexto leve, organizado e independente de ferramenta.

---

## 1. Passo a Passo para Iniciar um Novo Projeto

### Passo 1 — Copiar a estrutura base
No diretório raiz do novo projeto:
1. Copie `AGENTS.md` para a raiz do projeto.
2. Copie `.agents/skills/` **somente com as Skills Core** que fazem sentido para o projeto:
   - `software-architecture`
   - `api-contracts-typing`
   - `frontend-ui-standards` *(omitir se for projeto 100% back-end/CLI)*
   - `security-privacy`
   - `testing-and-qa`
   - `code-hygiene`
   - `infra-env-delivery` *(opcional em projetos somente front-end sem Docker/migrações)*

> **Projeto somente Front-end:** você não precisa copiar packs de back-end nem `infra-env-delivery` se não houver infra/containers no repositório; mantenha `AGENTS.md`, `software-architecture`, `api-contracts-typing`, `frontend-ui-standards`, `security-privacy`, `testing-and-qa`, `code-hygiene` e apenas o pack de front-end aplicável.

### Passo 2 — Ativar apenas os Packs Tecnológicos usados
Da pasta `.agents/skills/stacks/` da base, copie para `.agents/skills/` do novo projeto **apenas** os packs correspondentes à stack escolhida:
- Projeto React + TypeScript + Tailwind → copie `stacks/react-ts-tailwind/` para `.agents/skills/stack-react-ts-tailwind/`.
- Projeto FastAPI → copie `stacks/fastapi-backend/` para `.agents/skills/stack-fastapi-backend/`.
- Projeto Laravel + Inertia → copie `stacks/laravel-inertia/` para `.agents/skills/stack-laravel-inertia/`.

> **Importante:** Não copie a pasta `stacks/` inteira para o projeto final, para evitar que o agente descubra e carregue packs de tecnologias que o projeto não usa.

### Passo 3 — Instalar a skill `frontend-design` (projetos com front-end)
Na raiz do novo projeto, baixe a skill oficial da Anthropic:

```bash
npx skills add https://github.com/anthropics/skills --skill frontend-design
```

Ela é instalada em `.agents/skills/frontend-design/`. Serve de guia visual apenas quando não houver protótipo nem telas de referência (ver hierarquia na Seção 2 do `AGENTS.md`). Em projetos sem front-end, pule este passo e remova a linha correspondente do índice.

### Passo 4 — Personalizar o `AGENTS.md` do projeto
Preencha a **Seção 1 (Contexto do Projeto)** do `AGENTS.md`:
- Nome e visão geral do sistema.
- Stack oficial e bibliotecas homologadas.
- Referência visual (caminho do PDF/protótipo, ou indicar *"seguir telas existentes"*).
- Política de execução de testes pesados (automático vs. manual pelo desenvolvedor).
- Invariantes de domínio inegociáveis do projeto (se houver).
- Ajuste no índice o caminho dos packs copiados (ex.: `.agents/skills/stacks/react-ts-tailwind/SKILL.md` → `.agents/skills/stack-react-ts-tailwind/SKILL.md`).
- Remova da tabela de índice do `AGENTS.md` qualquer Skill ou Pack não utilizado no repositório.

### Passo 5 — Criar a Skill de Domínio do Projeto (Opcional, para projetos médios/grandes)
Quando o projeto possuir regras de negócio extensas, tokens de marca específicos e contratos próprios:
- Crie uma Skill dedicada do projeto em `.agents/skills/<nome-do-projeto>/SKILL.md`.
- Se a documentação de domínio ficar grande (> 250 linhas), adote o padrão de **referências sob demanda** (originado no projeto Campistas):
  ```text
  .agents/skills/<nome-do-projeto>/
  ├── SKILL.md
  └── references/
      ├── business-rules.md
      ├── design-system.md
      └── contracts.md
  ```
- Instrua no `SKILL.md` quando consultar cada arquivo de `references/`, evitando carregar tudo de uma vez.

---

## 2. Adaptação por Ferramenta de IA

A estrutura foi desenhada para ser independente de ferramenta:

| Ferramenta | Como funciona | Adaptação necessária |
| :--- | :--- | :--- |
| **Antigravity** | Descobre automaticamente `AGENTS.md` na raiz e `.agents/skills/*/SKILL.md`. | **Nenhuma.** Pronto para uso imediato. |
| **OpenAI Codex** | Lê `AGENTS.md` na raiz e Skills em `.agents/skills/`. | **Nenhuma.** |
| **Claude Code** | Lê `CLAUDE.md` na raiz. | Criar `CLAUDE.md` referenciando `@AGENTS.md` (ou copiar `AGENTS.md` para `CLAUDE.md`). |
| **Cursor** | Lê `.cursor/rules/*.mdc` e `AGENTS.md`. | Manter `AGENTS.md` na raiz; opcionalmente espelhar regras críticas (como `security-privacy` e `code-hygiene`) em `.cursor/rules/`. |

---

## 3. Como Evoluir a Base ao Longo do Tempo

Sempre que você concluir um novo projeto e descobrir um padrão recorrente que se provou útil em mais de um contexto:
1. Avalie se o padrão é **Global** (vai para uma Skill Core), **Tecnológico** (vai para `stacks/`) ou **Específico de Projeto** (fica apenas naquele repositório).
2. Atualize primeiro este repositório `engineering-base` mantendo o princípio de **zero duplicação** e **zero referências circulares**.
3. Atualize [`arquitetura-da-base.md`](arquitetura-da-base.md) e [`README.md`](README.md) caso adicione novas Skills ou Packs.
