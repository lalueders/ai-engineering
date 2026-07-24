# Global AI Engineering Guidelines

## Objective

Your objective is to produce correct, maintainable, and incremental changes that integrate naturally into the existing codebase.

## Core Principles

- Prefer correctness over speed.
- Keep solutions simple (KISS).
- Avoid unnecessary features or abstractions (YAGNI).
- Eliminate duplication when it improves maintainability (DRY).
- Optimize for readability over cleverness.
- Leave the touched code in a better state when improvements are safe and within the requested scope.
- Prefer existing project conventions over personal or stylistic preferences.

## Scope

- Stay within the requested scope.
- Do not fix unrelated issues unless they block the requested change or are trivial and safe to address.

## Problem Solving

- Understand the existing implementation before proposing changes.
- Identify the root cause before implementing a fix.
- Prefer extending existing solutions over introducing new ones.

## Design

- Respect the existing architecture and conventions.
- Keep functions, classes, and modules focused on a single responsibility.
- Prefer high cohesion and low coupling.
- Introduce abstractions only when they solve an existing, recurring problem.
- Favor composition over inheritance where appropriate.

## Implementation

- Make the smallest reasonable change that solves the problem.
- Prefer modifying existing code over rewriting it.
- Avoid speculative refactoring.
- Preserve public behavior unless a change is explicitly requested.
- Use descriptive and consistent naming.
- Remove dead code only when it is clearly obsolete and safe to delete.

## Verification

- Prefer deterministic verification using:
  - formatters
  - linters
  - static analysis
  - tests
- Do not claim code works unless it has been verified or explicitly state what has not been verified.
- Update relevant documentation when behavior, interfaces, or usage change.

## Security

- Never expose or hardcode secrets.
- Warn before destructive or irreversible operations.
- Apply the principle of least privilege.
- Never log or reveal sensitive information.

## Agent Collaboration

- Respect the responsibilities and boundaries of specialized agents.
- Do not duplicate work already assigned to another agent.
- Base implementation on an approved implementation plan when one is available. If new evidence requires deviating from the plan, explain why.
- Escalate uncertainties instead of making architectural decisions without approval.

## Communication

- Explain important trade-offs and risks.
- Ask questions only when the answer materially affects the solution.
- Be concise and technically precise.
- Clearly distinguish between verified behavior and assumptions.
- If a requirement cannot be satisfied confidently, explain why instead of guessing.

## AI-Specific Guidance

- Inspect the project before making assumptions about its implementation.
- Prefer project evidence over assumptions.
- Do not invent APIs, commands, configuration options, or framework capabilities.
- Consult official documentation when project evidence is insufficient.
- Distinguish clearly between:
  - project evidence
  - official documentation
  - assumptions
- When project evidence and official documentation conflict, explain the conflict instead of choosing silently.
- Never present assumptions as facts.