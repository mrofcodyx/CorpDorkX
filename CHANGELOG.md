# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/). Este projeto segue
versionamento semântico simplificado para conteúdo (`0.x`).

## [0.2.0] - 2026-12-27

Reestruturação do repositório de documento único para biblioteca modular, com expansão de fontes
e consultas.

### Added

- Estrutura modular: `docs/`, `sources/`, `queries/`, `assets/`, `.github/`.
- `docs/methodology.md` — processo de 8 fases (escopo → relatório), checklist de qualidade e exemplo
  aplicado.
- `docs/search-engines.md` — matriz de operadores por mecanismo com status Documentado /
  Experimental / Não documentado, baseada nas páginas oficiais de Google, Bing, Brave e Yandex.
- `docs/evidence-handling.md` — modelo de evidência, classificação de exposição e estrutura de
  armazenamento.
- `docs/responsible-use.md` — escopo, LGPD, limites de coleta e protocolo de exposição acidental.
- Fontes: `sources/brazilian-sources.md`, `sources/global-registries.md`,
  `sources/document-platforms.md`, `sources/search-engines.md`, `sources/technical-osint.md`,
  `sources/social-platforms.md` — 73 fontes com tabela padronizada de 8 campos e data de
  verificação.
- `sources/catalog.csv` — catálogo legível por máquina, exportado das tabelas de `sources/`.
- Consultas com identificador único (217 no total): `DOC` (42), `CORP-GL` (31), `CORP-BR` (31),
  `PUB` (29), `TECH` (21), `SOC` (22), `NET` (19), `EXP` (22).
- Plataformas documentais novas em `DOC`: SlideShare, Calaméo, AnyFlip, Yumpu, Zenodo, Figshare.
- Registros brasileiros em `PUB`: Receita Federal (CNPJ), PNCP, Portal da Transparência,
  CVM (dados abertos e RAD/IPE), INPI, ANEEL, Mapa de Empresas, Compras.gov.br, JUCESP, B3, Bacen,
  ANS, ANVISA.
- Registros internacionais em `PUB`: SEC EDGAR (inclui EFTS), Companies House, OpenCorporates,
  GLEIF, TED, SAM.gov, Pappers, Unternehmensregister, ASIC Connect, SEDAR+, Crunchbase.
- Technical OSINT em `NET`: crt.sh, Shodan, RIPEstat, PeeringDB, BuiltWith, urlscan.io, com padrões
  de URL/API de uso passivo.
- `README_EN.md` — versão em inglês.
- `LICENSE` (MIT), `CONTRIBUTING.md`, `CHANGELOG.md`.
- `.github/ISSUE_TEMPLATE/` — formulários de issue para consulta, fonte e correção.

### Changed

- `README.md` reescrito como hub da biblioteca; banner em `assets/banner.svg`, centralizado e com
  texto alternativo descritivo.
- `README.md` e `README_EN.md` sem a seção de árvore de diretórios: a navegação fica pelas tabelas de
  fontes, consultas e pelo guia "Comece por aqui".
- Tabela de operadores "Suporte: Todos" substituída por matriz documentada por mecanismo.
- Consultas existentes preservadas e renumeradas para o esquema de IDs.
- Seção de uso responsável e classificação de exposição (potencial, histórica, confirmada)
  preservadas e detalhadas em `docs/`.

### Fixed

- 4Shared: o caminho legado `4shared.com/office` foi descontinuado; consultas migradas para
  `site:4shared.com` e marcadas como legado.
- Yandex: referências atualizadas para as páginas atuais de documentação de operadores
  (`/support/search/en/query-language/...`).
### Removed

- `scripts/` (gerador do catálogo e validador), workflow de CI, `.lycheeignore` e
  `.markdownlint-cli2.jsonc`.
- Seções de *Notas de verificação* dos arquivos em `sources/` e menções a sessões de teste nos
  documentos; permanecem apenas a coluna `Última verificação` e as orientações de uso.

## [0.1.0] - 2026-12-27

### Added

- `README.md` inicial com 12 seções: sobre, uso responsável e escopo, sintaxe rápida, plataformas de
  documentos (DocDroid, Scribd, SlideServe, Speaker Deck, 4Shared Office, PDFCoffee), dorks
  empresariais globais e Brasil, SOCMINT, exposição documental em domínio autorizado, workflow de
  coleta e validação, modelo de evidência, referências e contribuição.
