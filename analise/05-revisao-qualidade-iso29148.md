# Revisão de Qualidade dos Requisitos — ISO/IEC/IEEE 29148

Revisão sistemática aplicando o checklist de características de qualidade apresentado no
Quadro 7 da Unidade III. A GenAI foi utilizada como **etapa preliminar de triagem**; o
julgamento final e as reescritas são de responsabilidade da análise.

| Característica | Pergunta orientadora |
|---|---|
| Completo | Há alguma informação importante ausente? |
| Consistente | Existe conflito com outros requisitos? |
| Não ambíguo | Todas as pessoas interpretarão este requisito da mesma forma? |
| Verificável | É possível testar objetivamente este requisito? |
| Viável | Pode ser implementado dentro das restrições do projeto? |
| Necessário | Realmente agrega valor ao sistema? |
| Rastreável | É possível identificar sua origem e acompanhar sua implementação? |

---

## Parte 1 — Requisitos reescritos após a revisão

Nesta seção estão os casos em que a revisão **mudou de fato o texto** do requisito. São o
resultado mais concreto desta etapa.

---

### Caso 1 — "Acompanhar inscrições em tempo real"

| | |
|---|---|
| **Falha** | Não ambíguo ❌ · Verificável ❌ |
| **Origem** | E-ORG |

**Antes (como veio da elicitação):**
> "Gostaríamos de acompanhar a quantidade de inscritos em tempo real."

**Problema:** "tempo real" comporta interpretações que diferem por três ordens de grandeza — de
atualização por push instantâneo a "não precisar consolidar planilha manualmente". Nenhum teste
objetivo pode ser escrito a partir dessa formulação.

**Depois:**
> **RF-12** — O sistema deve disponibilizar ao organizador um painel com total de inscritos, vagas
> remanescentes, inscrições pendentes de pagamento, cancelamentos e tamanho da lista de espera.
>
> **RNF-03** 🟡 — Os indicadores do painel devem refletir alterações ocorridas nas inscrições em
> no máximo 30 segundos.

**Nota:** a separação em RF + RNF é deliberada. *O que* o painel mostra e *com que rapidez*
atualiza são decisões independentes, verificáveis por testes distintos.

---

### Caso 2 — "O sistema deve ser fácil de usar"

| | |
|---|---|
| **Falha** | Não ambíguo ❌ · Verificável ❌ |
| **Origem** | ⚠️ **sugestão gerada pela IA — não veio de nenhum stakeholder** |

**Problema:** é o exemplo canônico de requisito não verificável citado na seção 2.1.3.1 da
Unidade II. A IA o propôs espontaneamente ao ser solicitada uma lista de RNFs de usabilidade.

**Decisão:** **descartado como requisito.** Reformulado em algo mensurável:

> **RNF-15** 🟡 — Um participante já cadastrado deve concluir a inscrição em um evento gratuito
> em no máximo 3 interações a partir da página do evento.

**Aprendizado registrado:** a IA reproduz com facilidade formulações que ela mesma é capaz de
criticar quando questionada. Gerar e revisar são operações distintas — a revisão precisa ser
solicitada explicitamente.

---

### Caso 3 — "Cancelar minha inscrição sem precisar entrar em contato"

| | |
|---|---|
| **Falha** | Completo ❌ · Consistente ❌ |
| **Origem** | E-PAR |

**Problema duplo:**
1. **Incompleto** — não define até quando o cancelamento é possível ([GAP-01](04-lacunas-ambiguidades-inconsistencias.md#gap-01)).
2. **Inconsistente** — conflita com a fala dos organizadores, *"nem todos os eventos permitem o
   cancelamento"* ([INC-02](04-lacunas-ambiguidades-inconsistencias.md#inc-02)).

**Depois:**
> **RF-07** — O sistema deve permitir que o participante cancele sua própria inscrição, sem
> necessidade de contato com a organização, **nos eventos cuja política permita cancelamento**.
>
> **RN-02** — A política de cancelamento é atributo do evento.
> **RN-12 ⏳** — O prazo limite permanece indefinido e está registrado como pendência.

**Nota:** o requisito **não foi fechado à força**. A parte decidível foi especificada; a parte que
depende da Eventus foi isolada como pendência explícita.

---

### Caso 4 — "Confirmar os pagamentos antes de liberar determinadas inscrições"

| | |
|---|---|
| **Falha** | Não ambíguo ❌ · Completo ❌ |
| **Origem** | E-FIN |

**Problema:** "determinadas" não delimita o conjunto ([AMB-03](04-lacunas-ambiguidades-inconsistencias.md#amb-03)). O
requisito não permite decidir, para uma inscrição concreta, se a confirmação prévia se aplica.

**Depois:**
> **RN-04** — Em eventos cuja política exija confirmação prévia de pagamento
> (`exigeConfirmacaoPagamento`), a inscrição só é considerada confirmada após a confirmação do
> pagamento. Até lá, permanece na situação *pendente de pagamento*.

**Pendência mantida:** o critério que define quais eventos têm essa exigência continua com a
equipe financeira.

---

### Caso 5 — "Emitir meu certificado depois do evento"

| | |
|---|---|
| **Falha** | Completo ❌ |
| **Origem** | E-PAR |

**Problema:** não estabelece elegibilidade. Basta ter se inscrito? É preciso ter comparecido?
([GAP-04](04-lacunas-ambiguidades-inconsistencias.md#gap-04))

**Depois:**
> **RF-18** — O participante pode emitir o certificado após o término do evento, desde que
> atendido o **critério de elegibilidade definido para aquele evento**.
> **RN-09** — Certificado somente após o término do evento. *(decidido)*
> **RN-13 ⏳** — Critério de elegibilidade. *(pendente)*
> **RF-19** — Registro de presença: **requisito condicional**, entra no escopo apenas se RN-13
> exigir presença comprovada.

**Nota sobre viabilidade:** esta é a lacuna com maior impacto de **custo**. Resolver GAP-04 no
sentido de exigir presença adiciona um módulo inteiro (captura de presença em campo, dispositivos,
operação no dia do evento) que hoje não está dimensionado.

---

## Parte 2 — Requisitos aprovados com ressalva

| Req. | Ressalva | Encaminhamento |
|---|---|---|
| RF-08 | Verificável ⚠️ — "sobreposição" não define tolerância (atividades que se cruzam em 15 min?) | [GAP-07](04-lacunas-ambiguidades-inconsistencias.md#gap-07) |
| RF-10 | Completo ❌ — depende integralmente de RN-15, ainda indefinida | [GAP-03](04-lacunas-ambiguidades-inconsistencias.md#gap-03); UC-02 escrito com pressuposto sinalizado |
| RF-17 | Completo ❌ — não define quais campos são visíveis | [GAP-08](04-lacunas-ambiguidades-inconsistencias.md#gap-08); adotado conjunto mínimo por precaução |
| RNF-01, 03, 04, 05, 14, 15, 17 | Viável ⚠️ — limiares numéricos são hipóteses da análise, não acordos | Marcados 🟡 em [02-requisitos-nao-funcionais.md](02-requisitos-nao-funcionais.md) |
| RF-02 | Necessário ⚠️ — filtros são derivados, não pedidos | Mantido como *Should have*; com catálogo pequeno, RF-01 sozinho pode bastar |

---

## Parte 3 — Itens rejeitados na revisão

Requisitos que **não entraram** na especificação. A maioria foi proposta pela GenAI.

| Item proposto | Origem | Motivo da rejeição |
|---|---|---|
| "O sistema deve ser fácil de usar" | IA | Não verificável (ver Caso 2) |
| "O sistema deve ser rápido e responsivo" | IA | Não verificável; substituído por RNF-01 |
| Aplicativo móvel nativo (iOS/Android) | IA | **Necessário ❌** — nenhum stakeholder mencionou. Substituído por RNF-17 (responsividade), que atende a necessidade real com fração do custo |
| Gamificação e sistema de pontos | IA | **Necessário ❌** — sem origem na elicitação |
| Chatbot de atendimento | IA | **Necessário ❌** — sem origem na elicitação |
| Integração com redes sociais | IA | **Necessário ❌** — sem origem na elicitação |
| Emissão de nota fiscal eletrônica | IA | **Necessário ⚠️** — plausível no domínio, mas fora do que foi elicitado. Registrado como **pergunta** ao financeiro, não como requisito |
| Check-in por QR code | IA | **Prematuro** — depende de GAP-04. Se a presença não for exigida, o requisito não existe |
| "Cancelamento permitido até 48h antes do evento" | IA | **Rastreável ❌** — número sem fonte. Convertido em GAP-01 |
| "Reembolso integral em até 7 dias" | IA | **Rastreável ❌** — número sem fonte. Convertido em GAP-02 |
| Avaliação do evento pelos participantes | IA | Fora do escopo elicitado; registrado como sugestão para versão futura |
| Modelo entidade-relacionamento; escolha de stack | IA | **Fora do tipo de artefato** — são decisões de projeto da solução, não de especificação de requisitos |

---

## Síntese da revisão

| Resultado | Quantidade |
|---|---|
| Requisitos reescritos por falha de qualidade | 5 |
| Requisitos aprovados com ressalva registrada | 11 |
| Itens propostos e rejeitados | 12 |
| Requisitos que passaram sem alteração | 27 |

### Observação metodológica

O padrão de falha mais frequente **não foi o requisito errado — foi o requisito não verificável**.
Termos como *"rapidamente"*, *"tempo real"*, *"fácil de usar"* e *"logo após"* atravessam a
elicitação inteira e são exatamente os exemplos que a Unidade I usa ao tratar de ambiguidade.

O segundo padrão, específico do uso de GenAI: **a IA preenche lacunas com valores plausíveis em
vez de sinalizá-las**. Dos 12 itens rejeitados, 10 vieram da IA — e os dois mais perigosos
(prazo de cancelamento e prazo de reembolso) eram números completamente inventados, apresentados
com a mesma fluência e confiança dos requisitos legítimos. Nenhum sinal textual os distinguia.

**Consequência prática adotada neste projeto:** todo número que entra na especificação precisa
apontar para uma fonte. Sem fonte, vira pergunta — nunca requisito.
