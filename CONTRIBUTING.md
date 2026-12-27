# Contribuindo com o CorpDorkX

Obrigado pelo interesse. Este projeto cresce por contribuições de **fontes**, **consultas** e
**correções de documentação**, sempre com foco em inteligência empresarial a partir de informação
pública.

## Antes de tudo: escopo

Não são aceitas contribuições que busquem credenciais, tokens, chaves, documentos pessoais de
terceiros ou coleta de dados de funcionários identificáveis. Veja [docs/responsible-use.md](docs/responsible-use.md).

## Tipos de contribuição

| Tipo | Como enviar |
|---|---|
| Nova consulta | Issue *Query suggestion* ou PR em `queries/*.md` |
| Nova fonte | Issue *Source suggestion* ou PR em `sources/*.md` |
| Erro de documentação / link quebrado | Issue *Bug report* ou PR direto |
| Novo módulo regional | Abra uma issue de discussão antes (Roadmap, Fase 5) |

## Adicionar uma consulta

1. Escolha o arquivo pelo prefixo: `DOC`, `CORP-GL`, `CORP-BR`, `PUB`, `TECH`, `SOC`, `NET`, `EXP`.
2. Use o próximo número livre no formato `PREFIXO-NNN` (três dígitos).
3. Adicione uma linha na tabela:

   ```markdown
   | DOC-043 | `site:example.com "<COMPANY>" (report OR presentation)` | Descrição curta da finalidade |
   ```

4. Regras:
   - IDs são únicos e nunca reutilizados.
   - Placeholders em maiúsculas: `<COMPANY>`, `<DOMAIN>`, `<BRAND>`, `<EMPRESA>`, `<RAZÃO SOCIAL>`,
     `<CNPJ>`, `<MARCA>`, `<ASN>`, `<GITHUB_ORG>`.
   - Uma linha = uma consulta. Sem `|` dentro da consulta (o `OR` textual substitui o pipe).
   - Informe a finalidade; não adicione consulta cuja finalidade não possa ser descrita.
   - Operador fora do help oficial do motor: mencione a ressalva na finalidade ou na seção *Notas*.
   - Não use `filetype:` em consulta destinada ao Yandex (use `mime:`) nem ao Brave (não documentado).

## Adicionar uma fonte

1. Escolha o arquivo em `sources/` que corresponde à família da fonte.
2. Adicione uma linha com as **8 colunas** padronizadas:

   ```markdown
   | [Nome da fonte](https://example.com/) | Categoria | País | Tipo | Acesso | Custo | Método de busca | AAAA-MM-DD |
   ```

3. Vocabulário (use exatamente estes valores):
   - **Categoria:** Corporate Registry, Corporate Research, Procurement Intelligence, Public Records,
     Brand Intelligence, Sector Intelligence, Document Platform, Research Repository, Search Engine,
     Technical OSINT, Social Platform, Arquivo histórico.
   - **Tipo:** Oficial, Agregador, Plataforma, Mecanismo de busca, Comercial, Arquivo público,
     Serviço técnico, Plataforma comunitária, Documentação oficial.
   - **Acesso:** Web, API, Web + API, Web + Download.
   - **Custo:** Gratuito, Freemium, Pago, Gratuito (chave), Gratuito (token).
   - **Método de busca:** Busca nativa, Dork (site:), API, Download em massa,
     Consulta por identificador, Operadores próprios, Referência.
4. `Última verificação` é a data em que você abriu o link e confirmou que a página responde.
5. Se o portal exigir navegador (bloqueio a clientes HTTP automatizados), registre isso na seção
   *Como usar* do arquivo — sem relatar a sua sessão de teste.

## Manter o catálogo e as contagens em sincronia

- `sources/catalog.csv` é a exportação em CSV das tabelas de `sources/`: ao adicionar ou alterar uma
  fonte, replique a linha no CSV (mesmas colunas: name, category, country, source_type, access, cost,
  search_method, last_verified, url, file).
- Ao adicionar ou remover consultas, atualize a tabela de contagens e os badges de `README.md` e
  `README_EN.md`.

## Checklist do pull request

- [ ] ID no formato `PREFIXO-NNN`, único no repositório.
- [ ] Consulta na tabela do arquivo correto, com finalidade.
- [ ] Fonte com 8 colunas, link oficial, data de verificação real.
- [ ] `sources/catalog.csv` e contagens do README atualizados.
- [ ] Sem credenciais, dados pessoais ou material sensível.
- [ ] `CHANGELOG.md` atualizado em `Unreleased` quando o PR adiciona ou muda conteúdo.

## Estilo de escrita

- Português claro, frases curtas; inglês em `README_EN.md`.
- Tabelas com cabeçalho e separador; código em bloco cercado com linguagem (`text`, `bash`, etc.).
- Sem promoção de ferramenta comercial; descreva o que a fonte oferece e o limite do plano gratuito.

## Conduta

Seja direto e técnico. Críticas são bem-vindas quando apontam o erro concreto (link, operador, data,
fonte). Discussões sobre autorização de uso não pertencem ao repositório: cada operador é
responsável pelo escopo do seu próprio trabalho.
