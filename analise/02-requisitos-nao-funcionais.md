# Requisitos Não Funcionais — Sistema de Gestão de Eventos (Eventus)

> **Ponto de partida.** A última observação do documento de elicitação registra explicitamente:
> *"Não foram levantados requisitos relacionados à segurança, desempenho, disponibilidade,
> acessibilidade e privacidade dos dados."*
>
> Ou seja: **nenhum RNF deste documento veio dos stakeholders.** Todos foram derivados na análise,
> com apoio da GenAI, percorrendo sistematicamente as categorias de atributos de qualidade
> (desempenho, segurança, confiabilidade, disponibilidade, usabilidade, escalabilidade e
> conformidade). Por isso, cada requisito abaixo carrega um marcador de confiança:

| Marcador | Significado |
|---|---|
| 🟢 **Consolidado** | Decorre de obrigação legal ou de necessidade estrutural do domínio; o *valor* pode ser negociado, mas a existência do requisito não. |
| 🟡 **Provisório** | O requisito é pertinente, mas o **limiar numérico é uma hipótese de trabalho** que precisa ser validada com organizadores e equipe de TI antes de virar contrato. |

---

## Desempenho

### RNF-01 🟡 — Tempo de resposta da consulta ao catálogo
O sistema deve apresentar o resultado da consulta ao catálogo de eventos (RF-01, RF-02) em até
**2 segundos** em 95% das requisições, em condições normais de operação.

- **Substitui:** o termo subjetivo *"tempo real"* usado pelos organizadores em RF-12.
- **Justificativa do limiar:** hipótese de trabalho. Deve ser confirmada com a equipe de TI.

### RNF-02 🟢 — Integridade do controle de vagas sob concorrência
O sistema não deve permitir que o número de inscrições efetivadas exceda o número de vagas do
evento, **mesmo diante de solicitações simultâneas**. Toda inscrição deve ser processada de forma
atômica sobre o saldo de vagas.

- **Justificativa:** é o problema central que motivou o projeto ("dificultando o controle de
  vagas" com planilhas). Um sistema que faça overbooking não resolve a dor de origem.
- **Relacionado a:** RF-09, RF-04

### RNF-03 🟡 — Atualização do painel do organizador
Os indicadores do painel (RF-12) devem refletir alterações ocorridas nas inscrições em no
máximo **30 segundos**.

- **Substitui:** [AMB-01](04-lacunas-ambiguidades-inconsistencias.md#amb-01) — *"acompanhar em tempo real"*.
- **Observação:** o valor foi escolhido para tornar o requisito verificável. A necessidade real
  (decidir sobre abertura de novas turmas? acompanhar a abertura de vendas?) ainda precisa ser
  investigada — a resposta pode mover esse número em qualquer direção.

### RNF-04 🟡 — Capacidade em pico de abertura de inscrições
O sistema deve suportar **200 inscrições simultâneas** sem degradação que ultrapasse os limites
definidos em RNF-01.

- **Justificativa:** a abertura de inscrições de um congresso concentra acessos em poucos minutos.
  O número é hipótese e depende do porte real dos eventos da Eventus — dado não coletado na elicitação.

---

## Disponibilidade e confiabilidade

### RNF-05 🟡 — Disponibilidade
O sistema deve apresentar disponibilidade mínima de **99,5%** apurada mensalmente, excluídas
janelas de manutenção previamente comunicadas.

### RNF-06 🟢 — Consistência de operações financeiras
Falhas de comunicação durante o processo de pagamento não devem resultar em cobrança sem
inscrição registrada, nem em inscrição confirmada sem pagamento correspondente. Operações de
pagamento devem ser idempotentes.

- **Relacionado a:** RF-14, RN-04

---

## Segurança

### RNF-07 🟢 — Autenticação
O acesso às funcionalidades restritas deve exigir autenticação. Senhas devem ser armazenadas
exclusivamente na forma de hash com algoritmo de derivação de chave resistente a força bruta.

### RNF-08 🟢 — Autorização por perfil
O sistema deve implementar controle de acesso por perfil (participante, organizador, equipe
financeira, palestrante, administrador), garantindo que cada perfil acesse apenas as
funcionalidades e os dados pertinentes ao seu papel.

- **Relacionado a:** RN-10, RF-17 — o palestrante não pode alcançar participantes de atividades alheias.

### RNF-09 🟢 — Proteção do tráfego
Toda a comunicação entre cliente e servidor deve utilizar HTTPS com TLS 1.2 ou superior.

### RNF-10 🟢 — Trilha de auditoria
O sistema deve registrar, de forma não editável, autor, data e hora das operações de:
confirmação de pagamento, registro de reembolso, cancelamento de inscrição, convocação de lista
de espera e alteração de dados do evento.

- **Justificativa:** operações com efeito financeiro e sobre direitos do participante precisam
  ser reconstituíveis em caso de contestação.
- **Relacionado a:** RF-14, RF-15, RF-07, RF-10

### RNF-11 🟡 — Autenticação reforçada para perfis administrativos
Os perfis organizador e equipe financeira devem utilizar autenticação multifator.

- **Observação:** medida proporcional ao impacto (acesso a dados pessoais de todos os inscritos e
  a operações financeiras), mas com custo de usabilidade. Decisão da Eventus.

---

## Privacidade e conformidade

### RNF-12 🟢 — Conformidade com a LGPD
O tratamento dos dados pessoais dos participantes deve observar a Lei nº 13.709/2018,
contemplando: base legal registrada para cada finalidade, aviso de privacidade acessível no
momento da inscrição, e atendimento aos direitos do titular (acesso, correção e eliminação).

- **Justificativa:** o sistema trata dados pessoais identificáveis de pessoas físicas. Não é opcional.

### RNF-13 🟢 — Minimização de dados expostos ao palestrante
A consulta de participantes pelo palestrante (RF-17) deve expor apenas os campos estritamente
necessários à finalidade declarada, definidos na resolução de
[GAP-08](04-lacunas-ambiguidades-inconsistencias.md#gap-08).

- **Observação:** enquanto GAP-08 não for resolvida, adota-se por padrão o conjunto mínimo
  (nome e situação da inscrição), por ser a alternativa conservadora.

### RNF-14 🟡 — Retenção de dados
Dados pessoais de participantes devem ser eliminados ou anonimizados após **5 anos** do término
do último evento em que houve participação, ressalvadas as obrigações legais de guarda fiscal.

- **Observação:** prazo precisa ser validado com a área jurídica/contábil da Eventus.

---

## Usabilidade e acessibilidade

### RNF-15 🟡 — Esforço de inscrição
Um participante já cadastrado deve concluir a inscrição em um evento gratuito em no máximo
**3 interações** a partir da página do evento.

- **Nota:** esta formulação substitui a proposta descartada *"o sistema deve ser fácil de usar"*,
  que não é verificável. Ver [05-revisao-qualidade-iso29148.md](05-revisao-qualidade-iso29148.md).

### RNF-16 🟢 — Acessibilidade
As interfaces destinadas aos participantes devem atender às diretrizes **WCAG 2.1, nível AA**.

- **Justificativa:** eventos abertos ao público envolvem participantes com deficiência; além do
  aspecto legal, é a categoria de RNF que o documento de elicitação aponta nominalmente como ausente.

### RNF-17 🟡 — Compatibilidade
As interfaces devem ser responsivas e funcionar nas duas versões estáveis mais recentes dos
navegadores Chrome, Firefox, Safari e Edge, em telas a partir de 360 px de largura.

---

## Rastreabilidade e integridade documental

### RNF-18 🟢 — Verificabilidade dos certificados
Cada certificado emitido deve conter um código único de verificação, e o sistema deve
disponibilizar consulta pública que confirme sua autenticidade sem exigir autenticação.

- **Relacionado a:** RF-18, RF-20

---

## Resumo por categoria

| Categoria | RNFs | Consolidados 🟢 | Provisórios 🟡 |
|---|---|---|---|
| Desempenho | RNF-01 a RNF-04 | 1 | 3 |
| Disponibilidade / Confiabilidade | RNF-05, RNF-06 | 1 | 1 |
| Segurança | RNF-07 a RNF-11 | 4 | 1 |
| Conformidade / Privacidade | RNF-12 a RNF-14 | 2 | 1 |
| Usabilidade / Acessibilidade | RNF-15 a RNF-17 | 1 | 2 |
| Integridade documental | RNF-18 | 1 | 0 |
| **Total** | **18** | **10** | **8** |

> Os 8 requisitos marcados como 🟡 provisórios constituem, por si sós, uma pauta de reunião com
> os organizadores e a equipe de TI. Eles **não devem ser tratados como acordados** enquanto não
> forem validados.
