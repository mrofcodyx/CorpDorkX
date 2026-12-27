# Metodologia — Corporate OSINT e Reconhecimento Passivo

Este documento descreve o processo de coleta e validação usado no CorpDorkX. O objetivo é
transformar resultados de busca em achados defensáveis, com origem rastreável e limitações
declaradas.

A metodologia **não** depende de um mecanismo específico. As consultas em `queries/` são
atalhos de descoberta; a confirmação vem sempre de uma fonte primária (registro oficial,
documento da própria organização, API, certificado, dados estruturados).

## 1. Princípios

- **Passivo por padrão.** Pesquisa em índice público, arquivo histórico e base pública. Nada de
  interação direta com o ativo do alvo sem autorização explícita.
- **Fonte primária vence.** Agregadores (OpenCorporates, terceiros de CNPJ, BuiltWith) geram
  pistas; o relatório cita a fonte oficial da jurisdição/registro sempre que possível.
- **Três estados de exposição.** Exposição potencial, exposição histórica e exposição confirmada
  são registradas separadamente (ver `evidence-handling.md`).
- **Fato ≠ indício ≠ hipótese.** Uma menção em vaga de emprego é indício; um contrato público com
  CNPJ é fato; uma conclusão sobre uso interno de tecnologia a partir de blog é hipótese.
- **Minimização.** Coletar o mínimo necessário para comprovar o achado e apoiar a recomendação.
- **Limitação declarada.** "Ausência de resultado não prova ausência de exposição" é frase fixa
  no relatório, acompanhada de motor, data (UTC) e escopo pesquisado.

## 2. Fases

### 2.1 Escopo (obrigatório antes de qualquer consulta)

- Domínio raiz e subdomínios autorizados.
- Marcas, produtos, nomes fantasia e razão social (incluindo subsidiárias do grupo).
- CNPJ ou identificador legal (LEI, CIK, número de registro) quando existir.
- Regiões, idiomas e plataformas relevantes.
- Exclusões (entidades fora do contrato, ativos de terceiros, temas sensíveis).
- Contato do cliente para reporte de exposição acidental.

### 2.2 Seeds

| Seed | Exemplo (fictício) | Uso |
|---|---|---|
| Razão social | `Nimbus Logística S.A.` | Registros oficiais, CVM, EDGAR |
| Nome fantasia | `Nimbus Log` | Plataformas de documentos, SOCMINT |
| CNPJ / LEI / CIK | `12.345.678/0001-90` | Portal da Transparência, PNCP, GLEIF |
| Domínio raiz | `nimbuslog.com.br` | `site:`, CT, urlscan, técnicas |
| Domínios históricos | `nimbus-log.com.br` | Wayback, certs antigos, aquisições |
| Produtos e marcas | `Nimbus Frete`, `Nimbus Track` | Dorks de produto, catálogos |
| Subsidiárias / unidades | `Nimbus Transportes Ltda` | Registros separados, contratos |
| Contas oficiais | LinkedIn, GitHub | SOCMINT institucional |

### 2.3 Coleta

1. Consultas de documentos em plataformas (`queries/document-discovery.md`).
2. Consultas corporativas globais e brasileiras (`queries/corporate-global.md`,
   `queries/corporate-brazil.md`).
3. Registros estruturados e compras públicas (`queries/public-records.md`).
4. Pegada tecnológica e infraestrutura passiva (`queries/technology-footprint.md`,
   `queries/infrastructure.md`).
5. SOCMINT institucional (`queries/socmint.md`).
6. Revisão de exposição em domínio autorizado (`queries/exposure-review.md`).

Cadência: lotes pequenos por motor, com pausa entre lotes; a mesma consulta em pelo menos dois
motores quando o objetivo é concluir ausência. Respeitar limites e captchas; não automatizar em
ritmo agressivo (ver `responsible-use.md`).

### 2.4 Validação

Para cada resultado, responder antes de avançar:

- **Origem:** o domínio pertence ao alvo, à sua cadeia (fornecedor, parceiro, subsidiária) ou é
  um terceiro que apenas cita o nome?
- **Autoria:** quem publicou? A conta/site é oficial?
- **Data:** quando foi publicado/capturado? O conteúdo ainda está online?
- **Contexto:** o documento descreve o alvo ou outra entidade com nome semelhante (homônimo)?
- **Corroboração:** outra fonte independente confirma?

Homônimo é a causa mais comum de falso positivo. Nomes genéricos ("Alpha", "Centro Médico") e
razões sociais parecidas exigem confirmação por CNPJ/LEI/CIK, domínio ou endereço.

### 2.5 Correlação

- Cruzar registro oficial com material não estruturado (documento + CNPJ + contrato).
- Comparar índice ao vivo com arquivo histórico (Wayback, Common Crawl) para detectar conteúdo
  removido — e classificar como exposição histórica.
- Relacionar certificados (CT), ASN (RIPE/PeeringDB) e tecnologias (BuiltWith) para uma visão de
  infraestrutura apenas quando esses ativos estão no escopo.

### 2.6 Classificação

| Estado | Critério | Exemplo |
|---|---|---|
| Informativo | Publicado intencionalmente | Relatório anual no site |
| Exposição potencial | Indício de material interno acessível publicamente | PDF com "uso interno" indexado |
| Exposição confirmada | URL responde, metadados verificados, dados internos presentes | Planilha com contatos e tabelas internas |
| Exposição histórica | Só existe em arquivo; não disponível hoje | Página capturada em 2021 pelo Wayback |

### 2.7 Evidência

Registrar o mínimo necessário: URL, título, tipo de arquivo, HTTP status, data da consulta (UTC),
motor, consulta usada, classificação e recomendação. Não copiar conteúdo sensível; não capturar
tela de segredo. Modelo completo em `evidence-handling.md`.

### 2.8 Relatório

Estrutura mínima por achado:

1. Descrição e classificação.
2. Evidência (referência, não conteúdo sensível).
3. Impacto e risco para o objetivo do teste.
4. Limitações da análise.
5. Recomendação de correção na origem (permissão, remoção de índice, política de publicação).

## 3. Critérios de qualidade antes de fechar

- [ ] Escopo escrito e assinado antes da coleta.
- [ ] Toda URL do relatório acessível na data da consulta (ou marcada como histórica).
- [ ] Nenhum achado apoiado apenas em agregador comercial.
- [ ] Nenhuma conclusão de "ausência" sem ao menos dois motores.
- [ ] Classificação de exposição consistente com a evidência.
- [ ] Limitação de cobertura declarada.
- [ ] Dados pessoais minimizados e tratados conforme o contrato.

## 4. Exemplo aplicado (fictício)

Objetivo: reconhecimento passivo de `Nimbus Logística S.A.` (`nimbuslog.com.br`,
`12.345.678/0001-90`) antes de exercício de Red Team, cobertura nacional + EUA.

| Fase | Ação | Resultado |
|---|---|---|
| Escopo | Domínio, marca, CNPJ, subsidiária `Nimbus Transportes Ltda` | Autorizado pelo cliente |
| Coleta (BR) | `PUB-001`, `PUB-006` com CNPJ e razão social | Contratos e atas no PNCP/Transparência |
| Coleta (global) | `PUB-018`, `PUB-022` | Registro na Companies House de subsidiária no UK |
| Documentos | `DOC-014`, `DOC-018` | Apresentação em SlideShare com organograma de fornecedores |
| Técnico | `NET-001` (crt.sh), `TECH-004` | Subdomínios de homologação citados em certificados |
| Validado | CNPJ e endereço confirmados nos registros; apresentação atribuída à conta oficial | — |
| Classificado | Apresentação institucional = informativo; PDF em domínio autorizado com planilha de contatos = exposição confirmada (evidência mínima) | — |
| Relatado | Recomendação de remoção de índice e revisão de permissão na origem | — |

## 5. Referências

- [docs/search-engines.md](search-engines.md) — operadores por mecanismo e diferenças reais.
- [docs/evidence-handling.md](evidence-handling.md) — modelo de evidência e classificação.
- [docs/responsible-use.md](responsible-use.md) — escopo, LGPD e limites.
