# Consultas — descoberta documental (prefixo `DOC`)

Consulta por plataforma de documentos, apresentações e repositórios de pesquisa.
Substitua `<COMPANY>` pelo nome comercial/razão social, `<BRAND>` por marca ou produto e `<EMPRESA>`
pelo nome em português. A lista de plataformas, com categoria e data de verificação, está em
[sources/document-platforms.md](../sources/document-platforms.md).

Sintaxe conforme a documentação oficial de cada motor; `filetype:` é documentado no Google e não no
help oficial do Brave — ver [docs/search-engines.md](../docs/search-engines.md).

## DocDroid

| ID | Consulta | Finalidade |
|---|---|---|
| DOC-001 | `site:docdroid.com "<COMPANY>"` | Descoberta inicial de documentos no DocDroid |
| DOC-002 | `site:docdroid.com "<COMPANY>" (brochure OR presentation OR "company profile")` | Perfil corporativo e brochuras |
| DOC-003 | `site:docdroid.com "<COMPANY>" (manual OR catalog OR report)` | Manuais, catálogos e relatórios |
| DOC-004 | `site:docdroid.com "<COMPANY>" filetype:pdf` | Restringir a PDF |

## Scribd

| ID | Consulta | Finalidade |
|---|---|---|
| DOC-005 | `site:scribd.com "<COMPANY>"` | Descoberta inicial no Scribd |
| DOC-006 | `site:scribd.com "<COMPANY>" ("annual report" OR brochure OR presentation)` | Relatórios anuais e apresentações |
| DOC-007 | `site:scribd.com "<COMPANY>" (catalog OR manual OR "case study")` | Catálogos, manuais e casos de sucesso |

## SlideServe

| ID | Consulta | Finalidade |
|---|---|---|
| DOC-008 | `site:slideserve.com "<COMPANY>"` | Descoberta inicial no SlideServe |
| DOC-009 | `site:slideserve.com "<COMPANY>" (corporate OR business OR strategy)` | Estratégia e negócios |
| DOC-010 | `site:slideserve.com "<COMPANY>" (product OR service OR technology)` | Produto, serviço e tecnologia |

## Speaker Deck

| ID | Consulta | Finalidade |
|---|---|---|
| DOC-011 | `site:speakerdeck.com "<COMPANY>"` | Descoberta inicial no Speaker Deck |
| DOC-012 | `site:speakerdeck.com "<COMPANY>" (engineering OR technology OR product)` | Apresentações técnicas |
| DOC-013 | `site:speakerdeck.com "<COMPANY>" (conference OR presentation OR roadmap)` | Conferências e roadmap |

## SlideShare

| ID | Consulta | Finalidade |
|---|---|---|
| DOC-014 | `site:slideshare.net "<COMPANY>"` | Descoberta inicial no SlideShare |
| DOC-015 | `site:slideshare.net "<COMPANY>" (corporate OR technology OR strategy)` | Estratégia e tecnologia corporativa |
| DOC-016 | `site:slideshare.net "<COMPANY>" (product OR roadmap OR "case study")` | Produto, roadmap e casos |

## Calaméo

| ID | Consulta | Finalidade |
|---|---|---|
| DOC-017 | `site:calameo.com "<COMPANY>"` | Descoberta inicial no Calaméo |
| DOC-018 | `site:calameo.com "<COMPANY>" (catalog OR brochure OR report)` | Catálogos, brochuras e relatórios |
| DOC-019 | `site:calameo.com "<COMPANY>" filetype:pdf` | Restringir a PDF |

## AnyFlip

| ID | Consulta | Finalidade |
|---|---|---|
| DOC-020 | `site:anyflip.com "<COMPANY>"` | Descoberta inicial no AnyFlip |
| DOC-021 | `site:anyflip.com "<COMPANY>" (manual OR catalog OR presentation)` | Manuais, catálogos e apresentações |
| DOC-022 | `site:anyflip.com "<COMPANY>" (brochure OR "annual report")` | Brochuras e relatórios |

## Yumpu

| ID | Consulta | Finalidade |
|---|---|---|
| DOC-023 | `site:yumpu.com "<COMPANY>"` | Descoberta inicial no Yumpu |
| DOC-024 | `site:yumpu.com "<COMPANY>" (brochure OR "annual report")` | Brochuras e relatórios anuais |
| DOC-025 | `site:yumpu.com "<COMPANY>" (catalog OR magazine OR "company profile")` | Catálogos, revistas e perfil |

## Zenodo

| ID | Consulta | Finalidade |
|---|---|---|
| DOC-026 | `site:zenodo.org "<COMPANY>"` | Descoberta inicial no Zenodo |
| DOC-027 | `site:zenodo.org "<COMPANY>" (report OR research OR presentation)` | Pesquisa, relatórios e apresentações |
| DOC-028 | `site:zenodo.org "<COMPANY>" filetype:pdf` | Restringir a PDF |

## Figshare

| ID | Consulta | Finalidade |
|---|---|---|
| DOC-029 | `site:figshare.com "<COMPANY>"` | Descoberta inicial no Figshare |
| DOC-030 | `site:figshare.com "<COMPANY>" (dataset OR publication)` | Datasets e publicações |
| DOC-031 | `site:figshare.com "<COMPANY>" (presentation OR report OR poster)` | Apresentações, relatórios e pôsteres |

## PDFCoffee

| ID | Consulta | Finalidade |
|---|---|---|
| DOC-032 | `site:pdfcoffee.com "<COMPANY>"` | Descoberta inicial no PDFCoffee |
| DOC-033 | `site:pdfcoffee.com "<COMPANY>" (manual OR report OR presentation)` | Manuais, relatórios e apresentações |
| DOC-034 | `site:pdfcoffee.com "<COMPANY>" (catalog OR "case study")` | Catálogos e casos |

## 4Shared (legado)

A área `/office` do 4Shared foi descontinuada (`/office.jsp` redireciona para a home). Consultas antigas com `site:4shared.com/office` devem ser reescritas sem o caminho.

| ID | Consulta | Finalidade |
|---|---|---|
| DOC-035 | `site:4shared.com "<COMPANY>" (brochure OR catalog OR presentation)` | Descoberta no 4Shared (sem o path legado) |
| DOC-036 | `site:4shared.com "<COMPANY>" filetype:pdf` | Restringir a PDF |

## Consultas combinadas (multi-plataforma)

| ID | Consulta | Finalidade |
|---|---|---|
| DOC-037 | `(site:docdroid.com OR site:scribd.com OR site:slideserve.com OR site:slideshare.net) "<COMPANY>"` | Varredura combinada em quatro plataformas |
| DOC-038 | `(site:speakerdeck.com OR site:pdfcoffee.com OR site:calameo.com OR site:anyflip.com) "<COMPANY>"` | Varredura combinada em quatro plataformas |
| DOC-039 | `(site:yumpu.com OR site:zenodo.org OR site:figshare.com OR site:docdroid.com) "<COMPANY>"` | Varredura combinada em quatro plataformas |
| DOC-040 | `("<COMPANY>" OR "<BRAND>") (brochure OR "company profile" OR presentation) filetype:pdf` | Material institucional em qualquer domínio |

## Termos em português

| ID | Consulta | Finalidade |
|---|---|---|
| DOC-041 | `("<EMPRESA>" OR "<MARCA>") (catálogo OR "apresentação institucional" OR folder) filetype:pdf` | Material institucional brasileiro |
| DOC-042 | `site:slideshare.net "<EMPRESA>" (institucional OR estratégia OR resultados)` | Apresentações institucionais em PT |

## Cuidados

- Autoria: uma apresentação ou catálogo em plataforma de upload livre pode ser de parceiro,
  integrador ou ex-funcionário. Confirmar perfil do autor e data.
- O mesmo arquivo em várias plataformas indica recirculação, não exposição independente.
- Material atrás de login/paywall (Scribd, Calaméo) não é exposição pública. Não contornar.
- Resultado é pista; a confirmação de vínculo com o alvo usa domínio, CNPJ/LEI ou documento oficial.
