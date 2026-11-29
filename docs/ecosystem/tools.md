# Other Tools

| Tool | What it does | Repo |
|------|-------------|------|
| `@wxn0brp/db` | Meta-package - bundles core + dir adapter + client for zero-config use | [GitHub](https://github.com/wxn0brP/ValtheraDB) |
| `@wxn0brp/db-core` | Core engine - provides ValtheraClass, Collection, Relation, operators, types | [GitHub](https://github.com/wxn0brP/ValtheraDB-core) |
| `@wxn0brp/db-resolver` | Auto-selects storage adapter via config, env var (`VALTHERA_<NAME>`), or `force` option | [GitHub](https://github.com/wxn0brP/ValtheraDB-resolver) |
| `@wxn0brp/db-client` | Remote client (`ValtheraRemote`) - proxies operations via HTTP to a ValtheraDB server | [GitHub](https://github.com/wxn0brP/ValtheraDB-client) |
| `@wxn0brp/db-conduit` | Embeds ValtheraDB as a Bun binary over a framed stdio protocol, with bridges for Python, Go, Rust, and others | [GitHub](https://github.com/wxn0brP/ValtheraDB-conduit) |
| `@wxn0brp/db-fivem` | Lua-first FiveM bindings with embedded dir or remote HTTP transport | [GitHub](https://github.com/wxn0brP/ValtheraDB-fivem) |
| `@wxn0brp/db-electron-utils` | Electron helpers for database paths, IPC, and SQLite setup | [GitHub](https://github.com/wxn0brP/ValtheraDB-electron-utils) |
| `@wxn0brp/db-e2e` | Compliance test suite for any `AdapterBase` adapter - `bunx @wxn0brp/db-e2e` | [GitHub](https://github.com/wxn0brP/ValtheraDB-e2e) |
| `@wxn0brp/db-benchmark` | Cross-adapter CRUD benchmarks with web visualization - `bunx @wxn0brp/db-benchmark` | [GitHub](https://github.com/wxn0brP/ValtheraDB-benchmark) |
| `@wxn0brp/db-string-query` | Parses queries in SQL-like (`SELECT *`) syntax | [GitHub](https://github.com/wxn0brP/ValtheraDB-string-query) |
| `@wxn0brp/create-db-adapter` | Scaffold generator for storage and specialized adapter packages | [GitHub](https://github.com/wxn0brP/ValtheraDB-create-adapter) |
