+++
title = 'Resume'
url = '/resume/'
exclude_from_rss = true
+++

**Douglas Nahogyil** · [DNahogyil@gmail.com](mailto:DNahogyil@gmail.com) · [linkedin.com/in/dnahogyil](https://www.linkedin.com/in/dnahogyil/)

## Summary

Engineering lead and backend integration engineer with 9 years in P&C insurance, from homeowners rating to high-volume partner integrations. Lead engineers through legacy modernization, testing and reliability work, including cutting a comparative rater API's response time by two-thirds.

## Experience

### Allstate Technology Solutions (formerly National General) · Remote
**Jul 2023 – Present**

**Managing Engineer** · Sep 2026 – Present

- Lead a 2-engineer team as a player-coach within a cross-functional Scrum group (project manager, platform architect, business architect), coaching engineers on TDD and code reviews.
- Grew the unit-test suite in a large legacy codebase from near zero to 500+ tests, using GitHub Copilot to speed up test writing; set team testing standards and CI quality gates after QA was absorbed into engineering.
- Plan scope, risk and phased rollout for the .NET Core rewrite with product and project management: continuous delivery behind feature flags, deploying alongside the legacy codebase before phasing it out.
- Own production health and security for the comparative rater API: ~0.03% error rate as traffic grew 48%, backed by Datadog monitoring, NuGet vulnerability fixes and a secrets-vault migration.
- Stay hands-on in C#: insurance logic, Elastic logging of ACORD requests and exceptions, and code standardization that makes changes faster and less error-prone.

**Senior Consultant 2** · Jul 2023 – Sep 2026

- Built and maintained an ACORD-aligned XML integration API connecting third-party comparative raters and direct-to-consumer channels to policy systems, with SQL Server processing for dynamic vendor data.
- Cut average API response time ~67% by optimizing stored procedures and API calls, after setting up Datadog monitoring and alerting that surfaced the bottlenecks; later built the Elastic logging integration.
- Moved state, coverage and fee rules from hardcoded conditions to data-driven mappings across Home, Auto and Package lines, so new states, coverages and fees became configuration changes instead of code releases.
- Reduced application C# by ~3,500 lines net by consolidating obsolete logic and dependencies and modernizing XML transforms; contributed to feasibility research for the .NET Core rewrite.

### Berkshire Hathaway GUARD · Wilkes-Barre, PA
**Nov 2017 – Jul 2023**

**Programmer II**

- Wrote and maintained homeowners rating for 23 states, including CA, NY and TX, within the company's shared rating engine, which also priced commercial auto, BOP and workers' comp.
- Built rating support for a new California surplus lines program after the admitted carrier stopped writing homeowners there due to wildfire risk, keeping the company in the California market.
- Developed T-SQL stored procedures, functions, triggers and indexes behind the rating engine and a database of hundreds of thousands of customer records.
- Delivered unit-tested C# features in ASP.NET MVC 4, working with business analysts on continuous releases.

## Skills

- **Languages & data:** C#, .NET / .NET Core, ASP.NET MVC, T-SQL / SQL Server; also Python, Rust
- **Integration & security:** REST/JSON and ACORD XML APIs, real-time data exchange, secrets management
- **Tools:** GitHub Copilot, Datadog, Elastic, Postman, Git, Azure DevOps CI/CD, Agility (Digital.ai), Linux/CLI
- **Practices:** Agile/Scrum, TDD, unit testing (MSTest/Moq), dependency injection, CI quality gates, feature flags

## Education

**Misericordia University** · Dallas, PA · B.S., Information Technology · 2017
