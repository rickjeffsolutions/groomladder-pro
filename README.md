# GroomLadder Pro
> Tournament management for competitive dog grooming shows — brackets, scheduling, and breed standard scoring in one place

GroomLadder Pro is an early-stage prototype built to replace the spreadsheet chaos common in competitive dog grooming show management. It's aimed at show organizers, head judges, and show secretaries who need to coordinate multi-table events without drowning in tabs.

## Features
- Tournament bracket management for competitive grooming divisions
- Heat scheduling across multiple grooming tables with conflict awareness
- Breed standard rubric scoring to give judges a shared reference during evaluation
- NAPCG and IGA certification tracking per competitor entry
- Auto-generated show packets with consistent formatting

## Integrations
None yet.

## Architecture
This is a prototype at the concept and scaffolding stage — the codebase is structured as a single application without external services or persistent infrastructure wired up. Data lives in application state rather than a database, and the show-packet export is a document generation step rather than an integration with a third-party service. The goal is to validate the core scheduling and scoring workflows before layering in persistence.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT