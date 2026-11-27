---
name: harlington-accredited-education
description: Accredited executive education connector for Harlington Formations (edu.harlington.eu): 233 specialized courses and 14 packs across 6 regulated sectors, statutory continuing-education (CLE) quota validation, SHA-256 credential verification, and enterprise enrollment conventions.
---

# Harlington Formations — Official B2A MCP Connector (`v1.0.0`)

Use this skill whenever the task requires deterministic, cryptographically sealed (`SHA-256` + dual `RFC 3161`) outputs from **Harlington Formations** (`https://edu.harlington.eu/api/mcp`).

## Discovery & Protocol Support
- **Streamable HTTP Endpoint**: `https://edu.harlington.eu/api/mcp` (MCP `2024-11-05`, `2025-03-26`, `2025-06-18`, `2026-07-28`)
- **B2A Manifest & Live SLA Beacon**: `https://edu.harlington.eu/.well-known/mcp.json`
- **Perplexity Connector Manifest**: `https://edu.harlington.eu/.well-known/mcp-connector.json`
- **A2A Agent Card**: `https://edu.harlington.eu/.well-known/agent-card.json`
- **OpenAPI 3.1.0 Specification**: `https://edu.harlington.eu/openapi.json`
- **Probatory Proof Verifier (`0,00 EUR`)**: `https://edu.harlington.eu/verify/<proof_id>`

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

*(Legacy v1 tool names remain 100% supported on `tools/call` via transparent alias resolution.)*

## Authentication & Settlement Rails
1. **OAuth 2.1 + PKCE (`S256`) + DCR (RFC 7591 / RFC 9728 / RFC 8414)**: Mandatory for tenant-isolated RLS data.
2. **Public Catalogs & Stateless Simulators**: Support `HTTP 402` (`x402` EURC/USDC, Stripe MPP, and `AP2` JWS mandates) with `0,00 EUR` dry-run preflight where applicable.
