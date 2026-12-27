# Consultas — pegada tecnológica (prefixo `TECH`)

Pistas de tecnologia publicadas pela própria organização: documentação, status page, vagas, blog
técnico, repositórios públicos e documentos compartilhados publicamente. É **indício**, não
confirmação de uso interno.

Placeholders: `<DOMAIN>`, `<COMPANY>`, `<GITHUB_ORG>`, `<PRODUCT>`.

## Documentação, status e conteúdo técnico

| ID | Consulta | Finalidade |
|---|---|---|
| TECH-001 | `site:<DOMAIN> (documentation OR docs OR developer OR api)` | Documentação e portal de desenvolvedor |
| TECH-002 | `site:<DOMAIN> (status OR "service status" OR uptime)` | Página de status (fornecedores de nuvem e serviços) |
| TECH-003 | `site:<DOMAIN> ("powered by" OR "built with" OR "hosted on")` | Tecnologias citadas em páginas do domínio |
| TECH-004 | `site:<DOMAIN> (careers OR jobs OR vagas) (SAP OR Salesforce OR Oracle OR TOTVS)` | ERP/CRM em vagas |
| TECH-005 | `site:<DOMAIN> (careers OR jobs OR vagas) (AWS OR Azure OR "Google Cloud")` | Nuvem em vagas |
| TECH-006 | `site:<DOMAIN> (careers OR jobs OR vagas) (Kubernetes OR Docker OR Terraform OR Ansible)` | Stack de plataforma em vagas |
| TECH-007 | `"<COMPANY>" (arquitetura OR "technology stack" OR "stack tecnológica")` | Arquitetura e stack citados |
| TECH-008 | `"<COMPANY>" (Snowflake OR Databricks OR BigQuery OR Redshift)` | Data platform citada |

## Repositórios e documentação pública

| ID | Consulta | Finalidade |
|---|---|---|
| TECH-009 | `site:builtwith.com "<DOMAIN>"` | Registro de tecnologias no BuiltWith |
| TECH-010 | `site:github.com/<GITHUB_ORG> (terraform OR ansible OR helm OR dockerfile)` | Infra como código público (confirmar owner) |
| TECH-011 | `site:github.com "<COMPANY>" (sdk OR api OR integration OR "case study")` | SDKs, integrações e casos |
| TECH-012 | `site:gitlab.com "<COMPANY>" (sdk OR docs OR terraform)` | Repositórios no GitLab |
| TECH-013 | `site:bitbucket.org "<COMPANY>" (docs OR wiki OR sdk)` | Repositórios no Bitbucket |
| TECH-014 | `site:stackoverflow.com "<COMPANY>" OR "<DOMAIN>"` | Menções em perguntas técnicas |
| TECH-015 | `site:postman.com "<COMPANY>"` | Coleções públicas de API |
| TECH-016 | `site:dev.to "<COMPANY>"` | Artigos técnicos de engenheiros |
| TECH-017 | `site:medium.com "<COMPANY>" (engineering OR architecture)` | Blog técnico no Medium |

## Documentos e wikis compartilhados publicamente

| ID | Consulta | Finalidade |
|---|---|---|
| TECH-018 | `site:docs.google.com "<COMPANY>"` | Documentos públicos no Google Docs |
| TECH-019 | `site:docs.google.com/spreadsheets "<COMPANY>"` | Planilhas públicas no Google Sheets |
| TECH-020 | `site:notion.site "<COMPANY>"` | Páginas públicas no Notion |
| TECH-021 | `site:trello.com "<COMPANY>" (roadmap OR backlog)` | Quadros públicos de roadmap |

## Notas

- Vagas e blog técnico descrevem a **intenção** e o **histórico** da organização; não provam o
  ambiente atual. Classifique como indício.
- `site:docs.google.com` e `site:notion.site` retornam conteúdo compartilhado como "qualquer pessoa
  com o link". Se aparecer material interno, aplicar o protocolo de exposição acidental
  ([docs/evidence-handling.md](../docs/evidence-handling.md)) e não compartilhar o conteúdo.
- Confirme o owner em qualquer repositório antes de atribuir ao alvo.
