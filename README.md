# Control de Gastos (Budget Tracker)

A small single-page app built with React, TypeScript and Vite to track a budget and personal expenses.

**What it does**
- Set and manage a monthly budget.
- Add, edit and delete expenses with amount, category and description.
- View total spent vs. remaining budget and per-category breakdown.
- Filter expenses by category and view expense details in a modal.

**Features**
- Persistent state using the app context and reducer logic.
- Simple, accessible UI components for forms and lists.
- Lightweight, no backend required (client-side only).

**Tech stack**
- React + TypeScript
- Vite for dev server and build
- Plain CSS for styles

**Run locally**
1. Install dependencies:

```
npm install
```

2. Start development server:

```
npm run dev
```

3. Build for production:

```
npm run build
```

**Key files**
- `src/components` — UI components (e.g. BudgetForm, ExpenseForm, ExpenseList).
- `src/context/BudgetContext.tsx` — app context and provider.
- `src/hooks/useBudget.ts` — custom hook for budget logic.
- `src/reducers/budget-reducer.ts` — reducer handling budget/expense actions.

**Where to look first**
- The main UI and state lives in `src/components/BudgetTracker.tsx` and the context in `src/context/BudgetContext.tsx`.

If you want the README in Spanish or want screenshots/usage examples added, tell me and I will update it.
