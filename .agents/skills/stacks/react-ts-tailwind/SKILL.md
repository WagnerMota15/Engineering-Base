---
name: stack-react-ts-tailwind
description: >-
  [Pack Tecnológico] Padrões específicos para projetos com React, TypeScript estrito, Tailwind CSS, lucide-react,
  react-toastify e recharts. Copie para .agents/skills/ apenas em projetos que utilizam esta stack.
---

# Pack Tecnológico: React + TypeScript + Tailwind CSS

Complementa as Skills Core (`frontend-ui-standards`, `api-contracts-typing`, `code-hygiene`) com convenções específicas de React + TypeScript + Tailwind CSS.

---

## 1. TypeScript Estrito

- Configurar e respeitar `strict: true` e `noImplicitAny: true` no `tsconfig.json`.
- Proibir `any` e `as unknown as` sem justificativa técnica documentada.
- Tipar explicitamente props de componentes, retornos de hooks customizados e contratos de API/Inertia.

---

## 2. Bibliotecas Homologadas (Quando Aplicáveis)

- **Ícones:** `lucide-react` (padronizar `size` e `strokeWidth` consistentes no projeto).
- **Notificações:** `react-toastify` encapsulado em um helper/componente único (ex.: `lib/toast.ts` ou `<FlashToaster />`) para garantir estilo consistente e evitar múltiplos containers de toast.
- **Gráficos / Dashboards (quando o projeto possuir):** `recharts` encapsulado em wrappers responsivos com `<ResponsiveContainer>` usando exclusivamente tokens de cor do Design System.
- **Consumo HTTP em SPAs REST (quando aplicável):** `ApiClient` único tipado (ex.: `axios` ou `fetch`) + hooks com `@tanstack/react-query`, mantendo cache e invalidação fora dos componentes visuais.
  - Em SPAs que usam `axios` + `react-toastify`, centralizar o parsing de erros em `src/utils/http-error.ts` antes de exibir no toast:

```ts
import axios from 'axios';

export function getErrorMessage(error: unknown): string {
  if (axios.isAxiosError(error)) {
    if (!error.response) {
      return 'Não foi possível conectar ao servidor';
    }

    const data = error.response.data;
    if (typeof data === 'string' && data.trim()) {
      return data;
    }

    if (data && typeof data === 'object') {
      const payload = data as Record<string, unknown>;
      const nestedError =
        payload.error && typeof payload.error === 'object'
          ? (payload.error as Record<string, unknown>).message
          : undefined;

      const candidate =
        nestedError ??
        payload.detail ??
        payload.message ??
        payload.erro ??
        payload.error ??
        payload.title;

      if (typeof candidate === 'string' && candidate.trim()) {
        return candidate;
      }
    }

    if (error.response.status === 400 || error.response.status === 422) {
      return 'Requisição inválida';
    }

    return 'Erro na requisição';
  }

  if (error instanceof Error && error.message.trim()) {
    return error.message;
  }

  return 'Erro inesperado';
}
```

---

## 3. Estilização Tailwind CSS

- Utilizar apenas tokens semânticos configurados no tema (`tailwind.config` / `@theme` em CSS); evitar cores hexadecimais arbitrárias (`bg-[#...]`) em componentes quando existir token equivalente.
- Respeitar a configuração de `.prettierrc` / ESLint do projeto (incluindo ordenação de imports e classes Tailwind quando configurada).

---

## 4. Formulários e Acessibilidade em React

- Associar sempre `<label htmlFor={id}>` e `<input id={id} />`.
- Expor `aria-invalid` e `aria-describedby` em campos com mensagem de erro.
- Manter estados `disabled` e `loading`/`processing` sincronizados no botão de submit para evitar envios duplicados.

---

## 5. Verificações Estáticas Recomendadas

- Durante desenvolvimento: `npm run types` (ou `npx tsc --noEmit`) e `npm run lint`.
- Pré-entrega / pré-commit: `npm run types`, `npm run lint`, `npm run format:check` (se configurado) e `npm run build`.
