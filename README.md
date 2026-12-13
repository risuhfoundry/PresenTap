# PresenTap

**Tap. Record. Done.**

PresenTap is an RFID attendance platform MVP for schools and colleges, designed to connect affordable ESP8266 and RC522 hardware to a centralized attendance dashboard.

## Scope

The intended workflow is RFID card scan → device API → student identification → attendance record → dashboard. The repository contains a Next.js application, Supabase integration, database migrations, and tests. Physical end-to-end device validation is not established by this README.

## Stack

- Next.js 14, React 18, TypeScript
- Supabase and PostgreSQL
- Tailwind CSS
- Vitest
- Target hardware: ESP8266 and RC522 RFID reader

## Local development

Install Node.js compatible with Next.js 14 and configure a Supabase project.

```sh
npm ci
```

Copy `.env.example` to `.env.local` and configure the required values. Review the database documentation and migrations in `supabase/` before connecting a database.

```sh
npm run dev
npm run typecheck
npm test
npm run build
```

## Documentation

- [Product requirements](Docs/PRD.md)
- [Architecture](Docs/Architecture.md)
- [Backend schema](Docs/Backend%20Schema.md)
- [Development phases](Docs/Phases.md)
- [Design](Docs/Design.md)

## Status

MVP development. Refer to the project documentation for intended functionality and validation requirements; this project is not represented as a production deployment.

See [LICENSE](LICENSE) for licensing terms.
