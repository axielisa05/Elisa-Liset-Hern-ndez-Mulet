# Betweeneli

**Existing Lovable project:** Betweeneli  
**Project owner:** Elisa Liset Hernández Mulet

Betweeneli is a bilingual (Spanish/English) mobile community for adult women, including trans women. It is not a dating app.

## Product principles

- Inclusion, dignity, consent, privacy, accessibility, and transparent AI.
- Safety tools and fair, accountable moderation.
- No beauty or popularity rankings.
- Least-privilege access and server-enforced authorization.
- Never expose Supabase service-role keys or other secrets in the client.

## Technology direction

- Mobile application: Expo, React Native, and TypeScript.
- Backend: the existing Supabase project connected to the Lovable project.
- Source control: this GitHub repository.

## Current verified starting point

This repository is being prepared as the source-control home for the existing Betweeneli project. The repository was empty when this documentation was added. The connected Supabase project was verified as active, with no application tables, migrations, or Edge Functions yet.

The actual Lovable application source has not yet been synchronized into this repository. Do not create a parallel replacement app or claim that features are implemented until the existing source is available and tested.

## Development approach

Build in small, reviewable phases. Start by bringing the existing Lovable source into this repository, then inspect its actual framework, routes, dependencies, and Supabase connection before changing architecture or database schema.

See [docs/architecture.md](docs/architecture.md) for architecture and security guardrails.
