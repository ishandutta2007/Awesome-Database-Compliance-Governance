<p align="center">
  <img src="assets/banner.svg" alt="Awesome Database Compliance and Governance Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Database-Compliance-Governance/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Database-Compliance-Governance?style=social" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Database Compliance & Governance

## 🚀 Top Database Compliance, Auditing, Data Masking & Governance Ecosystem

**Curated List of SaaS Platforms & Open-Source GitHub Projects**  
*Focused on Database Auditing, Dynamic Data Masking, PII/PHI Discovery, Access Governance, DSPM & Regulatory Compliance (GDPR, HIPAA, SOC 2, PCI-DSS, ISO 27001, CCPA)*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Database Compliance & Governance**. These tools enforce regulatory standards (**GDPR, HIPAA, SOC 2, PCI-DSS, ISO 27001**), automate **PII/sensitive data discovery**, apply **dynamic data masking**, audit **database queries**, manage **fine-grained access policies**, and maintain **verifiable data lineage** across relational, NoSQL, and cloud-native databases.

> 💡 **Ideal for:** DBAs, Security Engineers, Data Governance Teams, DevSecOps, and Compliance Architects.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global database security, data governance, and compliance automation market is estimated at **$12B–$18B+ annually** (growing at ~15–20% CAGR) as organizations face stricter privacy regulations (GDPR, HIPAA, CCPA) and AI-driven data governance demands. The sector is **moderately fragmented**—spanning specialized point solutions in DSPM, GRC automation, and privacy ops—while steadily consolidating around major cloud security and enterprise data platforms.

---

## ☁️ SaaS/Hosted Platforms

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

---

## 🔓 Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Trivy (`aquasecurity/trivy`)](https://github.com/aquasecurity/trivy)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers)  
  Comprehensive open-source security scanner for vulnerabilities, misconfigurations, secrets, and compliance benchmarks across databases, containers, and cloud infrastructure.

- **[Teleport (`gravitational/teleport`)](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Identity-native infrastructure access plane providing short-lived certificates, RBAC, and full session/query audit recording for PostgreSQL, MySQL, MongoDB, and CockroachDB.

- **[OpenMetadata (`open-metadata/OpenMetadata`)](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata platform for data discovery, end-to-end column-level lineage, data quality testing, PII tagging, and governance collaboration across databases.

- **[Prowler (`prowler-cloud/prowler`)](https://github.com/prowler-cloud/prowler)** [![GitHub_Stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers)  
  Open-source cloud security tool performing automated compliance assessments (CIS, GDPR, HIPAA, SOC 2, PCI-DSS) across AWS RDS, Aurora, DynamoDB, Azure SQL, and GCP Cloud SQL.

- **[Bytebase (`bytebase/bytebase`)](https://github.com/bytebase/bytebase)** [![GitHub_Stars](https://img.shields.io/github/stars/bytebase/bytebase?style=social&color=white)](https://github.com/bytebase/bytebase/stargazers)  
  Open-source database DevSecOps and CI/CD platform offering SQL review policies, fine-grained access control, dynamic data masking, and full schema/query audit logs.

- **[dbt (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Open-source analytics engineering framework supporting column-level documentation, model contracts, data tests, and governance metadata.

- **[DataHub (`datahub-project/datahub`)](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Extensible metadata and data governance platform originally built at LinkedIn offering automated schema ingestion, compliance tagging, access governance, and lineage tracking.

- **[Open Policy Agent (`open-policy-agent/opa`)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  General-purpose policy engine used to enforce declarative, fine-grained authorization, query filtering, and compliance guardrails across database proxies and microservices.

- **[Microsoft Presidio (`microsoft/presidio`)](https://github.com/microsoft/presidio)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  Open-source context-aware PII detection and anonymization SDK for identifying, redacting, and masking sensitive entities in structured database records and text columns.

- **[Great Expectations (`great-expectations/great_expectations`)](https://github.com/great-expectations/great_expectations)** [![GitHub_Stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Open-source data quality and validation framework used to enforce schema contracts, completeness rules, and compliance assertions on database tables.

- **[Steampipe (`turbot/steampipe`)](https://github.com/turbot/steampipe)** [![GitHub_Stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers)  
  Zero-ETL tool that lets engineers query cloud database configurations, IAM permissions, and compliance benchmarks (CIS, HIPAA, SOC 2) using standard SQL.

- **[Cloud Custodian (`cloud-custodian/cloud-custodian`)](https://github.com/cloud-custodian/cloud-custodian)** [![GitHub_Stars](https://img.shields.io/github/stars/cloud-custodian/cloud-custodian?style=social&color=white)](https://github.com/cloud-custodian/cloud-custodian/stargazers)  
  CNCF rules engine for cloud security and governance that automatically detects unencrypted databases, enforces tagging policies, and remediates public database snapshots in real time.

- **[Amundsen (`amundsen-io/amundsen`)](https://github.com/amundsen-io/amundsen)** [![GitHub_Stars](https://img.shields.io/github/stars/amundsen-io/amundsen?style=social&color=white)](https://github.com/amundsen-io/amundsen/stargazers)  
  Open-source data discovery and metadata engine developed at Lyft for indexing database tables, tracking ownership, and surfacing compliance tags.

- **[CISO Assistant (`intuitem/ciso-assistant-community`)](https://github.com/intuitem/ciso-assistant-community)** [![GitHub_Stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=social&color=white)](https://github.com/intuitem/ciso-assistant-community/stargazers)  
  Open-source Governance, Risk, and Compliance (GRC) platform supporting risk assessments, audit tracking, and control mapping for ISO 27001, SOC 2, GDPR, and HIPAA.

- **[HashiCorp Boundary (`hashicorp/boundary`)](https://github.com/hashicorp/boundary)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/boundary?style=social&color=white)](https://github.com/hashicorp/boundary/stargazers)  
  Open-source identity-based access management tool that provides audited, just-in-time access to private databases without exposing network credentials.

- **[Chef InSpec (`inspec/inspec`)](https://github.com/inspec/inspec)** [![GitHub_Stars](https://img.shields.io/github/stars/inspec/inspec?style=social&color=white)](https://github.com/inspec/inspec/stargazers)  
  Open-source compliance-as-code testing framework for auditing database server hardening and CIS benchmarks.

- **[OpenLineage (`OpenLineage/OpenLineage`)](https://github.com/OpenLineage/OpenLineage)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenLineage/OpenLineage?style=social&color=white)](https://github.com/OpenLineage/OpenLineage/stargazers)  
  Open standard and ecosystem for metadata and lineage collection across database pipelines, enabling auditable data provenance for regulatory compliance.

- **[Soda Core (`sodadata/soda-core`)](https://github.com/sodadata/soda-core)** [![GitHub_Stars](https://img.shields.io/github/stars/sodadata/soda-core?style=social&color=white)](https://github.com/sodadata/soda-core/stargazers)  
  Open-source CLI tool and Python library for testing data reliability, freshness, and governance rules directly against SQL databases and data warehouses.

- **[Marquez (`MarquezProject/marquez`)](https://github.com/MarquezProject/marquez)** [![GitHub_Stars](https://img.shields.io/github/stars/MarquezProject/marquez?style=social&color=white)](https://github.com/MarquezProject/marquez/stargazers)  
  Open-source metadata service for the collection, aggregation, and visualization of a data ecosystem's metadata and OpenLineage-compatible data lineage.

- **[Apache Atlas (`apache/atlas`)](https://github.com/apache/atlas)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/atlas?style=social&color=white)](https://github.com/apache/atlas/stargazers)  
  Scalable open-source metadata management and governance framework enabling organizations to classify sensitive data assets, track lineage, and enforce compliance policies.

- **[pgAudit (`pgaudit/pgaudit`)](https://github.com/pgaudit/pgaudit)** [![GitHub_Stars](https://img.shields.io/github/stars/pgaudit/pgaudit?style=social&color=white)](https://github.com/pgaudit/pgaudit/stargazers)  
  Production-grade PostgreSQL extension providing detailed session and object audit logging required to meet government, financial, and ISO/SOC 2 compliance certifications.

- **[Apache Ranger (`apache/ranger`)](https://github.com/apache/ranger)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  Comprehensive framework to enable, monitor, and manage centralized fine-grained access control, dynamic row/column masking, and security auditing across data platforms.

- **[Fides (`ethyca/fides`)](https://github.com/ethyca/fides)** [![GitHub_Stars](https://img.shields.io/github/stars/ethyca/fides?style=social&color=white)](https://github.com/ethyca/fides/stargazers)  
  Open-source privacy engineering platform for automating GDPR/CCPA data subject requests (DSAR) and consent enforcement across databases.

- **[Piicatcher (`tokern/piicatcher`)](https://github.com/tokern/piicatcher)** [![GitHub_Stars](https://img.shields.io/github/stars/tokern/piicatcher?style=social&color=white)](https://github.com/tokern/piicatcher/stargazers)  
  Open-source scanner that inspects relational databases and data warehouses (PostgreSQL, MySQL, Snowflake, BigQuery, Redshift) to discover and catalog PII/PHI columns.

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update SaaS platforms or open-source database compliance tools. Keep descriptions factual, include official links, and follow the [Awesome-Awesome-Awesome](https://github.com/ishandutta2007/Awesome-Awesome-Awesome) curation guidelines.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Database-Compliance-Governance&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Database-Compliance-Governance&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Database Compliance & Governance**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and sharing it with your engineering, security, and compliance teams
- ☕ **Buying me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)
