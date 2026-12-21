# Changelog

All notable changes to `Pure.RelationalSchema.Storage.PostgreSQL.Existence` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0-preview.1.0.0] - 2026-12-21

### Changed

- **Breaking:** `PostgreSqlStoredSchemaExistence.Equals` now throws `NotSupportedException`, as `GetHashCode` and `ToString` already did and as in `Pure.Primitives` 4.0.0. It used to return `true` for the same instance and `false` for `null` or another type, and threw for two different instances only by accident. Compare the `BoolValue`s instead.
- **Breaking:** updated `Pure.RelationalSchema.HashCodes` to 4.0.0, which changes `SchemaHash` values, so the looked-up PostgreSQL schema name changes: storage created with older versions is no longer found. Recompute persisted hashes and migrate existing storage to the new names (see `Pure.RelationalSchema.Storage.PostgreSQL.Migration`). Use a `Pure.RelationalSchema.Storage.PostgreSQL.Creation` built on the same `Pure.RelationalSchema.HashCodes` version.
- Updated `Pure.Primitives.String.Operations` to 2.0.0, which brings in `Pure.Primitives` 4.1.0.

## [0.1.0-preview.0.2.0] - 2026-11-11

### Added

- .NET 11 support: the library now also targets `net11.0`, and the tests and CI run on .NET 11.

### Changed

- Updated `Pure.Primitives.String.Operations` to 1.8.0 and `Pure.RelationalSchema.HashCodes` to 3.4.0.

## [0.1.0-preview.0.1.0] - 2026-10-26

### Added

- Schema existence check: `PostgreSqlStoredSchemaExistence` is an `IBool` that tells whether the PostgreSQL storage of an `ISchema`, as created by `PostgreSqlCreatedSchema`, exists. Every read of `BoolValue` queries `pg_catalog.pg_namespace` again with the hash-based schema name as a parameter, in whatever transaction the connection has, so storage created or dropped between reads is seen. Other schemas' storage does not count.
