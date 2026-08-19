# Critérios de Aceitação — Sistema de Gestão de Eventos (Eventus)

Estrutura **Dado – Quando – Então** (*given – when – then*), amplamente empregada em abordagens de
desenvolvimento orientado por comportamento (*behavior-driven development* — BDD).

- **Dado (Given):** contexto ou estado inicial do sistema
- **Quando (When):** ação executada pelo ator
- **Então (Then):** comportamento esperado do sistema

Cada bloco corresponde a uma história de [01-historias-de-usuario.md](01-historias-de-usuario.md)
e serve de base direta para os casos de teste.

> **Convenção adotada:** critérios marcados com ⚠️ dependem de decisão pendente. O texto está
> escrito de forma a **não fixar o valor indefinido** — ele referencia o parâmetro
> (ex.: *"dentro do prazo configurado para o evento"*) em vez de um número inventado.

---

## CA-01 — HU-01: Encontrar eventos disponíveis

| Dado | Quando | Então |
|---|---|---|
| Existem eventos com inscrições abertas | O visitante acessa o catálogo | O sistema apresenta a lista de eventos com título, tipo, data, horário, local, modalidade de cobrança e situação das vagas |
| O catálogo está sendo exibido | O usuário aplica filtro por tipo e período | O sistema apresenta apenas os eventos que atendem simultaneamente aos dois filtros |
| Um evento atingiu o limite de vagas | O usuário visualiza o catálogo | O evento é exibido com a marcação **"Lotado"** e, se houver lista de espera habilitada, com a opção de entrar na fila |
| Não há eventos que atendam aos filtros | O usuário aplica os filtros | O sistema informa que nenhum evento foi encontrado e oferece a opção de limpar os filtros |
| O período de inscrição de um evento já encerrou | O usuário acessa o catálogo | O evento é exibido com a marcação "Inscrições encerradas" e sem ação de inscrição |

---

## CA-02 — HU-02: Inscrever-se em um evento gratuito

| Dado | Quando | Então |
|---|---|---|
| O participante está autenticado e o evento é gratuito com vagas disponíveis | Confirma a inscrição | O sistema registra a inscrição com situação **confirmada**, decrementa uma vaga e apresenta o comprovante |
| O participante **não** está autenticado | Tenta se inscrever | O sistema solicita autenticação e, concluída, retorna ao ponto onde a inscrição foi interrompida |
| O participante já possui inscrição ativa no mesmo evento | Tenta se inscrever novamente | O sistema impede a operação e informa que já existe inscrição ativa *(RN-11)* |
| O evento atingiu o limite de vagas entre a exibição da tela e a confirmação | Confirma a inscrição | O sistema não efetiva a inscrição, informa que o evento lotou e oferece a lista de espera, quando habilitada *(RNF-02)* |
| Duas inscrições são confirmadas simultaneamente para a última vaga | Ambas são processadas | Exatamente uma é efetivada; a outra recebe a informação de evento lotado. **O total de confirmadas nunca excede o número de vagas** *(RNF-02)* |

---

## CA-03 — HU-03: Inscrever-se em um evento pago

> ⚠️ Estes critérios assumem **reserva temporária da vaga durante o pagamento**. É a decisão
> provisória de [GAP-06](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-06). Se a Eventus
> decidir que a vaga só é reservada após a confirmação, as linhas 2, 4 e 5 mudam integralmente.

| Dado | Quando | Então |
|---|---|---|
| O evento é pago, exige confirmação de pagamento e possui vagas | O participante confirma a inscrição | O sistema registra a inscrição como **pendente de pagamento** e apresenta as instruções de pagamento |
| ⚠️ A inscrição está pendente de pagamento | O sistema registra a reserva | A vaga fica reservada pelo prazo configurado para o evento, e o participante é informado do prazo e do horário de expiração |
| A inscrição está pendente e o pagamento é confirmado | A equipe financeira confirma o pagamento | O sistema altera a situação para **confirmada**, efetiva a vaga, emite o comprovante e notifica o participante *(RN-04)* |
| ⚠️ A reserva expira sem confirmação de pagamento | O prazo se esgota | O sistema cancela a inscrição pendente, devolve a vaga e notifica o participante sobre o cancelamento e o motivo |
| ⚠️ O pagamento é confirmado após a expiração e o evento já está lotado | A confirmação chega | O sistema **não** efetiva a inscrição, registra a ocorrência para tratamento pela equipe financeira e notifica o participante. **Cenário não previsto na elicitação** — ver [GAP-06](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-06), pergunta 5 |
| O evento é pago mas **não** exige confirmação prévia | O participante confirma a inscrição | O sistema registra a inscrição como confirmada e a cobrança como pendente *(RN-04, sujeito a [AMB-03](../analise/04-lacunas-ambiguidades-inconsistencias.md#amb-03))* |

---

## CA-04 — HU-04: Receber comprovante de inscrição

| Dado | Quando | Então |
|---|---|---|
| Uma inscrição foi efetivada | O registro é concluído | O sistema apresenta imediatamente o comprovante em tela, com identificador da inscrição, dados do evento, dados do participante e situação |
| O comprovante foi gerado | O sistema processa o envio | O comprovante é enviado ao e-mail cadastrado do participante |
| O envio por e-mail falha | A falha ocorre | O comprovante permanece acessível em "Minhas inscrições" e o sistema registra a falha de envio para nova tentativa |
| A inscrição está pendente de pagamento | O comprovante é gerado | O comprovante indica explicitamente a situação **pendente de pagamento**, sem sugerir vaga confirmada |

---

## CA-05 — HU-05: Acompanhar minhas inscrições

| Dado | Quando | Então |
|---|---|---|
| O participante possui inscrições registradas | Acessa "Minhas inscrições" | O sistema apresenta a lista com evento, data, situação atual e acesso ao comprovante |
| O participante não possui inscrições | Acessa "Minhas inscrições" | O sistema informa que não há inscrições registradas e oferece link para o catálogo |
| O participante seleciona uma inscrição | Solicita os detalhes | O sistema exibe os dados completos, o histórico de alterações de situação e as ações disponíveis para aquela inscrição |
| A inscrição pertence a evento cuja política **não** permite cancelamento | O participante visualiza os detalhes | O sistema não oferece a ação de cancelar e informa que aquele evento não admite cancelamento *(RN-02)* |

---

## CA-06 — HU-06: Cancelar minha inscrição

> ⚠️ Prazo e regra de reembolso permanecem indefinidos —
> [GAP-01](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-01) e
> [GAP-02](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-02). Os critérios referenciam
> o **parâmetro do evento**, sem fixar valores.

| Dado | Quando | Então |
|---|---|---|
| ⚠️ A inscrição está confirmada, o evento permite cancelamento e o prazo configurado ainda não expirou | O participante confirma o cancelamento | O sistema altera a situação para **cancelada**, devolve a vaga ao evento e notifica o participante |
| O evento **não** permite cancelamento | O participante acessa a inscrição | A ação de cancelar não é oferecida, e o sistema informa a política do evento *(RN-02)* |
| ⚠️ O prazo de cancelamento configurado já expirou | O participante tenta cancelar | O sistema impede o cancelamento e informa a data-limite que havia sido estabelecida |
| ⚠️ O cancelamento ocorre em evento pago com direito a reembolso | O cancelamento é efetivado | O sistema registra a solicitação de reembolso conforme a política do evento e a encaminha à equipe financeira *(RN-03)* |
| ⚠️ O cancelamento ocorre em evento pago **sem** direito a reembolso | O participante inicia o cancelamento | O sistema informa **antes de confirmar** que não haverá reembolso e exige confirmação explícita |
| A vaga é devolvida e existe lista de espera com pessoas aguardando | O cancelamento é efetivado | O sistema inicia a convocação do próximo da lista *(RF-10)* |

---

## CA-07 — HU-07: Lista de espera

> ⚠️ Todos os critérios deste bloco assumem **FIFO com prazo de resposta e vaga bloqueada durante
> o prazo** — decisão provisória de [GAP-03](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-03).

| Dado | Quando | Então |
|---|---|---|
| O evento está lotado e possui lista de espera habilitada | O participante solicita entrar na lista | O sistema registra a entrada, informa a posição na fila e confirma o registro |
| O evento está lotado e **não** possui lista de espera | O participante acessa o evento | O sistema informa que o evento está lotado e que não há lista de espera *(RN-06)* |
| ⚠️ Uma vaga é liberada e há pessoas na lista | A vaga é devolvida | O sistema convoca o **primeiro** da fila, notifica-o e bloqueia a vaga pelo prazo de resposta configurado |
| ⚠️ O convocado confirma dentro do prazo | Confirma o interesse | O sistema converte a posição em inscrição e segue o fluxo normal (gratuito ou pago) |
| ⚠️ O convocado não responde dentro do prazo | O prazo expira | O sistema encerra a convocação e convoca o próximo da fila |
| O participante está na lista de espera | Solicita sair da lista | O sistema remove sua posição e reordena os demais |

---

## CA-08 — HU-08: Múltiplos workshops e conflito de horário

| Dado | Quando | Então |
|---|---|---|
| O participante já está inscrito em um workshop das 9h às 11h | Inscreve-se em outro das 14h às 16h no mesmo dia | O sistema efetiva a inscrição normalmente *(RN-08)* |
| O participante já está inscrito em um workshop das 9h às 11h | Tenta se inscrever em outro das 10h às 12h | O sistema **impede** a inscrição e informa qual atividade gerou o conflito *(RN-07)* |
| O participante possui inscrição em atividade conflitante mas já a **cancelou** | Inscreve-se na atividade que antes conflitava | O sistema efetiva a inscrição, pois não há mais sobreposição ativa |
| ⚠️ Duas atividades se sobrepõem parcialmente (fim às 11h, início às 10h50) | O participante tenta se inscrever na segunda | O sistema trata como conflito. **A tolerância aceitável não foi definida** — [GAP-07](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-07) |

---

## CA-09 — HU-09: Emitir certificado

> ⚠️ O critério de elegibilidade é o objeto de
> [GAP-04](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-04). Os critérios abaixo
> referenciam *"o critério de elegibilidade configurado"* sem definir qual é.

| Dado | Quando | Então |
|---|---|---|
| ⚠️ O evento foi encerrado e o participante atende ao critério de elegibilidade configurado | Solicita a emissão | O sistema gera o certificado com nome, evento, carga horária, data e código de verificação |
| O evento ainda **não** foi encerrado | O participante tenta emitir | O sistema impede a emissão e informa a data a partir da qual o certificado ficará disponível *(RN-09)* |
| ⚠️ O evento foi encerrado e o participante **não** atende ao critério configurado | Tenta emitir | O sistema não emite o certificado e informa o motivo específico |
| A inscrição foi cancelada | O participante tenta emitir | O sistema não emite o certificado |
| Um certificado válido foi emitido | Um terceiro consulta o código de verificação | O sistema confirma a autenticidade, exibindo nome do participante, evento e data — sem exigir autenticação *(RF-20, RNF-18)* |
| Um código de verificação inexistente é consultado | A consulta é realizada | O sistema informa que o certificado não foi localizado |

---

## CA-10 — HU-10: Notificações

| Dado | Quando | Então |
|---|---|---|
| Uma inscrição é confirmada | A confirmação ocorre | O sistema notifica o participante com os dados do evento e o comprovante |
| Um pagamento é confirmado | A confirmação é registrada | O sistema notifica o participante sobre a efetivação da vaga |
| O participante é convocado da lista de espera | A convocação ocorre | O sistema o notifica informando o prazo para confirmar |
| A data, o horário ou o local do evento é alterado | O organizador salva a alteração | O sistema notifica **todos** os participantes com inscrição ativa |
| O certificado torna-se disponível | O evento é encerrado e a elegibilidade apurada | O sistema notifica os participantes elegíveis |

---

## CA-11 — HU-11: Criar e configurar evento

| Dado | Quando | Então |
|---|---|---|
| O organizador está autenticado | Cadastra um evento com todos os campos obrigatórios | O sistema registra o evento e o disponibiliza conforme o período de inscrição definido |
| Um campo obrigatório não foi informado | Tenta salvar | O sistema impede o registro e indica quais campos faltam |
| O organizador define o evento como pago | Salva o evento | O sistema exige valor da inscrição e política de reembolso *(RN-01, RN-03)* |
| O organizador define que o evento não permite cancelamento | Salva o evento | O sistema registra a política, e essa informação passa a ser exibida ao participante **no momento da inscrição** *(RN-02, [INC-02](../analise/04-lacunas-ambiguidades-inconsistencias.md#inc-02))* |
| O evento já possui inscritos | O organizador reduz o número de vagas para valor menor que o de inscritos | O sistema impede a alteração e informa o número atual de inscritos |
| O evento já possui inscritos | O organizador altera data, horário ou local | O sistema registra a alteração e dispara notificação a todos os inscritos ativos *(RF-21)* |

---

## CA-12 — HU-12: Controle automático de vagas

| Dado | Quando | Então |
|---|---|---|
| O evento possui vagas disponíveis | Uma inscrição é efetivada | O sistema decrementa em 1 a quantidade de vagas disponíveis |
| Uma inscrição confirmada é cancelada | O cancelamento é efetivado | O sistema incrementa em 1 a quantidade de vagas disponíveis |
| A última vaga é ocupada | A inscrição é efetivada | O sistema marca o evento como **lotado** e passa a recusar novas inscrições *(RN-05)* |
| O evento está lotado e uma vaga é devolvida | O cancelamento ocorre | O evento deixa de ser lotado, ou a vaga é destinada à lista de espera se houver fila |
| Várias inscrições concorrem pela mesma vaga | São processadas simultaneamente | O sistema garante que o total de confirmadas nunca ultrapasse o número de vagas *(RNF-02)* |

---

## CA-13 — HU-13: Painel de acompanhamento

| Dado | Quando | Então |
|---|---|---|
| O organizador possui eventos cadastrados | Acessa o painel de um evento | O sistema exibe total de inscritos, vagas remanescentes, pendentes de pagamento, cancelamentos e tamanho da lista de espera |
| Uma nova inscrição é registrada | O organizador está com o painel aberto | Os indicadores refletem a alteração em no máximo 30 segundos *(RNF-03)* |
| O evento ainda não possui inscritos | Acessa o painel | O sistema exibe os indicadores zerados, sem mensagem de erro |
| O organizador acessa o painel de evento de outro organizador | A tentativa ocorre | O sistema nega o acesso *(RNF-08)* |

---

## CA-14 — HU-14: Relação de inscritos

| Dado | Quando | Então |
|---|---|---|
| O evento possui inscritos | O organizador consulta a relação | O sistema apresenta os participantes com situação de cada inscrição |
| A relação está sendo exibida | O organizador solicita a exportação | O sistema gera o arquivo e **registra a operação na trilha de auditoria** *(RNF-10)* |
| A relação contém dados pessoais | Qualquer acesso ocorre | O acesso é restrito ao organizador responsável pelo evento *(RNF-08, RNF-12)* |

---

## CA-15 — HU-15: Confirmar pagamento

| Dado | Quando | Então |
|---|---|---|
| Existe inscrição pendente de pagamento | A equipe financeira confirma o pagamento | O sistema altera a situação para confirmada, efetiva a vaga e notifica o participante *(RN-04)* |
| Um pagamento é confirmado | A operação é registrada | O sistema grava autor, data e hora na trilha de auditoria *(RNF-10)* |
| A mesma confirmação é submetida duas vezes | A segunda submissão ocorre | O sistema não gera efeito duplicado *(RNF-06 — idempotência)* |
| A confirmação falha por erro de comunicação | A falha ocorre | O sistema não deixa a inscrição em estado intermediário: ou a confirmação se completa, ou nada é alterado *(RNF-06)* |

---

## CA-16 — HU-16: Controlar reembolsos

| Dado | Quando | Então |
|---|---|---|
| ⚠️ Um cancelamento gera direito a reembolso pela política do evento | O cancelamento é efetivado | O sistema cria a solicitação de reembolso com o valor apurado conforme a política e a encaminha à equipe financeira *(RN-03)* |
| Existe solicitação de reembolso pendente | A equipe financeira registra o processamento | O sistema atualiza a situação, notifica o participante e grava a operação na auditoria *(RNF-10)* |
| ⚠️ O cancelamento não gera direito a reembolso | O cancelamento é efetivado | Nenhuma solicitação de reembolso é criada, e o participante é informado |
| ⚠️ **A Eventus cancela o evento** | O cancelamento do evento é registrado | O sistema deve tratar o reembolso de todos os inscritos pagantes. **Cenário ausente da elicitação** — regra a definir em [INC-03](../analise/04-lacunas-ambiguidades-inconsistencias.md#inc-03) |

---

## CA-17 — HU-17: Programação do palestrante

| Dado | Quando | Então |
|---|---|---|
| O palestrante possui atividades atribuídas | Acessa sua programação | O sistema exibe as atividades com data, horário, local e número de inscritos |
| O palestrante não possui atividades atribuídas | Acessa sua programação | O sistema informa que não há atividades registradas |
| Uma atividade sob sua responsabilidade tem o horário alterado | A alteração é salva | O sistema notifica o palestrante |

---

## CA-18 — HU-18: Inscritos nas atividades do palestrante

> ⚠️ O conjunto de campos visíveis é o objeto de
> [GAP-08](../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-08). Até a definição, vale o
> conjunto mínimo.

| Dado | Quando | Então |
|---|---|---|
| ⚠️ O palestrante possui atividade com inscritos | Consulta a lista de participantes | O sistema exibe **apenas** os campos autorizados — por padrão, nome e situação da inscrição *(RNF-13)* |
| O palestrante tenta acessar os inscritos de atividade que **não** é sua | A tentativa ocorre | O sistema nega o acesso *(RN-10, RNF-08)* |
| A atividade não possui inscritos | O palestrante consulta a lista | O sistema informa que ainda não há participantes inscritos |
| ⚠️ O palestrante solicita exportação da lista | A solicitação ocorre | Comportamento **não definido** — depende de GAP-08, pergunta 4 (termo de responsabilidade pela saída do dado do controle da Eventus) |

---

## Cobertura e observações

| Indicador | Valor |
|---|---|
| Histórias com critérios definidos | 18 de 18 |
| Total de critérios (linhas Dado–Quando–Então) | 79 |
| Critérios de fluxo principal | 31 |
| Critérios de exceção, erro ou borda | 48 |
| Critérios marcados ⚠️ (dependentes de pendência) | 19 |

### Por que a maioria dos critérios trata de exceção

Cerca de **60% dos critérios descrevem situações excepcionais**, não o caminho feliz. Isso é
proposital: os stakeholders descrevem espontaneamente apenas o fluxo principal de suas
atividades. A elicitação da Eventus é um exemplo claro — nenhuma
entrevista menciona evento lotado durante a inscrição, pagamento confirmado após a expiração da
reserva, ou conferência simultânea pela última vaga.

Vários desses cenários foram propostos pela GenAI e mantidos após verificação; outros — como
"pagamento confirmado após expiração com evento lotado" e "a Eventus cancela o evento" — surgiram
ao cruzar as pendências entre si, e viraram perguntas em
[04-lacunas-ambiguidades-inconsistencias.md](../analise/04-lacunas-ambiguidades-inconsistencias.md).

### Relação com os testes

Cada linha destas tabelas é a base direta de um caso de teste. Os 19 critérios marcados ⚠️
**não devem gerar testes ainda**: testar um comportamento
baseado em pressuposto é registrar o pressuposto como se fosse acordo.
