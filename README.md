# Harlington Formations — Official B2A & Enterprise MCP Connector (`v1.0.0`)

Accredited executive education connector for Harlington Formations (edu.harlington.eu): 233 specialized courses and 14 packs across 6 regulated sectors, statutory continuing-education (CLE) quota validation, SHA-256 credential verification, and enterprise enrollment conventions.

## Sovereign Endpoints & Discovery
| Surface | URL |
| :--- | :--- |
| **MCP Streamable HTTP** | `https://edu.harlington.eu/api/mcp` |
| **MCP Discovery & SLA Beacon** | `https://edu.harlington.eu/.well-known/mcp.json` |
| **Perplexity Connector Manifest** | `https://edu.harlington.eu/.well-known/mcp-connector.json` |
| **A2A Agent Card** | `https://edu.harlington.eu/.well-known/agent-card.json` |
| **OAuth 2.1 Protected Resource (RFC 9728)** | `https://edu.harlington.eu/.well-known/oauth-protected-resource` |
| **OAuth 2.1 Authorization Server (RFC 8414)** | `https://edu.harlington.eu/.well-known/oauth-authorization-server` |
| **OpenAPI 3.1.0 Spec** | `https://edu.harlington.eu/openapi.json` |
| **Agent Index (`llms.txt`)** | `https://edu.harlington.eu/llms.txt` |

## Primary `Output-First` Tools
- `validate_continuing_education_hours`: Zero-cost (0 EUR) audit of completed vs mandatory annual CLE hours (Bar, CIF/IOBSP, DPO, AML/CFT).
- `recommend_accredited_curriculum_pathway`: Matches skill/regulatory gaps to optimal courses across 233 accredited modules and 14 executive packs.
- `certify_executive_credential_seal`: Verifies SHA-256 and RFC 3161 authenticity of issued completion certificates and CLE attestations.
- `benchmark_cohort_competency_readiness`: Benchmarks team or firm-wide regulatory competency coverage across 6 practice sectors.
- `orchestrate_enterprise_enrollment_saga`: Orchestrates multi-seat training conventions, OPCO/FIFPL dossier metadata, and Factur-X billing.
- `stage_pedagogical_convention_escalation`: Zero-cost (0 EUR) B2A2H escalation to Pedagogical Direction for bespoke intra-firm curricula.
- `subscribe_syllabus_regulatory_drift`: Subscribes to signed JWS webhooks when legislative reforms trigger updated mandatory training modules.
- `search`: Canonical search across 233 executive courses, 14 packs, and technical syllabi.
- `fetch`: Canonical deterministic retrieval of a course syllabus, pricing tier, or Clean-Feed study note.

## Guarantees
- **Zero Data Retention (`ZDR`)**: `X-Data-Retention: zero`, `X-Training-On-Payloads: false`, EU sovereign processing (`EU-FR-LU`).
- **AST Prompt-Injection Defense**: 6-layer deterministic sanitizer (`X-Prompt-Injection-Sanitized: ast-v2`).
- **Cryptographic Opposability**: `SHA-256` payload digest + dual qualified `RFC 3161` timestamps + `0,00 EUR` counterparty verification at `https://edu.harlington.eu/verify/<proof_id>`.
