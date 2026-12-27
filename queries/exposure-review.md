# Consultas — revisão de exposição em domínio autorizado (prefixo `EXP`)

Para revisar **somente domínios pertencentes ao cliente ou explicitamente autorizados**. O objetivo é
identificar documentos que o próprio responsável talvez não pretendesse disponibilizar publicamente —
não explorar seu conteúdo.

Placeholders: `<DOMAIN>` domínio ou subdomínio autorizado, `<CRAWL-ID>` identificador da coleta do
Common Crawl.

## 8.1 Inventário por tipo de arquivo

| ID | Consulta | Finalidade |
|---|---|---|
| EXP-001 | `site:<DOMAIN> filetype:pdf` | Documentos PDF indexados |
| EXP-002 | `site:<DOMAIN> (filetype:xls OR filetype:xlsx OR filetype:csv)` | Planilhas indexadas |
| EXP-003 | `site:<DOMAIN> (filetype:doc OR filetype:docx)` | Documentos de texto |
| EXP-004 | `site:<DOMAIN> (filetype:ppt OR filetype:pptx)` | Apresentações |
| EXP-005 | `site:<DOMAIN> (filetype:pdf OR filetype:docx OR filetype:xlsx OR filetype:pptx)` | Documentos de escritório em uma consulta |
| EXP-006 | `site:<DOMAIN> (filetype:bak OR filetype:log OR filetype:sql OR filetype:old)` | Arquivos residuais/backups expostos |
| EXP-017 | `site:<DOMAIN> (filetype:zip OR filetype:rar OR filetype:7z)` | Arquivos compactados expostos |

## 8.2 Revisão por área institucional

| ID | Consulta | Finalidade |
|---|---|---|
| EXP-010 | `site:<DOMAIN> (downloads OR documents OR publications OR resources)` | Diretórios de download e publicações |
| EXP-011 | `site:<DOMAIN> (manual OR guide OR specification OR datasheet)` | Manuais, guias e fichas técnicas |
| EXP-012 | `site:<DOMAIN> (press OR media OR investor OR reports)` | Imprensa, investidores e relatórios |
| EXP-013 | `site:<DOMAIN> (partners OR suppliers OR procurement)` | Parceiros, fornecedores e compras |
| EXP-014 | `site:<DOMAIN> (inurl:download OR inurl:uploads OR inurl:files)` | Diretórios de upload e arquivos |

## 8.3 Sinais de material interno ou residual

| ID | Consulta | Finalidade |
|---|---|---|
| EXP-007 | `site:<DOMAIN> (intitle:index.of OR "directory listing")` | Listagem de diretório habilitada |
| EXP-008 | `site:<DOMAIN> ("uso interno" OR "confidencial" OR "internal use only" OR "draft") filetype:pdf` | Documentos marcados como internos |
| EXP-009 | `site:<DOMAIN> ("not for distribution" OR "proprietary and confidential")` | Documentos com restrição de circulação |
| EXP-015 | `site:<DOMAIN> ("ambiente de homologação" OR staging OR "teste")` | Ambientes de teste em índice público |
| EXP-016 | `site:<DOMAIN> ("preço" OR "proposta" OR "proposal" OR "orçamento") filetype:pdf` | Propostas e preços expostos |

## 8.4 Fontes secundárias — Wayback e Common Crawl

Documentos removidos do índice ao vivo frequentemente continuam disponíveis em arquivos históricos.
Use como fonte secundária, com as mesmas regras de escopo e de não-cópia.

| ID | Consulta | Finalidade |
|---|---|---|
| EXP-018 | `https://web.archive.org/web/*/<DOMAIN>/*` | Capturas históricas do domínio |
| EXP-019 | `https://web.archive.org/web/*/<DOMAIN>/*.pdf` | Capturas históricas de PDFs |
| EXP-020 | `https://web.archive.org/cdx/search/cdx?url=<DOMAIN>/*&output=json&limit=5000` | Índice de URLs históricas (Wayback CDX) |
| EXP-021 | `https://index.commoncrawl.org/collinfo.json` | Lista das coletas disponíveis no Common Crawl |
| EXP-022 | `https://index.commoncrawl.org/<CRAWL-ID>-index?url=<DOMAIN>/*&output=json` | URLs capturadas na coleta do Common Crawl |

- Wayback retorna capturas antigas de URLs que podem hoje estar protegidas por autenticação; **não**
  trate uma captura histórica como exposição atual. Registre a data da captura e classifique como
  exposição histórica, não como ativo vivo.
- Cadastre a consulta `EXP-021` → `EXP-022` na ordem, para usar um `CRAWL-ID` válido.

## 8.5 Como tratar um possível achado

1. Confirme que o domínio está no escopo e que o resultado é realmente relacionado ao cliente.
2. Registre URL, título, tipo de arquivo, data de consulta (UTC) e consulta utilizada.
3. Avalie apenas metadados e contexto suficiente para classificar a exposição.
4. Se houver indício de dados pessoais, credenciais, segredos, informações financeiras não públicas
   ou conteúdo interno: **não copie, não compartilhe e não faça download adicional**.
5. **Não tire screenshot do conteúdo sensível.** URL + código HTTP + título + tamanho + data já
   comprovam a exposição. Copiar o segredo para o entregável transforma o achado em vazamento do
   próprio teste.
6. Interrompa a análise do conteúdo sensível e notifique o contato designado pelo cliente.
7. Recomende revisão de permissões, remoção do índice e correção na origem — não apenas ocultação do
   resultado de busca.

## Notas

- `intitle:`, `inurl:` não constam no help oficial do Google; use como heurística e confirme no
  resultado. `filetype:` não é documentado no Brave.
- Não usar esta seção para procurar credenciais, tokens, documentos pessoais ou dados financeiros de
  terceiros (ver [docs/responsible-use.md](../docs/responsible-use.md)).
- Modelo de evidência e classificação: [docs/evidence-handling.md](../docs/evidence-handling.md).
