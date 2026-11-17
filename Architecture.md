# Architecture — AWS Enterprise Document Migration

This page describes the architecture, core components, data flow, and execution model of AWS Enterprise Document Migration.

The framework separates document discovery from document transfer, allowing source connectors, migration manifests, and distributed workers to operate independently.

---

## 1. Architecture Overview

The solution uses Java-based migration workers and AWS-native services to migrate documents, metadata, and version history into Amazon S3.

### High-Level Architecture

    SOURCE SYSTEMS
          |
          v
    SOURCE CONNECTORS
    (Filesystem / S3 / Custom)
          |
          v
    DISCOVERY AND VALIDATION
          |
          v
    JSONL MANIFESTS
    (S3 / Shards)
          |
          v
    MIGRATION ORCHESTRATION
    (Step Functions)
          |
          v
    ECS / FARGATE WORKERS
          |
       +--+--+
       |     |
       v     v
    AMAZON  AMAZON
      S3   DYNAMODB
    DEST.   STATE
       |
       v
    SHA-256 VERIFICATION

The architecture is designed to support independently scalable discovery and transfer workloads.

---

## 2. Core Architecture Components

### 2.1 Source Connectors

Source connectors provide a consistent interface for reading documents from different systems.

Currently available starter connectors:

- Filesystem source connector.
- Amazon S3 source connector.

The framework uses the `DocumentSource` interface to separate source-specific implementation details from the migration engine.

Connectors are responsible for:

- Authenticating through an approved credential provider.
- Validating source permissions.
- Discovering documents and versions.
- Handling pagination.
- Streaming document content.
- Managing throttling with bounded exponential backoff and jitter.
- Exposing stable document and version identifiers.
- Closing resources correctly.

Additional connectors can be implemented without changing the migration engine.

### 2.2 Discovery and Manifest Management

The discovery process identifies documents and prepares migration metadata.

Migration instructions are represented using JSONL manifests.

Each line represents a document-version record.

The manifest provides information needed by migration workers, including document identity, source location, version information, and migration metadata.

Manifest processing is separated from document transfer to avoid requiring the complete document inventory to remain in application memory.

For large migrations, manifests can be divided into shards.

### 2.3 Migration Engine

The migration engine coordinates document processing.

Its responsibilities include:

- Reading manifest records.
- Resolving source connector operations.
- Applying version policies.
- Managing document processing.
- Calculating and verifying SHA-256 checksums.
- Writing documents to the destination.
- Recording migration state.
- Handling failures and recovery metadata.

### 2.4 Amazon ECS / Fargate Workers

The migration workers execute document transfer workloads.

Workers can process independently assigned manifest shards.

Their responsibilities include:

- Reading assigned migration records.
- Claiming eligible documents.
- Retrieving source content.
- Processing document data.
- Verifying data integrity.
- Uploading documents to Amazon S3.
- Updating migration state in DynamoDB.

The containerized execution model provides a foundation for scaling migration workloads.

### 2.5 Amazon S3

Amazon S3 serves two roles in the architecture.

**Manifest and staging storage**

- Stores prepared migration manifests and shards.
- Provides manifest artifacts for distributed execution.

**Destination storage**

- Stores migrated documents.
- Uses deterministic destination-key strategies.
- Supports server-side encryption with SSE-S3 in the destination writer.
- Supports large-object multipart uploads.

The current S3 writer uses:

- A single PUT for objects up to 64 MiB.
- Sequential multipart uploads for objects larger than 64 MiB.

The writer stages document content using temporary local disk rather than loading complete objects into application heap memory.

Workers must have sufficient ephemeral disk capacity.

### 2.6 Amazon DynamoDB

DynamoDB provides durable migration state and coordination.

The sharded execution architecture uses two separate tables.

**Document-state table**

Maintains document-level migration state, claims, leases, attempts, and processing outcomes.

**Job-state table**

Maintains job and shard lifecycle information, prepared-job configuration, and recovery-related state.

Conditional operations and lease management help coordinate distributed workers and prevent conflicting document processing.

### 2.7 AWS Step Functions

AWS Step Functions provides workflow orchestration for the sharded migration execution model.

It coordinates worker execution across registered shards and provides execution-level visibility.

The worker execution and recovery processes remain separate responsibilities.

### 2.8 Terraform

Terraform provides infrastructure-as-code foundations for deploying the AWS environment.

The repository includes:

- S3 infrastructure foundations.
- DynamoDB state tables.
- ECS/Fargate execution resources.
- Step Functions workflow resources.
- A separate environment bootstrap for private networking, VPC endpoints, worker security groups, and ECR.

The bootstrap and workload infrastructure are deployed and validated separately.

---

## 3. Document Migration Data Flow

The migration process follows these stages.

### Stage 1 — Source Discovery

The selected source connector discovers documents and their available metadata.

It identifies document paths, identifiers, version information, and other required attributes.

### Stage 2 — Manifest Preparation

The discovery output is represented as JSONL manifest records.

For sharded execution, the manifest is divided into registered shards.

### Stage 3 — Job Preparation

The job preparation process:

- Identifies the migration job.
- Fingerprints the exact manifest bytes.
- Associates the manifest fingerprint with the job.
- Registers the complete shard plan.
- Persists immutable job configuration.

Workers must use the same manifest bytes and shard configuration as the prepared job.

### Stage 4 — Worker Execution

ECS/Fargate workers process their assigned shards.

Each worker:

- Reads its assigned manifest records.
- Claims eligible documents.
- Retrieves source content.
- Processes document data.
- Calculates and verifies SHA-256.
- Uploads the document to the destination.
- Updates document and shard state.

### Stage 5 — Destination Verification

The migration writer stores documents in Amazon S3.

The migration process uses SHA-256 integrity verification to validate document content.

### Stage 6 — State Management

DynamoDB records document and job execution state.

The recorded state supports tracking, lease management, failure handling, and recovery workflows.

### Stage 7 — Reconciliation

Execution results are reconciled against migration state and destination objects.

A successful orchestration execution alone does not prove that all migrated data is correct.

---

## 4. Document Version Handling

The framework supports two migration policies.

### LATEST_ONLY

- Migrates the authoritative latest document version.
- The manifest must explicitly identify the latest version using `isLatest=true`.
- The engine does not guess the latest version by sorting version IDs or timestamps.

### ALL_VERSIONS

- Represents every source document version as a distinct destination object.
- Preserves source version history through the destination-key strategy.

**Important:** Source document version history and Amazon S3 bucket-native versioning are different concepts.

Enable S3 bucket versioning separately if required by the target environment.

---

## 5. Distributed Execution and Recovery

The framework supports an opt-in sharded execution model.

### Shard Execution

- A migration job is prepared before workers start.
- The manifest fingerprint is verified.
- A complete shard plan is registered.
- Each worker receives a specific shard assignment.
- Workers maintain document and shard execution state.
- Completed and failed outcomes are recorded.

Workers must use identical manifest bytes, job configuration, and total shard count.

### Lease Management

DynamoDB-backed leases coordinate document and shard processing.

The implementation includes:

- Conditional document claims.
- Lease expiry and reclamation.
- Attempt limits.
- Lease-owned state transitions.
- Worker identity and fencing.
- Lease renewal.

### Multipart Recovery

Large-object uploads use sequential multipart processing.

In context-backed sharded execution:

- Multipart checkpoints are persisted under the active document lease.
- The writer can resume after a worker or process restart.
- Recovery reconciles persisted checkpoints with uploaded S3 parts.

This capability requires validation in the target AWS environment.

### Operator Recovery

The repository includes an explicitly invoked recovery workflow.

It supports:

- Recovery planning.
- Immutable recovery configuration.
- Operator-confirmed dispatch.
- Execution reconciliation.
- Bounded foreground recovery.

Unattended scheduled dispatch, retry, and reconciliation are not included in the current release.

---

## 6. Security and Infrastructure Considerations

Deployment teams must validate security and infrastructure configuration in their target AWS environment.

Important considerations include:

- IAM least-privilege permissions.
- Approved credential providers and workload roles.
- S3 bucket encryption and access policies.
- DynamoDB access permissions.
- Network connectivity and VPC endpoints.
- Source-system authentication.
- Secrets management.
- CloudWatch monitoring and operational alerting.
- AWS service quotas and regional availability.

The bootstrap infrastructure creates private worker networking and VPC endpoints without a general internet route.

Source connectors that require public API access need a separately approved egress design.

---

## 7. Architecture Limitations

The current release is a community starter and reference implementation.

The following require additional validation:

- Real AWS deployment.
- Representative source-system integration.
- End-to-end migration pilots.
- Throughput and large-scale load testing.
- Security and IAM validation.
- Recovery and restore testing.
- Monitoring and operational procedures.
- AWS service quotas and cost estimation.

Local automated validation does not prove successful migration in a real AWS environment.

---

## 8. Related Documentation

- [Project Home](Home)
- [Local Development Guide](https://github.com/g-mayur/aws-enterprise-document-migration/blob/main/docs/local-development.md)
- [AWS Migration Quickstart](https://github.com/g-mayur/aws-enterprise-document-migration/blob/main/docs/quickstart.md)
- [Connector Development](https://github.com/g-mayur/aws-enterprise-document-migration/blob/main/docs/connector-development.md)
- [Deployment Validation](https://github.com/g-mayur/aws-enterprise-document-migration/blob/main/docs/deployment-validation.md)
- [Production Readiness](https://github.com/g-mayur/aws-enterprise-document-migration/blob/main/docs/production-readiness.md)

---

**Architecture documentation for AWS Enterprise Document Migration v0.1.0.**