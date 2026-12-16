# SINDHONE

**One Province · One Government · One Digital Ecosystem**

Province-wide proposed digital government and citizen-services platform for Sindh, Pakistan.

> **Status notice:** This repository contains a development prototype and proposed architecture. It is not an approved Government of Sindh system, notification, legal instrument, or live public service. Demonstration figures are synthetic. No government integrations are represented as live.

## Existing project baseline

The source project supplied for this work is a React 18 + TypeScript + Vite application with Supabase integration, citizen-facing modules, SQL migrations, visual assets, and architecture documents. Preserve the existing citizen portal while extending it with permission-controlled employee and departmental workspaces.

## Development priorities

1. Preserve and stabilize the citizen portal and authentication.
2. Establish institutional hierarchy, employee identity, roles, permissions and delegations.
3. Build E-Office: diary, correspondence, e-files, notes, routing, approvals, dispatch and audit history.
4. Build HR / establishment, Finance, Procurement, Operations, Projects, Assets and Reporting.
5. Add Federal-to-Sindh fiscal receipt tracking and provincial budget execution.
6. Connect local-government and citizen-service workflows after legal and technical approval.

## Technology baseline

- React + TypeScript + Vite (existing frontend)
- Supabase / PostgreSQL (existing integration; proposed schema additions require review)
- GIS-ready location data and object storage for controlled documents
- Role-, organization- and jurisdiction-scoped authorization
- PKR as the platform currency

## Local setup

1. Install Node.js 20 or later.
2. Run `npm ci`.
3. Copy `.env.example` to `.env.local`.
4. Add the Supabase project URL and anon/publishable key for an approved development project.
5. Run `npm run dev`; use `npm run typecheck`, `npm run lint` and `npm run build` before submitting changes.

Never commit `.env`, `.env.local`, service-role keys, passwords, private certificates or real citizen records.

## Important implementation controls

- Use synthetic data in development and testing.
- No NADRA, treasury, banking, SPPRA, payroll or other government integration is live unless explicitly authorized, implemented, tested and verified.
- Separate actual transfers to Sindh Government from direct Federal expenditure within Sindh.
- Validate laws, rules, notifications, budget classifications, delegations and procurement requirements with competent authorities.
- Apply database migrations only to an approved non-production environment first; test row-level security using separate roles.
- Protect sensitive Home, law-enforcement, anti-corruption, tax, land and privileged legal information through additional segregation.

See `docs/IMPLEMENTATION_STATUS.md` and `docs/DEPARTMENTAL_WORKSPACE_SPEC.md`.
