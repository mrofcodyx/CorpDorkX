# Mecanismos de busca — operadores e diferenças

Os mecanismos **não** são equivalentes. Sintaxe, cobertura, filtros de data, limite de termos e
tratamento de `filetype` mudam entre eles. Esta página documenta o que cada mecanismo declara nos
seus próprios documentos de ajuda e separa o que é **documentado oficialmente** do que circula em
guias de terceiros sem confirmação.

Páginas oficiais consultadas em **2026-12-27**.

## 1. Matriz de operadores

Legenda de status: **Documentado** — consta na ajuda oficial do mecanismo. **Experimental** —
consta, mas o próprio mecanismo avisa que é instável. **Não documentado** — não consta na ajuda
oficial; pode funcionar, mas precisa ser verificado manualmente antes de entrar em relatório.

| Operador | Google | Bing | Brave | Yandex | DuckDuckGo |
|---|---|---|---|---|---|
| `site:` | Documentado | Não documentado | Documentado | Documentado | Parcial (delega ao Bing) |
| `"frase exata"` | Documentado | Documentado | Documentado | Documentado | Sim |
| `-termo` / `NOT` | Documentado (`-`) | Documentado (`-` / `NOT`) | Documentado (`-` / `NOT`) | Documentado | Parcial |
| `OR` | Uso comum, não listado na ajuda de operadores | Documentado (capitalizado) | Documentado | Documentado | Parcial |
| `+` | Não documentado (legado) | Documentado | Documentado | Não testado | Não testado |
| `()` | Não documentado | Documentado (precedência) | Não documentado | Não documentado | Não testado |
| `filetype:` | Documentado | Não documentado na página de símbolos | Não documentado no help oficial | Não se aplica (usa `mime:`) | Parcial |
| `before:` / `after:` | Documentado | Não documentado | Não documentado | Não se aplica (usa `date:`) | Não documentado |
| `date:` | Não documentado | Não documentado | Não documentado | Documentado (`YYYYMMDD`, `..`, `<`, `>`, `*`) | Não documentado |
| `mime:` | Não se aplica | Não se aplica | Não se aplica | Documentado | Não se aplica |
| `lang:` | Não documentado | Não documentado | Documentado | Documentado | Não documentado |
| `loc:` / `location:` | Não se aplica ao operador | Não documentado | Documentado (ISO 3166-1 alpha-2) | Não documentado | Não documentado |
| `inpage:` | Não documentado | Não documentado | Documentado | Não documentado | Não documentado |
| `host:` / `rhost:` / `url:` | Não documentado | Não documentado | Não documentado | Documentado | Não documentado |
| `intitle:` / `inurl:` | Não documentado | Não documentado | Não documentado | Não documentado nesta matriz | Não documentado |

Notas por mecanismo:

- **Google** — a página *Refine Google searches* documenta apenas `""`, `site:`, `-`, `before:`,
  `after:` e `filetype:`, e avisa: **não colocar espaço entre operador e valor**. `OR`, `intitle:`,
  `inurl:` são amplamente usados e funcionam, mas não estão naquela página. Não há declaração
  oficial de suporte a `ext:`.
- **Bing** — a página de *Advanced search options* documenta `+`, `""`, `()`, `AND`/`&`, `NOT`/`-`,
  `OR`/`|`. Regras explícitas: os operadores booleanos precisam estar **em maiúsculas**; somente os
  **10 primeiros termos** são usados; precedência `()` → `""` → `NOT - +` → `AND &` → `OR |`.
- **Brave** — documenta `loc:`/`location:`, `site:`, `+`, `-`, `""`, `AND`, `OR`, `NOT`, `lang:`,
  `inpage:`. A própria página diz que os operadores são **experimentais**. `filetype:`, `ext:`,
  `intitle:` e `inbody:` não aparecem nessa página: verifique caso a caso antes de citar.
- **Yandex** — sintaxe própria: `mime:` (lista fechada: `pdf`, `xls`, `ods`, `rtf`, `ppt`, `odp`,
  `swf`, `odt`, `odg`, `doc`), `lang:` (ISO 639-1), `date:` com formatos `YYYYMMDD`,
  `date:<YYYYMMDD`, `date:YYYYMMDD..YYYYMMDD`, `*`; `url:`, `host:`, `rhost:`, `site:`. Os
  operadores são escritos **depois** do texto da consulta, separados por espaço; `host`/`rhost`
  exigem o domínio primário.
- **DuckDuckGo** — delega majoritariamente ao índice do Bing e perde filtros; útil como segunda
  opinião rápida, não como fonte de confirmação de cobertura. Os *bangs* (`!g`, `!b`) apenas
  redirecionam para outro motor.

## 2. Implicações práticas

1. **`filetype:pdf` não é universal.** No Yandex use `mime:pdf`. No Brave, não documentado.
2. **Filtro de data muda de forma.** Google: `after:2024-01-01`. Yandex: `date:>20240101`.
   Bing: filtro disponível na interface, sem operador documentado.
3. **`OR` precisa de parênteses.** No Bing, `OR` tem a menor precedência e `NOT`/`OR` exigem
   maiúsculas. Consultas com vários grupos sem parênteses se comportam de forma diferente entre
   motores.
4. **Limite de termos do Bing.** Consultas longas com muitos `OR` são truncadas em 10 termos.
   Prefira consultas curtas e iterações.
5. **Espaço quebra o operador.** `site: example.com` é tratado como texto no Google.
6. **`site:` não cobre o domínio todo.** Indexação é parcial; ausência de resultado não prova
   ausência de conteúdo. Rodar em dois mecanismos antes de concluir.
7. **Cobertura regional difere.** Yandex indexa melhor conteúdo em russo/cirílico; Google e Bing
   cobrem melhor o Brasil; nenhum índice é completo.

## 3. Quando usar cada um

| Objetivo | Motor principal | Apoio |
|---|---|---|
| Documentos (`filetype:pdf`, planilhas, apresentações) | Google | Bing, Yandex (`mime:`) |
| Filtro por data de publicação | Google (`before:`/`after:`) | Yandex (`date:`) |
| Encontrar menção a termo dentro da página | Brave (`inpage:`) | Google (`"frase"`) |
| Recorte por país | Brave (`loc:br`) | Interface de região do Google |
| Idioma específico | Yandex (`lang:pt`) | Brave (`lang:pt`) |
| Segunda opinião / cobertura extra | Bing | DuckDuckGo |

## 4. Fontes oficiais

- Google Search Help — Refine Google searches: <https://support.google.com/websearch/answer/2466433>
- Bing — Advanced search options: <https://support.microsoft.com/en-us/topic/advanced-search-options-b92e25f1-0085-4271-bdf9-14aaea720930>
- Brave Search — Search operators: <https://search.brave.com/help/operators>
- Yandex — Search pages and sites (`site:`, `host:`, `rhost:`, `url:`): <https://yandex.com/support/search/en/query-language/qlanguage>
- Yandex — Search by date, language, and file type (`mime:`, `lang:`, `date:`): <https://yandex.com/support/search/en/query-language/search-operators>

## 5. Como validar um operador antes de usar

1. Rode a consulta em um domínio que você controle (ou em um alvo de laboratório) e confirme que o
   resultado muda com e sem o operador.
2. Compare o mesmo termo entre dois motores documentados.
3. Registre o resultado na coluna de status acima antes de abrir contribuição que dependa dele.
