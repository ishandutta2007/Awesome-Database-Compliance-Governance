# Awesome-Database-Compliance-Governance

## Top Database Compliance & Governance Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Database Auditing, Data Masking, PII Discovery, Access Governance & Regulatory Compliance*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Database Compliance & Governance**. These tools enforce regulatory standards (GDPR, HIPAA, SOC 2, PCI-DSS, ISO 27001), automate PII/sensitive data discovery, apply dynamic data masking, audit database queries, manage fine-grained access policies, and maintain verifiable data lineage across relational, NoSQL, and cloud-native databases.



**Examples** include MongoDB Atlas Compliance, Vanta, Drata, Secureframe, Sprinto, OneTrust, Cyral, BigID, Wiz, and Nightfall AI (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, SQL audit logging, dynamic anonymization, data catalog governance, and automated compliance posture checks — ideal for DBAs, security engineers, data governance teams, and compliance architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Wiz (DSPM)](https://wiz.io)** | Cloud security and Data Security Posture Management (DSPM) platform that scans cloud databases for exposed sensitive data, misconfigurations, over-privileged identities, and compliance violations. | Starts at ~$24,000/year (entry-level up to ~100 workloads) | No self-serve free tier; guided Proof of Concept (PoC) trial available via sales | $32B valuation (acquired by Google Cloud; ~$500M–$750M ARR) |
| **[MongoDB Atlas Compliance](https://mongodb.com)** | Built-in enterprise security and compliance controls for MongoDB Atlas offering automated database auditing, client-side field-level encryption (CSFLE), queryable encryption, and HIPAA/SOC 2/GDPR attestations. | Flex tier starts at $8–$30/month; Dedicated M10 starts at $0.08/hour (~$58+/month) | Free forever M0 tier: 512 MB storage, shared RAM/vCPU, 500 max connections, 100 ops/sec, 1 cluster/project | ~$21B–$25B market cap (NASDAQ: MDB; ~$2.5B–$2.93B TTM revenue) |
| **[OneTrust](https://onetrust.com)** | Enterprise trust intelligence and data governance platform offering automated data discovery, privacy rights automation (DSAR), data retention enforcement, and regulatory compliance workflows. | Starts at $10,000/year (annual platform minimum) | No self-serve free tier; sales-coordinated Proof of Concept (PoC) only | $4.5B valuation (~$500M+ ARR) |
| **[Vanta](https://vanta.com)** | Automated security and compliance platform that continuously monitors cloud databases, access controls, encryption settings, and backup policies for SOC 2, ISO 27001, HIPAA, and GDPR readiness. | Starts at $7,500–$12,000/year (Essentials tier, single framework) | No self-serve free tier; limited-time PoC/trial via sales-assisted onboarding | $4.15B–$4.2B valuation (~$300M ARR) |
| **[Drata](https://drata.com)** | Continuous compliance automation platform integrating directly with cloud database providers to collect real-time audit evidence, monitor configuration drift, and enforce least-privilege access. | Starts at $7,500–$10,000/year (Foundation/Startup tier, single framework) | No self-serve free tier; demo and sales-assisted evaluation only | $2B valuation ($328M total funding; ~$30M+ ARR at Series C) |
| **[BigID](https://bigid.com)** | AI-driven data intelligence platform specializing in deep PII discovery, data classification, privacy governance, and compliance posture management across structured and unstructured databases. | Starts at ~$25,000/year (entry-level/foundation scope) | No self-serve free tier; custom PoC or risk assessment via sales/AWS Marketplace | $1B valuation (~$100M+ ARR) |
| **[Secureframe](https://secureframe.com)** | Automated governance, risk, and compliance (GRC) platform providing continuous database security checks, automated evidence collection, and policy enforcement across multi-cloud environments. | Fundamentals plan starts at $7,500/year (single framework) | No self-serve free tier; guided walkthrough/PoC via sales | ~$224M+ est. valuation ($79M total funding) |
| **[Sprinto](https://sprinto.com)** | Cloud-native compliance automation platform designed to track database encryption, access reviews, and security controls across relational and NoSQL data stores. | Foundation tier starts at $6,000–$8,000/year (single framework) | No self-serve free tier; virtual configured demo via sales | ~$100M+ est. valuation ($31.8M total funding; ~$7.3M+ ARR) |
| **[Nightfall AI](https://nightfall.ai)** | Cloud-native Data Loss Prevention (DLP) platform using machine learning detectors to discover, classify, redact, and alert on PII, PHI, and secrets stored inside databases and SaaS data stores. | Enterprise contracts start at ~$12,000/year (median ~$25,000/year) | Free developer API tier (3 GB scanned data/month); 7-day Proof of Value (POV) trial via sales | ~$60.3M total funding (~$25M–$35M est. revenue) |
| **[Cyral](https://cyral.com)** | Cloud-native database security and governance plane providing identity-aware access control, real-time query monitoring, dynamic data masking, and automated compliance auditing without code changes. | Starts at $50/month (base entry); ~$525/database/month for full monitoring | Free trial available for enterprise evaluation (contact sales to provision) | ~$41.1M–$46M total funding (~$3M–$9.6M est. ARR; acquired by Varonis in 2025) |





## Open-Source GitHub Projects



- **[PostgreSQL Anonymizer (`postgresql_anonymizer`)](https://github.com)**  

  Open-source extension for PostgreSQL that masks or replaces personally identifiable information (PII) and sensitive data using static masking, dynamic masking, and anonymous dumps.



- **[pgAudit (PostgreSQL Audit Extension)](https://github.com)**  

  Production-grade PostgreSQL extension providing detailed session and object audit logging required to meet government, financial, and ISO/SOC 2 compliance certifications.



- **[OpenMetadata](https://github.com)**  

  Unified open-source metadata platform for data discovery, end-to-end column-level lineage, data quality testing, PII tagging, and governance collaboration across databases.



- **[DataHub](https://github.com)**  

  Extensible metadata and data governance platform originally built at LinkedIn offering automated schema ingestion, compliance tagging, access governance, and lineage tracking.



- **[Apache Ranger](https://github.com)**  

  Comprehensive framework to enable, monitor, and manage centralized fine-grained access control, dynamic row/column masking, and security auditing across data platforms.



- **[Apache Atlas](https://github.com)**  

  Scalable open-source metadata management and governance framework enabling organizations to classify sensitive data assets, track lineage, and enforce compliance policies.



- **[Open Policy Agent (OPA)](https://github.com)**  

  General-purpose policy engine used to enforce declarative, fine-grained authorization, query filtering, and compliance guardrails across database proxies and microservices.



- **[Prowler](https://github.com)**  

  Open-source cloud security tool performing automated compliance assessments (CIS, GDPR, HIPAA, SOC 2, PCI-DSS) across AWS RDS, Aurora, DynamoDB, Azure SQL, and GCP Cloud SQL.



- **[Cloud Custodian](https://github.com)**  

  CNCF rules engine for cloud security and governance that automatically detects unencrypted databases, enforces tagging policies, and remediates public database snapshots in real time.



- **[Steampipe](https://github.com)**  

  Zero-ETL tool that lets engineers query cloud database configurations, IAM permissions, and compliance benchmarks (CIS, HIPAA, SOC 2) using standard SQL.



- **[Presidio (Microsoft)](https://github.com)**  

  Open-source context-aware PII detection and anonymization SDK for identifying, redacting, and masking sensitive entities in structured database records and text columns.



- **[Piicatcher](https://github.com)**  

  Open-source scanner that inspects relational databases and data warehouses (PostgreSQL, MySQL, Snowflake, BigQuery, Redshift) to discover and catalog PII/PHI columns.



- **[CISO Assistant](https://github.com)**  

  Open-source Governance, Risk, and Compliance (GRC) platform supporting risk assessments, audit tracking, and control mapping for ISO 27001, SOC 2, GDPR, and HIPAA.



- **[Great Expectations](https://github.com)**  

  Open-source data quality and validation framework used to enforce schema contracts, completeness rules, and compliance assertions on database tables.



- **[Soda Core](https://github.com)**  

  Open-source CLI tool and Python library for testing data reliability, freshness, and governance rules directly against SQL databases and data warehouses.



- **[Teleport](https://github.com)**  

  Open-source identity-native infrastructure access plane providing short-lived certificates, RBAC, and full session/query audit recording for PostgreSQL, MySQL, MongoDB, and CockroachDB.



- **[Boundary (HashiCorp)](https://github.com)**  

  Open-source identity-based access management tool that provides audited, just-in-time access to private databases without exposing network credentials.



- **[Amundsen](https://github.com)**  

  Open-source data discovery and metadata engine developed at Lyft for indexing database tables, tracking ownership, and surfacing compliance tags.



- **[OpenLineage](https://github.com)**  

  Open standard and ecosystem for metadata and lineage collection across database pipelines, enabling auditable data provenance for regulatory compliance.



- **[Metlo](https://github.com)**  

  Open-source API and data security platform that inventories sensitive PII endpoints and monitors data exposure risks across backend services and databases.



### Additional Strong Open-Source Options



- **[MariaDB Audit Plugin](https://github.com)** — Built-in open-source server plugin for logging database connections, query execution, and table access events in MariaDB and MySQL.

- **[Percona Audit Log Plugin](https://github.com)** — Open-source alternative to MySQL Enterprise Audit providing XML/JSON audit trails for compliance monitoring.

- **[dbt (Data Build Tool)](https://github.com)** — Open-source analytics engineering framework supporting column-level documentation, model contracts, and governance metadata.

- **[Fides (Ethyca)](https://github.com)** — Open-source privacy engineering platform for automating GDPR/CCPA data subject requests (DSAR) and consent enforcement across databases.

- **[InSpec (Chef)](https://github.com)** — Open-source compliance-as-code testing framework for auditing database server hardening and CIS benchmarks.
