---
name: testing-and-qa
description: >-
  Estratégia de testes automatizados (unitário, integração, E2E Playwright), validação no navegador e protocolo
  obrigatório de QA final interativo em contexto limpo. Consulte ao concluir fluxos relevantes ou revisar entregas.
---

# Skill: Testes Automatizados, Validação Browser e QA Final Interativo

Esta skill governa a garantia de qualidade de ponta a ponta — da escrita de testes até a auditoria final interativa com o desenvolvedor.

---

## 1. Princípios de Integridade em Testes

- **Testar comportamento real:** Testes devem validar regras de negócio, contratos e fluxos reais, não detalhes internos frágeis.
- **Proibido maquiar resultados:**
  - Nunca remova assertions para forçar a suíte a passar.
  - Nunca reduza cobertura ou exclua testes para contornar falhas.
  - Nunca declare que testes passaram sem tê-los executado de fato.
- **Isolamento e determinismo:** Testes devem ser independentes entre si, usar dados fictícios controlados e evitar dependência de relógio real ou serviços externos instáveis.

---

## 2. Pirâmide de Testes

1. **Testes Unitários (Back-end / Domínio):**
   - Cobrem regras de negócio puras, cálculos, transições de estado e serviços isolados de banco/rede.
2. **Testes de Integração (Back-end / API):**
   - Validam o fluxo completo (`Request → Controller/Router → Service → Banco de Teste → Response`).
   - Verificam constraints reais de banco (`UNIQUE`, chaves estrangeiras, transações atômicas), códigos de erro padronizados e isolamento RBAC/multi-tenant.
3. **Testes E2E (Front-end — Playwright):**
   - Cobrem fluxos críticos ponta a ponta em viewports Mobile (`375px–390px`) e Desktop (`1280px–1440px+`).
   - **Seletores semânticos obrigatórios:** preferir `getByRole`, `getByLabel` e `getByText`; evitar seletores acoplados a classes CSS frágeis.

---

## 3. Cadência e Política de Execução

### Checagens Rápidas (Sempre Automáticas pelo Agente)
Após alterações relevantes de código, executar verificações rápidas de análise estática:
- Typecheck (ex.: `npm run types` / `tsc --noEmit`).
- Lint e formatação (ex.: `ruff check`, `npm run lint`, `./vendor/bin/pint --test`).
- Evitar rodar `build` completo a cada micro-edição; rodar antes de concluir a entrega.

### Suítes Pesadas (Integração e E2E — Configurável por Projeto)
- Consultar a política definida na Seção 1 do `AGENTS.md` do projeto:
  - **Modo padrão:** executar os testes relevantes se o ambiente local suportar.
  - **Modo manual (quando o projeto/ambiente restringir):** **não** rodar a suíte pesada automaticamente; fornecer os comandos exatos ao desenvolvedor para execução no terminal e aguardar o retorno para análise.

---

## 4. Diagnóstico de Falhas

Quando um teste falhar:
1. Identifique o teste e a assertion que falhou.
2. Determine se a causa está na implementação, no teste ou no ambiente.
3. Investigue logs e mensagens reais de erro.
4. Corrija a causa raiz e reexecute o teste específico (e a suíte completa quando exigido por regressão).

---

## 5. Checklist de Validação Visual no Navegador (Quando Houver UI)

Sempre que concluir uma entrega visual relevante e houver ambiente rodando:
- [ ] **Console limpo:** zero `console.error` ou exceções não tratadas.
- [ ] **Rede saudável:** requisições retornam os status esperados e obedecem aos contratos.
- [ ] **Fidelidade visual:** tokens corretos, sem overflow horizontal em mobile e desktop, estados de erro/loading/empty funcionando.

---

## 6. Protocolo Obrigatório: QA Final Interativo (Contexto Limpo)

Antes de encerrar uma entrega ou módulo relevante:

1. **Auditoria em Contexto Limpo:**
   - Revise (preferencialmente via subagente somente leitura sem histórico da implementação) **exclusivamente os arquivos criados ou modificados** na entrega.
   - Verifique aderência ao `AGENTS.md`, arquitetura, contratos, segurança, testes e `code-hygiene` (`/unslop` e `/no-comments`).
2. **Classificação dos Achados:**
   - **BLOQUEANTE:** bug, violação de segurança/privacidade, quebra de contrato, teste ausente em fluxo crítico ou regressão.
   - **SUGESTÃO:** melhoria de clareza, simplificação, performance, acessibilidade ou manutenibilidade.
3. **Interação por Perguntas com o Programador:**
   - **Se encontrar erros ou oportunidades de melhoria, NÃO aplique alterações silenciosas fora do escopo.**
   - Apresente cada achado de forma objetiva e **pergunte ao programador o que deseja ajustar**, indicando sua recomendação técnica para cada ponto.
   - Aguarde a resposta do programador para aplicar apenas o que for aprovado.
4. **Relato Final de Encerramento:**
   - Informe claramente: o que foi implementado, arquivos alterados, testes executados (com resultados), testes **não** executados e eventuais pendências/limitações.
