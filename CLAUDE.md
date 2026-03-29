# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a starter expense tracker SPA built with React 19 + Vite. It is intentionally buggy and unpolished — it's a teaching project for a Claude Code course by Mosh, designed to be improved throughout the course.

## Commands

```bash
npm install       # Install dependencies
npm run dev       # Start dev server at http://localhost:5173
npm run build     # Production build (output: dist/)
npm run lint      # ESLint check
npm run preview   # Preview production build
```

No test runner is configured.

## Architecture

SPA with no routing, no state management library, no TypeScript.

**State:** `transactions` array lives in `App.jsx` (`useState`), no persistence (resets on reload). Initial transactions are hard-coded.

**Transaction shape:**
```js
{ id, description, amount, type, category, date }
// type: 'income' | 'expense'
// category: 'food' | 'housing' | 'utilities' | 'transport' | 'entertainment' | 'salary' | 'other'
```

**Component tree:**
```
App                      — owns transactions state, passes it down
├── Summary              — computes and displays income/expenses/balance
├── TransactionForm      — owns form state, calls onAdd prop to lift new transaction up
└── TransactionList      — owns filter state, renders filtered table
```

Components live in `src/components/`.

**ESLint:** Flat config (ESLint 9), React hooks + react-refresh plugins. `no-unused-vars` ignores uppercase/underscore-prefixed names.
