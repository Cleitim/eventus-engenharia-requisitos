# Lacunas, Ambiguidades e Inconsistências

Este é o artefato de **questões em aberto** do projeto. Cada item traz a pergunta a ser levada ao
stakeholder, o impacto de não respondê-la e a decisão provisória adotada para que a especificação
possa avançar sem travar.

> **Princípio adotado:** uma lacuna **não vira requisito por conveniência**. Onde faltava
> informação, o resultado foi uma pergunta endereçada — não um número plausível.
> Ver [README.md](../README.md#5-sugestões-aproveitadas-modificadas-e-descartadas).

**Legenda de status:** 🔴 bloqueante (impede especificar) · 🟠 relevante (permite avançar com hipótese) · 🟡 a confirmar

---

## Parte A — Lacunas (GAP)

As nove observações do documento de elicitação, transformadas em perguntas acionáveis.

---

### GAP-01
**🔴 Prazo limite para cancelamento de inscrição**

- **Observação de origem:** *"Não foi definido até quando o participante poderá cancelar sua inscrição."*
- **Stakeholder responsável:** Organizadores (com validação da Equipe Financeira)
- **Perguntas:**
  1. Existe um prazo único para todos os eventos ou ele varia conforme o evento?
  2. O prazo é contado a partir do início do evento ou da data da inscrição?
  3. O prazo é o mesmo para eventos gratuitos e pagos?
  4. Há tratamento excepcional (ex.: motivo de saúde) e quem o autoriza?
- **Impacto se não respondida:** RF-07 não pode ser implementado; o participante não sabe até
  quando tem direito ao cancelamento; a equipe financeira não consegue prever o volume de reembolsos.
- **Decisão provisória:** modelar como **atributo do evento** (`prazoCancelamentoHoras`), com o
  valor definido pelo organizador na criação. A especificação avança; o número fica com a Eventus.
- **Regra vinculada:** RN-12

---

### GAP-02
**🔴 Critérios de direito a reembolso**

- **Observação de origem:** *"Não está claro em quais situações haverá reembolso."*
- **Stakeholder responsável:** Equipe Financeira
- **Perguntas:**
  1. O reembolso é integral ou parcial? Existe taxa de administração retida?
  2. O direito depende do prazo em que o cancelamento ocorreu?
  3. O que acontece quando o **evento** é cancelado pela Eventus — o reembolso é automático?
  4. Qual o prazo de processamento e por qual meio o valor retorna ao participante?
  5. Há tratamento diferente para cancelamento pelo participante e por não comparecimento?
- **Impacto se não respondida:** RF-15 fica sem regra de cálculo; risco de exposição da Eventus
  ao Código de Defesa do Consumidor por política não declarada.
- **Decisão provisória:** modelar a política de reembolso como **atributo do evento** com três
  modalidades (integral / parcial / sem reembolso), deixando o percentual e as condições como
  parâmetro. O caso "evento cancelado pela organização" foi registrado como cenário obrigatório
  a decidir — ele **não** apareceu em nenhuma entrevista.
- **Regra vinculada:** RN-13

---

### GAP-03
**🔴 Funcionamento da lista de espera**

- **Observação de origem:** *"Não foi informado como funcionará a lista de espera."*
- **Stakeholder responsável:** Organizadores
- **Perguntas:**
  1. A convocação segue ordem de entrada (FIFO) ou existe algum critério de prioridade?
  2. Quando uma vaga é liberada, o convocado tem prazo para confirmar? Qual?
  3. Se o convocado não responder no prazo, a vaga passa automaticamente ao próximo?
  4. A vaga fica bloqueada durante esse prazo ou permanece aberta a qualquer pessoa?
  5. A lista tem tamanho máximo?
  6. Em evento pago, o convocado paga no ato da confirmação?
- **Impacto se não respondida:** RF-10 e UC-02 não podem ser especificados. A pergunta 4 é
  particularmente crítica: ela determina se a lista de espera é uma fila real ou apenas uma
  notificação de oportunidade.
- **Decisão provisória:** UC-02 foi redigido assumindo **FIFO com prazo de resposta parametrizável
  e vaga bloqueada durante o prazo** — a alternativa mais justa com o participante — e o
  pressuposto está **marcado explicitamente dentro do caso de uso**.
- **Regra vinculada:** RN-15

---

### GAP-04
**🔴 Critério de emissão do certificado**

- **Observação de origem:** *"Não foi definido se os certificados serão emitidos automaticamente ou dependerão da confirmação da presença."*
- **Stakeholder responsável:** Organizadores
- **Perguntas:**
  1. Basta estar inscrito e o evento ter ocorrido, ou é exigida presença comprovada?
  2. Se a presença é exigida, **como** ela será registrada (check-in no local, QR code, lista assinada, tempo mínimo de conexão em evento on-line)?
  3. Existe percentual mínimo de participação em eventos de vários dias?
  4. O certificado registra carga horária? Ela varia conforme a presença efetiva?
  5. O critério é o mesmo para todos os tipos de evento?
- **Impacto se não respondida:** determina a **existência ou não de RF-19** (registro de presença).
  Esta lacuna não muda apenas um parâmetro: ela adiciona ou remove um módulo inteiro do escopo,
  com impacto direto em prazo e custo.
- **Decisão provisória:** RF-18 especificado com **critério de elegibilidade parametrizável por
  evento**; RF-19 marcado como **requisito condicional**, fora da linha de base até que a decisão
  seja tomada.
- **Regra vinculada:** RN-13

---

### GAP-05
**🟠 Canais de envio de comprovantes e notificações**

- **Observação de origem:** *"Não foi informado como serão enviados comprovantes de inscrição e demais notificações aos participantes."*
- **Stakeholder responsável:** Organizadores + Equipe de TI
- **Perguntas:**
  1. Quais canais: e-mail, SMS, WhatsApp, notificação dentro do próprio sistema?
  2. O participante pode escolher seus canais ou definir quais notificações deseja receber?
  3. O comprovante é anexo em PDF, link ou apenas texto no corpo da mensagem?
  4. Existe exigência de confirmação de entrega/leitura?
  5. Se o envio falhar, o comprovante continua acessível no sistema?
- **Impacto se não respondida:** afeta RF-05 e RF-21, além de custo operacional (SMS e WhatsApp
  são serviços tarifados) e escopo de integração.
- **Decisão provisória:** especificado **e-mail como canal padrão + disponibilidade permanente do
  comprovante dentro do sistema** (RF-06), o que garante o resultado esperado mesmo se a entrega
  externa falhar. Demais canais tratados como extensão futura.

---

### GAP-06
**🔴 Momento da reserva da vaga no fluxo de pagamento**

- **Observação de origem:** *"Não está definido se a vaga será reservada no momento em que o participante iniciar o pagamento ou somente após sua confirmação."*
- **Stakeholder responsável:** Organizadores + Equipe Financeira
- **Perguntas:**
  1. A vaga é bloqueada quando o participante inicia o pagamento?
  2. Se sim, por quanto tempo a reserva permanece válida?
  3. Como fica o boleto, cuja compensação leva dias — a vaga fica presa todo esse período?
  4. Expirada a reserva, a vaga volta ao público ou vai para a lista de espera?
  5. O que acontece se o pagamento for confirmado **depois** da expiração da reserva, com o evento já lotado?
- **Impacto se não respondida:** é a lacuna **de maior impacto técnico** do conjunto. Ela define
  se existe o conceito de *reserva temporária com expiração*, o que altera o modelo de estados da
  inscrição, o fluxo de UC-01, a interação com a lista de espera (UC-02) e o requisito de
  concorrência RNF-02. A pergunta 5 descreve um cenário de conflito real que **não foi levantado
  em nenhuma entrevista** e que geraria incidente em produção.
- **Decisão provisória:** UC-01 foi escrito com **reserva temporária de prazo parametrizável**,
  por ser a alternativa que protege o participante que já iniciou o pagamento. O pressuposto está
  sinalizado dentro do caso de uso.
- **Regra vinculada:** RN-14

---

### GAP-07
**🟠 Tratamento de inscrições com horários conflitantes**

- **Observação de origem:** *"Não foi discutido como o sistema deverá tratar tentativas de inscrição em atividades com horários conflitantes."*
- **Stakeholder responsável:** Organizadores
- **Perguntas:**
  1. O sistema deve **impedir** a inscrição ou apenas **alertar** e deixar o participante decidir?
  2. Sobreposição parcial (atividades que se cruzam em 15 minutos) conta como conflito?
  3. Deve-se considerar tempo de deslocamento entre salas/locais diferentes?
  4. Há perfis autorizados a ignorar o bloqueio (ex.: organizador inscrevendo um convidado)?
- **Impacto se não respondida:** afeta RF-08 e a experiência de inscrição. Um bloqueio rígido
  incorreto frustra o participante; a ausência de bloqueio gera ocupação de vagas por quem não
  poderá comparecer — exatamente o desperdício que a lista de espera pretende evitar.
- **Decisão provisória:** especificado como **bloqueio com mensagem explicativa**, indicando qual
  atividade gerou o conflito. É o comportamento coerente com RN-07 e com o objetivo de controle
  de vagas.
- **Regra vinculada:** RN-07

---

### GAP-08
**🟠 Dados de participantes visíveis ao palestrante**

- **Observação de origem:** *"Não foi definido quais informações dos participantes poderão ser visualizadas pelos palestrantes."*
- **Stakeholder responsável:** Organizadores + responsável pela proteção de dados da Eventus
- **Perguntas:**
  1. Quais campos são realmente necessários: nome? instituição? cargo? e-mail? telefone?
  2. **Qual a finalidade** declarada para cada campo? (a LGPD exige finalidade específica, não conveniência)
  3. O participante é informado de que seus dados serão vistos pelo palestrante?
  4. O palestrante pode exportar a lista? Se sim, o dado sai do controle da Eventus — há termo de responsabilidade?
  5. O acesso permanece disponível após o término do evento? Por quanto tempo?
- **Impacto se não respondida:** exposição indevida de dados pessoais. É a lacuna de maior
  **risco jurídico** do conjunto, ainda que de baixa complexidade técnica.
- **Decisão provisória:** adotado o **conjunto mínimo** (nome e situação da inscrição), por ser a
  alternativa conservadora. Ampliação depende de finalidade declarada.
- **Requisitos vinculados:** RF-17, RNF-13, RN-10

---

### GAP-09
**🟡 Ausência integral de requisitos não funcionais**

- **Observação de origem:** *"Não foram levantados requisitos relacionados à segurança, desempenho, disponibilidade, acessibilidade e privacidade dos dados."*
- **Stakeholder responsável:** Equipe de TI + Organizadores
- **Encaminhamento:** esta lacuna foi tratada de forma diferente das demais. Em vez de uma única
  pergunta, ela originou um **documento inteiro** —
  [02-requisitos-nao-funcionais.md](02-requisitos-nao-funcionais.md) — com 18 RNFs candidatos,
  dos quais **8 estão marcados como provisórios (🟡)** e constituem pauta direta de reunião.
- **Impacto se não respondida:** conforme a Unidade I, é o caminho clássico para um sistema
  *funcionalmente correto, porém inadequado ao contexto de uso*.

---

## Parte B — Ambiguidades (AMB)

Termos presentes na elicitação que admitem mais de uma interpretação.

### AMB-01
**"Acompanhar a quantidade de inscritos em tempo real"** — E-ORG

- **Problema:** "tempo real" não é critério verificável. Pode significar atualização instantânea
  via push, atualização a cada minuto, ou simplesmente "sem precisar consolidar planilha à mão"
  — que, dado o contexto atual da Eventus, é a leitura mais provável.
- **Pergunta ao stakeholder:** qual decisão você toma olhando esse número, e com que rapidez
  precisa tomá-la?
- **Resolução aplicada:** substituído por **RNF-03** (latência máxima de 30 s), marcado como
  provisório até a resposta.

### AMB-02
**"Receber um comprovante logo após a inscrição"** — E-PAR

- **Problema:** "logo após" é impreciso, e "receber" não define canal nem formato.
- **Resolução aplicada:** especificado como disponibilização **imediata dentro do sistema**
  (RF-05/RF-06) mais envio por e-mail (RF-21), com o canal sujeito a [GAP-05](#gap-05).

### AMB-03
**"Confirmar os pagamentos antes de liberar determinadas inscrições"** — E-FIN

- **Problema:** *quais* inscrições são "determinadas"? Todas as pagas? Apenas acima de certo
  valor? Apenas de certos tipos de evento?
- **Impacto:** define diretamente o comportamento de RN-04 e o fluxo de UC-01.
- **Resolução aplicada:** modelado como **atributo do evento** (`exigeConfirmacaoPagamento`),
  aguardando definição.

### AMB-04
**"Os workshops que acontecem no mesmo horário devem ocorrer simultaneamente"** — E-ORG

- **Problema:** a frase é quase tautológica e admite ao menos duas leituras: (a) constatação de
  que atividades concorrentes existem na grade, logo o participante deve escolher entre elas;
  (b) exigência de que o sistema **agende** atividades em paralelo.
- **Resolução aplicada:** adotada a leitura (a), que é coerente com a lacuna sobre conflito de
  horários ([GAP-07](#gap-07)) e origina RN-07. **A leitura precisa ser confirmada** — se a
  intenção era (b), há um requisito de montagem de grade de programação inteiramente ausente do
  escopo.

---

## Parte C — Inconsistências (INC)

Pontos em que informações de diferentes stakeholders divergem entre si.

### INC-01
**Mesmo dia × mesmo horário**

| Fonte | Afirmação |
|---|---|
| Participantes | *"Gostaria de me inscrever em vários workshops que acontecerão no mesmo dia."* |
| Organizadores | *"Os workshops que acontecem no mesmo horário devem ocorrer simultaneamente."* |

- **Natureza:** contradição **aparente**, não real. "Mesmo dia" e "mesmo horário" são coisas
  distintas — a colisão só existe quando há sobreposição de horário.
- **Resolução:** desdobrada em duas regras complementares — **RN-08** (múltiplas inscrições no
  mesmo dia são permitidas) e **RN-07** (sobreposição de horário não é permitida) — mais **RF-08**
  (detecção de conflito). Nenhum dos dois grupos foi contrariado.

### INC-02
**Autonomia de cancelamento × política restritiva**

| Fonte | Afirmação |
|---|---|
| Participantes | *"Quando não puder participar, gostaria de cancelar minha inscrição sem precisar entrar em contato com a organização."* |
| Organizadores | *"Nem todos os eventos permitem o cancelamento da inscrição."* |

- **Natureza:** conflito **real** de interesses, do tipo descrito na seção 2.1.3.3 da Unidade II —
  usuários querem autonomia, gestores querem controle.
- **Resolução:** o conflito **não foi resolvido arbitrariamente na análise**. Foi modelado como
  **RN-02** (política de cancelamento por evento): quando o evento permite, o participante cancela
  sozinho — atendendo integralmente a expectativa de autonomia; quando não permite, o sistema
  informa isso **de forma transparente no momento da inscrição**, e não apenas na hora de cancelar.
- **Ponto que exige negociação:** a Eventus deve decidir se é aceitável ter eventos com
  cancelamento totalmente vedado, considerando o direito de arrependimento previsto no art. 49 do
  Código de Defesa do Consumidor para contratações fora do estabelecimento. **Esta questão não foi
  levantada por nenhum stakeholder e é a que apresenta maior risco jurídico do conjunto.**

### INC-03
**Cancelamento pelo participante × ausência de tratamento para cancelamento do evento**

- **Natureza:** lacuna de simetria. Toda a elicitação trata do participante cancelando sua
  inscrição. **Nenhuma fala trata da Eventus cancelando ou adiando um evento** — situação
  corriqueira no domínio, com consequências diretas em reembolso (RF-15), notificação (RF-21) e
  certificado (RF-18).
- **Resolução:** registrado como escopo faltante, encaminhado junto a [GAP-02](#gap-02).

---

## Painel consolidado

| ID | Descrição resumida | Status | Bloqueia | Responsável |
|---|---|---|---|---|
| GAP-01 | Prazo de cancelamento | 🔴 | RF-07, UC-03 | Organizadores |
| GAP-02 | Critérios de reembolso | 🔴 | RF-15 | Financeiro |
| GAP-03 | Funcionamento da lista de espera | 🔴 | RF-10, UC-02 | Organizadores |
| GAP-04 | Critério do certificado | 🔴 | RF-18, RF-19 | Organizadores |
| GAP-05 | Canais de notificação | 🟠 | RF-05, RF-21 | Organizadores + TI |
| GAP-06 | Momento da reserva da vaga | 🔴 | RF-04, RF-14, UC-01 | Organizadores + Financeiro |
| GAP-07 | Tratamento de conflito de horário | 🟠 | RF-08 | Organizadores |
| GAP-08 | Dados visíveis ao palestrante | 🟠 | RF-17 | Organizadores + DPO |
| GAP-09 | Ausência de RNFs | 🟡 | transversal | TI + Organizadores |
| AMB-01 | "Tempo real" | ✅ resolvida via RNF-03 | — | — |
| AMB-02 | "Logo após a inscrição" | ✅ resolvida via RF-05/RF-06 | — | — |
| AMB-03 | "Determinadas inscrições" | 🟠 | RN-04, UC-01 | Financeiro |
| AMB-04 | "Ocorrer simultaneamente" | 🟡 | RN-07 | Organizadores |
| INC-01 | Mesmo dia × mesmo horário | ✅ resolvida via RN-07 + RN-08 | — | — |
| INC-02 | Autonomia × política de cancelamento | 🟠 modelada, exige negociação | RF-07 | Organizadores + Jurídico |
| INC-03 | Cancelamento do evento pela Eventus | 🔴 escopo ausente | RF-15, RF-21 | Organizadores |

**Totais:** 9 lacunas · 4 ambiguidades · 3 inconsistências = **16 questões**, das quais **6 são
bloqueantes** para a especificação completa.

> As três questões destacadas em negrito ao longo do documento — GAP-06 (pergunta 5),
> INC-02 (risco do CDC) e INC-03 (cancelamento do evento) — **não constavam das observações do
> documento de elicitação**. Surgiram durante a análise crítica e representam o retorno concreto
> desta etapa.
