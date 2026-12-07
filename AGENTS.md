# SwelogDb agent instructions

Read [README.md](README.md). This is an inactive, schema-specific EF Core model, not an implementation of the Swelog business system. An interested developer is welcome to take over maintenance.

Preserve database mappings, column types, keys, keyless views and relationships. Do not infer the schema of another Swelog version, generate migrations or modify a real database without explicit authorization. Use partial classes for extensions where appropriate. Never put connection strings, credentials, actual customer data or business records in tests or reports. Do not infer a license grant from public availability; no repository-wide license has been established.
