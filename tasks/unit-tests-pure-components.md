---
Status: Not Started
Date: 2026-04-02
---

# Unit Tests for Pure Components Task List

## Overview
This task tracks the implementation of unit tests for pure UI components and common elements within the `find-it-now-app`. Pure components are mostly presentational and rely purely on their props without complex external side effects, making them ideal candidates for unit testing with Jest and React Testing Library.

## Requirements Checklist
- [ ] Setup/Verify Jest and React Testing Library configuration for Next.js.
- [ ] Create basic rendering tests for all presentational components.
- [ ] Test properties, variants, and event callbacks (like `onClick`, `onChange`).
- [ ] Verify accessibility properties (ARIA roles, states, and labels) where applicable.

## 1. UI Components (`src/components/ui/`)
Ensure each file below has its accompanying `__tests__` directory or `.test.tsx` file.

- [ ] `avatar.tsx`
- [ ] `badge.tsx`
- [ ] `button.tsx`
- [ ] `card.tsx`
- [ ] `input.tsx`
- [ ] `label.tsx`
- [ ] `separator.tsx`
- [ ] `skeleton.tsx`
- [ ] `textarea.tsx`
- [ ] `tooltip.tsx`
- [ ] `popover.tsx`
- [ ] `dialog.tsx`
- [ ] `status-screen.tsx`

## 2. Common Components (`src/components/common/`)
- [ ] `ai-button.tsx`
- [ ] `refresh-button.tsx`

## 3. Verification & Coverage
- [ ] Run `npm run test` (or equivalent test runner command).
- [ ] Run `npm run test -- --coverage` to verify the coverage metrics for these pure components.
- [ ] Fix any failing tests or snapshot mismatches.
