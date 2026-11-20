# Coding Standards

## General
- Match the existing project conventions.
- Prefer simple, explicit, readable code.
- Use meaningful names and small cohesive functions.
- Avoid duplicated business rules.
- Keep configuration separate from application logic.
- Avoid hidden side effects.
- Handle errors explicitly and provide actionable messages.
- Add comments for intent, constraints, and non-obvious decisions—not to narrate obvious syntax.

## Interfaces and data
- Define and document API inputs, outputs, errors, and compatibility expectations.
- Validate data at boundaries.
- Use stable identifiers; avoid relying on display labels as keys.
- Treat dates, time zones, currency, rounding, and locale as explicit domain concerns.
- Do not silently change data formats or schema.

## Dependencies
- Prefer standard library and existing dependencies.
- Before adding a dependency, assess maintenance, license, size, security, and alternatives.
- Pin or lock versions when the ecosystem supports it.
- Do not add a dependency solely to avoid a small amount of clear code.

## Testing
- Test business rules and edge cases.
- Keep tests deterministic and independent.
- Avoid tests that require production credentials or live customer data.
- Use fixtures with synthetic data.

## Accessibility and UX
For user-facing apps:
- Use clear labels and actionable errors.
- Support keyboard interaction where practical.
- Preserve responsive behavior.
- Avoid relying on color alone to convey status.
