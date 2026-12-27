# Consultas — infraestrutura e exposição técnica passiva (prefixo `NET`)

Padrões de consulta para fontes públicas de infraestrutura: Certificate Transparency, Shodan,
RIPEstat, PeeringDB, BuiltWith e urlscan.io. **Uso passivo**: consulta a índice/registro público.
Não interagir com o ativo do alvo (nada de varredura, login ou scan submetido sem autorização).

Placeholders: `<DOMAIN>` domínio raiz ou subdomínio autorizado, `<COMPANY>` nome da organização,
`<ASN>`, `<IP>`, `<CRAWL-ID>`.

## Certificate Transparency — crt.sh

| ID | Consulta | Finalidade |
|---|---|---|
| NET-001 | `https://crt.sh/?q=%25.<DOMAIN>&output=json` | Todos os certificados e nomes do domínio (JSON) |
| NET-002 | `https://crt.sh/?q=%25.<DOMAIN>&exclude=expired` | Somente certificados não expirados |
| NET-003 | `site:crt.sh "<DOMAIN>"` | Menção ao domínio em registros do crt.sh |

## Shodan

| ID | Consulta | Finalidade |
|---|---|---|
| NET-004 | `https://www.shodan.io/search?query=hostname:<DOMAIN>` | Hosts indexados com o domínio |
| NET-005 | `https://www.shodan.io/search?query=ssl:"<DOMAIN>"` | Certificados TLS contendo o domínio |
| NET-006 | `https://www.shodan.io/search?query=org:"<COMPANY>"` | Faixa/organização registrada no Shodan |
| NET-007 | `https://www.shodan.io/search?query=http.title:"<COMPANY>"` | Título de página com o nome da organização |

## RIPEstat — roteamento e ASN

| ID | Consulta | Finalidade |
|---|---|---|
| NET-008 | `https://stat.ripe.net/data/prefix-overview/data.json?resource=<ASN>` | Prefixos anunciados pelo ASN |
| NET-009 | `https://stat.ripe.net/data/asn-neighbours/data.json?resource=<ASN>` | Vizinhos de roteamento do ASN |
| NET-010 | `https://stat.ripe.net/data/whois/data.json?resource=<ASN>` | Objetos WHOIS do ASN/prefixo |
| NET-011 | `https://stat.ripe.net/data/routing-status/data.json?resource=<IP\|prefixo>` | Estado e histórico de anúncio |

## PeeringDB

| ID | Consulta | Finalidade |
|---|---|---|
| NET-012 | `https://www.peeringdb.com/api/net?asn=<ASN>` | Rede, IXPs e colocation (JSON) |
| NET-013 | `https://www.peeringdb.com/search?q=<COMPANY>` | Busca de redes e organizações |

## BuiltWith

| ID | Consulta | Finalidade |
|---|---|---|
| NET-014 | `https://builtwith.com/<DOMAIN>` | Tecnologias declaradas no site |
| NET-015 | `site:builtwith.com "<DOMAIN>"` | Listagens indexadas de tecnologias |

## urlscan.io

| ID | Consulta | Finalidade |
|---|---|---|
| NET-016 | `https://urlscan.io/api/v1/search/?q=domain:<DOMAIN>` | Scans públicos que incluem o domínio (JSON) |
| NET-017 | `https://urlscan.io/api/v1/search/?q=page.domain:<DOMAIN>` | Scans cujo domínio da página é o alvo |
| NET-018 | `https://urlscan.io/api/v1/search/?q=domain:<DOMAIN> AND filename:pdf` | Documentos PDF observados em scans públicos |
| NET-019 | `site:urlscan.io "<DOMAIN>"` | Páginas de resultado indexadas |

## Notas

- urlscan: **consultar o índice é passivo**; submeter um novo scan é interação ativa e só no escopo
  autorizado.
- Shodan: consultar o índice é passivo; não conectar nem "verificar" hosts encontrados.
- Certificate Transparency mostra o **histórico** de nomes em certificados; um subdomínio pode não
  existir mais. Confirmar antes de afirmar presença.
- Nomes de domínio e ASN são ativos organizacionais; dados de IP residencial ou de contato de NOC
  são dados pessoais quando identificam pessoa natural.
- API de PeeringDB e RIPEstat é pública e gratuita; Shodan, BuiltWith e urlscan têm limites no plano
  gratuito.
