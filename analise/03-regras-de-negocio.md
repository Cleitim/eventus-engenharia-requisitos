# Regras de Negócio — Sistema de Gestão de Eventos (Eventus)

Regras de negócio são **políticas, normas ou decisões da organização** que orientam ou restringem
a execução das funcionalidades. Elas não são funcionalidades.

> **Critério de separação aplicado** (dica da seção 1.2.3 da Unidade I):
> *se a informação continua válida mesmo sem a existência do sistema, provavelmente é uma regra
> de negócio.*
>
> Exemplo desta análise: *"o sistema deve permitir cancelar a inscrição"* é um **requisito
> funcional** (RF-07). Já *"nem todos os eventos permitem cancelamento"* é uma **regra de negócio**
> (RN-02) — ela já vale hoje, na operação com planilhas, e continuaria valendo se o sistema
> jamais fosse construído.

---

## Regras confirmadas

### RN-01 — Modalidade de cobrança do evento
Um evento é **gratuito** ou **pago**. A modalidade é definida na criação do evento e determina se
haverá cobrança na inscrição.

- **Origem:** E-FIN — *"Alguns eventos são gratuitos e outros exigem pagamento."*
- **Aplica-se a:** RF-04, RF-11, RF-14

### RN-02 — Política de cancelamento é atributo do evento
Cada evento define se **permite ou não** o cancelamento da inscrição pelo participante. O sistema
deve respeitar essa definição por evento, e não aplicar uma política única global.

- **Origem:** E-ORG — *"Nem todos os eventos permitem o cancelamento da inscrição."*
- **Aplica-se a:** RF-07, RF-11
- **Nota de análise:** esta regra **conflita** com a expectativa dos participantes
  (*"gostaria de cancelar minha inscrição"*, sem ressalvas). Ver
  [INC-02](04-lacunas-ambiguidades-inconsistencias.md#inc-02). A modelagem como atributo do evento
  é justamente o que permite acomodar os dois lados sem escolher arbitrariamente um deles.

### RN-03 — Política de reembolso é atributo do evento
O direito a reembolso em caso de cancelamento é definido **por evento**, podendo ser integral,
parcial ou inexistente.

- **Origem:** E-FIN — *"Em alguns casos o participante tem direito ao reembolso, em outros não."*
- **Aplica-se a:** RF-07, RF-11, RF-15
- **Pendência:** os critérios que determinam cada caso não foram informados — ver [GAP-02](04-lacunas-ambiguidades-inconsistencias.md#gap-02).

### RN-04 — Efetivação de inscrição condicionada ao pagamento
Em eventos cuja política exija confirmação prévia de pagamento, a inscrição só é considerada
**confirmada** após a confirmação do pagamento. Até lá, permanece na situação *pendente de pagamento*.

- **Origem:** E-FIN — *"Precisamos confirmar os pagamentos antes de liberar determinadas inscrições."*
- **Aplica-se a:** RF-04, RF-14
- **Pendência:** [AMB-03](04-lacunas-ambiguidades-inconsistencias.md#amb-03) — *quais* inscrições são "determinadas"?

### RN-05 — Limite de vagas por evento
Cada evento possui um número máximo de vagas. Atingido esse limite, o evento é considerado
**lotado** e não aceita novas inscrições confirmadas.

- **Origem:** E-ORG — *"Precisamos controlar automaticamente o número de vagas."*
- **Aplica-se a:** RF-04, RF-09, RF-10, RF-11

### RN-06 — Lista de espera é opcional por evento
A existência de lista de espera é definida por evento. Um evento lotado sem lista de espera
habilitada simplesmente não aceita novas inscrições.

- **Origem:** E-ORG — *"...seria interessante criar uma lista de espera"* (formulação condicional, não universal)
- **Aplica-se a:** RF-10, RF-11

### RN-07 — Impedimento de sobreposição de horários
Um participante não pode possuir duas inscrições ativas em atividades cujos horários se
sobreponham.

- **Origem:** DER, a partir de E-ORG — *"Os workshops que acontecem no mesmo horário devem ocorrer simultaneamente"* (isto é: são concorrentes entre si, não sequenciais).
- **Aplica-se a:** RF-04, RF-08
- **Pendência:** [GAP-07](04-lacunas-ambiguidades-inconsistencias.md#gap-07) — bloqueio rígido ou alerta com confirmação?

### RN-08 — Múltiplas inscrições no mesmo dia são permitidas
Um participante pode se inscrever em mais de uma atividade no mesmo dia, desde que respeitada a RN-07.

- **Origem:** E-PAR — *"Gostaria de me inscrever em vários workshops que acontecerão no mesmo dia."*
- **Aplica-se a:** RF-04, RF-08
- **Nota de análise:** RN-07 e RN-08 nasceram de falas aparentemente contraditórias de grupos
  diferentes. Explicitá-las como duas regras complementares — *mesmo dia sim, mesmo horário não* —
  foi o que resolveu a contradição aparente. Ver [INC-01](04-lacunas-ambiguidades-inconsistencias.md#inc-01).

### RN-09 — Certificado somente após o término do evento
O certificado de participação só pode ser emitido após a data e hora de encerramento do evento.

- **Origem:** E-PAR — *"Quero conseguir emitir meu certificado **depois do evento**."*
- **Aplica-se a:** RF-18

### RN-10 — Visibilidade restrita ao escopo do palestrante
O palestrante só pode acessar dados de participantes inscritos nas atividades sob sua própria
responsabilidade.

- **Origem:** E-PAL, interpretada com o princípio da finalidade (LGPD)
- **Aplica-se a:** RF-17
- **Pendência:** [GAP-08](04-lacunas-ambiguidades-inconsistencias.md#gap-08) — *quais campos*?

### RN-11 — Inscrição única por participante em cada evento
Um participante não pode possuir mais de uma inscrição ativa no mesmo evento. Após cancelar,
pode se inscrever novamente se houver vaga e o período de inscrição estiver aberto.

- **Origem:** DER — necessidade implícita; sem ela, o controle de vagas (RN-05) é contornável.
- **Aplica-se a:** RF-04, RF-07

---

## Regras pendentes de definição

> As quatro regras abaixo **não foram inventadas**. Estão registradas como lacunas porque a
> ausência delas impede a especificação completa dos requisitos correspondentes. Cada uma
> corresponde diretamente a uma observação do documento de elicitação.

### RN-12 ⏳ — Prazo limite para cancelamento
**Estado:** indefinido. O documento registra: *"Não foi definido até quando o participante poderá
cancelar sua inscrição."*
**Bloqueia:** RF-07, [UC-03](../especificacao/03-casos-de-uso.md#uc-03--cancelar-inscrição-com-eventual-reembolso)
**Ver:** [GAP-01](04-lacunas-ambiguidades-inconsistencias.md#gap-01)
**Encaminhamento:** modelado como **prazo parametrizável por evento** (em horas antes do início),
mantendo a decisão do valor com a Eventus. Assim a especificação avança sem fixar um número
arbitrário.

### RN-13 ⏳ — Critério de elegibilidade para o certificado
**Estado:** indefinido. *"Não foi definido se os certificados serão emitidos automaticamente ou
dependerão da confirmação da presença."*
**Bloqueia:** RF-18 e a **existência** de RF-19 (registro de presença)
**Ver:** [GAP-04](04-lacunas-ambiguidades-inconsistencias.md#gap-04)

### RN-14 ⏳ — Momento da reserva da vaga no fluxo de pagamento
**Estado:** indefinido. *"Não está definido se a vaga será reservada no momento em que o
participante iniciar o pagamento ou somente após sua confirmação."*
**Bloqueia:** RF-04, RF-09, RF-14, [UC-01](../especificacao/03-casos-de-uso.md#uc-01--realizar-inscrição-em-evento-pago)
**Ver:** [GAP-06](04-lacunas-ambiguidades-inconsistencias.md#gap-06)
**Impacto:** é a lacuna de maior efeito técnico do conjunto. Ela define se existe ou não o
conceito de *reserva temporária com expiração* no modelo — o que altera fluxo, estados da
inscrição e o comportamento da lista de espera.

### RN-15 ⏳ — Funcionamento da lista de espera
**Estado:** indefinido. *"Não foi informado como funcionará a lista de espera."*
**Bloqueia:** RF-10, [UC-02](../especificacao/03-casos-de-uso.md#uc-02--ingressar-em-lista-de-espera-e-ser-convocado)
**Ver:** [GAP-03](04-lacunas-ambiguidades-inconsistencias.md#gap-03)
**Sub-decisões necessárias:** ordem de convocação (FIFO ou por critério?), prazo de resposta do
convocado, comportamento em caso de não resposta, e se a lista tem tamanho máximo.

---

## Resumo

| Situação | Quantidade | Identificadores |
|---|---|---|
| ✅ Confirmadas | 11 | RN-01 a RN-11 |
| ⏳ Pendentes de definição | 4 | RN-12 a RN-15 |

**Observação final.** As quatro regras pendentes correspondem a 4 das 9 observações do documento
de elicitação. Elas foram deliberadamente mantidas **em aberto** em vez de preenchidas com valores
plausíveis — a decisão é da Eventus, não da análise.
