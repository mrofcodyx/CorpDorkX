# Uso responsável e escopo

O CorpDorkX é material de pesquisa para OSINT corporativo e reconhecimento passivo em trabalhos
autorizados. Nenhuma consulta aqui concede autorização para testar, acessar ou coletar de qualquer
organização.

## 1. Regra de autorização

Trabalhe somente com:

- Autorização por escrito do proprietário do ativo (contrato, escopo assinado, carta de teste).
- Escopo que liste domínios, marcas, subsidiárias, regiões e exclusões.
- Canal de reporte definido para achados que envolvam dados pessoais ou exposição acidental.

Sem isso, o uso adequado deste repositório é estudo em alvos de laboratório próprios ou em dados
públicos agregados que não identificam pessoas.

## 2. Limites de coleta

- Não contornar autenticação, paywall, controle de acesso ou permissão de compartilhamento.
- Não automatizar consultas em ritmo agressivo; motores aplicam rate limit e captcha.
- Não usar evasão de captcha ou rotação agressiva de user-agent.
- Respeitar os termos de serviço de cada mecanismo e plataforma.
- Não baixar em massa documentos de terceiros nem redistribuir material interno.
- Não usar os resultados para phishing, engenharia social, fraude, doxxing ou acesso não autorizado.

## 3. LGPD e dados pessoais

- **Minimização:** coletar apenas o necessário para o objetivo aprovado.
- **Finalidade:** dados pessoais tratados apenas para a finalidade do teste autorizado.
- **Publicidade não é consentimento:** um dado disponível publicamente continua sujeito à LGPD
  quando identifica pessoa natural (art. 5º, I).
- **Documentos oficiais de pessoa jurídica** (CNPJ, contratos, registros de empresa) são o foco
  deste projeto. Dados de sócios e representantes legais são públicos em parte, mas seu uso deve
  respeitar finalidade e minimização.
- **Transferência internacional:** fontes fora do Brasil (SEC, Companies House, TED, etc.) podem
  envolver transferência internacional de dados pessoais se houver dados de pessoas naturais;
  avaliar antes de registrar.
- **Incidente:** se dados pessoais expostos forem encontrados, seguir o protocolo de
  `evidence-handling.md` e notificar o controlador (cliente) sem ampliar a coleta.

Referências: Lei nº 13.709/2018 (LGPD) e orientações da ANPD.

## 4. O que este repositório não aceita

Contribuições com consultas destinadas a:

- Encontrar credenciais, tokens, chaves privadas ou arquivos de configuração com segredos.
- Localizar documentos pessoais (identidade, financeiro, saúde) de terceiros.
- Coletar dados de funcionários identificáveis ou contatos privados.
- Interagir com ativos do alvo (varredura, força bruta, exploração) a partir de consulta de busca.
- Contornar controles de acesso ou paywall.

## 5. Exposição acidental

1. Confirmar que o ativo está no escopo.
2. Registrar o mínimo (URL, título, tipo, HTTP status, data UTC) e interromper.
3. Não copiar, não capturar tela, não compartilhar.
4. Notificar o contato designado do cliente pelo canal acordado.
5. Recomendar correção na origem: permissão, remoção de índice, política de publicação.

## 6. Isenção

O projeto é educacional e destinado a pesquisa OSINT ética, educação e avaliações de segurança
autorizadas. O autor não incentiva nem se responsabiliza pelo uso indevido das consultas. A
responsabilidade por uso, autorização e conformidade legal é de quem executa a pesquisa.
