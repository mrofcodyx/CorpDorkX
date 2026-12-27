<p align="center">
  <img width="1280" height="640" alt="CorpDorkX — banner: biblioteca de fontes, consultas e metodologia para inteligência empresarial" src="assets/banner.svg" />
</p>

<h1 align="center">CorpDorkX</h1>

<p align="center"><strong>Corporate Intelligence &amp; Reconnaissance Toolkit</strong><br />
Biblioteca colaborativa de fontes públicas, consultas avançadas e metodologias de inteligência
empresarial para OSINT, SOCMINT e reconhecimento passivo em operações de Red Team.</p>

<p align="center">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-green" />
  <img alt="Consultas" src="https://img.shields.io/badge/consultas-217-blue" />
  <img alt="Fontes" src="https://img.shields.io/badge/fontes-73-informational" />
  <img alt="PRs bem-vindos" src="https://img.shields.io/badge/PRs-bem--vindos-brightgreen" />
</p>

> **Escopo:** Corporate OSINT • Document platforms • Registros oficiais (BR + global) • Technical OSINT • SOCMINT

---

## O que é

O CorpDorkX reúne **fontes**, **consultas** e **metodologia** para reconhecimento de organizações a
partir de informação pública: registros oficiais, plataformas de documentos, mecanismos de busca,
fontes técnicas passivas e presença institucional em redes sociais.

Não é apenas uma coleção de Google Dorks. A biblioteca separa:

| Pilar | O que cobre | Onde |
|---|---|---|
| **Global Intelligence** | Registros empresariais e contratações fora do Brasil | [sources/global-registries.md](sources/global-registries.md) |
| **Corporate OSINT (BR)** | CNPJ, PNCP, Transparência, CVM, INPI, ANEEL, juntas comerciais | [sources/brazilian-sources.md](sources/brazilian-sources.md) |
| **Document Discovery** | Plataformas de documentos, apresentações e repositórios de pesquisa | [sources/document-platforms.md](sources/document-platforms.md) |
| **Technical OSINT** | CT (crt.sh), Shodan, RIPEstat, PeeringDB, BuiltWith, urlscan.io | [sources/technical-osint.md](sources/technical-osint.md) |
| **SOCMINT** | Presença institucional em LinkedIn, X, YouTube, Reddit, GitHub | [sources/social-platforms.md](sources/social-platforms.md) |
| **Metodologia** | Escopo, coleta, validação, classificação de exposição, evidência | [docs/methodology.md](docs/methodology.md) |

Idioma: este README está em português. Versão em inglês: [README_EN.md](README_EN.md).

## Comece por aqui

| Quero... | Vá para |
|---|---|
| Consultar um registro oficial brasileiro | [queries/public-records.md](queries/public-records.md) |
| Encontrar registros de empresas no exterior | [sources/global-registries.md](sources/global-registries.md) + `PUB-018`…`PUB-029` |
| Achar documentos e apresentações da empresa | [queries/document-discovery.md](queries/document-discovery.md) |
| Levantar perfil corporativo e parceiros (global) | [queries/corporate-global.md](queries/corporate-global.md) |
| Levantar perfil corporativo e licitações (Brasil) | [queries/corporate-brazil.md](queries/corporate-brazil.md) |
| Mapear pistas de tecnologia | [queries/technology-footprint.md](queries/technology-footprint.md) |
| Fazer reconhecimento técnico passivo | [queries/infrastructure.md](queries/infrastructure.md) |
| Ler presença institucional em redes | [queries/socmint.md](queries/socmint.md) |
| Revisar exposição de domínio autorizado | [queries/exposure-review.md](queries/exposure-review.md) |
| Entender limites de operadores por motor | [docs/search-engines.md](docs/search-engines.md) |
| Registrar um achado corretamente | [docs/evidence-handling.md](docs/evidence-handling.md) |

## Consultas e identificadores

Cada consulta tem um identificador único, referenciável em relatório de pentest.

| Prefixo | Arquivo | Cobertura | Quantidade |
|---|---|---|---|
| `DOC` | [queries/document-discovery.md](queries/document-discovery.md) | Plataformas de documentos e apresentações | 42 |
| `CORP-GL` | [queries/corporate-global.md](queries/corporate-global.md) | Perfil, produtos, parceiros, compliance, publicações | 31 |
| `CORP-BR` | [queries/corporate-brazil.md](queries/corporate-brazil.md) | Empresas brasileiras, licitações, conformidade | 31 |
| `PUB` | [queries/public-records.md](queries/public-records.md) | Registros oficiais BR e globais | 29 |
| `TECH` | [queries/technology-footprint.md](queries/technology-footprint.md) | Pegada tecnológica declarada | 21 |
| `SOC` | [queries/socmint.md](queries/socmint.md) | Presença institucional em redes e comunidades | 22 |
| `NET` | [queries/infrastructure.md](queries/infrastructure.md) | Infraestrutura pública passiva (CT, ASN, HTTP) | 19 |
| `EXP` | [queries/exposure-review.md](queries/exposure-review.md) | Exposição em domínio autorizado | 22 |

Total: **217 consultas**. Placeholders: `<COMPANY>`, `<DOMAIN>`, `<BRAND>`, `<EMPRESA>`,
`<RAZÃO SOCIAL>`, `<CNPJ>`, `<MARCA>`, `<ASN>`, `<GITHUB_ORG>`.

Exemplo de referência em relatório: `EXP-002` (planilhas indexadas em domínio autorizado) ou
`PUB-004` (sanções no Portal da Transparência por razão social).

## Catálogo de fontes

Cada fonte é uma linha de tabela padronizada em `sources/*.md` e o conjunto é exportado em
[sources/catalog.csv](sources/catalog.csv).

| Campo | Exemplo |
|---|---|
| Name | SEC EDGAR — Full-Text Search |
| Category | Corporate Registry |
| Country | Estados Unidos |
| Source type | Oficial |
| Access | Web + API |
| Cost | Gratuito |
| Search method | Busca nativa |
| Last verified | 2026-12-27 |
| URL | extraída do link do nome |
| File | `sources/global-registries.md` |

Vocabulário do catálogo:

- **Category:** Corporate Registry, Corporate Research, Procurement Intelligence, Public Records,
  Brand Intelligence, Sector Intelligence, Document Platform, Research Repository, Search Engine,
  Technical OSINT, Social Platform, Arquivo histórico.
- **Tipo de fonte:** Oficial, Agregador, Plataforma, Mecanismo de busca, Comercial, Arquivo público,
  Serviço técnico, Plataforma comunitária, Documentação oficial.
- **Acesso:** Web, API, Web + API, Web + Download.
- **Custo:** Gratuito, Freemium, Pago, Gratuito (chave), Gratuito (token).
- **Regra do projeto:** agregador (OpenCorporates, Pappers, sites de CNPJ, Crunchbase) gera pista;
  a confirmação cita a fonte oficial da jurisdição.

## Mecanismos de busca: o que é documentado

A matriz completa está em [docs/search-engines.md](docs/search-engines.md). Pontos práticos:

- `filetype:` é documentado no Google, **não** na página oficial do Brave; no Yandex usa-se `mime:`.
- Filtro de data: Google `before:`/`after:`; Yandex `date:>`; Bing sem operador documentado.
- Bing: `NOT`/`OR` precisam estar em maiúsculas e só os **10 primeiros termos** valem.
- Brave: operadores documentados como **experimentais**; `loc:`, `lang:` e `inpage:` constam no help.
- `site:` não cobre todo o domínio; ausência de resultado não prova ausência de exposição.

## Classificação de exposição

Preservada do desenho original e detalhada em [docs/evidence-handling.md](docs/evidence-handling.md):

| Estado | Critério |
|---|---|
| Informativo | Publicado de propósito (relatório anual, página institucional) |
| Exposição potencial | Indício de material interno acessível publicamente |
| Exposição confirmada | URL responde, metadados verificados, conteúdo interno presente |
| Exposição histórica | Só existe em arquivo (Wayback, Common Crawl) |

## Metodologia em uma tela

Escopo → Seeds → Coleta → Validação → Correlação → Classificação → Evidência → Relatório.
Detalhe, checklist de qualidade e exemplo aplicado em [docs/methodology.md](docs/methodology.md).

## Roadmap

| Fase | Entrega | Status |
|---|---|---|
| 1 | Expansão de fontes (documentos, BR, internacional, mecanismos) | Concluído |
| 2 | Technical OSINT (crt.sh, Shodan, RIPEstat, PeeringDB, BuiltWith, urlscan.io) | Concluído |
| 3 | Biblioteca modular (docs/, sources/, queries/) | Concluído |
| 4 | Qualidade e manutenção (IDs, datas de revisão, licença, catálogo) | Concluído |
| 5 | Expansão internacional por região e idioma | Em aberto |

## Uso responsável

Material educacional para pesquisa legítima e testes **autorizados**. Respeite leis, contratos,
termos de uso e a LGPD (Lei nº 13.709/2018). Não contorne autenticação, paywall ou controle de
acesso; não automatize consultas em ritmo agressivo. Leia [docs/responsible-use.md](docs/responsible-use.md)
antes de usar.

## Contribuindo

Sugestões de consultas e fontes são bem-vindas: regras de ID, formato das tabelas e checklist
estão em [CONTRIBUTING.md](CONTRIBUTING.md).

## Licença

MIT — veja [LICENSE](LICENSE).
