# Casos de Uso — Sistema de Gestão de Eventos (Eventus)

## Por que apenas três casos de uso

A Unidade III observa que casos de uso, por apresentarem maior nível de detalhamento, **demandam
mais tempo de elaboração** do que outros artefatos, e que sua utilização depende das
características do projeto.

Aplicando esse critério, foram detalhados em caso de uso **somente os três fluxos com alta
densidade de exceções e efeito financeiro ou sobre direitos do participante**:

| Caso de uso | Por que foi detalhado |
|---|---|
| **UC-01** — Inscrição em evento pago | Envolve dinheiro, concorrência por vaga, estados intermediários e três pendências abertas |
| **UC-02** — Lista de espera | Fila com convocação, prazos e reentrada no fluxo de inscrição — sequência impossível de comunicar em uma história |
| **UC-03** — Cancelamento com reembolso | Cruza duas políticas do evento, tem efeito financeiro e materializa um conflito real entre stakeholders |

As demais 15 funcionalidades ficaram representadas por **história de usuário + critérios de
aceitação**, que para elas comunicam o necessário a custo muito menor. Detalhar tudo em caso de
uso produziria documentação volumosa e de baixo retorno.

---

## UC-01 — Realizar inscrição em evento pago

> ⚠️ **Pressuposto sinalizado.** Os passos 6, 7 e o fluxo A3 assumem **reserva temporária da vaga
> durante o pagamento**. Essa é a decisão provisória registrada em
> [GAP-06](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-06) — **não é uma definição da
> Eventus**. Se a decisão for "vaga reservada apenas após confirmação", este caso de uso muda
> estruturalmente.

| Campo | Descrição |
|---|---|
| **Nome** | Realizar inscrição em evento pago |
| **Objetivo** | Permitir que um participante se inscreva em evento pago, com a vaga efetivada conforme a política de pagamento do evento |
| **Ator principal** | Participante |
| **Atores secundários** | Equipe Financeira · Serviço de pagamento (externo) |
| **Requisitos** | RF-04, RF-05, RF-08, RF-09, RF-14, RF-21 |
| **Regras** | RN-01, RN-04, RN-05, RN-07, RN-11, RN-14 ⏳ |
| **Pré-condições** | Participante autenticado; evento pago com inscrições abertas e ao menos uma vaga disponível; participante sem inscrição ativa no evento |

### Fluxo principal

1. O participante seleciona um evento pago no catálogo.
2. O sistema apresenta os dados do evento, o valor da inscrição e as políticas de cancelamento e reembolso.
3. O participante solicita a inscrição.
4. O sistema verifica se há vaga disponível.
5. O sistema verifica se há conflito de horário com outras inscrições ativas do participante *(RN-07)*.
6. ⚠️ O sistema registra a inscrição com situação **pendente de pagamento** e reserva a vaga pelo prazo configurado.
7. ⚠️ O sistema informa o valor, as instruções de pagamento e o horário-limite da reserva.
8. O participante realiza o pagamento pelo meio disponibilizado.
9. A equipe financeira (ou a integração com o serviço de pagamento) confirma o recebimento.
10. O sistema altera a situação da inscrição para **confirmada** e efetiva a vaga *(RN-04)*.
11. O sistema gera o comprovante de inscrição.
12. O sistema notifica o participante sobre a confirmação.

### Fluxos alternativos

**A1 — Evento lotou entre a exibição e a solicitação** *(passo 4)*
O sistema não registra a inscrição e informa que o evento está lotado. Havendo lista de espera
habilitada, oferece o ingresso na fila → [UC-02](#uc-02--ingressar-em-lista-de-espera-e-ser-convocado).
Caso contrário, o caso de uso é encerrado.

**A2 — Conflito de horário detectado** *(passo 5)*
O sistema impede a inscrição e informa qual atividade gerou o conflito *(RN-07,
[GAP-07](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-07))*. Caso de uso encerrado.

**A3 — ⚠️ Reserva expira sem confirmação do pagamento** *(entre 7 e 9)*
O sistema cancela a inscrição pendente, devolve a vaga ao evento e notifica o participante
informando o motivo. Havendo lista de espera, inicia a convocação. Caso de uso encerrado.

**A4 — Evento pago que não exige confirmação prévia** *(passo 6)*
O sistema registra a inscrição diretamente como **confirmada**, com a cobrança pendente, e segue
para o passo 11 *(RN-04, sujeito a [AMB-03](../analise/04-lacunas-ambiguidades-inconsistencias.md#amb-03))*.

**A5 — Participante já possui inscrição ativa no evento** *(passo 3)*
O sistema impede a operação e informa a inscrição existente *(RN-11)*. Caso de uso encerrado.

### Fluxos de exceção

**E1 — Falha na comunicação com o serviço de pagamento** *(passo 8)*
O sistema mantém a inscrição como pendente, preserva a reserva e apresenta a opção de nova
tentativa. **Nenhuma cobrança é registrada sem inscrição correspondente** *(RNF-06)*.

**E2 — ⚠️ Pagamento confirmado após a expiração da reserva, com evento lotado** *(passo 9)*
O sistema não efetiva a inscrição, registra a ocorrência para tratamento manual pela equipe
financeira e notifica o participante.
**Este cenário não foi previsto em nenhuma entrevista.** Foi identificado durante a análise e está
registrado como pergunta 5 de [GAP-06](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-06).
O tratamento acima é uma proposta — envolve dinheiro já recebido de um participante que não terá
vaga, e a decisão é da Eventus.

**E3 — Concorrência pela última vaga** *(passo 4)*
Duas ou mais solicitações disputam a mesma vaga. O sistema efetiva exatamente uma; as demais
seguem por A1. O total de inscrições efetivadas nunca excede o número de vagas *(RNF-02)*.

### Pós-condições

- **Sucesso:** inscrição confirmada, vaga efetivada, comprovante emitido, participante notificado, pagamento registrado na trilha de auditoria *(RNF-10)*.
- **Insucesso:** nenhuma vaga é consumida e nenhuma cobrança permanece sem inscrição correspondente.

---

## UC-02 — Ingressar em lista de espera e ser convocado

> ⚠️ **Pressuposto sinalizado.** Este caso de uso assume **ordem FIFO, prazo de resposta
> parametrizável e vaga bloqueada durante o prazo**. É a decisão provisória de
> [GAP-03](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-03) — **a Eventus não definiu
> o funcionamento da lista de espera**. As seis perguntas em aberto estão em GAP-03.

| Campo | Descrição |
|---|---|
| **Nome** | Ingressar em lista de espera e ser convocado |
| **Objetivo** | Permitir que o participante aguarde vaga em evento lotado e seja convocado quando uma vaga for liberada |
| **Ator principal** | Participante |
| **Atores secundários** | Sistema (temporizador de expiração da convocação) |
| **Requisitos** | RF-10, RF-09, RF-21 |
| **Regras** | RN-05, RN-06, RN-15 ⏳ |
| **Pré-condições** | Participante autenticado; evento lotado com lista de espera habilitada; participante sem inscrição ativa nem posição na lista daquele evento |

### Fluxo principal

1. O participante seleciona um evento marcado como lotado.
2. O sistema informa que o evento está lotado e oferece o ingresso na lista de espera *(RN-06)*.
3. O participante solicita o ingresso.
4. ⚠️ O sistema registra a posição ao final da fila e informa ao participante sua posição atual.
5. Uma vaga é liberada por cancelamento ou expiração de reserva.
6. ⚠️ O sistema identifica o primeiro participante da fila e bloqueia a vaga.
7. O sistema notifica o convocado, informando o prazo para confirmar.
8. O convocado confirma o interesse dentro do prazo.
9. O sistema converte a posição em inscrição e prossegue pelo fluxo de inscrição aplicável — [UC-01](#uc-01--realizar-inscrição-em-evento-pago) para evento pago, inscrição direta para gratuito.
10. O sistema remove a posição da fila e reordena os demais.

### Fluxos alternativos

**A1 — Evento lotado sem lista de espera habilitada** *(passo 2)*
O sistema informa que o evento está lotado e que não há lista de espera. Caso de uso encerrado
*(RN-06)*.

**A2 — ⚠️ Convocado não responde dentro do prazo** *(passo 8)*
O sistema encerra a convocação, libera o bloqueio da vaga e convoca o próximo da fila, retornando
ao passo 6. Se a fila se esvaziar, a vaga retorna ao público geral.

**A3 — Convocado recusa a vaga** *(passo 8)*
O sistema remove sua posição e convoca o próximo, retornando ao passo 6.

**A4 — Participante desiste de aguardar** *(qualquer momento após o passo 4)*
O participante solicita a saída da lista; o sistema remove a posição e reordena os demais.

**A5 — Vaga liberada com a fila vazia** *(passo 6)*
A vaga retorna ao público geral e o evento deixa de ser marcado como lotado.

### Fluxos de exceção

**E1 — ⚠️ Múltiplas vagas liberadas simultaneamente** *(passo 5)*
Cada vaga liberada gera uma convocação independente, respeitando a ordem da fila. Nenhum
participante pode ser convocado para duas vagas do mesmo evento.
**Comportamento não coberto por GAP-03** — identificado nesta análise.

**E2 — Convocado confirma no exato limite do prazo** *(passo 8)*
O sistema deve resolver de forma determinística e a favor do participante: confirmações recebidas
até o instante do limite são aceitas. **Regra proposta pela análise**, sujeita à decisão da Eventus.

### Pós-condições

- **Sucesso:** posição convertida em inscrição, fila reordenada, participante notificado.
- **Insucesso:** vaga desbloqueada e disponível ao próximo da fila ou ao público geral. Nenhuma vaga permanece bloqueada indefinidamente.

---

## UC-03 — Cancelar inscrição com eventual reembolso

> ⚠️ **Pressuposto sinalizado.** O prazo-limite de cancelamento
> ([GAP-01](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-01)) e os critérios de
> reembolso ([GAP-02](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-02)) **não foram
> definidos**. Este caso de uso referencia os parâmetros do evento sem fixar valores.

| Campo | Descrição |
|---|---|
| **Nome** | Cancelar inscrição com eventual reembolso |
| **Objetivo** | Permitir que o participante cancele sua inscrição por conta própria, liberando a vaga e acionando o reembolso quando devido |
| **Ator principal** | Participante |
| **Atores secundários** | Equipe Financeira |
| **Requisitos** | RF-07, RF-09, RF-10, RF-15, RF-21 |
| **Regras** | RN-02, RN-03, RN-12 ⏳, RN-13 ⏳ |
| **Pré-condições** | Participante autenticado com inscrição ativa; evento cuja política permita cancelamento *(RN-02)* |

### Fluxo principal

1. O participante acessa "Minhas inscrições" e seleciona uma inscrição ativa.
2. O sistema verifica a política de cancelamento do evento *(RN-02)*.
3. ⚠️ O sistema verifica se o prazo configurado para cancelamento ainda está válido.
4. ⚠️ O sistema apresenta as consequências do cancelamento, incluindo se haverá reembolso e em qual condição *(RN-03)*.
5. O participante confirma o cancelamento.
6. O sistema altera a situação da inscrição para **cancelada**.
7. O sistema devolve a vaga ao evento *(RF-09)*.
8. ⚠️ Havendo direito a reembolso, o sistema cria a solicitação com o valor apurado pela política e a encaminha à equipe financeira *(RF-15)*.
9. O sistema notifica o participante sobre o cancelamento e, quando aplicável, sobre o reembolso.
10. Havendo lista de espera com participantes aguardando, o sistema inicia a convocação → [UC-02](#uc-02--ingressar-em-lista-de-espera-e-ser-convocado), passo 6.

### Fluxos alternativos

**A1 — Evento não permite cancelamento** *(passo 2)*
A ação não é oferecida ao participante, e o sistema informa a política do evento. Caso de uso
encerrado *(RN-02)*.

> **Nota sobre [INC-02](../analise/04-lacunas-ambiguidades-inconsistencias.md#inc-02).** Este é o
> ponto exato onde o conflito entre a autonomia desejada pelos participantes e a política
> restritiva dos organizadores se materializa. A especificação exige que a restrição seja exibida
> **no momento da inscrição** *(CA-11)*, e não apenas aqui — o participante não deve descobrir a
> política somente quando tenta cancelar.

**A2 — ⚠️ Prazo de cancelamento expirado** *(passo 3)*
O sistema impede o cancelamento e informa a data-limite que havia sido estabelecida. Caso de uso
encerrado.

**A3 — ⚠️ Cancelamento sem direito a reembolso** *(passo 4)*
O sistema informa explicitamente que não haverá devolução e exige confirmação adicional antes de
prosseguir para o passo 5.

**A4 — Inscrição ainda pendente de pagamento** *(passo 1)*
O cancelamento é efetivado sem gerar reembolso, e a cobrança pendente é baixada.

**A5 — Participante desiste do cancelamento** *(passo 5)*
Nenhuma alteração é realizada. Caso de uso encerrado.

### Fluxos de exceção

**E1 — Falha ao registrar a solicitação de reembolso** *(passo 8)*
O cancelamento **não** é efetivado. Cancelamento e criação da solicitação de reembolso devem ser
atômicos — cancelar a inscrição sem registrar o reembolso devido deixaria o participante sem vaga
e sem restituição *(RNF-06)*.

**E2 — ⚠️ Evento cancelado pela Eventus**
**Cenário ausente da elicitação** — ver
[INC-03](../analise/04-lacunas-ambiguidades-inconsistencias.md#inc-03). Toda a elicitação trata do
participante cancelando sua inscrição; ninguém tratou da organização cancelando o evento. Nesse
caso, a política de reembolso do evento provavelmente **não deve** se aplicar (o participante não
deu causa), mas isso precisa ser decidido pela Eventus, não presumido aqui.

### Pós-condições

- **Sucesso:** inscrição cancelada, vaga devolvida, solicitação de reembolso registrada quando devida, participante notificado, operação gravada na auditoria *(RNF-10)*.
- **Insucesso:** inscrição permanece inalterada; nenhuma vaga é devolvida indevidamente.

---

## Cobertura dos casos de uso

| | UC-01 | UC-02 | UC-03 |
|---|---|---|---|
| Fluxos alternativos | 5 | 5 | 5 |
| Fluxos de exceção | 3 | 2 | 2 |
| Pendências referenciadas | GAP-06, GAP-07, AMB-03 | GAP-03 | GAP-01, GAP-02, INC-02, INC-03 |
| Passos marcados ⚠️ | 5 | 4 | 5 |

**Ponto de atenção.** Três fluxos — UC-01/E2, UC-02/E1 e UC-03/E2 — descrevem situações que
**não apareceram em nenhuma entrevista** e que também **não constavam das nove observações** do
documento de elicitação. Emergiram ao detalhar os fluxos de exceção e ao cruzar as pendências
entre si. São o retorno mais concreto da decisão de detalhar estes três fluxos em caso de uso:
uma história de usuário não teria estrutura para expor nenhum dos três.
