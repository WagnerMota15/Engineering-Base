# AGENTS.md — Base Reutilizável de Engenharia de Software

Este documento é o **guia central de engenharia** para agentes de IA atuando em projetos baseados nesta fundação. Ele funciona como um **orientador de engenharia pragmático**, e não como uma especificação rígida que impeça decisões técnicas justificadas.

> **Ao iniciar um novo projeto:** personalize a seção **1. Contexto do Projeto** abaixo com a stack, fontes de verdade, regras de domínio e políticas específicas do repositório.

---

## 1. Contexto do Projeto (Preencher por Repositório)

- **Nome / Objetivo:** `<!-- Descrever o sistema e módulos principais -->`
- **Idioma da interface e comunicação:** Português do Brasil (`pt-BR`) salvo especificação contrária do projeto.
- **Stack Oficial:** `<!-- Ex.: Backend FastAPI + PostgreSQL | Frontend React + TypeScript + Tailwind -->`
- **Referência Visual (UI):** `<!-- Ex.: docs/prototipos.pdf (ou "seguir telas existentes do projeto") -->`
- **Política de Execução de Testes (E2E / Ambiente):** `<!-- Back-end TDD: unitários e integração em banco isolado rodam automaticamente; E2E Playwright: executar se o ambiente permitir ou "manual pelo desenvolvedor — fornecer comandos exatos" -->`
- **Telas / Fluxos Críticos (QA no navegador):** `<!-- Ex.: login, cadastro, checkout. Informar URL local e onde obter o usuário de teste, sem escrever senhas aqui -->`
- **Packs Tecnológicos Ativos:** `<!-- Ex.: react-ts-tailwind, fastapi-backend -->`

---

## 2. Hierarquia de Instruções e Fontes de Verdade

Sempre respeite esta ordem de precedência:

1. **Instruções e requisitos explícitos do projeto atual** (regras de negócio, contratos do back-end, documentação funcional e seção específica deste `AGENTS.md`).
2. **Código existente validado no repositório** — investigue o código antes de alterar; nunca presuma que a documentação descreve perfeitamente a implementação atual.
3. **Referências visuais aprovadas** (PDF base / protótipos do projeto, ou telas já existentes quando não houver protótipo).
4. **Skills específicas de stack** (`.agents/skills/` copiadas de `stacks/`).
5. **Skills Core globais** (`.agents/skills/`).
6. **Skills externas** (ex.: `frontend-design`) — orientam apenas o que os itens acima não definem.

### Resolução de Conflitos
- **Conflito entre base global e regra do projeto:** prevalece a regra do projeto, desde que tecnicamente segura.
- **Conflito entre fontes de mesma precedência ou ausência de definição:** **pare imediatamente**, descreva a divergência com opções objetivas (prós/contras) e pergunte ao usuário antes de implementar. Nunca invente requisitos, endpoints, campos ou comportamentos.

---

## 3. Princípios Gerais de Engenharia

1. **Simplicidade e Anti-Over-Engineering:** Resolva o problema real com o mínimo de complexidade necessária. Não crie abstrações artificiais, camadas extras sem justificativa ou padrões genéricos aplicados indiscriminadamente.
2. **Modularidade e SRP:** Unidades pequenas com responsabilidade única e coesa. Separe roteamento/transporte, regras de negócio, acesso a dados e componentes visuais.
3. **Reutilize Antes de Criar:** Inspecione componentes, hooks, serviços e utilitários existentes antes de escrever código novo.
4. **Tipagem Estrita e Contratos Reais:** Espelhe fielmente contratos entre back-end e front-end. Evite `any` e casts inseguros (`as unknown as`).
5. **Decisões Arquiteturais Justificadas:** Qualquer decisão estrutural relevante (nova camada, biblioteca, mudança de contrato ou desvio de padrão estabelecido) deve ser explicada e justificada objetivamente.
6. **Segurança por Padrão:** Validação e autorização são sempre autoritativas no back-end; nunca exponha PII ou segredos.
7. **Honestidade Operacional:** Nunca declare testes como aprovados sem executá-los, nunca remova assertions para forçar sucesso e informe explicitamente qualquer validação pendente ou limitação.

---

## 4. Autonomia, Permissões e Human-in-the-Loop

Classifique toda ação antes de executá-la:

- **Rotineiras:** executar diretamente conforme as instruções do projeto (ex.: ajustes pontuais, tipagem, testes unitários locais, lint).
- **Relevantes:** investigar impactos e apresentar um **plano curto** antes de implementar (ex.: tarefas com múltiplos arquivos, novos fluxos ou mudanças estruturais).
- **Críticas:** **solicitar autorização explícita antes de executar**.

### Ações que Sempre Exigem Permissão Explícita
- Criar, aplicar ou reverter migrações de banco de dados ou alterar schema produtivo.
- Alterar regras de negócio, políticas de acesso/RBAC, autenticação, criptografia ou retenção/expurgo de dados.
- Instalar, atualizar ou remover dependências externas.
- Excluir arquivos relevantes, resetar dados ou executar refatorações amplas fora do escopo solicitado.
- Alterar `.env`, Dockerfiles, pipelines CI/CD ou configurações de infraestrutura.

> Não interprete uma solicitação de implementação de interface ou ajuste técnico como autorização tácita para alterar regras de negócio.

---

## 5. Índice de Skills e Quando Consultar

Consulte apenas as Skills relevantes para a tarefa atual — não carregue todas indiscriminadamente.

### Skills Core (Agnósticas — `.agents/skills/`)

| Skill | Arquivo | Quando consultar |
| :--- | :--- | :--- |
| **Alinhamento & Design** | `.agents/skills/design-alignment/SKILL.md` | Em features novas, mudanças estruturais ou requisitos ambíguos, antes de planejar ou codar. Pular em ajustes pontuais já especificados. |
| **Arquitetura de Software** | `.agents/skills/software-architecture/SKILL.md` | Ao estruturar módulos, camadas, serviços, repositórios, exceções de domínio ou decisões arquiteturais. |
| **Contratos & Tipagem** | `.agents/skills/api-contracts-typing/SKILL.md` | Ao definir/alterar endpoints, payloads, envelopes de resposta/erro, schemas ou tipos compartilhados. |
| **Frontend & UI Standards** | `.agents/skills/frontend-ui-standards/SKILL.md` | Ao criar/alterar telas, layouts, componentes visuais, tokens de design, estados ou responsividade. |
| **Segurança & Privacidade** | `.agents/skills/security-privacy/SKILL.md` | Ao lidar com autenticação, autorização, formulários, dados pessoais (PII/LGPD), sessões, tokens ou armazenamento. |
| **Testes & QA** | `.agents/skills/testing-and-qa/SKILL.md` | Ao escrever testes, definir validação de fluxos críticos, validar no browser ou executar a revisão de QA final. |
| **Higiene de Código** | `.agents/skills/code-hygiene/SKILL.md` | Ao revisar código próprio ou gerado por IA para remover *AI slop* (`/unslop`) e aplicar política de comentários (`/no-comments`). |
| **Infra, Ambiente & Entrega** | `.agents/skills/infra-env-delivery/SKILL.md` | Ao configurar Docker local, `.env.example`, migrações de banco ou pipelines de CI/CD. |

### Packs Tecnológicos Opcionais (`.agents/skills/stacks/` — ativar somente os usados pelo projeto)

| Pack | Arquivo | Quando usar |
| :--- | :--- | :--- |
| **React + TypeScript + Tailwind** | `.agents/skills/stacks/react-ts-tailwind/SKILL.md` | Projetos com front-end React, TypeScript e Tailwind CSS. |
| **FastAPI Backend** | `.agents/skills/stacks/fastapi-backend/SKILL.md` | Projetos com back-end Python + FastAPI + Pydantic v2 + SQLAlchemy + OpenAPI. |
| **Laravel + Inertia** | `.agents/skills/stacks/laravel-inertia/SKILL.md` | Projetos com back-end Laravel + Inertia.js v2 + Ziggy. |

### Skills Externas (instaladas por projeto, não versionadas nesta base)

| Skill | Arquivo | Quando consultar |
| :--- | :--- | :--- |
| **Frontend Design (Anthropic)** | `.agents/skills/frontend-design/SKILL.md` | Em projetos com front-end, ao criar telas **sem** protótipo aprovado nem telas existentes como referência. Havendo referência visual ou tokens, eles prevalecem. Se não estiver instalada, peça autorização para executar `npx skills add https://github.com/anthropics/skills --skill frontend-design`. |
| **Security Audit (Cloudflare)** | `.agents/skills/security-audit/SKILL.md` | Auditoria ativa de vulnerabilidades (complementa `security-privacy`, não a substitui). **Acionar:** ao finalizar um bloco de tarefas grandes (3+ tarefas ou módulo completo), no QA Final e sempre que alterar áreas sensíveis (auth, RBAC, pagamentos, uploads, PII/LGPD, criptografia ou segredos) usando modo focado/`pr-diff`. Reservar auditoria completa (`full`) para pedido explícito. Se não estiver instalada, peça autorização para executar `npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit`. |

---

## 6. Fluxo Padrão de Desenvolvimento

1. **Investigar primeiro:** Leia o código existente, contratos reais e a documentação aplicável antes de propor ou editar arquivos.
2. **Consultar Skills pertinentes:** Carregue apenas as Skills correspondentes ao escopo da tarefa.
3. **Alinhar antes de planejar (quando novo/ambíguo):** Em funcionalidades novas, mudanças estruturais ou requisitos abertos, aplique `design-alignment` (perguntas uma por vez com recomendação + alternativas) e valide o design com o usuário antes de codificar.
4. **Planejar quando relevante:** Para mudanças multi-arquivo ou de impacto médio/alto, apresente um plano objetivo antes de codificar.
5. **Travar contratos antes da implementação:** Em entregas full-stack, alinhe primeiro os tipos e contratos back↔front.
6. **Implementar de forma incremental e limpa:**
   - No **back-end**, aplicar **TDD em fatias verticais** (Red → Green → Refactor) para regras de negócio, endpoints/controllers, validadores e bugfixes (conforme `testing-and-qa`), executando automaticamente testes unitários e de integração em ambiente/banco isolado.
   - Aplicar modularidade, reutilização e as regras de `code-hygiene`.
7. **Validar conforme cadência do projeto:**
   - Rode checagens rápidas (`typecheck`, `lint`, formatação) e testes back-end (unitários e integração isolados) automaticamente após alterações.
   - Para suítes **E2E (Playwright)**, siga a política definida na Seção 1 (executar se permitido ou entregar comandos exatos ao desenvolvedor).
8. **Executar QA Final Interativo (obrigatório em entregas relevantes):**
   - Realizar auditoria em **contexto limpo** (ou via subagente de revisão somente leitura) exclusivamente sobre os arquivos criados/alterados, conferindo aderência a este `AGENTS.md` e às Skills aplicáveis (incluindo `code-hygiene`).
   - Ao finalizar **blocos grandes** (3+ tarefas ou módulo completo), no **QA Final** ou quando tocar **áreas sensíveis** (auth, RBAC, pagamentos, uploads, PII/LGPD, criptografia ou segredos), acionar a skill externa **`security-audit`** em modo focado/`pr-diff` (auditoria `full` apenas sob pedido explícito) e incorporar os achados nesta revisão (conforme `testing-and-qa`).
   - Se a entrega envolver uma **tela importante do front-end**, também acessar a tela pelo navegador e simular o fluxo como usuário, procurando erros (conforme `testing-and-qa`).
   - Classificar achados em **BLOQUEANTE** (erro, bug, fluxo que não se conclui, risco de segurança confirmado ou quebra de contrato) e **SUGESTÃO** (melhoria de clareza, usabilidade, performance, manutenção ou hipótese de segurança pendente de validação).
   - **Se encontrar erros ou melhorias, apresentar ao desenvolvedor em formato de perguntas objetivas** (com recomendação clara para cada item) e aguardar a resposta antes de aplicar alterações adicionais.
9. **Relatar o encerramento com transparência:**
   - Resumo do que foi implementado e arquivos alterados.
   - Componentes/serviços existentes reutilizados.
   - Verificações, testes e auditoria de segurança (`security-audit`, quando aplicável) executados com resultados — e o que **não** foi executado.
   - Pendências, limitações ou pontos do QA final.

---

## 7. Orquestração Condicional com Subagentes (Projetos Grandes / Full-Stack)

Quando a tarefa envolver múltiplos diretórios independentes (ex.: `backend/` e `frontend/`):
1. Trave primeiro os contratos compartilhados.
2. Delegue implementações paralelas com escopo claro de diretório.
3. Use um subagente leve para verificações estáticas/build (`typecheck`, `lint`, schema) evitando poluir o contexto principal.
4. Use um subagente somente leitura em contexto limpo para o **QA Final Interativo** (Seção 6, passo 8). "Somente leitura" vale para o código: na simulação de uso, ele pode operar a interface e gravar dados fictícios no ambiente de teste. Se o subagente não tiver acesso ao navegador, o agente principal executa a simulação.
