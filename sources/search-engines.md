# Mecanismos de busca

Mecanismos usados pelas consultas do CorpDorkX e as páginas de documentação oficial de cada um.
A compatibilidade real de operadores está em [docs/search-engines.md](../docs/search-engines.md),
com status **Documentado / Experimental / Não documentado** por mecanismo.

| Nome | Categoria | País / Cobertura | Tipo de fonte | Acesso | Custo | Método de busca | Última verificação |
|---|---|---|---|---|---|---|---|
| [Google Search](https://www.google.com) | Search Engine | Global | Mecanismo de busca | Web | Gratuito | Operadores próprios | 2026-12-27 |
| [Google Search Help — Refine Google searches](https://support.google.com/websearch/answer/2466433) | Search Engine | Global | Documentação oficial | Web | Gratuito | Referência | 2026-12-27 |
| [Bing](https://www.bing.com) | Search Engine | Global | Mecanismo de busca | Web | Gratuito | Operadores próprios | 2026-12-27 |
| [Bing — Advanced search options](https://support.microsoft.com/en-us/topic/advanced-search-options-b92e25f1-0085-4271-bdf9-14aaea720930) | Search Engine | Global | Documentação oficial | Web | Gratuito | Referência | 2026-12-27 |
| [Brave Search](https://search.brave.com) | Search Engine | Global | Mecanismo de busca | Web + API | Gratuito / Pago (API) | Operadores próprios | 2026-12-27 |
| [Brave Search — Search operators](https://search.brave.com/help/operators) | Search Engine | Global | Documentação oficial | Web | Gratuito | Referência | 2026-12-27 |
| [Yandex](https://yandex.com) | Search Engine | Global | Mecanismo de busca | Web | Gratuito | Operadores próprios | 2026-12-27 |
| [Yandex — Search pages and sites](https://yandex.com/support/search/en/query-language/qlanguage) | Search Engine | Global | Documentação oficial | Web | Gratuito | Referência | 2026-12-27 |
| [Yandex — Search by date, language, and file type](https://yandex.com/support/search/en/query-language/search-operators) | Search Engine | Global | Documentação oficial | Web | Gratuito | Referência | 2026-12-27 |
| [DuckDuckGo](https://duckduckgo.com) | Search Engine | Global | Mecanismo de busca | Web | Gratuito | Operadores herdados do Bing | 2026-12-27 |

## Como usar

- Google é o motor principal para documentos e filtros de data.
- Bing e DuckDuckGo servem como segunda opinião; DuckDuckGo delega ao Bing e perde filtros.
- Brave tem `loc:`, `lang:` e `inpage:` documentados, mas a documentação oficial marca os
  operadores como experimentais.
- Yandex usa sintaxe própria: `mime:`, `lang:`, `date:`, `url:`, `host:`, `rhost:`; os operadores
  vêm **depois** do texto da consulta.
