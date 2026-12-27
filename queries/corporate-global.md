# Consultas — perfil corporativo global (prefixo `CORP-GL`)

Placeholders: `<COMPANY>` nome comercial, `<DOMAIN>` domínio oficial, `<BRAND>` marca ou produto,
`<GITHUB_ORG>` organização no GitHub.

As consultas abaixo são de **descoberta**. Registros estruturados (SEC, Companies House, GLEIF,
TED, SAM.gov) estão em [queries/public-records.md](public-records.md).

## 5.1 Perfil corporativo e materiais institucionais

| ID | Consulta | Finalidade |
|---|---|---|
| CORP-GL-001 | `"<COMPANY>" ("company profile" OR "corporate overview" OR "about us")` | Perfil institucional |
| CORP-GL-002 | `"<COMPANY>" (brochure OR "press kit" OR "media kit") filetype:pdf` | Brochura, press kit, media kit |
| CORP-GL-003 | `"<COMPANY>" ("annual report" OR "investor presentation" OR "financial results")` | Relatórios e resultados |
| CORP-GL-004 | `"<COMPANY>" ("sustainability report" OR ESG OR "impact report") filetype:pdf` | Sustentabilidade e ESG |
| CORP-GL-005 | `"<COMPANY>" ("brand guidelines" OR "brand book" OR "visual identity")` | Identidade e diretriz de marca |

## 5.2 Produtos, serviços e documentação pública

| ID | Consulta | Finalidade |
|---|---|---|
| CORP-GL-006 | `site:<DOMAIN> (products OR services OR solutions)` | Catálogo público |
| CORP-GL-007 | `site:<DOMAIN> (documentation OR docs OR support OR help)` | Documentação e suporte |
| CORP-GL-008 | `site:<DOMAIN> (API OR developers OR integrations)` | Integrações e APIs |
| CORP-GL-009 | `"<COMPANY>" (datasheet OR whitepaper OR "technical brief") filetype:pdf` | Material técnico de produto |
| CORP-GL-010 | `"<BRAND>" (manual OR datasheet OR specification) filetype:pdf` | Manual e especificação de produto |

## 5.3 Fornecedores, parceiros e cadeia de negócio

| ID | Consulta | Finalidade |
|---|---|---|
| CORP-GL-011 | `"<COMPANY>" (supplier OR vendor OR partner OR distributor)` | Relação de fornecedores e parceiros |
| CORP-GL-012 | `"<COMPANY>" ("supplier code of conduct" OR "vendor requirements")` | Política de fornecedores |
| CORP-GL-013 | `"<COMPANY>" ("partner program" OR "technology partner" OR "channel partner")` | Programa de parceiros |
| CORP-GL-014 | `"<COMPANY>" ("request for proposal" OR RFP OR procurement)` | Editais e procurement privado |
| CORP-GL-015 | `"<COMPANY>" ("terms and conditions" OR "service agreement") filetype:pdf` | Termos e contratos-modelo |

## 5.4 Tecnologia e engenharia — fontes públicas

| ID | Consulta | Finalidade |
|---|---|---|
| CORP-GL-016 | `"<COMPANY>" ("engineering blog" OR "technical blog" OR architecture)` | Blog técnico e arquitetura |
| CORP-GL-017 | `"<COMPANY>" (AWS OR Azure OR "Google Cloud") (engineering OR careers)` | Pistas de nuvem em conteúdo público |
| CORP-GL-018 | `"<COMPANY>" (Kubernetes OR Docker OR Terraform) (engineering OR jobs)` | Pistas de stack em vagas e blog |
| CORP-GL-019 | `"<COMPANY>" (Okta OR "Microsoft Entra" OR "Google Workspace") (careers OR engineering)` | Pistas de identidade/SSO |
| CORP-GL-020 | `site:github.com/<GITHUB_ORG> <COMPANY>` | Organização no GitHub (confirmar owner) |

**Cuidado com GitHub:** `site:github.com/<ORG>` também retorna forks, mirrors, clones não oficiais e
repositórios pessoais de ex-funcionários. Confirme o **owner** do repositório e se a conta é a
oficial da empresa; repositórios sob `github.com/<ORG>` podem incluir contribuições da comunidade
que não refletem o ambiente interno.

## 5.5 Certificações, conformidade e segurança institucional

| ID | Consulta | Finalidade |
|---|---|---|
| CORP-GL-021 | `"<COMPANY>" ("ISO 27001" OR "ISO 27701" OR "SOC 2")` | Certificações declaradas |
| CORP-GL-022 | `"<COMPANY>" ("PCI DSS" OR "business continuity" OR "disaster recovery")` | Continuidade e pagamentos |
| CORP-GL-023 | `site:<DOMAIN> (security OR privacy OR compliance OR "trust center")` | Trust center e compliance |
| CORP-GL-024 | `site:<DOMAIN> ("security.txt" OR "responsible disclosure" OR "bug bounty")` | Divulgação responsável |
| CORP-GL-025 | `"<COMPANY>" ("privacy policy" OR "data protection" OR "privacy notice")` | Política de privacidade |

## 5.6 Presença internacional e publicações regulatórias

| ID | Consulta | Finalidade |
|---|---|---|
| CORP-GL-026 | `"<COMPANY>" (subsidiary OR subsidiaries OR "global offices" OR headquarters)` | Subsidiárias e escritórios |
| CORP-GL-027 | `"<COMPANY>" (acquisition OR merger OR "press release")` | Aquisições e comunicados |
| CORP-GL-028 | `"<COMPANY>" ("public filing" OR "regulatory filing" OR "investor relations")` | Publicações regulatórias |
| CORP-GL-029 | `site:sec.gov "<COMPANY>"` | Documentos na SEC (atalho; ver PUB-018) |
| CORP-GL-030 | `"<COMPANY>" ("modern slavery statement" OR "tax strategy" OR "proxy statement")` | Divulgações obrigatórias UK/EUA |
| CORP-GL-031 | `"<COMPANY>" (webinar OR conference OR summit) (slides OR presentation) filetype:pdf` | Material de evento e palestra |

## Notas

- `site:sec.gov` é exemplo para os Estados Unidos. Para outra jurisdição, use o registro oficial
  correspondente (ver [sources/global-registries.md](../sources/global-registries.md)).
- Menção a fornecedor, tecnologia ou certificação é **indício** — não confirma uso no ambiente atual.
- Nomes de empresa são ambíguos entre jurisdições: confirmar por domínio, CIK, LEI ou número de registro.
- `site:` não cobre todo o domínio; rodar a consulta em dois mecanismos antes de concluir ausência.
