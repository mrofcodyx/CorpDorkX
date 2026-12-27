# Fontes técnicas passivas

Fontes públicas de infraestrutura e tecnologia. São **passivas**: leem registros públicos
(certificados, dados de roteamento, metadados indexados). Não fazem varredura no ativo.

| Nome | Categoria | País / Cobertura | Tipo de fonte | Acesso | Custo | Método de busca | Última verificação |
|---|---|---|---|---|---|---|---|
| [crt.sh](https://crt.sh) | Technical OSINT | Global | Serviço técnico | Web + API | Gratuito | Consulta por identificador | 2026-12-27 |
| [Shodan](https://www.shodan.io) | Technical OSINT | Global | Comercial | Web + API | Freemium | Busca nativa | 2026-12-27 |
| [RIPEstat (RIPE NCC)](https://stat.ripe.net) | Technical OSINT | Global | Oficial (RIR) | Web + API | Gratuito | API | 2026-12-27 |
| [PeeringDB](https://www.peeringdb.com) | Technical OSINT | Global | Plataforma comunitária | Web + API | Gratuito | Busca nativa | 2026-12-27 |
| [BuiltWith](https://builtwith.com) | Technical OSINT | Global | Comercial | Web + API | Freemium | Busca nativa | 2026-12-27 |
| [urlscan.io](https://urlscan.io) | Technical OSINT | Global | Plataforma | Web + API | Freemium | Busca nativa | 2026-12-27 |
| [Wayback Machine](https://web.archive.org) | Arquivo histórico | Global | Arquivo público | Web + API | Gratuito | Consulta por identificador | 2026-12-27 |
| [Common Crawl Index](https://index.commoncrawl.org) | Arquivo histórico | Global | Arquivo público | Web + API | Gratuito | Consulta por identificador | 2026-12-27 |

## Como usar

### crt.sh — Certificate Transparency

- Consulta registros públicos de certificados: nomes de domínio e subdomínios que apareceram em
  certificados emitidos.
- URL de consulta: `https://crt.sh/?q=%25.<DOMAIN>&output=json` (`%` é curinga).
- Diz respeito ao **passado** — certificados expirados apontam subdomínios que podem ainda existir.
- Nomes em certificados são pistas de inventário; confirmar com DNS/urlscan quando autorizado.

### Shodan

- Indexa metadados de serviços expostos na Internet (banners, TLS, título de página).
- Filtros úteis: `org:"<COMPANY>"`, `hostname:<DOMAIN>`, `ssl:"<DOMAIN>"`, `http.title:`.
- Uso passivo: consulta ao índice, não contato com o alvo. Não interagir com os hosts encontrados.

### RIPEstat (RIPE NCC)

- Dados públicos de IP, ASN, prefixos, roteamento e histórico de anúncios.
- API: `https://stat.ripe.net/data/prefix-overview/data.json?resource=<ASN|prefixo>`.
- Útil para mapear a rede anunciada do escopo e detectar mudanças de ASN/prefixo ao longo do tempo.

### PeeringDB

- Rede de provedores, pontos de troca (IXPs), colocation e contatos de NOC publicados por cada rede.
- API: `https://www.peeringdb.com/api/net?asn=<ASN>`.
- Serve para contextualizar a infraestrutura pública; o registro é auto-declarado pela própria rede.

### BuiltWith

- Identifica tecnologias declaradas no site: CMS, analytics, e-commerce, frameworks.
- Leitura de conjunto (tecnologia usada em escala de site público); não confirma instalação
  interna nem versão. Plano gratuito limitado.

### urlscan.io

- Registros públicos de carga de páginas: recursos, domínios de terceiros, certificados, servidores.
- API: `https://urlscan.io/api/v1/search/?q=domain:<DOMAIN>` — consulta o índice de scans feitos.
- Submeter um scan novo é **interação ativa** com um site; só no escopo autorizado.

### Wayback Machine e Common Crawl

- Ver [queries/exposure-review.md](../queries/exposure-review.md) para o uso como fonte secundária.
- Wayback: `https://web.archive.org/web/*/<DOMAIN>/*`.
- Common Crawl: `https://index.commoncrawl.org/` — consulta por URL/domínio no índice mensal.

## Limites

- Todos os serviços desta página dependem de dado indexado/declarado e podem estar incompletos ou
  defasados.
- Nenhuma destas consultas substitui a confirmação no ativo dentro do escopo autorizado.
- Não usar para ampliar a coleta a pessoas (proprietários de IP residencial, contatos de NOC).
