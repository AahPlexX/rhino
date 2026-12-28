# RHINO

**R**eactive **H**uman-First **I**ntuitive **N**ative-Speed **O**ne-Stack

> *Thick-skinned safety. One straight path forward. Heavy-duty power without a herd of dependencies.*

Rhino is a zero-dependency TypeScript/JavaScript meta-language layer designed so developers of any experience level—and AI agents seeing it for the first time—can build complete, high-speed web applications out of the box while keeping 100% access to the JavaScript ecosystem.

---

## Why "Rhino"?

1. **Thick-Skinned Safety:** One unified schema guards compile-time types, runtime inputs, database tables, and forms simultaneously.
2. **Charges Straight Ahead:** One canonical way to write state, styles, motion, views, and queries—eliminating setup detours and legacy pattern guesswork.
3. **Heavyweight Built-Ins, Zero Runtime Dependencies:** Validation, database queries, fine-grained signals, dependency injection, utility class merging, spring motion, routing, and forms ship together as one cohesive core.

---

## Progressive Depth (Three Tiers)

- **Tier 1 — Zero-Friction Surface (Default):** Plain-English primitives with smart defaults that handle validation, cleanup, accessibility, and performance automatically.
- **Tier 2 — Explicit Power Controls (Opt-In):** Fine-grained options on the exact same primitives (custom spring physics, transactions, deferred loading triggers, subtree DI overrides).
- **Tier 3 — Raw Escape Hatch (Unrestricted):** Import any standard JavaScript package or drop into native browser/SQL APIs at any time without lock-in.

---

## Quick Start

Requires **Node.js 22+ (LTS)** and **pnpm**.

```bash
pnpm install
pnpm test
pnpm demo
```

### Run the Built-In Static Checker

```bash
pnpm check src/examples/tasks-app.ts
```

---

## Core Modules

| Module | Import | Replaces | Purpose |
| :--- | :--- | :--- | :--- |
| **Schema** | `schema` | TypeScript + Zod | Single blueprint for types, validation, defaults, and fuzz testing |
| **Database** | `db` | Drizzle / ORM | Schema-typed ANSI SQL builder, DDL generator, and swappable drivers |
| **State & DI** | `signal`, `computed`, `effect`, `store`, `provide`, `inject`, `resource` | Zustand + Angular Signals + Context | Fine-grained reactivity, hierarchical DI, and race-safe async state |
| **Styling** | `tokens`, `cn`, `recipe`, `slotRecipe` | `clsx` + `tailwind-merge` + `cva` | Decoupled design tokens, deterministic conflict resolution, and variants |
| **Motion** | `motion`, `spring`, `behaviors` | Framer Motion / GSAP basics | Trigger-vs-behavior WAAPI animations with automatic reduced-motion |
| **View** | `el`, `when`, `each`, `defer`, `mount`, `renderToString` | React + Angular `@defer` | Composable views with surgical DOM updates and lazy loading |
| **Shell** | `createRouter`, `createForm` | Router + Form libraries | Schema-validated routing and reactive form state |
| **Compiler** | `analyzeSource`, `preResolveStaticCn` | Custom linter + build optimizer | Plain-English diagnostics and static class pre-resolution |

---

## AI-Agent Native Reference

Read [`llms.txt`](./llms.txt) for the complete single-page canonical specification designed to fit in a minimal context window.
