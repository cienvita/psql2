# psql2

[![stability: experimental](https://img.shields.io/badge/stability-experimental-orange)](https://github.com/cienvita/.github/blob/main/STABILITY.md)
[![license](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

> **Experimental.** This project is an experiment. Do not rely on it in
> production or for any other work that matters: it may have serious bugs
> and can change in incompatible ways at any time. See the
> [stability stages](https://github.com/cienvita/.github/blob/main/STABILITY.md).

An attempt to make a psql client with tab completions.

Early work in progress. A REPL shell: a `#` prompt with tab completion
against a stub keyword list, command history persisted to
`~/.psql2_history`, and `\q` to quit. It can connect to PostgreSQL and run
queries, printing results as an aligned table.

## Install

Not on crates.io. Install the binary from this repo (needs a Rust toolchain):

    cargo install --git https://github.com/cienvita/psql2

Pin to a tag, branch, or commit:

    cargo install --git https://github.com/cienvita/psql2 --tag v0.1.0
    cargo install --git https://github.com/cienvita/psql2 --branch main
    cargo install --git https://github.com/cienvita/psql2 --rev <sha>

This builds and places `psql2` in `~/.cargo/bin`.

## Usage

Pass a libpq connection string as the first argument, or set the `PG*`
environment variables (`PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`,
`PGPASSWORD`):

    cargo run -- "host=localhost user=postgres dbname=postgres"
    PGHOST=localhost PGUSER=postgres PGDATABASE=db cargo run

With no connection string it starts offline (completion and history only).
Type a few letters and press Tab to complete. `\q` or Ctrl-D exits,
Ctrl-C clears the current line.

## Non-interactive use

For scripts and tools, run a single command and exit:

    psql2 -c "select id, email from users" "host=localhost dbname=db"
    psql2 -c "select id, email from users" --json    # uses PG* env vars

With `--json`, row data is written to stdout as a JSON array of objects;
diagnostics and errors go to stderr, and the exit code is non-zero on a
database error.

Add `--columns` to get each result column's name and Postgres type:

    psql2 -c "select count(*) as n from orders" --columns

This changes the output to a `{"columns": [...], "rows": [...]}` object.
Types are resolved for any query, including computed columns and aggregates.
Nullability is not included: Postgres does not report it for arbitrary
result columns (use `--schema` for per-table nullability).

Schema discovery (always JSON on stdout):

    psql2 --schema                 # list tables with column counts
    psql2 --schema users orders    # columns, types, primary key, foreign keys

When using `--schema` with table names, supply the connection via the `PG*`
environment variables (a positional connection string would be consumed as a
table name). Foreign-key output assumes single-column keys.

Connections are made without TLS for now, so servers that require SSL are
not yet supported.

## License

Dual-licensed under either of MIT or Apache-2.0, at your option.
