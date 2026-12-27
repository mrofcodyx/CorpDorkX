# Consultas — SOCMINT institucional (prefixo `SOC`)

Presença pública de organizações, marcas e perfis profissionais em plataformas sociais e
comunidades. SOCMINT aqui é a leitura de conteúdo publicado voluntariamente — o foco é a presença
institucional, não a vigilância de pessoas.

Placeholders: `<COMPANY>`, `<BRAND>`, `<GITHUB_ORG>`.

## LinkedIn — páginas, publicações e vagas

| ID | Consulta | Finalidade |
|---|---|---|
| SOC-001 | `site:linkedin.com/company "<COMPANY>"` | Página institucional no LinkedIn |
| SOC-002 | `site:linkedin.com "<COMPANY>" (posts OR publicações)` | Publicações da empresa |
| SOC-003 | `site:linkedin.com/jobs "<COMPANY>"` | Vagas publicadas |
| SOC-004 | `site:linkedin.com "<COMPANY>" (engineering OR technology OR careers)` | Conteúdo técnico e de carreira |
| SOC-005 | `site:linkedin.com/posts "<COMPANY>" (launch OR product OR event OR partnership)` | Lançamentos, produtos e parcerias |
| SOC-006 | `site:linkedin.com/jobs "<COMPANY>" (security OR cloud OR infrastructure)` | Vagas com pistas de stack |

## X / Twitter, Instagram, Facebook e YouTube

| ID | Consulta | Finalidade |
|---|---|---|
| SOC-007 | `site:x.com "<COMPANY>"` | Perfil e menções no X |
| SOC-008 | `site:x.com "<COMPANY>" (launch OR announcement OR update)` | Comunicados no X |
| SOC-009 | `site:twitter.com "<COMPANY>" (event OR product OR partnership)` | Perfil legado no Twitter |
| SOC-010 | `site:instagram.com "<BRAND>" (official OR company OR product)` | Perfil de marca no Instagram |
| SOC-011 | `site:facebook.com "<COMPANY>" (official OR announcement OR event)` | Página no Facebook |
| SOC-012 | `site:youtube.com "<COMPANY>" (webinar OR keynote OR product OR conference)` | Canal e vídeos institucionais |

## Comunidades, notícias e repositórios

| ID | Consulta | Finalidade |
|---|---|---|
| SOC-013 | `site:reddit.com "<COMPANY>" (product OR service OR outage)` | Relatos de usuários sobre o serviço |
| SOC-014 | `site:github.com/<GITHUB_ORG>` | Organização oficial no GitHub |
| SOC-015 | `site:github.com/<GITHUB_ORG> (README OR documentation)` | Documentação pública da organização |
| SOC-016 | `site:glassdoor.com "<COMPANY>" (reviews OR salary)` | Contexto institucional agregado |
| SOC-017 | `site:slideshare.net "<COMPANY>" (conference OR meetup OR summit)` | Palestras e meetups |
| SOC-018 | `site:medium.com "<COMPANY>" (engineering OR architecture)` | Blog técnico no Medium |
| SOC-019 | `site:dev.to "<COMPANY>"` | Artigos técnicos de engenheiros |
| SOC-020 | `"<COMPANY>" ("press release" OR newsroom OR media)` | Comunicados e sala de imprensa |
| SOC-021 | `"<COMPANY>" (conference OR webinar OR keynote OR meetup)` | Eventos, palestras e webinars |
| SOC-022 | `"<COMPANY>" (changelog OR "release notes" OR "status page")` | Notas de versão e página de status |

## O que observar

- Comunicados oficiais, lançamentos, aquisições e parcerias.
- Mudanças públicas na oferta de produtos e serviços.
- Temas técnicos publicados pela equipe institucional.
- Vagas e competências descritas publicamente.
- Participação em eventos, palestras e webinars corporativos.
- Referências públicas a fornecedores e integrações.

## Notas

- Confirme se a conta é oficial: o link no site institucional é a prova mais direta.
- `site:glassdoor.com` é contexto agregado de ambiente de trabalho; não extrair nomes nem relatos
  individuais de funcionários.
- Conteúdo de redes sociais é afirmação da própria organização ou de terceiros — não é registro
  oficial. Cruzar com documentação e fontes primárias.
- Não transformar isso em coleta de rotina, localização, contatos privados ou dados pessoais de
  funcionários.
- Respeitar termos de uso das plataformas e a LGPD; conteúdo público não é consentimento.
