# Ghi migrations

Apply and roll back SQL migrations on SQLite, MySQL and PostgreSQL. Track checksums and build reversible schema changes. Requires Ghi 1.0.0.

```sh
mojave add arm092/migrations https://github.com/arm092/ghi-migrations.git v0.5.1
```

Create a directory containing ordered SQL files, for example
`001_initial.sql` and its rollback `001_initial.down.sql`. Keep applied
files unchanged. Back up the database before destructive changes.

```ghi
import arm092.migrations.Migrator
import sql "go:database/sql"
import _ "go:modernc.org/sqlite"

db := sql.Open("sqlite", "app.db")
defer db.Close()
db.SetMaxOpenConns(1)
migrator := new Migrator(db, "migrations")
applied := migrator.up()
println(applied, migrator.version())
```

Use `down(1)` to roll back one migration. Pass `"mysql"` or `"postgres"`
as the third constructor argument with the corresponding open database.
MySQL DDL can commit implicitly. Keep each MySQL migration to one change.

Run `mojave install`, `ghi lint .` and `ghi test -v .`. Set GHI_TEST_MYSQL_DSN
and GHI_TEST_POSTGRES_DSN only for disposable databases. Tests drop tables.

Requires Mojave 1.0.0 and a compiler embedding Mojave 1.0.0 for named libraries.
