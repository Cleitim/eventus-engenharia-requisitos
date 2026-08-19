# Histórias de Usuário — Sistema de Gestão de Eventos (Eventus)

Formato adotado (seção 3.2.2 da Unidade III):

> **Como** \<tipo de usuário\>, **quero** \<funcionalidade\>, **para** \<benefício esperado\>.

Cada história aponta para seus critérios de aceitação em
[02-criterios-de-aceitacao.md](02-criterios-de-aceitacao.md) e para os requisitos que a originaram.

**Legenda:** 🔴 bloqueada por pendência · ⚙️ depende de regra parametrizável ainda indefinida

---

## Participante

### HU-01 — Encontrar eventos disponíveis
> **Como** participante, **quero** visualizar todos os eventos disponíveis em um único lugar,
> **para** escolher aqueles em que desejo me inscrever sem precisar procurar informação em vários canais.

`RF-01` `RF-02` · Prioridade: **Must have** · Critérios: [CA-01](02-criterios-de-aceitacao.md#ca-01--hu-01-encontrar-eventos-disponíveis)

---

### HU-02 — Inscrever-se em um evento gratuito
> **Como** participante, **quero** me inscrever em um evento gratuito com poucos passos,
> **para** garantir minha vaga rapidamente.

`RF-04` `RF-09` `RN-01` `RN-05` `RN-11` · Prioridade: **Must have** · Critérios: [CA-02](02-criterios-de-aceitacao.md#ca-02--hu-02-inscrever-se-em-um-evento-gratuito)

---

### HU-03 — Inscrever-se em um evento pago ⚙️
> **Como** participante, **quero** me inscrever em um evento pago e efetuar o pagamento,
> **para** ter minha vaga confirmada.

`RF-04` `RF-14` `RN-01` `RN-04` · Prioridade: **Must have** · Caso de uso: [UC-01](03-casos-de-uso.md#uc-01--realizar-inscrição-em-evento-pago) · Critérios: [CA-03](02-criterios-de-aceitacao.md#ca-03--hu-03-inscrever-se-em-um-evento-pago)

> ⚙️ O comportamento da vaga durante o pagamento depende de [GAP-06](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-06). Os critérios assumem reserva temporária e sinalizam esse pressuposto.

---

### HU-04 — Receber comprovante de inscrição
> **Como** participante, **quero** receber um comprovante logo após a inscrição,
> **para** ter registro de que minha participação foi registrada.

`RF-05` `RF-21` · Prioridade: **Must have** · Critérios: [CA-04](02-criterios-de-aceitacao.md#ca-04--hu-04-receber-comprovante-de-inscrição)

> Resolve [AMB-02](../analise/04-lacunas-ambiguidades-inconsistencias.md#amb-02). O comprovante fica disponível no sistema **e** é enviado por e-mail — assim o resultado esperado se sustenta mesmo se a entrega externa falhar.

---

### HU-05 — Acompanhar minhas inscrições
> **Como** participante, **quero** consultar todas as minhas inscrições e sua situação atual,
> **para** saber em quais eventos estou confirmado e o que ainda depende de mim.

`RF-06` · Prioridade: **Must have** · Critérios: [CA-05](02-criterios-de-aceitacao.md#ca-05--hu-05-acompanhar-minhas-inscrições)

---

### HU-06 — Cancelar minha inscrição sem contato com a organização 🔴
> **Como** participante, **quero** cancelar minha inscrição por conta própria,
> **para** liberar minha vaga sem precisar telefonar ou escrever para a organização.

`RF-07` `RN-02` `RN-03` `RN-12⏳` · Prioridade: **Must have** · Caso de uso: [UC-03](03-casos-de-uso.md#uc-03--cancelar-inscrição-com-eventual-reembolso) · Critérios: [CA-06](02-criterios-de-aceitacao.md#ca-06--hu-06-cancelar-minha-inscrição)

> 🔴 Bloqueada por [GAP-01](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-01) (prazo) e [GAP-02](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-02) (reembolso).
> Reflete [INC-02](../analise/04-lacunas-ambiguidades-inconsistencias.md#inc-02): a autonomia pedida pelo participante existe **onde a política do evento permitir**, e essa condição é informada no momento da inscrição — não apenas quando ele tenta cancelar.

---

### HU-07 — Entrar na lista de espera de um evento lotado 🔴
> **Como** participante, **quero** entrar na lista de espera quando um evento estiver lotado,
> **para** ter chance de participar caso alguém cancele.

`RF-10` `RN-06` `RN-15⏳` · Prioridade: **Should have** · Caso de uso: [UC-02](03-casos-de-uso.md#uc-02--ingressar-em-lista-de-espera-e-ser-convocado) · Critérios: [CA-07](02-criterios-de-aceitacao.md#ca-07--hu-07-lista-de-espera)

> 🔴 Bloqueada por [GAP-03](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-03).

---

### HU-08 — Inscrever-me em vários workshops no mesmo dia
> **Como** participante, **quero** me inscrever em vários workshops no mesmo dia,
> **para** aproveitar ao máximo minha ida ao evento — sendo avisado quando dois deles ocorrerem
> no mesmo horário.

`RF-08` `RN-07` `RN-08` · Prioridade: **Must have** · Critérios: [CA-08](02-criterios-de-aceitacao.md#ca-08--hu-08-múltiplos-workshops-e-conflito-de-horário)

> Materializa a resolução de [INC-01](../analise/04-lacunas-ambiguidades-inconsistencias.md#inc-01): mesmo dia é permitido, mesmo horário não. A segunda oração do "para" é intencional — comunica ao participante que o bloqueio o protege, em vez de restringi-lo arbitrariamente.

---

### HU-09 — Emitir meu certificado 🔴
> **Como** participante, **quero** emitir meu certificado após o evento,
> **para** comprovar minha participação.

`RF-18` `RF-20` `RN-09` `RN-13⏳` · Prioridade: **Must have** · Critérios: [CA-09](02-criterios-de-aceitacao.md#ca-09--hu-09-emitir-certificado)

> 🔴 Bloqueada por [GAP-04](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-04).

---

### HU-10 — Ser notificado sobre mudanças na minha inscrição
> **Como** participante, **quero** ser avisado quando algo mudar na minha inscrição ou no evento,
> **para** não perder prazos nem descobrir tarde demais que houve alteração.

`RF-21` · Prioridade: **Must have** · Critérios: [CA-10](02-criterios-de-aceitacao.md#ca-10--hu-10-notificações)

---

## Organizador

### HU-11 — Criar e configurar um evento
> **Como** organizador, **quero** cadastrar um evento definindo vagas, cobrança e políticas de
> cancelamento e certificado, **para** que o sistema aplique automaticamente essas regras a todas
> as inscrições.

`RF-11` `RN-01` `RN-02` `RN-03` `RN-05` `RN-06` · Prioridade: **Must have** · Critérios: [CA-11](02-criterios-de-aceitacao.md#ca-11--hu-11-criar-e-configurar-evento)

> Esta é a história que sustenta o modelo adotado em toda a especificação: as políticas divergentes entre stakeholders viram **configuração do evento**, não código condicional espalhado.

---

### HU-12 — Ter o controle de vagas feito pelo sistema
> **Como** organizador, **quero** que o sistema controle automaticamente o número de vagas,
> **para** não depender de conferência manual em planilha e não correr risco de aceitar mais
> inscritos do que a capacidade.

`RF-09` `RNF-02` `RN-05` · Prioridade: **Must have** · Critérios: [CA-12](02-criterios-de-aceitacao.md#ca-12--hu-12-controle-automático-de-vagas)

---

### HU-13 — Acompanhar as inscrições de um evento
> **Como** organizador, **quero** acompanhar a quantidade de inscritos e a situação das inscrições,
> **para** tomar decisões durante o período de inscrições.

`RF-12` `RNF-03` · Prioridade: **Must have** · Critérios: [CA-13](02-criterios-de-aceitacao.md#ca-13--hu-13-painel-de-acompanhamento)

> Resolve [AMB-01](../analise/04-lacunas-ambiguidades-inconsistencias.md#amb-01): "tempo real" foi substituído por latência máxima verificável (RNF-03).

---

### HU-14 — Consultar e exportar a relação de inscritos
> **Como** organizador, **quero** consultar e exportar a relação de inscritos de um evento,
> **para** organizar credenciamento, materiais e logística.

`RF-13` `RNF-08` `RNF-12` · Prioridade: **Should have** · Critérios: [CA-14](02-criterios-de-aceitacao.md#ca-14--hu-14-relação-de-inscritos)

---

## Equipe Financeira

### HU-15 — Confirmar pagamentos ⚙️
> **Como** integrante da equipe financeira, **quero** confirmar os pagamentos recebidos,
> **para** que apenas inscrições efetivamente pagas sejam liberadas.

`RF-14` `RN-04` `RNF-06` `RNF-10` · Prioridade: **Must have** · Critérios: [CA-15](02-criterios-de-aceitacao.md#ca-15--hu-15-confirmar-pagamento)

> ⚙️ Escopo de "determinadas inscrições" pendente — [AMB-03](../analise/04-lacunas-ambiguidades-inconsistencias.md#amb-03).

---

### HU-16 — Controlar reembolsos 🔴
> **Como** integrante da equipe financeira, **quero** registrar e acompanhar os reembolsos
> devidos, **para** cumprir a política do evento e manter o controle financeiro.

`RF-15` `RN-03` `RN-13⏳` `RNF-10` · Prioridade: **Must have** · Critérios: [CA-16](02-criterios-de-aceitacao.md#ca-16--hu-16-controlar-reembolsos)

> 🔴 Bloqueada por [GAP-02](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-02) e por [INC-03](../analise/04-lacunas-ambiguidades-inconsistencias.md#inc-03) (reembolso quando é a Eventus que cancela o evento — cenário ausente da elicitação).

---

## Palestrante

### HU-17 — Consultar minha programação
> **Como** palestrante, **quero** consultar as atividades sob minha responsabilidade com data,
> horário e local, **para** me organizar para o evento.

`RF-16` · Prioridade: **Should have** · Critérios: [CA-17](02-criterios-de-aceitacao.md#ca-17--hu-17-programação-do-palestrante)

---

### HU-18 — Consultar os inscritos nas minhas atividades 🔴
> **Como** palestrante, **quero** consultar a lista de participantes inscritos nas minhas
> atividades, **para** preparar o conteúdo de acordo com o público.

`RF-17` `RN-10` `RNF-13` · Prioridade: **Should have** · Critérios: [CA-18](02-criterios-de-aceitacao.md#ca-18--hu-18-inscritos-nas-atividades-do-palestrante)

> 🔴 Bloqueada por [GAP-08](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-08). Até a definição, vale o conjunto mínimo de campos (nome + situação da inscrição), por precaução — RNF-13.
> O benefício declarado no "para" foi escrito de forma deliberadamente específica: ele é a **finalidade** que a LGPD exige para justificar cada campo exposto.

---

## Cobertura

| Perfil | Histórias | Requisitos funcionais cobertos |
|---|---|---|
| Participante | HU-01 a HU-10 | RF-01, 02, 04, 05, 06, 07, 08, 09, 10, 18, 20, 21 |
| Organizador | HU-11 a HU-14 | RF-09, 11, 12, 13 |
| Equipe Financeira | HU-15, HU-16 | RF-14, 15 |
| Palestrante | HU-17, HU-18 | RF-16, 17 |
| **Total** | **18 histórias** | **20 de 21 RFs** |

**Não coberto por história:** `RF-03` (cadastro e autenticação) e `RF-19` (registro de presença).

- **RF-03** é habilitador transversal — aparece como pré-condição nos casos de uso e nos critérios
  de aceitação, não como história de valor autônoma.
- **RF-19** é condicional: só existirá se [GAP-04](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-04)
  for resolvida no sentido de exigir presença comprovada. Escrever sua história agora seria
  especificar algo que pode não integrar o escopo.

**Situação das histórias:** 12 prontas para refinamento · **6 bloqueadas** por pendências
(HU-03 ⚙️, HU-06, HU-07, HU-09, HU-15 ⚙️, HU-16, HU-18).
