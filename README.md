# Golden IT Academy (GITA) Platform

Online-first technology education platform for Golden IT Academy, Ilorin, Kwara State, Nigeria.

Tagline: Learn. Innovate. Excel.

## Status

Currently in **GITA-PHASE-00: Project Discovery and Technical Foundation**, awaiting approval.
See [docs/PROJECT-STATUS.md](docs/PROJECT-STATUS.md) for the full picture.

## Documentation

| Document | Purpose |
|---|---|
| [PROJECT-STATUS.md](docs/PROJECT-STATUS.md) | Where the project is right now |
| [PROJECT-ROADMAP.md](docs/PROJECT-ROADMAP.md) | All 17 phases and their outcomes |
| [PROJECT-ARCHITECTURE.md](docs/PROJECT-ARCHITECTURE.md) | How the pieces fit together |
| [DECISION-LOG.md](docs/DECISION-LOG.md) | Technical decisions and their reasons |
| [LEARNING-NOTES.md](docs/LEARNING-NOTES.md) | Concepts explained as we go |
| [ENVIRONMENT-CHECKLIST.md](docs/ENVIRONMENT-CHECKLIST.md) | Accounts and tools needed |
| [CHANGELOG.md](docs/CHANGELOG.md) | History of changes |
| [KNOWN-ISSUES.md](docs/KNOWN-ISSUES.md) | Open problems and limitations |
| [phases/](docs/phases/) | One completion report per phase |

## Working rules

- Development happens one phase at a time. No phase starts without explicit approval.
- Production runs from the `main` branch only. Untested work stays on feature branches.
- Phase completions are tagged, for example `gita-phase-00-complete`. Approved tags are never overwritten.
- Secrets (API keys, passwords, service-account keys) are never committed. See `.env.example` once it exists.
