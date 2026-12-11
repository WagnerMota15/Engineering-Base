---
name: frontend-ui-standards
description: >-
  Padrões agnósticos de interface, referência visual, Design System baseado em tokens, reutilização de componentes,
  responsividade Mobile-First, matriz de estados e acessibilidade. Consulte ao criar ou editar telas e componentes UI.
---

# Skill: Padrões de Frontend, Design System e Experiência do Usuário

Esta skill define os critérios visuais, estruturais e de usabilidade aplicáveis a qualquer projeto com interface web.

---

## 1. Referência Visual Antes de Codificar

1. **Quando existir PDF base ou protótipo aprovado no projeto:** utilize-o fielmente como referência visual de layout, hierarquia, textos e estados.
2. **Quando NÃO existir protótipo prévio:** utilize como base as **telas já existentes no projeto**, preservando consistência visual, espaçamentos, componentes e padrões de navegação.
3. Não invente variações de tema (ex.: dark mode não solicitado) nem introduza bibliotecas visuais extras sem autorização.

---

## 2. Design System Baseado em Tokens

- **Proibido usar cores hexadecimais arbitrárias** diretamente em componentes quando o projeto possuir tokens definidos (CSS variables / tema Tailwind). Utilize exclusivamente os tokens semânticos da marca e de status.
- **Notificações / Toasts centralizados:** Use um único mecanismo global de notificações (ex.: wrapper de `toast` ou `<FlashToaster />`). Nunca duplique containers de toast nem dispare estilos inconsistentes por tela.
- **Ícones padronizados:** Padronize biblioteca, tamanho e espessura de traço conforme o projeto (ex.: `lucide-react`).

---

## 3. Reutilização e Componentização

1. **Inspecione antes de criar:** Verifique sempre `components/ui/`, `components/shared/` e `components/domain/` antes de escrever novo JSX/HTML.
2. **Separação clara:**
   - `components/ui/`: componentes puros de apresentação (zero regra de negócio).
   - `components/domain/` (ou por módulo): componentes que conhecem contratos e regras visuais do domínio.
3. **Extração pragmática:** Extraia novos componentes apenas quando houver reutilização real ou complexidade que justifique isolamento — evite fragmentação artificial.
4. **Ações críticas destrutivas ou irreversíveis:** Exigem confirmação explícita do usuário (modal/dialog de confirmação explicando o efeito da ação).

---

## 4. Matriz Obrigatória de Estados de Tela

Toda tela ou fluxo relevante deve tratar explicitamente além do caminho feliz:

- **Loading State:** skeleton ou indicador claro de carregamento (evitar layout shift).
- **Empty State:** mensagem objetiva quando não houver registros.
- **Disabled / Locked State:** estado visual claro quando uma ação estiver indisponível ou bloqueada por regra de negócio.
- **Error State:** feedback legível por campo (validação) e feedback global para erros de domínio/rede, preservando dados já digitados pelo usuário sempre que possível.

---

## 5. Responsividade Mobile-First, Performance e Acessibilidade

- **Mobile-First:** Projete priorizando telas móveis (**`375px–390px`**) com área de toque mínima adequada (`44x44px` em alvos principais) e valide também em Desktop (**`1280px–1440px+`**).
- **Zero overflow horizontal:** Garantir que tabelas, cards e cabeçalhos não quebrem o layout em telas pequenas.
- **Acessibilidade básica obrigatória:**
  - Associar `label` e `input` via `htmlFor` e `id`.
  - Utilizar `aria-invalid`, `aria-describedby` e elementos HTML semânticos (`button`, `nav`, `main`, `dialog`).
  - Garantir foco visível (`focus-visible`) e navegação por teclado.
  - Em erros de validação de formulários extensos, direcionar foco/scroll para o primeiro campo inválido.
- **Performance de mídia:** Evitar carregamento automático pesado em listas (ex.: usar `preload="metadata"` e lazy loading quando aplicável).
