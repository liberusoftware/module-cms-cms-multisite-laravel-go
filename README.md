# CMS Multisite — Laravel Go

> Tenant-scoped site network governance built on the existing CMS Site and SiteFactory boundaries. It owns site administrators, quotas, lifecycle transitions, network operations, and safe shared/isolated cross-site references.

[Product reference](https://github.com/liberusoftware/project-cms-laravel-filament) · [Boilerplate reference](https://github.com/liberusoftware/project-boilerplate-laravel-filament) · [Liberu Software](https://liberusoftware.com)

## Overview

This repository is the planned Go module for the **[Liberu CMS](https://www.liberu.co.uk)** product. It is intended to provide a reusable Go capability package in the product workspace, with a clear public boundary that can be composed by the product host and reused without depending on host-specific implementation details.

## Planned capability scope

- Tenant-scoped site network governance built on the existing CMS Site and SiteFactory boundaries. It owns site administrators, quotas, lifecycle transitions, network operations, and safe shared/isolated cross-site references.

## Integration direction

- Keep domain rules, validation, and capability-specific persistence within this module.
- Expose explicit actions, queries, policies, and integration contracts for the host application.
- Keep tenant and actor context explicit across requests, jobs, and persistence operations.
- Add migrations, API routes, and web delivery only where this capability requires them.
- Keep optional API behavior aligned with Liberu's shared API contract and avoid coupling the module to a particular presentation layer.

## Repository status

This is a public module skeleton. It currently documents the intended capability boundary; implementation code, migrations, tests, and CI have not yet been added. The listed scope describes planned behavior, not shipped functionality.

## Related projects

- [Product application reference](https://github.com/liberusoftware/project-cms-laravel-filament)
- [Liberu Boilerplate README](https://github.com/liberusoftware/project-boilerplate-laravel-filament/blob/main/README.md)
- [Liberu documentation](https://github.com/liberusoftware/documentation)
