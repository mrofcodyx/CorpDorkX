# Fontes brasileiras — registros, contratações e dados abertos

Fontes oficiais e agregadores que complementam a busca textual com **registros estruturados**.
Onde a fonte oferece busca nativa ou API, prefira-a à dork: o `site:` serve como atalho de
descoberta, não como substituto do registro oficial.

| Nome | Categoria | País / Cobertura | Tipo de fonte | Acesso | Custo | Método de busca | Última verificação |
|---|---|---|---|---|---|---|---|
| [Receita Federal — CNPJ (dados abertos)](https://www.gov.br/receitafederal/pt-br/acesso-a-informacao/dados-abertos/cadastros/cnpj) | Corporate Registry | Brasil | Oficial | Web + Download | Gratuito | Download em massa | 2026-12-27 |
| [Consulta CNPJ — Receita Federal](https://solucoes.receita.fazenda.gov.br/servicos/cnpjreva/cnpjreva_solicitacao.asp) | Corporate Registry | Brasil | Oficial | Web | Gratuito | Consulta por identificador | 2026-12-27 |
| [PNCP — Portal Nacional de Contratações Públicas](https://pncp.gov.br) | Procurement Intelligence | Brasil | Oficial | Web + API | Gratuito | Busca nativa | 2026-12-27 |
| [Portal da Transparência](https://portaldatransparencia.gov.br) | Public Records | Brasil | Oficial | Web + API | Gratuito | Busca nativa | 2026-12-27 |
| [API Portal da Transparência](https://api.portaldatransparencia.gov.br) | Public Records | Brasil | Oficial | API | Gratuito (token) | API | 2026-12-27 |
| [CVM — Dados Abertos](https://dados.cvm.gov.br) | Corporate Research | Brasil | Oficial | Web + Download | Gratuito | Download em massa | 2026-12-27 |
| [CVM — RAD / IPE (documentos regulatórios)](https://www.rad.cvm.gov.br/ENET/frmConsultaExternaCVM.aspx) | Corporate Research | Brasil | Oficial | Web | Gratuito | Consulta por identificador | 2026-12-27 |
| [INPI — Portal](https://www.gov.br/inpi/pt-br) | Brand Intelligence | Brasil | Oficial | Web | Gratuito | Busca nativa | 2026-12-27 |
| [INPI — Busca de marcas](https://busca.inpi.gov.br) | Brand Intelligence | Brasil | Oficial | Web | Gratuito | Busca nativa | 2026-12-27 |
| [ANEEL — Dados Abertos](https://dadosabertos.aneel.gov.br) | Sector Intelligence | Brasil | Oficial | Web + API | Gratuito | Download em massa | 2026-12-27 |
| [Mapa de Empresas — MEMP](https://www.gov.br/empresas-e-negocios/pt-br/mapa-de-empresas) | Corporate Registry | Brasil | Oficial | Web | Gratuito | Busca nativa | 2026-12-27 |
| [Compras.gov.br — Dados Abertos](https://dadosabertos.compras.gov.br) | Procurement Intelligence | Brasil | Oficial | Web + API | Gratuito | Busca nativa | 2026-12-27 |
| [dados.gov.br — catálogo de dados abertos](https://dados.gov.br) | Public Records | Brasil | Oficial | Web | Gratuito | Busca nativa | 2026-12-27 |
| [JUCESP — Junta Comercial de São Paulo](https://www.jucesp.sp.gov.br) | Corporate Registry | Brasil | Oficial | Web | Gratuito | Consulta por identificador | 2026-12-27 |
| [B3 — fatos relevantes e RI](https://www.b3.com.br) | Corporate Research | Brasil | Oficial | Web | Gratuito | Busca nativa | 2026-12-27 |
| [Banco Central do Brasil](https://www.bcb.gov.br) | Sector Intelligence | Brasil | Oficial | Web | Gratuito | Busca nativa | 2026-12-27 |
| [ANS — Saúde Suplementar](https://www.gov.br/ans/pt-br) | Sector Intelligence | Brasil | Oficial | Web | Gratuito | Busca nativa | 2026-12-27 |
| [ANVISA](https://www.gov.br/anvisa/pt-br) | Sector Intelligence | Brasil | Oficial | Web | Gratuito | Busca nativa | 2026-12-27 |
| [Casa dos Dados](https://casadosdados.com.br) | Corporate Registry | Brasil | Agregador | Web | Freemium | Consulta por identificador | 2026-12-27 |
| [CNPJ.ws](https://cnpj.ws) | Corporate Registry | Brasil | Agregador | API | Freemium | API | 2026-12-27 |

## Como usar

### Receita Federal — CNPJ

- Cadastro base de pessoas jurídicas: razão social, nome fantasia, CNAE, natureza jurídica,
  situação cadastral, data de abertura, endereço e quadro societário.
- A página de dados abertos publica os arquivos do CNPJ; a **Consulta CNPJ** (CNPJreva) valida um
  número individualmente e emite o cartão CNPJ.
- A consulta pública do CNPJ **não** traz e-mail nem telefone desde a restrição de 2021 no
  CNPJreva público. Se o material citar contatos, confirme a origem.
- Use o CNPJ como chave primária para cruzar com PNCP, Portal da Transparência e CVM.

### PNCP — Portal Nacional de Contratações Públicas

- Editais, contratos, atas de registro de preços, planos de contratação anual.
- Endpoint de consulta pública de contratações por CNPJ do fornecedor e por órgão.
- Para investigação de fornecedores, combine o CNPJ com o Portal da Transparência.

### Portal da Transparência e API

- Contratos, convênios, licitações, sanções (CEIS, CNEP, CEAF), servidores, despesas.
- A **API** exige token gratuito (cadastro no portal) e oferece consultas estruturadas por órgão,
  favorecido e período.
- Nomes de sanção podem ser homônimos: confirmar por CNPJ e pelo número do processo.

### CVM

- **Dados abertos** (`dados.cvm.gov.br`): arquivos CSV/ZIP de companhias abertas, demonstrações
  financeiras, fundos, agentes autônomos.
- **RAD / IPE** (`rad.cvm.gov.br`): documentos periódicos e eventuais (fatos relevantes, ITR, DFP,
  formulário de referência). É a fonte primária para companhias listadas.
- Acervo de documentos pode ter captura em Wayback; confirmar o documento vigente no RAD.

### INPI

- Busca de marcas em `busca.inpi.gov.br`: marca, titular, número de processo, classe de Nice,
  situação (vigente, arquivada, indeferida).
- Útil para: marcas do grupo, marcas de produto antes do lançamento, conflitos de marca e
  movimentação de titulares.

### ANEEL e dados setoriais

- ANEEL: cadastro de agentes do setor elétrico (geração, transmissão, distribuição, comercialização).
- Fontes setoriais adicionais: Bacen (instituições autorizadas), ANS (operadoras de saúde), ANVISA
  (licenças e registros). Cada uma publica atos, cadastros e processos administrativos sancionadores.

### Mapa de Empresas (MEMP)

- Indicadores de abertura, fechamento, tempo de abertura e empresas ativas por unidade federativa e
  CNAE. Use para contexto de mercado, não para atribuição individual.

### Compras.gov.br — Dados Abertos

- Catálogo de fornecedores, itens homologados, contratações federais. Complementa o PNCP em
  contratações mais antigas.

### Juntas Comerciais estaduais

- Abertura, alteração e arquivamento de atos societários são registrados nas juntas estaduais
  (JUCESP em São Paulo, JUCERJA, JUcemg, etc.). Cada estado tem portal próprio; a cobertura
  digital varia. Confirme qual junta registrou a empresa pelo código NIRE.

### B3 e Companhias abertas

- Fatos relevantes, comunicados ao mercado, formulário de referência e governança. Combine com a
  CVM para o documento oficial.

### Volume dos arquivos

- Os arquivos de CNPJ da Receita e de CVM são volumosos (vários GB); baixe e filtre localmente em vez
  de tentar busca em massa no portal.

### Agregadores de CNPJ

- Casa dos Dados e CNPJ.ws reempacotam dados da Receita; podem ser convenientes para consulta
  rápida, mas podem estar defasados e oferecem API paga.
- **Regra do projeto:** agregador gera pista; a confirmação vem da fonte oficial.
