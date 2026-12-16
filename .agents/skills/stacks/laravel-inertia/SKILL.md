---
name: stack-laravel-inertia
description: >-
  [Pack Tecnológico] Padrões para aplicações Laravel + Inertia.js v2 + Ziggy + React/TypeScript.
  Copie para .agents/skills/ apenas em projetos que utilizam Laravel com Inertia.
---

# Pack Tecnológico: Laravel + Inertia.js v2 + Ziggy

Complementa as Skills Core (`software-architecture`, `api-contracts-typing`, `frontend-ui-standards`) com convenções específicas de Laravel + Inertia.

---

## 1. Contratos Inertia e Props Compartilhadas

- Tipar `SharedData` (incluindo `auth.user` e `flash`) consumido via `usePage<SharedData>().props`.
- Espelhar fielmente os nomes das props retornadas pelos controllers Laravel (geralmente em `snake_case`), sem inventar campos ou transformar contratos no front-end sem acordo no back-end.
- Respeitar `getRouteKeyName()` (ex.: route model binding por `slug`) ao montar parâmetros de rota.

---

## 2. Rotas com Ziggy e Navegação Inertia

- Utilizar sempre `route('nome.da.rota', params)` via **Ziggy**; não escrever URLs manualmente quando existir rota nomeada.
- Conferir nomes e parâmetros reais das rotas definidas em `routes/` antes de referenciá-las.
- Utilizar `router.get` com `preserveState` e `preserveScroll` em filtros e listagens quando apropriado. Em buscas com debounce, incluir `replace: true` para não criar uma entrada no histórico do navegador a cada termo digitado.

---

## 3. Formulários, Erros e Flash Messages

- Utilizar `useForm` de `@inertiajs/react` para submissões Inertia, respeitando `processing`, `errors` e os redirects do back-end.
- Exibir erros de validação por campo (`errors['campo']` ou chaves aninhadas como `items.0.campo`) abaixo do respectivo campo.
- Exibir erros de regra de negócio e confirmações globais via `flash` (ex.: `<FlashToaster />` montado uma única vez em `resources/js/app.tsx`), sem duplicar containers de toast.

---

## 4. Downloads Binários (PDF / Arquivos)

- **Nunca** usar `router.get()` do Inertia para endpoints que retornam respostas binárias (`application/pdf`, `application/octet-stream`, downloads).
- Utilizar navegação padrão do navegador (`<a href={route(...)}>` ou `window.location.assign(url)`).

---

## 5. Verificações e Testes

- Durante desenvolvimento PHP: rodar o teste específico relacionado (`php artisan test tests/Feature/... --stop-on-failure`).
- Formatação PHP: `./vendor/bin/pint --test`.
- Pré-commit: `npm run types`, `npm run lint`, `npm run format:check`, `npm run build`, `./vendor/bin/pint --test`, `php artisan test --stop-on-failure` (e Playwright E2E conforme política do projeto).
- Quando o ambiente rodar em containers, executar via `docker compose exec app ...`.
