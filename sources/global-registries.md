# Registros empresariais internacionais

Fontes de registro e contratação fora do Brasil. A distinção entre **fonte oficial** e **agregador**
é obrigatória no relatório: OpenCorporates agrega registros; SEC, Companies House, GLEIF e TED
publicam o registro da própria jurisdição.

| Nome | Categoria | País / Cobertura | Tipo de fonte | Acesso | Custo | Método de busca | Última verificação |
|---|---|---|---|---|---|---|---|
| [SEC EDGAR — Full-Text Search](https://www.sec.gov/edgar/search/) | Corporate Registry | Estados Unidos | Oficial | Web + API | Gratuito | Busca nativa | 2026-12-27 |
| [SEC EDGAR — Full-Text Search API (EFTS)](https://efts.sec.gov/LATEST/search-index?q=) | Corporate Registry | Estados Unidos | Oficial | API | Gratuito | API | 2026-12-27 |
| [Companies House — Find and update company information](https://find-and-update.company-information.service.gov.uk/) | Corporate Registry | Reino Unido | Oficial | Web + API | Gratuito | Busca nativa | 2026-12-27 |
| [Companies House — API](https://developer.company-information.service.gov.uk/) | Corporate Registry | Reino Unido | Oficial | API | Gratuito (chave) | API | 2026-12-27 |
| [OpenCorporates](https://opencorporates.com) | Corporate Registry | Internacional (145+ jurisdições) | Agregador | Web + API | Freemium | Busca nativa | 2026-12-27 |
| [GLEIF — LEI Search](https://search.gleif.org) | Corporate Registry | Internacional | Oficial | Web + API | Gratuito | Consulta por identificador | 2026-12-27 |
| [GLEIF — API](https://api.gleif.org/api/v1/lei-records) | Corporate Registry | Internacional | Oficial | API | Gratuito | API | 2026-12-27 |
| [TED — Tenders Electronic Daily](https://ted.europa.eu/en/) | Procurement Intelligence | União Europeia | Oficial | Web + API | Gratuito | Busca nativa | 2026-12-27 |
| [SAM.gov](https://sam.gov) | Procurement Intelligence | Estados Unidos | Oficial | Web + API | Gratuito (conta) | Busca nativa | 2026-12-27 |
| [Unternehmensregister](https://www.unternehmensregister.de) | Corporate Registry | Alemanha | Oficial (portal) | Web | Freemium | Busca nativa | 2026-12-27 |
| [Pappers](https://www.pappers.fr) | Corporate Registry | França | Agregador | Web + API | Freemium | Busca nativa | 2026-12-27 |
| [Registro Imprese](https://www.registroimprese.it) | Corporate Registry | Itália | Oficial | Web | Freemium | Busca nativa | 2026-12-27 |
| [ASIC Connect](https://connectonline.asic.gov.au) | Corporate Registry | Austrália | Oficial | Web | Freemium | Consulta por identificador | 2026-12-27 |
| [SEDAR+](https://www.sedarplus.ca) | Corporate Research | Canadá | Oficial | Web | Gratuito | Busca nativa | 2026-12-27 |
| [Crunchbase](https://www.crunchbase.com) | Corporate Research | Internacional | Agregador | Web | Freemium | Busca nativa | 2026-12-27 |

## Como usar

### SEC EDGAR (Estados Unidos)

- Documentos de companhias com registro na SEC: 10-K, 10-Q, 8-K, S-1, DEF 14A, formulários
  estrangeiros 20-F/6-K.
- **Full-Text Search** (`efts.sec.gov`) cobre documentos a partir de 2001; a busca por empresa usa
  o CIK.
- Consultas por dork entram pelo caminho de arquivo: `site:sec.gov/Archives/edgar/data/<COMPANY>`.
- A SEC exige `User-Agent` identificável em acessos automatizados; requisições sem contato são
  bloqueadas (HTTP 403).

### Companies House (Reino Unido)

- Registro oficial de empresas do UK: contas anuais, pessoas com controle significativo (PSC),
  oficiais, endereço registrado, histórico de nomes.
- API gratuita com chave para desenvolvedores; limite de requisições por minuto documentado.
- PSC e oficiais são dados de pessoas naturais: aplicar minimização.

### OpenCorporates (agregador)

- Cobertura declarada de mais de 145 jurisdições. Útil para descoberta e comparação, e para
  identificar o número de registro em cada país antes de consultar a fonte oficial.
- Acesso gratuito limitado; API e exportações são comerciais. Dados podem estar defasados.

### GLEIF (identificadores globais)

- LEI (Legal Entity Identifier) — identificador padronizado ISO 17442 com dados de referência da
  entidade e do seu relacionamento societário (relações pai/filho declaradas).
- API pública sem chave (`api.gleif.org`). Bom ponto de partida para grupos multinacionais: o LEI
  conecta subsidiárias a uma matriz.

### TED (União Europeia)

- Anúncios de contratação pública acima dos limiares europeus, com dados estruturados de
  contratante, contratado, objeto e valor.
- A busca pública cobre o diário eletrônico; a API exige chave de acesso (gratuita).

### SAM.gov (Estados Unidos)

- Cadastro de entidades que contratam com o governo federal (UEI), exclusões e oportunidades.
- Requer conta gratuita para algumas consultas; a API pública tem chave própria.
