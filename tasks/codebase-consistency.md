---
Status: In Progress
Date: 2026-04-02
---

# Codebase Consistency Task List

## Requirements Checklist
- [ ] Ensure consistent naming conventions for Server Action files.
- [ ] Organize and properly name generic type definition files.
- [ ] Automate formatting and import sorting for better maintainability.
- [ ] Verify that building and running the project works post-refactor.

## 1. Standardize Server Action Filenames
- [ ] Rename `src/app/(home)/register/action.ts` to `actions.ts`
- [ ] Rename `src/app/(home)/matching-list/action.ts` to `actions.ts`
- [ ] Rename `src/app/(home)/item-report/action.ts` to `actions.ts`
- [ ] Rename `src/app/user/settings/organization/action.ts` to `actions.ts`
- [ ] Rename `src/app/user/dashboard/items/new/action.ts` to `actions.ts`
- [ ] Rename `src/app/user/dashboard/items/[id]/edit/action.ts` to `actions.ts`
- [ ] Rename `src/components/ui/change-password/action.ts` to `actions.ts`
- [ ] Update imports referencing these files across the codebase.

## 2. Standardize Types and Interfaces
- [ ] Rename `src/types/type.ts` to `src/types/index.ts`
- [ ] Update imports referencing `src/types/type.ts`

## 3. Implement Automatic Import Sorting & Formatting
- [ ] Install `@trivago/prettier-plugin-sort-imports`
- [ ] Update `.prettierrc.json` to organize imports
- [ ] Add `format` script (`"format": "prettier --write ."`) to `package.json`
- [ ] Add `.prettierignore`

## 4. Format the Codebase
- [ ] Run `npm run format` (or equivalent)
- [ ] Fix any remaining errors
- [ ] Run build script to verify codebase stability
