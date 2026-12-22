# NOVA — Self-Hosted AI Infrastructure & Agent Platform

**Technical case study · Linux infrastructure · Agent orchestration · Data engineering · Secure automation**

NOVA is a self-hosted, modular AI platform developed to combine local language models, structured data, retrieval-augmented generation (RAG), automation and domain-specific tools in a single controlled environment. The initial application is mining engineering: making public Brazilian mineral-rights data searchable and useful through conversational interfaces.

> **Project status:** working development environment; mining module in controlled beta. This repository documents the architecture, implementation decisions and reported validation results. It is not a production deployment package or a claim that every planned feature is already available.

**Author and project operator:** Ailton Pantoja de Souza — Mining and Environmental Engineer, systems analyst and self-hosted AI developer. Developed iteratively with AI-assisted coding and hands-on Linux integration, deployment and testing.

## Table of contents

- [Problem and approach](#problem-and-approach)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Implemented capabilities](#implemented-capabilities)
- [Security and privacy](#security-and-privacy)
- [Reliability and operations](#reliability-and-operations)
- [Validation and lessons learned](#validation-and-lessons-learned)
- [Roadmap](#roadmap)
- [Repository scope](#repository-scope)

## Problem and approach

Mining consultants often work across disconnected regulatory datasets, documents, geospatial records and operational reports. A general chatbot cannot reliably answer precise questions about a specific process or guarantee that private client material remains isolated.

NOVA addresses this by separating language understanding from authoritative data access. The system uses deterministic, permission-aware queries for structured records and geospatial operations, while an LLM supports interpretation, context and communication. The architecture is intended to support additional specialist modules without rewriting the core.

Design goals:

- Run the core AI services on infrastructure controlled by the operator.
- Integrate multiple interfaces without duplicating business logic.
- Route sensitive, structured tasks to constrained tools rather than relying on model-generated facts.
- Enforce authorization before retrieving private data or invoking restricted capabilities.
- Build incremental releases with repeatable checks, backups and rollback procedures.

## Architecture

```mermaid
flowchart TD
    U[User / operator] --> T[Telegram interface]
    U --> W[Open WebUI]
    T --> G[Authenticated gateway]
    G --> A[Core orchestration]
    A --> P[Session, module permissions and quota checks]
    P --> R{Task routing}
    R --> M[Mining: authorized structured queries]
    R --> D[Document retrieval / RAG]
    R --> E[Economics and permitted public search]
    R --> L[Local model runtime]
    M --> SQL[(PostgreSQL snapshots)]
    M --> GEO[(PostGIS)]
    D --> VEC[(PostgreSQL / pgvector)]
    E --> SQL
    E --> SEARCH[Public search]
    M --> F[Response formatting and validation]
    D --> L
    E --> L
    L --> F
    F --> T
    W --> L
```

*Conceptual view of the recorded environment, not a literal workflow export. Open WebUI is a local model interface; the authenticated gateway and specialist workflow path are primarily exercised through Telegram.*

### Request lifecycle

1. A gateway receives a request and normalizes its input and channel.
2. The core checks identity, session validity, module permissions and usage limits.
3. A router chooses an authorized structured-data, geospatial, document, economic or general AI path.
4. Data is retrieved from the appropriate scope; the local model supports interpretation when needed.
5. Language and response validation guard the delivery path. An invalid or unauthorized request must fail closed.

The system differentiates deterministic database responses from LLM-assisted responses. For example, public mining records are retrieved from synchronized source data, not invented by the model.

## Technology stack

| Layer | Technology / responsibility |
| --- | --- |
| Host and operations | Ubuntu Linux, systemd, Docker, SSH/SFTP |
| Private remote access | Tailscale |
| AI inference | Ollama; locally hosted language models |
| Orchestration | n8n, JavaScript workflow logic, Python integration scripts |
| Data and state | PostgreSQL, isolated schemas and constrained database functions |
| Document search | pgvector, embedding-based retrieval and selected-document scope |
| Geospatial queries | PostGIS, spatial intersection and validation |
| Public search | Self-hosted SearXNG, permission-gated use |
| Interfaces | Telegram bot and Open WebUI |
| Hardware lab | Intel Core i9, approximately 64 GB RAM, NVIDIA RTX 3060 12 GB, SSD storage |

## Implemented capabilities

| Capability | Recorded status |
| --- | --- |
| Core orchestration and Telegram delivery | Operational in the development environment |
| Local inference and model interface | Operational |
| Session, authorization and quota checks | Implemented; targeted self-tests passed |
| Private RAG and selected-document retrieval | Implemented and tested on authorized scenarios |
| Mining process lookup | Implemented using synchronized public data from Brazil's National Mining Agency (ANM) |
| Mining coordinates and territory | Point lookup; KML/KMZ area validation and spatial intersections |
| OCR-assisted process lookup | Implemented with confirmation for image-derived identifiers |
| Multiple process lookup | Implemented as bounded queries |
| Digital protocol dataset | Import and conversational lookup recorded; requires ongoing freshness validation |
| Private mining portfolio | Logical folders and process organization implemented; document attachment integration remains under development |
| Economic indicators | Historical official series ingestion and query workflow; not a live market feed |
| Portuguese, English and Spanish | Text-language detection and response validation implemented; broader regression testing remains necessary |

### Data engineering: mining and geospatial workflows

NOVA integrates publicly available datasets from ANM, including cadastral information and SIGMINE spatial records. Importers normalize source formats and maintain queryable snapshots. Authorized users can search a specific mining process, compare process information or investigate overlapping areas using coordinates or provided KML/KMZ geometry.

The evaluation of each dataset includes provenance and freshness. A synchronized public record is not equivalent to a verified legal opinion, live regulatory status or access to private case documents.

### Document intelligence

The RAG design retrieves relevant text from PostgreSQL/pgvector before model-assisted synthesis. A selected document restricts retrieval to that document. A missing document must not silently expand the search to other documents or private namespaces. Retrieval and conversation memory are not the same as model retraining.

## Security and privacy

Security is part of the core architecture, rather than a prompt-only convention.

- Authenticated sessions and per-module permissions before tool access.
- Scope isolation between the owner and authorized beta users.
- Database access mediated through restricted functions and least-privilege roles.
- Request counting and quota enforcement, including invalid-token scenarios.
- Private resources are not used as input to public web search without a permitted scope.
- Structured data and model responses pass through validation before delivery.
- Credentials, session tokens, live configuration, network addresses and client documents are excluded from this public repository.

These are implemented design controls and reported checks, not an independent penetration-test certification. Additional adversarial evaluation and operational review remain roadmap items.

## Reliability and operations

NOVA is operated as a Linux-based lab with containerized services and scheduled dataset synchronization. Maintenance work includes:

- Inspecting service health, storage, GPU and memory usage.
- Updating workflow versions incrementally and checking the active published version.
- Diagnosing failures through sanitized service logs and targeted database checks.
- Backing up database dumps, workflow exports, container volumes and model files before changes.
- Using versioned release packages, preflight checks and rollback instructions rather than replacing the complete deployment.

A full disaster-recovery exercise and sustained multi-user load testing are still required. A running container is not, by itself, proof of functional availability.

## Validation and lessons learned

Recorded development checks (through December 19, 2026):

| Test scenario | Reported outcome |
| --- | --- |
| Invalid authentication token | Rejected |
| Beta access to owner-private data | Denied in tested scenarios |
| Usage-limit boundary | Expected allow/deny behavior in beta self-test |
| Selected-document retrieval | Relevant passages obtained; missing document did not broaden scope |
| Workflow authorization and gateway control | Relevant checks passed after release changes |
| Public process lookup and bounded multi-query | Functional checks reported by operator |
| Language-validator correction | Updated rules published and a previously blocked greeting worked; full multilingual regressions still outstanding |
| Backup artifacts | Database, workflow, volume and model backups recorded; full restore not yet demonstrated |

### Examples of real engineering problems addressed

- **Database permissions:** a scheduled economics importer could reach its source but could not write observations. The cause was identified as a database permission issue; a dedicated synchronization role and corrected configuration resolved a manual run. Future scheduled runs still need verification.
- **Response validation:** short Portuguese responses could be misclassified and blocked. Language detection and selection logic were refined without removing authorization or integrity checks.
- **External data ingestion:** encoding and header variations in a public digital-protocol dataset required parser changes and snapshot validation.
- **Deployment consistency:** published n8n workflow versions are distinct from drafts. Release checks verify the active workflow rather than relying on its name or editor state.

These lessons illustrate debugging across application logic, data contracts, infrastructure and permissions. The evidence is based on project logs and operator-reported tests, not a current independent audit of the live server.

## Roadmap

### Next: mining module

- Private document attachments and retrieval scoped to a selected process.
- Incremental change detection in authorized public process snapshots.
- Idempotent event generation and notification tracking.
- Telegram alerts first; email and WhatsApp delivery after integration and consent controls are validated.
- Broader regression, backup-restore and concurrency testing before production scaling.

### Longer-term platform evolution

- A reusable framework for specialist agents and authorized tools.
- Structured context and user-specific memory controls.
- Verified real-time data integrations with explicit freshness and provenance.
- Additional domains, including environment, engineering, automation and software development.

## Repository scope

This is a public technical portfolio case study. It describes the system's architecture, operational practices, capabilities and engineering trade-offs. It does **not** distribute the private production environment, confidential workflows, customer records, credentials or live deployment configuration. An independently reproducible demo and sanitized source examples are future deliverables, not currently included.

For professional inquiries, see [Ailton's GitHub profile](https://github.com/devpro-ailton).
