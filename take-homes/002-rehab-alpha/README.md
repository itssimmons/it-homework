# PointClickCare Integration Architecture - RehabAlpha

## Executive Summary

This repository contains the integration architecture for synchronizing clinical and administrative data from PointClickCare (PCC) into RehabAlpha[cite: 1]. To keep the system scalable and resilient to the inherent complexity of the healthcare domain, the architecture employs a Modular Domain-Driven Design (DDD-Lite) using the Adapter Pattern and a Canonical Data Model (CDM). This ensures RehabAlpha remains fully decoupled from provider-specific EMR schemas while allowing easy extension for future EMR integrations.

## Project Structure

The TypeScript codebase is structured around 3 core bounded contexts (Domains), maintaining a clean separation of concerns and a unified structure across each domain:

```text
rehabalpha-pcc-integration/
├── src/
│   ├── domains/
│   │   ├── patients/                   # Domain 1: Patient Identity & Matching
│   │   │   ├── dto/
│   │   │   │   ├── pcc-patient.dto.ts       # Raw payload from PCC
│   │   │   │   └── normalized-patient.dto.ts # RehabAlpha Canonical Model
│   │   │   ├── normalizers/
│   │   │   │   └── patient.normalizer.ts    # Transforms PCC DTO -> Normalized DTO
│   │   │   ├── adapters/
│   │   │   │   └── pcc-patient.adapter.ts   # PCC-specific retrieval & mapping
│   │   │   └── services/
│   │   │       └── patient-matching.service.ts # Cross-reference & Demographics Matching
│   │   │
│   │   ├── admissions/                 # Domain 2: SNF Stays & Disciplines
│   │   │   ├── dto/
│   │   │   │   ├── pcc-admission.dto.ts
│   │   │   │   └── normalized-admission.dto.ts
│   │   │   ├── normalizers/
│   │   │   │   └── admission.normalizer.ts
│   │   │   └── adapters/
│   │   │       └── pcc-admission.adapter.ts # Discipline allocation (PT, OT, SLP)
│   │   │
│   │   └── payors/                     # Domain 3: Insurance & Coverage Rules
│   │       ├── dto/
│   │       │   ├── pcc-payor.dto.ts
│   │       │   └── normalized-payor.dto.ts
│   │       ├── normalizers/
│   │       │   └── payor.normalizer.ts
│   │       └── adapters/
│   │           └── pcc-payor.adapter.ts    # Effective ranges & authorization rules
│   │
│   ├── shared/                         # Shared Core Kernel
│   │   ├── interfaces/
│   │   │   └── emr-adapter.interface.ts     # Unified contract for EMR adapters
│   │   ├── constants/
│   │   │   └── payor-dictionary.ts         # Payor mapping dictionary
│   │   └── infrastructure/
│   │       ├── database/                   # ORM / Database client
│   │       └── messaging/                  # SQS event consumers
│   │
│   └── handlers/                       # Serverless Entry Points (AWS Lambda)
│       ├── webhook-ingestor.ts             # High-throughput API Gateway consumer
│       └── pcc-event-processor.ts          # Asynchronous SQS queue processor
│
├── terraform/                          # Infrastructure as Code
│   ├── main.tf
│   ├── sqs.tf
│   ├── lambda.tf
│   └── apigateway.tf
│
├── README.md
└── package.json

```

### Key Domain Boundaries (DDD-Lite)

1. **Patients Domain**

- **Responsibility**: Ingests demographic data and resolves patient identity.

- **Key Components**: `patient-matching.service.ts`: Cross-references external IDs (`pcc_patient_id` + `facility_id`) against RehabAlpha's Master Patient Index using deterministic fallback (SSN + DOB + Name).

2. **Admissions Domain**

- **Responsibility**: Manages facility stays (SNF admissions) and tracks active clinical disciplines (Physical Therapy, Occupational Therapy, Speech-Language Pathology).

- **Key Components**: `admission.normalizer.ts`: Maps stay durations, status transitions (Active/Discharged), and assigned therapy workflows.

3. **Payors & Insurance Domain**

- **Responsibility**: Captures coverage details, primary/secondary hierarchy, authorization constraints, and effective date ranges.

- **Key Components**: `payor.normalizer.ts`: Standardizes vendor-specific payor names into normalized categories to enforce clinical documentation rules in RehabAlpha.

## Architectural Decisions

### Diagram

<img width="100%" height="auto" alt="Visual Diagram" src="https://github.com/user-attachments/assets/35a1ec5c-9c17-4d60-baf7-0dd89ff74c1f" />

### Breakdown

1. **Webhook Reception:** PCC fires HTTP POST webhooks (e.g., `patient.created`, `admission.updated`, `coverage.changed`) to the public endpoint exposed by Amazon API Gateway.

2. **Signature Verification & Fast Ack:** The Webhook Ingestion Lambda validates the HMAC signature from PCC headers to verify payload integrity and origin. It immediately enqueues the raw payload onto Amazon SQS and responds with an HTTP `200 OK` (under 200ms response time).
3. **Decoupled Queue Buffer:** Amazon SQS acts as a buffer to handle high-concurrency event bursts and prevent rate limiting or load spikes on downstream services.
4. **Asynchronous Batch Processing:** The PCC Event Processor Lambda consumes messages in batches from SQS and routes them to the appropriate domain adapter (Patients, Admissions, or Payors).
5. **Normalization & Persistence:**

- **Domain Normalizers** transform vendor-specific DTOs into RehabAlpha's canonical format.
- **Patient Matching Service** resolves external IDs (`pcc_patient_id` + `facility_id`) against RehabAlpha internal records or performs demographic matching (SSN + DOB + Name).
- **Data is persisted in Amazon Aurora PostgreSQL** with full provenance tracking.

6. **Error Handling & Dead Letter Queue (DLQ):** Messages that fail processing after 3 retry attempts are automatically moved to an SQS Dead Letter Queue (DLQ) for inspection and manual reprocessing.

## Assumptions & Design Decisions

1. **Frontend Real-Time Push Strategy:** For live UI updates in RehabAlpha, real-time mechanisms like WebSockets, Server-Sent Events (SSE), or HTTP short-polling will be used downstream to stream state changes directly to active therapist sessions.
2. **Cloud & High-Throughput Ingestion:** AWS is assumed to be the primary cloud provider, with API Gateway and SQS configured to ingest and buffer thousands of concurrent webhook events from PointClickCare (PCC) without dropping payloads or exceeding rate limits.
3. **Batch Processing & Concurrency Control:** Messages from SQS are consumed and processed in batches by the event processor Lambda to write updates in chunks rather than row-by-row, minimizing database connection overhead and avoiding row-level deadlocks in Amazon Aurora.
4. **Stateless Transformation Layer:** Normalizers and Adapters are designed as pure, stateless TypeScript modules executing inside serverless compute (AWS Lambda), requiring no dedicated Virtual Machines (VMs) or persistent local state.
5. **Deterministic + Probabilistic Identity Matching:** Patients are matched primarily via cross-referenced external IDs (`pcc_patient_id` + `facility_id`). For initial onboarding or unlinked records, a deterministic fallback using Social Security Number (SSN), Date of Birth (DOB), and Full Name is used to prevent duplicate or orphaned records.
6. **Strict Monotonic Event Ordering:** Webhook events carry a source timestamp or version vector (`lastUpdatedTimestamp`). Out-of-order events with timestamps older than the currently persisted state are safely ignored to prevent race conditions.
7. **Isolated Quarantine Queue for Unmatched Data:** Any incoming event that cannot be matched to a RehabAlpha patient record with 100% confidence is routed to a quarantine/review queue for manual resolution rather than being partially saved into the primary database.
8. **Mid-Stay Payor Switching & Historical Retention:** Patient coverage changes during a facility stay (e.g., transition from Medicare Part A to Medicaid) are appended as versioned coverage ranges rather than overwriting historical coverage, preserving the audit trail for clinical documentation and billing.

## Author

This repository is the property of @itssimmons and is intended to showcase the approach I took to this take-home challenge.

<sup><em>last update: Sunday 23, August 2026 16:38 -0300</em><sup>

