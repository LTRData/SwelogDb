# Build and validation

The historical project targets net6.0 and net7.0 with EF Core 7 SQL Server dependencies. See [README.md](README.md) for the existing build and configuration instructions.

Compile validation is not schema validation. Do not connect to production databases or execute migrations, updates or deletes for testing. Use authorized disposable databases and synthetic data; record the exact schema/version and results. The project is not actively maintained.
