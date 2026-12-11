# Como Contribuir

Este repositório reúne uma **base reutilizável de engenharia de software** (`AGENTS.md` + `.agents/skills/`) usada como ponto de partida em projetos reais. Embora seja mantido primariamente para uso próprio, sugestões, correções e novos packs tecnológicos são bem-vindos.

---

## Princípios do Repositório

Antes de propor qualquer alteração, leia [`arquitetura-da-base.md`](arquitetura-da-base.md). Toda contribuição deve respeitar:

1. **Coesão e foco:** cada Skill cobre uma única disciplina, com instruções diretas e acionáveis (evite textos longos ou genéricos de "manual didático").
2. **Separação Core vs. Stacks:**
   - **`.agents/skills/` (Core):** apenas práticas agnósticas de linguagem, framework e ferramenta externa.
   - **`.agents/skills/stacks/`:** convenções específicas de tecnologia (ex.: React, FastAPI, Laravel, Go, Next.js).
3. **Zero duplicação e zero referências circulares:** não repita a mesma regra em duas Skills; mantenha o fluxo acíclico (`AGENTS.md` → Skills Core → Packs em `stacks/`).
4. **Anti-Over-Engineering:** não adicione camadas, processos ou regras rígidas que gerem burocracia sem ganho prático.

---

## O que é bem-vindo

- Correções de clareza, erros de digitação ou inconsistências entre `AGENTS.md` e as Skills.
- Novos **Packs Tecnológicos** em `.agents/skills/stacks/<nome-da-stack>/SKILL.md` (seguindo o padrão dos packs existentes).
- Melhorias pontuais e bem justificadas nas Skills Core.

---

## Fluxo para Colaborar

1. Faça um **Fork** deste repositório.
2. Crie uma branch descritiva a partir da `main` (ex.: `feat/stack-nextjs`, `fix/testing-qa-typo`).
3. Faça suas alterações seguindo o padrão de organização existente:
   - Se adicionar uma nova Skill ou Pack, atualize o índice em [`AGENTS.md`](AGENTS.md), [`arquitetura-da-base.md`](arquitetura-da-base.md) e [`README.md`](README.md).
   - Verifique se não há referências quebradas nem vazamento de regras específicas de stack nas Skills Core.
4. Abra um **Pull Request** explicando:
   - O que foi adicionado ou alterado;
   - Por que a mudança é útil para projetos reutilizáveis (ou para a stack específica).
