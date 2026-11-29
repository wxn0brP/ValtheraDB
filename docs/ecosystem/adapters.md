# Storage Adapters

ValtheraDB uses pluggable storage engines. Adapters fall into two classes:

- **CRUD** - the full `AdapterBase` interface, named `db-storage-<name>`.
- **Specialized** - non-document data models, named `db-spec-<name>`.

## Quick Start: VDB() API

The easiest way to use adapters -
auto-resolves based on config or env vars.

```bash
bun add @wxn0brp/db-resolver @wxn0brp/db-core
```

```typescript
import { VDB } from "@wxn0brp/db-resolver";

// Dir adapter (default)
const db = VDB().dir("./data");

// SQLite with Bun
const db = VDB().sqlite.bun("db.sqlite");

// MongoDB
const db = VDB().mongodb("mongodb://localhost:27017", "mydb");

// Typed collections
const db = VDB<{ users: { id: number; name: string } }>().dir("./data");
await db.users.add({ id: 1, name: "Ala" });
```

**Resolution order:** `force` option -> `VALTHERA_<NAME>`
env var -> `def` fallback -> `./vdb-data/<name>`

In development, missing adapters are auto-installed.

Short names resolve to first-party `@wxn0brp/db-storage-*` packages. Third-party adapters are referenced by their full id (`@scope/db-storage-<name>:<variant>`); see [Publishing](../dev/publishing.md).

-> [Full Resolver Docs](https://github.com/wxn0brP/ValtheraDB-resolver#vdb-api)

## Manual Installation

To use an adapter manually, install the package and create an instance.

| Adapter | Storage | Install | Repo |
|---------|---------|---------|------|
| dir | Directory of JSON5/JSON/YAML files | `bun add @wxn0brp/db-storage-dir` | [GitHub](https://github.com/wxn0brP/ValtheraDB-storage-dir) |
| dir-index | Directory storage with BTree index files (`.idx`) for binary-search queries | `bun add @wxn0brp/db-storage-dir-index` | [GitHub](https://github.com/wxn0brP/ValtheraDB-storage-dir-index) |
| sqlite | SQLite (Bun/Node/better-sqlite3) | `bun add @wxn0brp/db-storage-sqlite` | [GitHub](https://github.com/wxn0brP/ValtheraDB-storage-sqlite) |
| postgresql | PostgreSQL via `pg` (`strict` or `lazy` mode) | `bun add @wxn0brp/db-storage-postgresql pg` | [GitHub](https://github.com/wxn0brP/ValtheraDB-storage-postgresql) |
| mariadb | MariaDB / MySQL via `mariadb`, `mysql2`, or Bun SQL | `bun add @wxn0brp/db-storage-mariadb mariadb` | [GitHub](https://github.com/wxn0brP/ValtheraDB-storage-mariadb) |
| mongodb | MongoDB | `bun add @wxn0brp/db-storage-mongodb` | [GitHub](https://github.com/wxn0brP/ValtheraDB-storage-mongodb) |
| bin | Single binary file (msgpack) | `bun add @wxn0brp/db-storage-bin` | [GitHub](https://github.com/wxn0brP/ValtheraDB-storage-bin) |
| dir-c | Native C via bun:ffi (Linux) | Manual installation (see repo) | [GitHub](https://github.com/wxn0brP/ValtheraDB-c-engine) |
| csv | CSV files | `bun add @wxn0brp/db-storage-csv` | [GitHub](https://github.com/wxn0brP/ValtheraDB-storage-csv) |
| web-storage | Browser localStorage/sessionStorage/IndexedDB | `bun add @wxn0brp/db-storage-web` | [GitHub](https://github.com/wxn0brP/ValtheraDB-storage-web) |
| length | Fixed-length binary records | `bun add github:wxn0brP/ValtheraDB-storage-length#dist` | [GitHub](https://github.com/wxn0brP/ValtheraDB-storage-length) |
| crypt | AES-256-GCM encrypted | `bun add github:wxn0brP/ValtheraDB-storage-crypt#dist` | [GitHub](https://github.com/wxn0brP/ValtheraDB-storage-crypt) |
| rocks | RocksDB key-value | `bun add github:wxn0brP/ValtheraDB-storage-rocks#dist` | [GitHub](https://github.com/wxn0brP/ValtheraDB-storage-rocks) |
| accdb | MS Access via ODBC | `bun add github:wxn0brP/ValtheraDB-storage-accdb#dist` | [GitHub](https://github.com/wxn0brP/ValtheraDB-storage-accdb) |
| xlsx | Excel via xlsx-js | `bun add github:wxn0brP/ValtheraDB-storage-xlsx#dist` | [GitHub](https://github.com/wxn0brP/ValtheraDB-storage-xlsx) |
| rn | React Native AsyncStorage | `bun add @wxn0brp/db-storage-rn` | [GitHub](https://github.com/wxn0brP/ValtheraDB-storage-rn) |
| git | Git-backed storage (dir) | `bun add @wxn0brp/db-storage-git` | [GitHub](https://github.com/wxn0brP/ValtheraDB-storage-git) |

## Creating a Custom Adapter

See the [Adapter Tutorial](../dev/adapter.md) for a step-by-step guide on building your own storage adapter - CRUD variants A/B/C and the specialized Variant D.

To skip the boilerplate, scaffold a ready-to-build package with the generator:

```bash
bun create @wxn0brp/db-adapter
```

It wires the naming, versioning, build, deploy and compliance-suite setup for the variant you pick. See [Adapter Scaffold](./create.md).
