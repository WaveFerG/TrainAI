# TrainAI Project Constitution

> These principles are **non-negotiable**. Every line of code, every commit, and every decision must honor this constitution.

---

## 1. Code Quality Standards

### 1.1 Clean Code Principles
- Write self-documenting code. Names must reveal intent — no abbreviations, no mystery variables.
- Functions do ONE thing. If you need the word "and" to describe what a function does, split it.
- Maximum function length: **20 lines**. If it's longer, decompose it.
- Maximum file length: **300 lines**. If it's longer, extract modules.
- No magic numbers or hardcoded strings — use named constants.
- No dead code, no commented-out code. Delete it; git remembers.

### 1.2 Type Safety
- Use strict typing everywhere. No `any` types in TypeScript. No untyped parameters.
- Define interfaces/types for all data structures, API responses, and component props.
- Prefer discriminated unions over loose optional fields.

### 1.3 Error Handling
- Never swallow errors silently. Every catch block must log or re-throw with context.
- Use structured error types — not raw strings.
- Validate at system boundaries (user input, API responses, external data).
- Internal code trusts internal contracts — no redundant defensive checks.

### 1.4 Code Formatting
- Consistent formatting enforced by linter/prettier. No debates — automate it.
- Imports organized: external libs > internal modules > relative imports > types.

---

## 2. TDD & Testing Standards

### 2.1 Test-Driven Development (Mandatory)
- **Red-Green-Refactor** cycle for every feature:
  1. Write a failing test that defines the expected behavior.
  2. Write the minimum code to make it pass.
  3. Refactor while keeping tests green.
- No feature code without a corresponding test. Period.

### 2.2 Test Coverage Requirements
- **Unit tests**: Every utility function, hook, service method, and business logic module.
- **Integration tests**: Every API endpoint, data flow, and module interaction.
- **Component tests**: Every UI component's rendering, user interactions, and state changes.
- **E2E tests**: Critical user journeys (auth, core workflows, payments if applicable).
- Minimum coverage target: **80%** for all modules, **95%** for business logic.

### 2.3 Test Quality Rules
- Tests must be independent — no shared mutable state, no execution order dependency.
- Each test tests ONE behavior. Name pattern: `should [expected behavior] when [condition]`.
- Use factories/fixtures for test data — never hardcode test objects inline.
- Mock external dependencies only. Never mock the unit under test.
- Tests must run fast: unit tests < 5s total, integration tests < 30s total.

### 2.4 Before Every Commit
- All existing tests must pass. No exceptions.
- New code must include new tests.
- Run the full test suite locally before pushing.

---

## 3. User Experience Consistency

### 3.1 Design System Compliance
- Use the project's design system tokens for all colors, spacing, typography, and shadows.
- Never use raw hex/rgb values or pixel values outside the design system.
- All interactive elements must have hover, focus, active, and disabled states.
- Use the `/frontend-design` skill when building any UI component or page.

### 3.2 Responsive & Accessible
- Mobile-first responsive design. Test at: 320px, 768px, 1024px, 1440px breakpoints.
- WCAG 2.1 AA compliance minimum:
  - All images have meaningful alt text.
  - All interactive elements are keyboard-navigable.
  - Color contrast ratio >= 4.5:1 for text, >= 3:1 for large text.
  - Form inputs have associated labels.
  - Focus indicators are visible.

### 3.3 Loading & Error States
- Every async operation must show: loading state, success state, error state, and empty state.
- Use skeleton loaders over spinners for content areas.
- Error messages must be user-friendly and actionable — never show raw error codes to users.

### 3.4 Consistency Rules
- Same action = same interaction pattern everywhere in the app.
- Toast notifications for background actions, inline feedback for form actions.
- Confirm before destructive actions (delete, discard changes).
- Consistent animation timing: 150ms for micro-interactions, 300ms for transitions.

---

## 4. Performance Requirements

### 4.1 Load Performance
- First Contentful Paint (FCP): < **1.5s**
- Largest Contentful Paint (LCP): < **2.5s**
- Time to Interactive (TTI): < **3.5s**
- Cumulative Layout Shift (CLS): < **0.1**

### 4.2 Runtime Performance
- No unnecessary re-renders. Use memoization (`useMemo`, `useCallback`, `React.memo`) where profiling shows benefit.
- Virtualize long lists (>50 items).
- Lazy load routes, heavy components, and below-the-fold content.
- Images: use modern formats (WebP/AVIF), responsive sizes, and lazy loading.

### 4.3 Bundle Performance
- Monitor and limit bundle size. No dependency added without justifying its size cost.
- Tree-shake aggressively. Prefer modular imports (`import { x } from 'lib/x'`).
- Code-split by route at minimum.

### 4.4 API Performance
- Debounce user-triggered API calls (search, filters): 300ms minimum.
- Cache GET responses where data freshness allows.
- Paginate or cursor-paginate all list endpoints.
- Set timeout limits: 10s for standard requests, 30s for file uploads.

---

## 5. Commit Discipline

### 5.1 Commit Early, Commit Often
- **Commit after every meaningful change** — a completed function, a passing test, a fixed bug, a refactor step.
- Never leave work uncommitted at the end of a session.
- Small, atomic commits are better than large, mixed commits.

### 5.2 Commit Message Standards
- Format: `type(scope): description`
- Types: `feat`, `fix`, `test`, `refactor`, `style`, `docs`, `chore`, `perf`
- Description: imperative mood, lowercase, no period, max 72 chars.
- Examples:
  - `feat(auth): add JWT token refresh logic`
  - `fix(cart): prevent duplicate item addition`
  - `test(user-service): add unit tests for registration flow`

### 5.3 Pre-Commit Checklist
- [ ] All tests pass
- [ ] No linter warnings or errors
- [ ] No `console.log` or debug statements left behind
- [ ] No secrets, credentials, or .env files staged
- [ ] Changes are focused — one concern per commit

### 5.4 Use `/commit` Skill
- Always use the `/commit` skill (or code-review tools) when committing to ensure quality.

---

## 6. Reusable Components & Functions

### 6.1 DRY — But Intentionally
- If code appears **twice**, consider extraction. If it appears **three times**, extraction is mandatory.
- Extract shared logic into:
  - **UI Components** → `components/shared/` or `components/ui/`
  - **Custom Hooks** → `hooks/`
  - **Utility Functions** → `utils/` or `lib/`
  - **Services** → `services/`

### 6.2 Component Design Rules
- Components must be **composable**: accept children, render props, or slots.
- Components must be **configurable**: use props with sensible defaults.
- Components must be **isolated**: no side effects on mount unless explicitly documented.
- Every shared component must have:
  - TypeScript props interface with JSDoc descriptions.
  - At least one unit test covering default and edge-case rendering.
  - A clear single responsibility.

### 6.3 Utility Function Rules
- Pure functions preferred — same input, same output, no side effects.
- Group related utilities in domain-specific files (`string-utils.ts`, `date-utils.ts`, `validation-utils.ts`).
- Export named functions only — no default exports for utility modules.

### 6.4 Before Writing New Code
- **Search first.** Check if a similar component, hook, or utility already exists.
- **Extend before duplicating.** If something close exists, extend it with a parameter/variant rather than creating a near-copy.

---

## 7. Centralized Business Logic

### 7.1 Separation of Concerns
- **UI Layer** (components): Rendering and user interaction only. No business logic, no direct API calls.
- **Logic Layer** (hooks/stores/services): Business rules, data transformations, state management.
- **Data Layer** (API clients/repositories): Data fetching, caching, persistence.

### 7.2 Single Source of Truth
- Each piece of business logic lives in **exactly one place**.
- State management follows a unidirectional data flow.
- Derived/computed values are calculated — never stored as separate state.
- Constants, enums, and configuration live in dedicated files (`constants/`, `config/`).

### 7.3 Domain-Driven Organization
```
src/
  domains/           # Business domains
    auth/
      components/    # Domain-specific UI
      hooks/         # Domain-specific logic
      services/      # Domain-specific API/business rules
      types.ts       # Domain types
      constants.ts   # Domain constants
    user/
    ...
  components/
    ui/              # Shared/reusable UI primitives
    layout/          # Layout components
  hooks/             # Shared hooks
  utils/             # Shared utilities
  services/          # Shared services (API client, logger, etc.)
  types/             # Shared types
  constants/         # Global constants & config
```

### 7.4 API & Data Access
- All API calls go through a centralized API client with interceptors for auth, error handling, and logging.
- No `fetch` or `axios` calls scattered in components — always go through the service layer.
- Data transformation happens in the service layer, not in components.

---

## 8. Development Workflow & Skills Usage

### 8.1 Available Skills — Use Them
| Skill | When to Use |
|---|---|
| `/frontend-design` | Building any UI component, page, or layout |
| `/code-review` | Before merging or when reviewing code quality |
| `/commit` | When committing changes to the repository |

### 8.2 Development Checklist (Every Feature)
1. **Understand** — Read existing related code before writing new code.
2. **Plan** — Use plan mode for non-trivial features.
3. **Test first** — Write failing tests that define the acceptance criteria.
4. **Implement** — Write the minimum code to pass tests.
5. **Refactor** — Clean up while tests stay green.
6. **Review** — Use `/code-review` to catch issues.
7. **Commit** — Use `/commit` with a clear message.
8. **Verify** — Run the full test suite one more time.

### 8.3 Git Workflow
- Initialize git at project start. Every project must be version-controlled.
- Use feature branches: `feat/`, `fix/`, `refactor/`, `test/` prefixes.
- Commit after every completed unit of work (see Section 5).
- Never push directly to `main` — always use branches + PR review.

---

## 9. Security & Safety

- No secrets in code. Use environment variables and `.env` files (never committed).
- Sanitize all user input before rendering (prevent XSS).
- Parameterize all database queries (prevent SQL injection).
- Use HTTPS for all external communication.
- Validate and sanitize file uploads (type, size, content).
- Implement rate limiting on public endpoints.

---

## 10. Documentation

- Code should be self-documenting through clear naming.
- Add comments only for **why**, never for **what** — the code shows what.
- Every public API/service function has a JSDoc block with params, return type, and thrown errors.
- Keep README.md updated with: setup instructions, architecture overview, and available scripts.

---

*This constitution is a living document. Update it as the project evolves — but never weaken its standards.*
