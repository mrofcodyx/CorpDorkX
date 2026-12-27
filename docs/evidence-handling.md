# Manuseio de evidências

Evidência, neste projeto, é o registro mínimo que comprova um achado sem ampliar a coleta nem
redistribuir conteúdo sensível. A regra prática: **URL + contexto comprovam a exposição; copiar o
segredo transforma o achado em vazamento do próprio teste.**

## 1. Modelo de evidência

| Campo | Descrição | Exemplo (fictício) |
|---|---|---|
| ID do achado | Identificador estável | `CASE-2026-014-F03` |
| Organização | Entidade dentro do escopo | `Nimbus Logística S.A.` |
| Ativo / domínio | Domínio ou plataforma avaliada | `files.nimbuslog.com.br` |
| Consulta | Dork usado, sem dados sensíveis | `EXP-001` + `site:files.nimbuslog.com.br filetype:pdf` |
| Buscador | Motor usado | Google |
| Data da consulta (UTC) | Momento da execução | `2026-12-27T18:10:00Z` |
| URL pública | Link do resultado | `https://files.nimbuslog.com.br/docs/inventario-2025.xlsx` |
| Fonte | Ao vivo ou arquivo histórico | Índice ao vivo / Wayback |
| Data da captura | Quando histórico | `2025-03-11` |
| Tipo de material | PDF, planilha, apresentação, página | XLSX |
| Validação | Origem, autoria, data, vínculo | Host do cliente, HTTP 200, 42 KB |
| Classificação | Nível de exposição | Exposição confirmada |
| Recomendação | Ação corretiva | Remover de índice, restringir por autenticação |

## 2. Classificação de exposição

| Classificação | Definição operacional | Critério |
|---|---|---|
| Informativo | Material publicado de propósito | Página institucional, relatório anual, catálogo |
| Exposição potencial | Indício de material interno publicamente acessível | Título/path sugere conteúdo interno; conteúdo não examinado |
| Exposição confirmada | URL responde e o conteúdo é interno | Metadados verificados, sem dados pessoais ampliados |
| Exposição histórica | Só existe em arquivo | Captura no Wayback/Common Crawl; não disponível hoje |

Regras:

- Exposição histórica **nunca** é reportada como ativo vivo.
- Material público legítimo (relatório no site institucional) é **informativo**, não vulnerabilidade.
- O estado é único por achado; se mudar ao longo do teste, registrar a transição com data.

## 3. Tratamento de conteúdo sensível

1. Registrar URL, código HTTP, título, tamanho e data — suficiente para provar a exposição.
2. **Não tirar screenshot do conteúdo sensível.**
3. Não baixar em massa; não abrir arquivos além do necessário para classificar.
4. Se aparecer dado pessoal, credencial, segredo comercial ou informação financeira não pública:
   interromper a análise e notificar o contato designado pelo cliente.
5. Nunca colar o segredo no relatório, no ticket ou no chat do projeto. Citar o path e o tipo.
6. Não publicar evidências de cliente neste repositório. Exemplos aqui são fictícios.

## 4. Estrutura de armazenamento sugerida

```text
case-2026-014/
├── scope.md          # escopo assinado
├── seeds.csv         # nomes, domínios, CNPJ, LEI, contas
├── findings.csv      # um registro por linha, conforme modelo
├── findings/         # notas por achado (sem conteúdo sensível)
└── report.md         # entregável
```

- `findings.csv`: arquivo texto, versionável, sem conteúdo sensível.
- Criptografia em repouso e controle de acesso quando o contrato exigir.
- Retenção: definir prazo no contrato; expurgar notas e evidências ao final do prazo.
- Metadados de arquivos exportados: remover autor, path local e nome de usuário antes de entregar.

## 5. Limitações a declarar em todo relatório

- "Coleta limitada à indexação pública de [motor], em [data UTC]; ausência de resultado não prova
  ausência de exposição."
- Cobertura de `site:` é parcial; `site:` não garante todos os subdomínios nem conteúdo não
  indexado.
- Fontes históricas (Wayback, Common Crawl) refletem capturas antigas e podem não corresponder ao
  estado atual.
- Agregadores (OpenCorporates, BuiltWith, terceiros de CNPJ) podem estar desatualizados; a
  confirmação usa a fonte oficial.

## 6. Modelo de achado (para o relatório)

```text
### F03 — Planilha de inventário de fornecedores pública

- Classificação: Exposição confirmada
- Ativo: files.nimbuslog.com.br
- Consulta: EXP-001 (site:<DOMAIN> filetype:xls OR filetype:xlsx)
- Motor: Google (2026-12-27T18:10:00Z)
- Evidência: https://files.nimbuslog.com.br/docs/inventario-2025.xlsx — HTTP 200, XLSX, 42 KB
- Validação: host do cliente, diretório de downloads sem autenticação, título indica inventário
- Limitação: conteúdo não foi baixado; classificação baseada em metadados e contexto
- Recomendação: restringir o diretório por autenticação, remover de índice, revisar política de
  publicação e revisar o acesso aos dados
```

## 7. Referências

- [docs/responsible-use.md](responsible-use.md)
- [docs/methodology.md](methodology.md)
- [queries/exposure-review.md](../queries/exposure-review.md)
