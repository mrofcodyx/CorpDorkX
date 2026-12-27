# Consultas — Brasil (prefixo `CORP-BR`)

Placeholders: `<EMPRESA>` nome fantasia ou razão social, `<RAZÃO SOCIAL>` razão social exata,
`<CNPJ>`, `<MARCA>`, `<DOMAIN>`.

Fontes oficiais estruturadas (CNPJ, PNCP, Transparência, CVM, INPI, ANEEL) estão em
[queries/public-records.md](public-records.md) e [sources/brazilian-sources.md](../sources/brazilian-sources.md).

## 6.1 Documentos institucionais e comerciais

| ID | Consulta | Finalidade |
|---|---|---|
| CORP-BR-001 | `"<EMPRESA>" ("apresentação institucional" OR "perfil corporativo")` | Perfil institucional |
| CORP-BR-002 | `"<EMPRESA>" (catálogo OR portfólio OR folder) filetype:pdf` | Catálogo e portfólio |
| CORP-BR-003 | `"<EMPRESA>" ("relatório anual" OR "relatório de sustentabilidade") filetype:pdf` | Relatórios anuais |
| CORP-BR-004 | `"<EMPRESA>" (manual OR especificação OR "ficha técnica") filetype:pdf` | Material técnico |
| CORP-BR-005 | `"<EMPRESA>" (fornecedor OR parceiro OR distribuidor)` | Rede de fornecedores e parceiros |

## 6.2 Licitações, contratos e compras públicas

| ID | Consulta | Finalidade |
|---|---|---|
| CORP-BR-006 | `site:gov.br "<EMPRESA>" (licitação OR pregão OR edital)` | Participação em licitações |
| CORP-BR-007 | `site:gov.br "<EMPRESA>" (contrato OR "termo de referência") filetype:pdf` | Contratos e termos de referência |
| CORP-BR-008 | `site:gov.br "<EMPRESA>" ("ata de registro de preços" OR adjudicação OR homologação)` | Atas e homologações |
| CORP-BR-009 | `"<EMPRESA>" ("compras públicas" OR "processo administrativo")` | Contexto de contratação pública |

Essas consultas localizam registros publicados por órgãos públicos. Confirme a origem e a data no
portal oficial (PNCP, Portal da Transparência) antes de tratar como evidência; a dork é atalho.

**Armadilha comum:** portais do `gov.br` retornam documentos de *outras* empresas que apenas
**mencionam** `<EMPRESA>` — como fornecedora, concorrente citada em parecer, ou parte em um contrato
de terceiro. Um match de string não é uma relação. Antes de registrar, confirme o **vínculo
jurídico** (contratante/contratada, CNPJ, objeto do contrato, data) no documento ou no portal
oficial da licitação. Não trate menção como vínculo.

## 6.3 Privacidade, segurança e conformidade

| ID | Consulta | Finalidade |
|---|---|---|
| CORP-BR-010 | `"<EMPRESA>" ("política de privacidade" OR "aviso de privacidade")` | Política e aviso de privacidade |
| CORP-BR-011 | `"<EMPRESA>" ("proteção de dados" OR encarregado OR DPO)` | Encarregado e programa de privacidade |
| CORP-BR-012 | `"<EMPRESA>" ("LGPD" OR "Lei Geral de Proteção de Dados") filetype:pdf` | Material sobre LGPD |
| CORP-BR-013 | `site:<DOMAIN> (privacidade OR segurança OR compliance)` | Páginas de privacidade e compliance |
| CORP-BR-014 | `site:<DOMAIN> ("canal de denúncias" OR "código de ética" OR integridade)` | Integridade e canal de denúncias |
| CORP-BR-015 | `"<EMPRESA>" ("ISO 27001" OR "ISO 27701" OR "PCI DSS")` | Certificações declaradas |
| CORP-BR-016 | `"<EMPRESA>" ("código de ética" OR "código de conduta") filetype:pdf` | Códigos internos publicados |
| CORP-BR-017 | `"<EMPRESA>" ("contrato social" OR "alteração contratual") filetype:pdf` | Atos societários publicados |

## 6.4 Tecnologia e fornecedores no mercado brasileiro

| ID | Consulta | Finalidade |
|---|---|---|
| CORP-BR-018 | `"<EMPRESA>" (AWS OR Azure OR "Google Cloud") (vagas OR tecnologia OR engenharia)` | Nuvem em vagas e conteúdo público |
| CORP-BR-019 | `"<EMPRESA>" (SAP OR TOTVS OR Salesforce OR Oracle) (vagas OR integração)` | ERP/CRM citados publicamente |
| CORP-BR-020 | `"<EMPRESA>" (ERP OR CRM OR "infraestrutura de TI")` | Sistemas citados em material público |
| CORP-BR-021 | `site:linkedin.com/jobs "<EMPRESA>" (cloud OR segurança OR infraestrutura)` | Vagas com pistas de stack |
| CORP-BR-022 | `"<EMPRESA>" ("blog técnico" OR engenharia OR arquitetura)` | Blog técnico e arquitetura |
| CORP-BR-023 | `site:github.com "<EMPRESA>"` | Repositórios que citam a empresa (confirmar owner) |

Trate resultados de vagas e materiais de marketing como pistas de contexto, não como confirmação
técnica do ambiente.

## 6.5 Pesquisa em domínios públicos brasileiros

| ID | Consulta | Finalidade |
|---|---|---|
| CORP-BR-024 | `site:gov.br "<EMPRESA>" filetype:pdf` | Documentos em portais do governo |
| CORP-BR-025 | `site:edu.br "<EMPRESA>" (projeto OR parceria OR estudo)` | Parcerias acadêmicas e projetos |
| CORP-BR-026 | `site:org.br "<EMPRESA>" (relatório OR parceria OR evento)` | Relatórios e eventos de terceiros |
| CORP-BR-027 | `site:jus.br "<EMPRESA>"` | Processos e atos judiciais (só com finalidade legítima e escopo definido) |

Ao pesquisar portais públicos, evite coletar ou compilar dados pessoais de terceiros. Prefira
informações institucionais e registros relacionados à pessoa jurídica.

## 6.6 Presença institucional e estrutura

| ID | Consulta | Finalidade |
|---|---|---|
| CORP-BR-028 | `site:<DOMAIN> (institucional OR governança OR "quem somos")` | Páginas institucionais |
| CORP-BR-029 | `"<EMPRESA>" ("fato relevante" OR "comunicado ao mercado")` | Comunicados ao mercado |
| CORP-BR-030 | `"<RAZÃO SOCIAL>" "<CNPJ>"` | Correlação razão social + CNPJ |
| CORP-BR-031 | `"<EMPRESA>" (filial OR unidade OR "centro de distribuição" OR planta)` | Unidades, plantas e CDs |

## Notas

- Homônimos são frequentes: confirmar por CNPJ, endereço ou domínio antes de atribuir resultado.
- Para grupos com várias unidades, pesquise nomes de subsidiárias e empresas do grupo **somente**
  quando estiverem no escopo.
- Documentos de `gov.br` podem ter WAF para clientes não interativos; acessar pelo navegador.
