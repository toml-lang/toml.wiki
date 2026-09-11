# Home

- [**Rules**](#rules)
- [**Implementations**](#implementations)
  - [TOML 1.1](#toml-11)
  - [TOML 1.0](#toml-10)
  - [TOML 0.5](#toml-05)
  - [TOML 0.4](#toml-04)
- [**Validation tools**](#validation-tools)
- [**Converters**](#converters)
- [**Formatters**](#formatters)

---

## Rules

**Purpose**  
This section documents the canonical rules and normative behavior for TOML parsing, serialization, and compatibility across versions.

**Key rules**
- **Deterministic parsing** — parsers must produce the same AST for identical input.
- **Roundtrip safety** — serialization of a parsed document should preserve semantic content where possible.
- **Version awareness** — implementations must declare which TOML version they target.
- **Error reporting** — errors must include line and column and be actionable.

---

## Implementations

This section lists maintained implementations grouped by TOML version. Each entry includes **status**, **language**, and **compat notes**.

### TOML 1.1
- **toml-rs** (Rust) — *stable*; full 1.1 support; recommended for server tooling.  
- **tomlkit** (Python) — *beta*; preserves comments and formatting; partial 1.1 features.

### TOML 1.0
- **BurntSushi/toml** (Go) — *stable*; widely used in Go ecosystem.  
- **toml-jvm** (Java) — *stable*; good for JVM projects.

### TOML 0.5
- **toml++** (C++) — *stable*; legacy compatibility mode available.  
- **toml-node** (Node.js) — *maintenance*; use only for legacy projects.

### TOML 0.4
- **legacy-toml** (various) — *deprecated*; only for historical artifacts and migration.

---

## Validation tools

**Purpose**  
Tools to validate TOML documents against grammar, schema, and style rules.

- **toml-lint** — CLI; checks syntax, duplicate keys, and common pitfalls.  
- **toml-schema-validator** — validates TOML against JSON Schema mappings.  
- **CI integrations** — GitHub Actions and GitLab CI snippets for pre-merge validation.

**Usage example**
```bash
# lint a file
toml-lint config/example.toml

# validate against schema
toml-schema-validator --schema schemas/service.json config/service.toml
