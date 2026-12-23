# Forma

Forma guides code design, maintainability assessment and behavior-preserving
refactoring.

## Layout

```text
└── skills/
    ├── shape/ ## forma:shape — design, assess and refactor
    └── using/ ## forma:using — choose a capability
```

## Getting Started

1. Install `forma@v41e` and reload your client.
2. Choose a mode with [Using](skills/using/) or ask [Shape](skills/shape/)
   directly. For example, select two similar functions and ask “Use
   `forma:shape` to assess whether these functions should share an
   implementation. Leave the code unchanged.”
3. Check how the recommendation accounts for each function's callers and the
   cost of sharing code.

## Sources

Names and catalog coverage follow
[Refactoring.Guru](https://refactoring.guru/),
[Fowler's Refactoring](https://martinfowler.com/books/refactoring.html), and
[Design Patterns](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-software-9780201633610).
Descriptions and mappings are original. The pattern inventory follows
Refactoring.Guru's 22 entries.
