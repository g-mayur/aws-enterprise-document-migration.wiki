# AWS Enterprise Document Migration

**A source-agnostic, extensible community starter for enterprise document migration to Amazon S3 using AWS-native technologies.**

Welcome to the **AWS Enterprise Document Migration** project wiki!

This wiki is the central starting point for exploring the project, understanding its architecture, getting started, accessing technical documentation, and following the development roadmap.

---

## 1. Project Overview

AWS Enterprise Document Migration is an independently developed, source-agnostic community starter and reference implementation for migrating documents, metadata, and version history to Amazon S3 using AWS-native building blocks.

The project explores reusable enterprise document migration patterns using Java and AWS services.

### Project Information

- **Project:** AWS Enterprise Document Migration
- **Current Release:** `v0.1.0` (Pre-release)
- **Programming Language:** Java 17
- **Build Tool:** Maven
- **Cloud Platform:** Amazon Web Services (AWS)
- **Infrastructure as Code:** Terraform
- **License:** Apache License 2.0
- **Repository:** [GitHub – AWS Enterprise Document Migration](https://github.com/g-mayur/aws-enterprise-document-migration)

> **Project Status:** This is an independently developed community starter and reference implementation inspired by AWS's published architecture. It is not an AWS-endorsed product or a certified, production-ready migration solution.

---

## 2. Key Capabilities

The project provides the following capabilities:

- **Extensible Connector Architecture:** Integrate different document source systems through a connector SPI.
- **Source Connectors:** Starter filesystem and Amazon S3 source connectors.
- **Manifest Management:** JSONL-based migration manifests and document metadata.
- **Document Version Handling:** Supports `LATEST_ONLY` and `ALL_VERSIONS` migration policies.
- **Data Integrity:** Streaming SHA-256 checksum calculation and verification.
- **Amazon S3 Destination:** Upload documents using SSE-S3 encryption and multipart handling for large objects.
- **Recovery Foundations:** Multipart checkpoints and resume support in context-backed sharded execution.
- **Migration State Management:** DynamoDB-backed migration state and lease management.
- **Infrastructure:** Terraform foundations for AWS resources.
- **Containerized Execution:** Docker and Amazon ECS/Fargate foundations.
- **Workflow Orchestration:** AWS Step Functions integration.
- **Automated Validation:** GitHub Actions, local validation, and integration-testing support.

---

## 3. Architecture Overview

The framework separates document discovery from document transfer.

### High-Level Architecture

```text
             Source Systems
                   |
                   v
            Source Connectors
          (Filesystem / S3 / Custom)
                   |
                   v
          Discovery and Validation
                   |
                   v
           JSONL Manifest Shards
                   |
                   v
          ECS/Fargate Workers
                   |
             +-----+-----+
             |           |
             v           v
        Amazon S3    DynamoDB
       Destination  Migration State
             |
             v
       SHA-256 Integrity
          Verification
```

### Core Components

- **Source Connectors:** Discover and read documents from source systems.
- **Migration Engine:** Coordinates document migration.
- **JSONL Manifests:** Store document metadata and migration instructions.
- **ECS/Fargate Workers:** Execute migration workloads.
- **Amazon S3:** Stores migrated documents.
- **DynamoDB:** Maintains migration state, leases, and recovery metadata.
- **AWS Step Functions:** Orchestrates migration workflows.
- **Terraform:** Provisions AWS infrastructure.

**Implementation note:** The current CLI stages each document to local temporary disk for size and checksum verification. The S3 writer uses a single PUT for objects up to 64 MiB and sequential multipart uploads above that threshold. Workers therefore require sufficient ephemeral disk space.

Multipart resume is supported in context-backed sharded execution. Actual recovery behavior must be validated in the target AWS environment.

---

## 4. Technology Stack

The project uses the following technologies:

- **Programming Language:** Java 17
- **Build and Dependency Management:** Maven
- **Object Storage:** Amazon S3
- **Migration State:** Amazon DynamoDB
- **Containerization:** Docker
- **Container Execution:** Amazon ECS / Fargate
- **Workflow Orchestration:** AWS Step Functions
- **Infrastructure as Code:** Terraform
- **Testing:** JUnit, DynamoDB Local, and LocalStack
- **CI/CD:** GitHub Actions

---

## 5. Getting Started

You can clone, build, and run the automated local validation suite without an AWS account or AWS credentials.

### Prerequisites

- Git
- Java 17 or later
- Maven 3.9+
- Docker (recommended for integration tests)
- Terraform (optional for local validation)

### Step 1: Clone the Repository

```bash
git clone https://github.com/g-mayur/aws-enterprise-document-migration.git

cd aws-enterprise-document-migration
```

### Step 2: Run Local Validation

```bash
bash scripts/local-validate.sh
```

The validation script runs the available local build and test checks.

> **Important:** Local validation does not deploy AWS infrastructure or verify a real S3 migration. Actual AWS operations require an AWS account, provisioned resources, approved IAM permissions, and credentials.

For detailed instructions, refer to the [Local Development Guide](https://github.com/g-mayur/aws-enterprise-document-migration/blob/main/docs/local-development.md).

---

## 6. Documentation Hub

Explore the repository documentation for detailed technical guidance.

### Getting Started and Development

- [README – Project Overview](https://github.com/g-mayur/aws-enterprise-document-migration/blob/main/README.md)
- [Local Development Guide](https://github.com/g-mayur/aws-enterprise-document-migration/blob/main/docs/local-development.md)
- [AWS Migration Quickstart](https://github.com/g-mayur/aws-enterprise-document-migration/blob/main/docs/quickstart.md)

### Architecture and Implementation

- [Connector Development Guide](https://github.com/g-mayur/aws-enterprise-document-migration/blob/main/docs/connector-development.md)

### Infrastructure and Operations

- [Deployment Validation Guide](https://github.com/g-mayur/aws-enterprise-document-migration/blob/main/docs/deployment-validation.md)
- [Production Readiness Guide](https://github.com/g-mayur/aws-enterprise-document-migration/blob/main/docs/production-readiness.md)

### Project Governance

- [Contributing Guidelines](https://github.com/g-mayur/aws-enterprise-document-migration/blob/main/CONTRIBUTING.md)
- [Security Policy](https://github.com/g-mayur/aws-enterprise-document-migration/blob/main/SECURITY.md)
- [Changelog](https://github.com/g-mayur/aws-enterprise-document-migration/blob/main/CHANGELOG.md)

---

## 7. Development Roadmap

### Completed — v0.1.0

- [x] Core migration framework and connector architecture
- [x] Filesystem and Amazon S3 source connectors
- [x] JSONL manifest contract and document version handling
- [x] SHA-256 integrity verification
- [x] S3 destination writer and multipart upload foundations
- [x] Multipart recovery checkpoints for context-backed sharded execution
- [x] DynamoDB-backed migration state and leases
- [x] Terraform infrastructure foundations
- [x] Docker-based worker execution foundations
- [x] Automated local validation and integration tests
- [x] Initial documentation and public release

### Next — Production Hardening

- [ ] Validate deployment in a real AWS environment.
- [ ] Execute representative end-to-end migration pilots.
- [ ] Conduct throughput and large-scale load testing.
- [ ] Strengthen security and IAM least-privilege validation.
- [ ] Validate recovery, reconciliation, and restore procedures.
- [ ] Establish operational monitoring and alerting.
- [ ] Establish realistic AWS service quota and cost baselines.
- [ ] Improve operational readiness and deployment guidance.

The roadmap will evolve as implementation, testing, and community feedback progress.

---

## 8. Production Readiness and Limitations

Version `v0.1.0` establishes the initial community starter and reference implementation. It should not be considered production-ready without additional environment-specific validation.

Before production use, engineering teams must independently validate:

- AWS deployment and service quotas.
- Source-system API limits and connector behavior.
- Security controls and IAM permissions.
- Migration throughput and scalability.
- Data integrity and failure recovery.
- Backup, restore, and rollback procedures.
- Operational monitoring and alerting.
- Total migration cost.

No fixed migration completion time, guaranteed throughput, or zero-data-loss production guarantee is implied.

Refer to the [Production Readiness Guide](https://github.com/g-mayur/aws-enterprise-document-migration/blob/main/docs/production-readiness.md) for the validation requirements.

---

## 9. Contributing

Contributions, suggestions, bug reports, and architecture discussions are welcome.

Before contributing, please review the project's contribution guidelines and security policy.

- [Open an Issue](https://github.com/g-mayur/aws-enterprise-document-migration/issues)
- [Explore Pull Requests](https://github.com/g-mayur/aws-enterprise-document-migration/pulls)
- [Contribution Guidelines](https://github.com/g-mayur/aws-enterprise-document-migration/blob/main/CONTRIBUTING.md)
- [Security Policy](https://github.com/g-mayur/aws-enterprise-document-migration/blob/main/SECURITY.md)

Contributions to new connectors should include capability declarations, tests, pagination and throttling behavior, and documentation.

---

## 10. Project Links

- **GitHub Repository:** https://github.com/g-mayur/aws-enterprise-document-migration
- **Issues:** https://github.com/g-mayur/aws-enterprise-document-migration/issues
- **Pull Requests:** https://github.com/g-mayur/aws-enterprise-document-migration/pulls
- **Releases:** https://github.com/g-mayur/aws-enterprise-document-migration/releases
- **Project Wiki:** https://github.com/g-mayur/aws-enterprise-document-migration/wiki

---

**Built with Java and AWS-native technologies. Open to community feedback, collaboration, and contributions.**