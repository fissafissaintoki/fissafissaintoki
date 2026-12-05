# Peter Fischer

**AI operations for logistics and process work.**

I build governed AI workflows that turn messy operational input into reviewable work products—with clear assumptions, verification steps, and human accountability.

My perspective comes from temperature-controlled logistics: warehouse processes, picking, staffing constraints, and cold-chain risk. I explore how AI can support real operational work without hiding uncertainty or shifting responsibility away from people.

## Start here

| Project | What it does | Status |
|---|---|---|
| [Prompterator](https://github.com/fissafissaintoki/operator-fischer-proof-of-work-demo) | Turns raw input into structured drafts and dossiers; independent model drafts are compared and contradictions are surfaced. | MVP / proof of work |
| [KYRON](https://github.com/fissafissaintoki/Kyron-runtime-public) | Release evidence and assurance patterns for MCP servers and AI agents. | Public assurance repository |
| [IntoKI OS](https://github.com/fissafissaintoki/gosseos-framework) | A framework for classifying work, selecting a working mode, and reviewing the resulting artifact. | Working framework |
| [KnowledgeOS](https://github.com/fissafissaintoki/knowledgeOS-app) | A versioned registry for artifacts, canonical terms, and governance records. | Registry / prototype |

**How the pieces connect:**

```text
operational input → problem class → working mode → artifact → verification → reusable knowledge
```

## What I work on

- Cold-chain and temperature-controlled warehouse operations
- Picking processes, operational risk, and process audits
- AI governance: assumptions, verification gates, and human approval
- Durable, versioned outputs rather than answers that disappear in a chat

## Evidence in the repositories

- **Prompterator:** provider failures are reported rather than presented as completed synthesis; tests and a command-safety gate are included in the repository.
- **KYRON:** release payload verification, tests, a documented trust model, and a read-only MCP endpoint for planning and metadata checks.
- **KnowledgeOS:** artifact and source registries, canonical-term records, drift reports, and governance policies.
- **IntoKI OS:** working-mode specifications, a governance gate, an artifact standard, and a logistics case study.

See each repository for the implementation, current scope, and verification details.

## Principles

1. **People own decisions.** AI can prepare and check; accountability stays with the human.
2. **Claims need evidence.** A polished demo is not, by itself, proof.
3. **Uncertainty stays visible.** Missing data, failed calls, and unverified assumptions should be explicit.
4. **Work should be reusable.** Outputs should be reviewable artifacts, not just chat history.

## Notes

These are working prototypes and proof-of-work projects, not certified products. Prompterator is an MVP; its data-protection terms have not been legally reviewed, so please do not submit personal or confidential data. KYRON's public repository contains release and verification evidence; the private implementation is not published.

I work in German and English. Questions and constructive feedback are welcome through the repositories.
