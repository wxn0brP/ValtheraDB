# Adapter Scaffold

`@wxn0brp/create-db-adapter` generates a ready-to-build adapter package with the naming, versioning, build, deploy and e2e setup already in place.

## Usage

```bash
bun create @wxn0brp/db-adapter
```

Without flags it opens a small TUI. Passing `-` and `-n` skips the wizard:

```bash
bunx @wxn0brp/create-db-adapter -v a -n csv
```

## Variants

| Variant | Base | You implement |
| ------- | ---- | ------------- |
| `a` | `CustomAdapterBase` + `CustomFileCpu` | `read`/`write` and collection management |
| `b` | `AdapterBase` + custom `FileCpu` | the `FileCpu` interface |
| `c` | `AdapterBase` (full) | every CRUD method, query translation |
| `d` | `AdapterBase` (partial) | only the operations your data model supports |

Variants `a`, `b` and `c` produce a CRUD package (`db-storage-*`, keyword `vdb-adapter`), variant `d` a specialized one (`db-spec-*`, keyword `vdb-spec`). The [Adapter Tutorial](../dev/adapter.md) covers the contract behind each variant.

-> [GitHub](https://github.com/wxn0brP/ValtheraDB-create-adapter)
