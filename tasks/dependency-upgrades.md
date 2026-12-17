# Dependency upgrades held back

Raised by the 0.8.0 release audit (2026-12-18), which moved every dependency it could to
its newest release and tested the rest against the full suite with all extras installed.

## DEP-UP-01 — sqlglot 29 and later change how RLS DDL is read

- **Status:** open · **Severity:** low
- **Observed:** with `sqlglot==29.0.1`,
  `tests/test_sql.py` `test_rls_policy_and_trigger_ddl_declare_tables_and_leave_the_analysis_complete`
  fails: `db/rls.sql:4` gains a `('public.customers', 'declares')` store edge. With
  `sqlglot==30.41.0` two more fail:
  `test_policy_expressions_routine_bodies_and_dcl_are_read_not_unsupported` and
  `tests/test_docs_generate.py` `test_the_schema_is_what_the_migrations_leave`.
  `tree-sitter==0.27.0` passed everything and its cap was raised to `<0.28`.
- **Required:** read the statement shapes sqlglot 29/30 now return for `ALTER TABLE … ENABLE
  ROW LEVEL SECURITY`, policies and routine bodies, adjust `impact/postgres.py` so the edges
  match 28.x, then raise the `stack` extra's `sqlglot` cap in `pyproject.toml`.
- **Why:** the cap keeps installs on 28.10.x, which will stop receiving dialect fixes. The
  extra edge is a false "declares" claim, so raising the cap without the fix trades
  freshness for precision.
- **Verify:** the full suite passes with the newest sqlglot and the extras installed.
