<p align="center">
  <img width="1280" height="640" alt="CorpDorkX — banner: biblioteca de fontes, consultas e metodologia para inteligência empresarial" src="assets/banner.svg" />
</p>

<h1 align="center">CorpDorkX</h1>

<p align="center"><strong>Corporate Intelligence &amp; Reconnaissance Toolkit</strong><br />
A collaborative library of public sources, advanced queries and methodologies for corporate
intelligence, OSINT, SOCMINT and passive reconnaissance in Red Team engagements.</p>

<p align="center">
  <img alt="MIT License" src="https://img.shields.io/badge/license-MIT-green" />
  <img alt="Queries" src="https://img.shields.io/badge/queries-217-blue" />
  <img alt="Sources" src="https://img.shields.io/badge/sources-73-informational" />
  <img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-brightgreen" />
</p>

> **Scope:** Corporate OSINT • Document platforms • Official registries (Brazil + global) • Technical OSINT • SOCMINT

The primary documentation is in Portuguese (pt-BR). This page is the English entry point.

## What this is

CorpDorkX collects **sources**, **queries** and **methodology** for organization-level
reconnaissance from public information: official registries, document-sharing platforms, search
engines, passive technical sources and institutional social presence.

| Pillar | Coverage | Where |
|---|---|---|
| **Global Intelligence** | Corporate registries and public procurement outside Brazil | [sources/global-registries.md](sources/global-registries.md) |
| **Corporate OSINT (BR)** | CNPJ, PNCP, Transparency Portal, CVM, INPI, ANEEL, state boards | [sources/brazilian-sources.md](sources/brazilian-sources.md) |
| **Document Discovery** | Document, presentation and research repositories | [sources/document-platforms.md](sources/document-platforms.md) |
| **Technical OSINT** | crt.sh, Shodan, RIPEstat, PeeringDB, BuiltWith, urlscan.io | [sources/technical-osint.md](sources/technical-osint.md) |
| **SOCMINT** | Institutional presence on LinkedIn, X, YouTube, Reddit, GitHub | [sources/social-platforms.md](sources/social-platforms.md) |
| **Methodology** | Scope, collection, validation, exposure classification, evidence | [docs/methodology.md](docs/methodology.md) (pt-BR) |

## Query identifiers

| Prefix | File | Coverage | Count |
|---|---|---|---|
| `DOC` | [queries/document-discovery.md](queries/document-discovery.md) | Document and presentation platforms | 42 |
| `CORP-GL` | [queries/corporate-global.md](queries/corporate-global.md) | Profile, products, partners, compliance, filings | 31 |
| `CORP-BR` | [queries/corporate-brazil.md](queries/corporate-brazil.md) | Brazilian companies, procurement, compliance | 31 |
| `PUB` | [queries/public-records.md](queries/public-records.md) | Official registries, Brazil and global | 29 |
| `TECH` | [queries/technology-footprint.md](queries/technology-footprint.md) | Publicly referenced technology footprint | 21 |
| `SOC` | [queries/socmint.md](queries/socmint.md) | Institutional social and community presence | 22 |
| `NET` | [queries/infrastructure.md](queries/infrastructure.md) | Passive infrastructure sources (CT, ASN, HTTP) | 19 |
| `EXP` | [queries/exposure-review.md](queries/exposure-review.md) | Exposure review on authorised domains | 22 |

Total: **217 queries**. Placeholders: `<COMPANY>`, `<DOMAIN>`, `<BRAND>`, `<EMPRESA>`,
`<RAZÃO SOCIAL>`, `<CNPJ>`, `<MARCA>`, `<ASN>`, `<GITHUB_ORG>`.

Each query ID can be cited in a pentest report (for example `EXP-002` or `PUB-004`).

## Source catalog

Every source is one standardised table row in `sources/*.md`; the full set is exported to
[sources/catalog.csv](sources/catalog.csv).

| Field | Example |
|---|---|
| Name | SEC EDGAR — Full-Text Search |
| Category | Corporate Registry |
| Country | United States |
| Source type | Oficial (official) |
| Access | Web + API |
| Cost | Gratuito (free) |
| Search method | Busca nativa (native search) |
| Last verified | 2026-12-27 |
| URL | taken from the source-name link |
| File | `sources/global-registries.md` |

Rule: an aggregator (OpenCorporates, Pappers, CNPJ resellers, Crunchbase) produces a lead; the
report cites the official registry of the jurisdiction for confirmation.

## Search engines: what is documented

Full matrix in [docs/search-engines.md](docs/search-engines.md) (pt-BR). Key points:

- `filetype:` is documented by Google, **not** on Brave's official operators page; Yandex uses `mime:`.
- Date filters differ: Google `before:`/`after:`; Yandex `date:>`; Bing has no documented operator.
- Bing requires uppercase `NOT`/`OR` and only uses the **first 10 terms**.
- Brave labels its operators **experimental**; `loc:`, `lang:` and `inpage:` are documented.
- `site:` does not cover a whole domain; absence of results does not prove absence of exposure.

## Exposure classification

| State | Criterion |
|---|---|
| Informative | Intentionally published (annual report, corporate page) |
| Potential exposure | Indexed internal-looking material, content not examined |
| Confirmed exposure | URL responds, metadata verified, internal content present |
| Historical exposure | Exists only in an archive (Wayback, Common Crawl) |

Details in [docs/evidence-handling.md](docs/evidence-handling.md) (pt-BR).

## Roadmap

| Phase | Delivery | Status |
|---|---|---|
| 1 | Source expansion (documents, Brazil, international, engines) | Done |
| 2 | Technical OSINT (crt.sh, Shodan, RIPEstat, PeeringDB, BuiltWith, urlscan.io) | Done |
| 3 | Modular library (docs/, sources/, queries/) | Done |
| 4 | Quality and maintenance (IDs, review dates, licence, catalog) | Done |
| 5 | International expansion by region and language | Open |

## Responsible use

Educational material for legitimate research and **authorised** engagements. Respect laws,
contracts, platform terms and Brazilian data protection law (LGPD, Law 13.709/2018). Do not bypass
authentication, paywalls or access controls; do not automate queries at aggressive rates. Read
[docs/responsible-use.md](docs/responsible-use.md) before use.

## Contributing

Query and source suggestions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md) for ID rules,
table format and the pull request checklist.

## License

MIT — see [LICENSE](LICENSE).
