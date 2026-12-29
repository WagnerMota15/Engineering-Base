---
name: design-alignment
description: >-
  Protocolo enxuto de alinhamento e design antes do plano (inspirado no brainstorming do superpowers).
  Conduz perguntas uma por vez com opção recomendada, compara 2–3 alternativas com prós/contras e exige
  aprovação explícita antes de planejar ou codificar. Consulte em features novas, mudanças estruturais
  ou requisitos ambíguos; pule em ajustes pontuais e tarefas já bem especificadas.
---

# Skill: Alinhamento e Design Antes do Plano

Esta skill evita suposições silenciosas e retrabalho em funcionalidades novas ou ambíguas, garantindo entendimento compartilhado antes do plano de implementação e do código.

---

## 1. Quando Usar vs. Saída Rápida

- **Use** quando a tarefa envolver:
  - Nova funcionalidade, módulo ou fluxo de usuário ainda não especificado em detalhes.
  - Mudança estrutural, de contrato ou de regra de negócio com impacto relevante.
  - Requisitos vagos, conflitantes ou com múltiplas abordagens técnicas plausíveis.
- **Saída Rápida (pule esta skill)** quando a tarefa for:
  - Ajuste pontual, bugfix óbvio ou refatoração pequena já delimitada.
  - Demanda totalmente especificada no pedido e nos contratos/código existentes.

---

## 2. Fluxo de Alinhamento (5 Passos)

### Passo 1 — Investigar o Contexto Primeiro
- Leia o código, contratos, documentação e regras existentes relacionados ao pedido.
- **Nunca pergunte ao usuário algo que pode ser respondido lendo o repositório.**

### Passo 2 — Entrevista Enxuta (1 Pergunta por Vez)
- Resolva decisões pendentes de escopo, regras de negócio, fluxos de erro e casos de borda.
- Faça **1 pergunta por vez** (no máximo 2 quando forem fortemente dependentes).
- Sempre apresente uma **opção recomendada** com justificativa curta, reduzindo esforço de decisão.

### Passo 3 — Propor Alternativas (2–3 Opções)
- Antes de fechar a solução, apresente **2 ou 3 abordagens objetivas** com prós, contras e impacto (complexidade, manutenção, risco).
- Destaque a recomendação guiada por **Simplicidade e Anti-Over-Engineering** (menor complexidade que resolve o problema real).

### Passo 4 — Resumo de Design Validado
Consolide em formato curto antes de planejar:
- **Objetivo:** o problema resolvido em 1–2 frases.
- **Escopo:** o que entra e o que fica explicitamente fora.
- **Fluxo e contratos afetados:** entradas, saídas, estados e principais casos de borda.
- **Critério de pronto:** como validar que a entrega funciona (testes/fluxos).

### Passo 5 — Gate de Aprovação
- **Não** crie planos extensos nem comece a editar código enquanto o usuário não aprovar o resumo de design (ou confirmar que prefere seguir direto).

---

## 3. Checklist Rápido Pré-Plano

- [ ] Código e contratos existentes foram lidos antes de perguntar.
- [ ] Perguntas foram feitas uma por vez (ou no máximo 2 relacionadas), sempre com recomendação.
- [ ] Pelo menos 2 alternativas relevantes foram comparadas com prós e contras.
- [ ] Escopo incluído, fora de escopo e casos de borda estão explícitos.
- [ ] Usuário aprovou a direção antes da implementação.
