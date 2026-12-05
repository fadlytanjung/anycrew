# 09 — Patterns and code quality

Developers should be able to decide *which* architecture style and *which* design patterns a product
uses, with the trade-offs in front of them, and have every agent then follow that decision. anycrew
ships the catalogues and the two skills that apply them.

## Catalogues (in `skills/`)

| File | Content |
|---|---|
| `crew-patterns/references/architecture-styles.md` | layered, hexagonal, clean, modular monolith, microservices, event-driven, CQRS, pipeline, serverless, BFF, plugin; frontend styles; agent systems; a decision checklist |
| `crew-patterns/references/design-patterns.md` | creational, structural, behavioural (the classic catalogue), plus enterprise and domain patterns (repository, value object, ports and adapters, composition root, policy as configuration, suggest-then-accept, idempotent handler, outbox, saga, …), each with the problem, when to reach for it and when to avoid it |
| `crew-refactor/references/code-smells.md` | bloaters, OO abusers, change preventers, dispensables, couplers, and backend/LLM-specific smells (impure domain, float money, non-idempotent handler, prompt in code, model decides truth), each with the refactoring that cures it, and the safe-refactor loop |

The catalogues are original anycrew writing under the repository's MIT licence: short tables for
choosing, not tutorials. They reproduce no text, tables, diagrams or code examples from any book or
website. The names of the styles, patterns and smells, and the usual grouping of smells, are the
field's common vocabulary; the descriptions, the "choose when / avoid when" guidance and the
backend and LLM-specific entries are anycrew's own.

## The first decision happens at init

`anycrew init` asks for the architecture style (or `--architecture <style>`; `anycrew styles` lists
them with choose/avoid guidance) and writes it as a **Proposed** `docs/adr/ADR-001`. Specs therefore
never start without a shape; `/crew-patterns` confirms or supersedes the ADR once the PRD states the
forces, and records the chosen patterns in `docs/13` and `.anycrew/config.json`.

## How the crew uses them

- **`/crew-patterns`** (architect, strong): names the forces, shortlists two styles, recommends one,
  picks patterns per concrete problem, records an ADR and the pattern table in `docs/13` section 3,
  draws the shape. A person accepts the ADR.
- **`/crew-architecture`** reads the same catalogues in its "choose the shape" step.
- **`/crew-implement`** follows the pattern table in `docs/13` and adds a row when a new problem
  needs a pattern.
- **`/crew-review`** reports a smell only when it makes a likely change expensive, and names the
  refactoring.
- **`/crew-refactor`** (quality-engineer, balanced): audit by smell, measure complexity and coverage,
  rank by change frequency, plan five refactorings as single commits with tests green before and
  after, then add the lint or layer rule that stops the smell returning.

## Choosing one or two, not all

A product should land on one architecture style and the handful of patterns its problems need. The
"avoid when" columns exist so that the agents, and the people reading the ADR, can say no to a
pattern as easily as yes.
