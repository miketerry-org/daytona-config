# @daytona/config

A strict, deterministic configuration loader for Node.js applications.

This module enforces a **single source of truth (`_common.env`)**, applies controlled overrides, validates configuration integrity, and exposes a globally cached config object.

---

## Installation

```bash
npm install @daytona/config
```

---

## Overview

This module provides:

- Deterministic config loading order
- `_common.env` as the **master schema**
- Strict validation (no unknown keys allowed in overrides)
- Environment-based overrides (`_development.env`, etc.)
- Safe `process.env` overrides (only existing keys)
- Automatic type coercion (string → number/boolean)
- Required key validation
- Global singleton config (cached)
- Alphabetically sorted output

---

## Core Concept: Schema Enforcement

`_common.env` is the **authoritative definition of all allowed config keys**.

### Rules

| Source             | Can define new keys? | Can override values? |
| ------------------ | -------------------- | -------------------- |
| `_common.env`      | Yes (master list)    | —                    |
| `_development.env` | No                   | Yes                  |
| `_production.env`  | No                   | Yes                  |
| `process.env`      | No                   | Yes                  |

If an environment-specific file introduces a key not found in `_common.env`, the app **throws immediately**.

---

## File Structure

Place these files in your project root:

```
_common.env
_development.env
_staging.env
_test.env
_production.env
```

---

## Load Order

Configuration is built in this exact order:

1. `_common.env` (base + schema)
2. `_${NODE_ENV}.env` (validated overrides)
3. `process.env` (final overrides, existing keys only)

---

## Usage

```js
const config = require("@daytona/config");

console.log(config.DB_HOST);
console.log(config.DB_PORT);
```

Config is automatically loaded on first import.

---

## Example

### \_common.env (required schema)

```env
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=default_user
DB_PASSWORD=default_pass
SESSION_SECRET=changeme
```

### \_development.env (overrides only)

```env
DB_USERNAME=devuser
DB_PASSWORD=devpass
```

### Invalid Example (will throw)

```env
NEW_FEATURE_FLAG=true
```

Error:

```bash
Error: Invalid config key "NEW_FEATURE_FLAG" found in _development.env. All keys must exist in _common.env
```

---

## Environment Selection

Set the environment using:

```bash
NODE_ENV=development
```

Defaults to:

```
development
```

---

## process.env Overrides

Environment variables override config **only if the key already exists**:

```bash
export DB_HOST=prod-db.example.com
```

Allowed:

```
DB_HOST → overridden
```

Ignored:

```
UNKNOWN_KEY → ignored
```

---

## Secret Management (Recommended)

Sensitive values (passwords, API keys, tokens, etc.) **should NOT be stored in `.env` files** in production.

Instead, store secrets directly in the **operating system environment variables**:

```bash
export DB_PASSWORD=super-secret-password
export SESSION_SECRET=very-secure-random-string
```

### Why this approach?

- Keeps secrets out of source control
- Works seamlessly with containerized and cloud environments
- Avoids accidental leaks from committed `.env` files
- Aligns with 12-factor app principles

### Recommended pattern

- `_common.env` → define all keys (non-sensitive defaults or placeholders)
- `_development.env` → local overrides (safe for development only)
- `process.env` → inject real secrets at runtime

Example:

```env
# _common.env
DB_PASSWORD=placeholder
SESSION_SECRET=placeholder
```

```bash
# production environment
export DB_PASSWORD=real-production-password
export SESSION_SECRET=real-production-secret
```

At runtime, `process.env` will safely override these values.

---

## Type Coercion

Values are automatically converted:

| Input   | Output |
| ------- | ------ |
| "true"  | true   |
| "false" | false  |
| "3000"  | 3000   |
| "text"  | "text" |

---

## Required Keys

The following keys must be present:

```js
["DB_HOST", "DB_PORT", "DB_USERNAME", "DB_PASSWORD", "SESSION_SECRET"];
```

Missing values will throw at startup:

```bash
Error: Missing required config value: DB_HOST
```

---

## Global Behavior

The config is stored on:

```js
global._config;
```

This ensures:

- Loaded only once
- Shared across the entire app
- No repeated file reads

---

## Key Sorting

All keys are sorted alphabetically before export.

Benefits:

- Predictable structure
- Easier debugging
- Stable logs and diffs

---

## Example Output

```js
{
  DB_HOST: "localhost",
  DB_PASSWORD: "devpass",
  DB_PORT: 5432,
  DB_USERNAME: "devuser",
  SESSION_SECRET: "changeme"
}
```

---

## Internal Behavior

### Parsing Rules

- Ignores empty lines
- Ignores comments starting with `#`
- Supports quoted values:

```env
KEY="value"
KEY='value'
```

---

### Merge Strategy

```js
// Step 1: base
config = { ...commonConfig };

// Step 2: validated overrides
config = { ...config, ...envConfig };

// Step 3: process.env overrides (existing keys only)
for (key in config) {
  if (process.env[key] !== undefined) {
    config[key] = process.env[key];
  }
}
```

---

### Validation Step

Before merging:

```js
if (!(key in commonConfig)) {
  throw new Error();
}
```

This guarantees `_common.env` is always the full schema.

---

## Initialization

Config initializes automatically:

```js
if (!global._config.__initialized) {
  loadConfig();
}
```

No manual setup required.

---

## Best Practices

- Treat `_common.env` as your **schema + defaults**
- Only override values in environment-specific files
- Use `process.env` for runtime injection (Docker, CI/CD)
- Never commit real production secrets
- Keep `_common.env` complete and explicit

---

## Error Handling

The module fails fast on:

- Missing required keys
- Invalid keys in environment-specific files

This prevents:

- Silent misconfiguration
- Runtime surprises
- Debugging ambiguity

---

## When to Use This Module

Use this when you want:

- Strong guarantees around configuration correctness
- A strict schema without extra dependencies
- Predictable, layered config loading
- A lightweight alternative to dotenv + validation libraries

---

## Limitations

- Flat key structure only (no nesting)
- No advanced schema typing (beyond required keys + coercion)
- No hot reload
- Loads only from project root

---

## License

MIT
