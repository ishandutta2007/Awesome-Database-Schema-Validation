![Awesome Database Schema Validation](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Updated-2026-blue.svg?style=flat-square" alt="Updated 2026" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Database Schema Validation

## 🌐 Top Database Schema Validation Ecosystem

**Curated List of SaaS Platforms & Open-Source GitHub Projects**  
*Focused on JSON Schema, Type-Safe Runtime Validators, Data Contracts & Self-Hosted Data Quality Frameworks*  
**Last updated: 2026**

This repository tracks the leading **SaaS platforms** and **open-source projects** for **Database Schema Validation**, **API payload validation**, and **data pipeline quality**. These tools help engineering and data teams enforce data structure, static/runtime types, and business rules across databases, APIs, and data warehouses—covering everything from JSON Schema validators and TypeScript-first runtime checkers to Python data quality frameworks and database-native validation engines.

**Open-source emphasis**: The open-source landscape is mature and widely adopted for self-hosted schema validation, type checking, and community-driven data quality—ideal for teams seeking to avoid per-seat SaaS validation fees and maintain full control over their data contracts. **Zod** leads TypeScript validation, **Pydantic** leads Python validation, and **Ajv** remains the JSON Schema standard for JavaScript.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global **data quality and schema validation tools market** is valued at roughly **$2.9 billion to $3.5 billion in 2026** (up from ~$2.6B–$2.85B in 2025, growing at ~17.5% CAGR), driven by AI/LLM data readiness, cloud warehouse migrations, and regulatory compliance. The sector is **moderately fragmented** rather than winner-take-all: open-source libraries dominate runtime application validation by language ecosystem (Zod in TypeScript, Pydantic in Python, Ajv for JSON Schema), while enterprise data observability and database-native validation remain split across specialized SaaS vendors and cloud database providers.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[MongoDB Atlas Schema Validation](https://www.mongodb.com/atlas)** | Managed MongoDB with built-in `$jsonSchema` and query-operator validation (`error`/`warn` actions, `strict`/`moderate` levels). | Flex starts at ~$0.011/hr ($8–$30/mo max); Dedicated M10 starts at ~$0.08/hr (~$57–$58/mo) | Free forever M0 tier: 512 MB storage, shared RAM/vCPU, no backups | ~$2.46B FY26 revenue (~$20B–$27B market cap) |
| **[Great Expectations Cloud (GX Cloud)](https://greatexpectations.io/cloud)** | Managed data quality platform with a no-code collaborative portal complementing open-source GX Core. | Discontinued (formerly Team/Enterprise paid tiers; GX Core OSS is $0) | Discontinued (formerly Developer free tier: up to 5 Data Assets/mo, 3 users, unlimited Expectations/rows) | ~$6M–$10.4M est. revenue (~$267M+ Series B valuation) |

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending):

- **[Zod](https://github.com/colinhacks/zod)** [![GitHub_Stars](https://img.shields.io/github/stars/colinhacks/zod?style=social&color=white)](https://github.com/colinhacks/zod/stargazers)  
  **TypeScript-first schema validation with static type inference (MIT).** **Zod 4** delivers faster runtime, slimmer bundles, and better `tsc` efficiency. TypeScript types derive directly from schemas—no duplication between validation and types. Best for TypeScript projects wanting the ecosystem leader with broad framework integrations.

- **[Pydantic](https://github.com/pydantic/pydantic)** [![GitHub_Stars](https://img.shields.io/github/stars/pydantic/pydantic?style=social&color=white)](https://github.com/pydantic/pydantic/stargazers)  
  **The most widely used Python data validation library (MIT).** Builds validated Python models from annotated field types—type hints become runtime validation, powered by a Rust core in v2. Best for Python APIs, data pipelines, and settings management.

- **[Yup](https://github.com/jquense/yup)** [![GitHub_Stars](https://img.shields.io/github/stars/jquense/yup?style=social&color=white)](https://github.com/jquense/yup/stargazers)  
  **Schema builder for runtime value parsing and validation (MIT).** Widely used with Formik and React forms for expressive, chainable object and form validation. Best for existing Formik/React codebases.

- **[Joi](https://github.com/hapijs/joi)** [![GitHub_Stars](https://img.shields.io/github/stars/hapijs/joi?style=social&color=white)](https://github.com/hapijs/joi/stargazers)  
  **Mature JavaScript object schema validation library (BSD-3-Clause).** Provides an extensive, battle-tested API for strings, numbers, arrays, and complex object rules. Best for Node.js backends wanting comprehensive built-in validation rules.

- **[Ajv](https://github.com/ajv-validator/ajv)** [![GitHub_Stars](https://img.shields.io/github/stars/ajv-validator/ajv?style=social&color=white)](https://github.com/ajv-validator/ajv/stargazers)  
  **The fastest JSON Schema validator for JavaScript (MIT).** Supports JSON Schema draft-06, draft-07, 2019-09, and 2020-12, compiling schemas into optimized JavaScript functions with standalone codegen support. Best for cross-language JSON Schema contracts.

- **[Great Expectations (GX Core)](https://github.com/great-expectations/great_expectations)** [![GitHub_Stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  **Open-source Python data quality framework for pipelines and warehouses (Apache-2.0).** Uses declarative Expectations (300+ built-in) for schema, missingness, ranges, and distributions, with Data Docs for HTML reporting. Best for pipeline-level data quality at rest and in motion.

- **[Valibot](https://github.com/fabian-hiller/valibot)** [![GitHub_Stars](https://img.shields.io/github/stars/fabian-hiller/valibot?style=social&color=white)](https://github.com/fabian-hiller/valibot/stargazers)  
  **Modular, bundle-first TypeScript schema library (MIT).** Tree-shakeable functional API (~1.4 KB core) designed for edge runtimes and bundle-sensitive TypeScript applications.

- **[ArkType](https://github.com/arktypeio/arktype)** [![GitHub_Stars](https://img.shields.io/github/stars/arktypeio/arktype?style=social&color=white)](https://github.com/arktypeio/arktype/stargazers)  
  **TypeScript's 1:1 validator with editor-native type syntax (MIT).** Parses TypeScript-like string definitions into optimized runtime validators with zero-overhead type inference.

- **[TypeBox](https://github.com/sinclairzx81/typebox)** [![GitHub_Stars](https://img.shields.io/github/stars/sinclairzx81/typebox?style=social&color=white)](https://github.com/sinclairzx81/typebox/stargazers)  
  **JSON Schema Type Builder with static type resolution for TypeScript (MIT).** Produces standard JSON Schema objects that also infer static TypeScript types, pairing naturally with Ajv and Fastify.

- **[Pandera](https://github.com/unionai-oss/pandera)** [![GitHub_Stars](https://img.shields.io/github/stars/unionai-oss/pandera?style=social&color=white)](https://github.com/unionai-oss/pandera/stargazers)  
  **Statistical and schema data validation for Python DataFrames (MIT).** Validates pandas, Polars, Dask, and PySpark DataFrames with expressive column types, checks, and hypothesis testing.

- **[Cerberus](https://github.com/pyeve/cerberus)** [![GitHub_Stars](https://img.shields.io/github/stars/pyeve/cerberus?style=social&color=white)](https://github.com/pyeve/cerberus/stargazers)  
  **Lightweight, extensible Python data validation (ISC).** Dictionary-based schema syntax (`Validator({'name': {'type': 'string'}})`), ideal for minimal, dependency-light Python validation.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

⭐ Star the repo if you find it useful!

## 💖 Support

Thank you for checking out **Awesome Database Schema Validation**! If this curated list helped you or your team:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with fellow engineers and data practitioners
- ☕ **Buy me a coffee / Sponsor** via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)

## 📈 Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Database-Schema-Validation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Database-Schema-Validation&type=date&legend=top-left)

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Schema validation tools process application data and API payloads; enforce proper input sanitization and **never trust validation alone for security**—schema checks prevent malformed data but not malicious intent.
- **Tool choice depends on whether you need runtime payload validation or pipeline data quality.** Use **Zod**, **Valibot**, **ArkType**, or **TypeBox** for TypeScript runtime validation; **Ajv** for cross-language JSON Schema contracts; **Pydantic** or **Cerberus** for Python APIs; and **Great Expectations**, **Pandera**, or **MongoDB Atlas** for pipeline and database-native data quality.

---

**Made for backend engineers, data engineers, and developers building data integrity infrastructure.**  
Let's make database schema validation more open, type-safe, and reliable.
