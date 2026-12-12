# Design decisions

- 2026-12-12: Project lives on F: drive (more free space). Data kept in data/ and git-ignored.
- 2026-12-12: Using DuckDB + Parquet instead of pandas for the GPS data (31 daily SQLite files).