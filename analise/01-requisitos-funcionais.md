# Requisitos Funcionais — Sistema de Gestão de Eventos (Eventus)

Requisitos funcionais descrevem **o que o sistema deve fazer**. Cada requisito abaixo está
rastreado até sua origem no [documento de elicitação](../elicitacao/documento-elicitacao.md).

**Legenda de origem:** `E-PAR` = entrevista com participantes · `E-ORG` = organizadores ·
`E-FIN` = equipe financeira · `E-PAL` = palestrantes · `DER` = derivado pela análise
(não declarado explicitamente, mas necessário para viabilizar outro requisito).

---

## Módulo: Catálogo e acesso

### RF-01 — Consultar catálogo de eventos
O sistema deve apresentar, em um único local, a relação de eventos disponíveis para inscrição,
exibindo para cada um: título, tipo (congresso, workshop ou evento corporativo), data, horário
de início e término, local, modalidade de cobrança (gratuito ou pago), valor quando aplicável e
situação das vagas (disponível, lotado ou com lista de espera).

- **Origem:** E-PAR — *"Gostaria de visualizar todos os eventos disponíveis em um único lugar."*
- **Prioridade:** Must have
- **Regras associadas:** RN-01, RN-05

### RF-02 — Filtrar e pesquisar eventos
O sistema deve permitir que o participante localize eventos por título, tipo, período de
realização e modalidade de cobrança.

- **Origem:** DER — decorrente de RF-01; sem filtros, "um único lugar" deixa de ser utilizável à medida que o catálogo cresce.
- **Prioridade:** Should have

### RF-03 — Cadastrar e autenticar participante
O sistema deve permitir o cadastro de participantes e a autenticação por credenciais próprias,
disponibilizando recuperação de senha.

- **Origem:** DER — pré-condição para RF-04, RF-06, RF-07 e RF-09; ausente nas entrevistas (necessidade implícita).
- **Prioridade:** Must have
- **Regras associadas:** RN-11

---

## Módulo: Inscrição

### RF-04 — Realizar inscrição em evento
O sistema deve permitir que um participante autenticado se inscreva em um evento com vagas
disponíveis, registrando data, hora e situação da inscrição.

- **Origem:** E-PAR, E-ORG (contexto geral do projeto)
- **Prioridade:** Must have
- **Regras associadas:** RN-01, RN-04, RN-05, RN-07, RN-11
- **Caso de uso detalhado:** [UC-01](../especificacao/03-casos-de-uso.md#uc-01--realizar-inscrição-em-evento-pago)

### RF-05 — Emitir comprovante de inscrição
Concluída a inscrição, o sistema deve gerar um comprovante contendo identificador da inscrição,
dados do evento, dados do participante e situação da inscrição, disponibilizando-o ao
participante.

- **Origem:** E-PAR — *"Seria interessante receber um comprovante logo após a inscrição."*
- **Prioridade:** Must have
- **Pendências:** [GAP-05](04-lacunas-ambiguidades-inconsistencias.md#gap-05) (canal de envio), [AMB-02](04-lacunas-ambiguidades-inconsistencias.md#amb-02) ("logo após")

### RF-06 — Consultar as próprias inscrições
O sistema deve permitir que o participante consulte suas inscrições, com situação atual
(pendente de pagamento, confirmada, em lista de espera, cancelada), histórico de alterações e
acesso ao comprovante.

- **Origem:** E-PAR (interesse declarado na tabela de stakeholders: *"acompanhar inscrições"*)
- **Prioridade:** Must have

### RF-07 — Cancelar inscrição
O sistema deve permitir que o participante cancele sua própria inscrição, sem necessidade de
contato com a organização, nos eventos cuja política permita cancelamento.

- **Origem:** E-PAR — *"...gostaria de cancelar minha inscrição sem precisar entrar em contato com a organização."*
- **Prioridade:** Must have
- **Regras associadas:** RN-02, RN-03, RN-12 *(pendente)*
- **Caso de uso detalhado:** [UC-03](../especificacao/03-casos-de-uso.md#uc-03--cancelar-inscrição-com-eventual-reembolso)

### RF-08 — Detectar conflito de horário entre atividades
Ao processar uma inscrição, o sistema deve verificar se o horário da atividade se sobrepõe ao de
outra inscrição ativa do mesmo participante e impedir a inscrição em caso de sobreposição,
informando qual atividade gerou o conflito.

- **Origem:** DER, a partir da inconsistência [INC-01](04-lacunas-ambiguidades-inconsistencias.md#inc-01) entre E-PAR e E-ORG
- **Prioridade:** Must have
- **Regras associadas:** RN-07, RN-08
- **Pendências:** [GAP-07](04-lacunas-ambiguidades-inconsistencias.md#gap-07) (impedir ou apenas alertar?)

---

## Módulo: Vagas e lista de espera

### RF-09 — Controlar automaticamente as vagas
O sistema deve controlar o número de vagas de cada evento, decrementando a disponibilidade a
cada inscrição efetivada, devolvendo a vaga em caso de cancelamento e bloqueando novas
inscrições quando o limite for atingido.

- **Origem:** E-ORG — *"Precisamos controlar automaticamente o número de vagas."*
- **Prioridade:** Must have
- **Regras associadas:** RN-05, RN-14 *(pendente)*
- **RNF associados:** RNF-02 (integridade sob concorrência)

### RF-10 — Gerenciar lista de espera
Quando um evento estiver lotado e possuir lista de espera habilitada, o sistema deve permitir
que o participante ingresse na lista, registrando a ordem de entrada, e deve convocá-lo quando
uma vaga for liberada.

- **Origem:** E-ORG — *"Quando um evento lotar, seria interessante criar uma lista de espera."*
- **Prioridade:** Should have
- **Regras associadas:** RN-06, RN-15 *(pendente)*
- **Pendências:** [GAP-03](04-lacunas-ambiguidades-inconsistencias.md#gap-03)
- **Caso de uso detalhado:** [UC-02](../especificacao/03-casos-de-uso.md#uc-02--ingressar-em-lista-de-espera-e-ser-convocado)

---

## Módulo: Organização de eventos

### RF-11 — Criar e manter eventos
O sistema deve permitir que o organizador crie e edite eventos, informando: dados de
identificação, data e horário, local, número de vagas, modalidade de cobrança e valor, política
de cancelamento, política de reembolso, existência de lista de espera e critério de emissão de
certificado.

- **Origem:** Tabela de stakeholders (*"Criar eventos"*), E-ORG, E-FIN
- **Prioridade:** Must have
- **Regras associadas:** RN-01, RN-02, RN-03, RN-05, RN-06

### RF-12 — Acompanhar inscrições em painel de indicadores
O sistema deve disponibilizar ao organizador um painel com o total de inscritos, vagas
remanescentes, inscrições pendentes de pagamento, cancelamentos e tamanho da lista de espera,
atualizado automaticamente.

- **Origem:** E-ORG — *"Gostaríamos de acompanhar a quantidade de inscritos em tempo real."*
- **Prioridade:** Must have
- **Pendências:** [AMB-01](04-lacunas-ambiguidades-inconsistencias.md#amb-01) — "tempo real" substituído por latência máxima verificável em RNF-01

### RF-13 — Gerenciar participantes de um evento
O sistema deve permitir que o organizador consulte a relação de inscritos de um evento, com
situação de cada inscrição, e exporte esses dados.

- **Origem:** Tabela de stakeholders — *"gerenciar participantes"*
- **Prioridade:** Should have
- **RNF associados:** RNF-08 (LGPD), RNF-09 (auditoria)

---

## Módulo: Financeiro

### RF-14 — Registrar e confirmar pagamento de inscrição
O sistema deve registrar a cobrança das inscrições em eventos pagos e permitir a confirmação do
pagamento, efetivando a inscrição somente após essa confirmação quando a política do evento
assim exigir.

- **Origem:** E-FIN — *"Precisamos confirmar os pagamentos antes de liberar determinadas inscrições."*
- **Prioridade:** Must have
- **Regras associadas:** RN-01, RN-04, RN-14 *(pendente)*
- **Pendências:** [AMB-03](04-lacunas-ambiguidades-inconsistencias.md#amb-03) ("determinadas inscrições"), [GAP-06](04-lacunas-ambiguidades-inconsistencias.md#gap-06)

### RF-15 — Registrar e processar reembolso
O sistema deve permitir que a equipe financeira registre e acompanhe reembolsos decorrentes de
cancelamentos, conforme a política de reembolso do evento.

- **Origem:** E-FIN — *"Em alguns casos o participante tem direito ao reembolso, em outros não."*
- **Prioridade:** Must have
- **Regras associadas:** RN-03, RN-13 *(pendente)*
- **Pendências:** [GAP-02](04-lacunas-ambiguidades-inconsistencias.md#gap-02)

---

## Módulo: Palestrantes

### RF-16 — Consultar a própria programação
O sistema deve permitir que o palestrante consulte as atividades sob sua responsabilidade, com
data, horário, local e número de inscritos.

- **Origem:** Tabela de stakeholders — *"Consultar a programação..."*
- **Prioridade:** Should have

### RF-17 — Consultar participantes das próprias atividades
O sistema deve permitir que o palestrante consulte a relação de participantes inscritos
exclusivamente nas atividades sob sua responsabilidade.

- **Origem:** E-PAL — *"Gostaria de consultar a lista de participantes inscritos em minhas atividades."*
- **Prioridade:** Should have
- **Regras associadas:** RN-10
- **Pendências:** [GAP-08](04-lacunas-ambiguidades-inconsistencias.md#gap-08) — quais campos são visíveis
- **RNF associados:** RNF-06, RNF-08

---

## Módulo: Certificados e notificações

### RF-18 — Emitir certificado de participação
O sistema deve permitir que o participante emita seu certificado após o término do evento,
desde que atendido o critério de elegibilidade definido para aquele evento.

- **Origem:** E-PAR — *"Quero conseguir emitir meu certificado depois do evento."*
- **Prioridade:** Must have
- **Regras associadas:** RN-09, RN-13 *(pendente)*
- **Pendências:** [GAP-04](04-lacunas-ambiguidades-inconsistencias.md#gap-04)

### RF-19 — Registrar presença dos participantes
O sistema deve permitir o registro da presença dos participantes nas atividades do evento.

- **Origem:** DER — **requisito condicional**: só integra o escopo se [GAP-04](04-lacunas-ambiguidades-inconsistencias.md#gap-04) for resolvida no sentido de que o certificado depende de confirmação de presença.
- **Prioridade:** Could have *(condicional — decisão pendente)*

### RF-20 — Validar autenticidade de certificado
O sistema deve gerar cada certificado com um código de verificação e disponibilizar uma consulta
pública que confirme sua autenticidade.

- **Origem:** DER — necessidade implícita do domínio; sem ela o certificado perde valor comprobatório.
- **Prioridade:** Should have
- **RNF associados:** RNF-13

### RF-21 — Notificar participantes
O sistema deve notificar o participante nos eventos relevantes de sua inscrição: confirmação de
inscrição, confirmação de pagamento, convocação da lista de espera, cancelamento, alteração de
data ou local do evento e disponibilidade do certificado.

- **Origem:** E-PAR (comprovante) + DER (demais eventos, decorrentes de RF-10, RF-14, RF-15, RF-18)
- **Prioridade:** Must have
- **Pendências:** [GAP-05](04-lacunas-ambiguidades-inconsistencias.md#gap-05) — canais a definir

---

## Resumo

| Faixa | Quantidade |
|---|---|
| Requisitos funcionais identificados | 21 |
| Declarados diretamente nas entrevistas | 12 |
| Derivados pela análise (`DER`) | 9 |
| Com pendência aberta bloqueando a especificação completa | 8 |

> **Nota metodológica.** Nenhum requisito derivado (`DER`) foi tratado como decidido. Todos
> foram levados de volta aos stakeholders como pergunta, e os que dependem de decisão pendente
> estão marcados. Ver [04-lacunas-ambiguidades-inconsistencias.md](04-lacunas-ambiguidades-inconsistencias.md).
