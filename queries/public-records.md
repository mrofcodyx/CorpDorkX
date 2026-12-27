# Consultas — registros públicos e compras (prefixo `PUB`)

Atalhos de descoberta para registros oficiais. Para investigação estruturada, use a busca nativa ou
a API da própria instituição ([sources/brazilian-sources.md](../sources/brazilian-sources.md),
[sources/global-registries.md](../sources/global-registries.md)).

Placeholders: `<RAZÃO SOCIAL>`, `<CNPJ>`, `<EMPRESA>`, `<MARCA>`, `<COMPANY>`, `<DOMAIN>`.

## Brasil — registros institucionais

| ID | Consulta | Finalidade |
|---|---|---|
| PUB-001 | `site:pncp.gov.br "<RAZÃO SOCIAL>"` | Contratações públicas no PNCP por razão social |
| PUB-002 | `site:pncp.gov.br "<CNPJ>"` | Contratações públicas no PNCP por CNPJ |
| PUB-003 | `site:portaldatransparencia.gov.br "<CNPJ>"` | Contratos e favores no Portal da Transparência |
| PUB-004 | `site:portaldatransparencia.gov.br "<RAZÃO SOCIAL>" (sanção OR CEIS OR CNEP)` | Sanções administrativas |
| PUB-005 | `site:gov.br/receitafederal "<RAZÃO SOCIAL>"` | Atos e dados da Receita Federal |
| PUB-006 | `site:gov.br/receitafederal "<CNPJ>"` | Atos da Receita por CNPJ |
| PUB-007 | `site:dados.cvm.gov.br "<EMPRESA>"` | Dados abertos da CVM |
| PUB-008 | `site:gov.br/cvm "<EMPRESA>" (documentos OR comunicados)` | Documentos e comunicados CVM |
| PUB-009 | `site:gov.br/inpi "<MARCA>"` | Marcas e propriedade industrial no INPI |
| PUB-010 | `site:dadosabertos.aneel.gov.br "<EMPRESA>"` | Agentes do setor elétrico (ANEEL) |
| PUB-011 | `site:dadosabertos.compras.gov.br "<EMPRESA>"` | Fornecedores em compras federais |
| PUB-012 | `site:gov.br/empresas-e-negocios "<EMPRESA>"` | Mapa de Empresas e atos empresariais |
| PUB-013 | `site:gov.br "<RAZÃO SOCIAL>" ("pregão" OR "dispensa de licitação") filetype:pdf` | Editais e dispensas publicados |
| PUB-014 | `site:jucesp.sp.gov.br "<EMPRESA>"` | Atos na Junta Comercial de São Paulo |
| PUB-015 | `site:gov.br/ans "<EMPRESA>"` | Operadoras e atos da ANS |
| PUB-016 | `site:gov.br/anvisa "<EMPRESA>"` | Licenças e atos da ANVISA |
| PUB-017 | `site:bcb.gov.br "<EMPRESA>"` | Atos e autorizações do Banco Central |

Para outras juntas comerciais estaduais, troque o domínio (`jucesp.sp.gov.br`) pelo portal da junta
do estado em que a empresa foi registrada (confirmado pelo NIRE).

## Global — registros empresariais e contratações

| ID | Consulta | Finalidade |
|---|---|---|
| PUB-018 | `site:sec.gov/Archives/edgar/data "<COMPANY>"` | Documentos arquivados na SEC (EDGAR) |
| PUB-019 | `site:sec.gov "<COMPANY>" (10-K OR 20-F OR 8-K) filetype:htm` | Formulários usuais da SEC |
| PUB-020 | `site:find-and-update.company-information.service.gov.uk "<COMPANY>"` | Companies House (Reino Unido) |
| PUB-021 | `site:opencorporates.com/companies "<COMPANY>"` | OpenCorporates (agregador, 145+ jurisdições) |
| PUB-022 | `site:gleif.org "<COMPANY>"` | GLEIF / LEI |
| PUB-023 | `site:ted.europa.eu "<COMPANY>"` | Contratações públicas da União Europeia (TED) |
| PUB-024 | `site:sam.gov "<COMPANY>"` | Cadastro federal dos EUA (SAM.gov) |
| PUB-025 | `site:pappers.fr "<COMPANY>"` | Registro francês (agregador Pappers) |
| PUB-026 | `site:unternehmensregister.de "<COMPANY>"` | Registro empresarial alemão |
| PUB-027 | `site:connectonline.asic.gov.au "<COMPANY>"` | Registro australiano (ASIC) |
| PUB-028 | `site:sedarplus.ca "<COMPANY>"` | Documentos regulatórios do Canadá (SEDAR+) |
| PUB-029 | `site:crunchbase.com/organization "<COMPANY>"` | Crunchbase (agregador comercial) |

## Notas

- Para registros estruturados, prefira a busca nativa e a API da instituição: o `site:` depende do
  índice do motor e pode não retornar o registro mais recente.
- Agregador (OpenCorporates, Pappers, Crunchbase, sites de CNPJ) gera pista; a confirmação vem da
  fonte oficial da jurisdição.
- Sanções por nome têm homônimos: confirmar CNPJ, número do processo e órgão sancionador.
