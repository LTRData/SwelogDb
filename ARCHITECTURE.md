# Architecture

See [README.md](README.md). The SwelogDb class library contains the scaffolded partial entities and SwedbContext in SwelogDb/Entity. The model describes an existing SQL Server schema, including tables and keyless reporting views, and does not implement business workflows or provision the database. Configuration uses the named Swedb connection string; OnModelCreatingPartial is an extension hook. Compare mappings with the specific database version before use.
