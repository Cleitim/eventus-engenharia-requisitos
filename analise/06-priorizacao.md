# Priorização de Requisitos — MoSCoW

Priorização segundo a técnica MoSCoW (Clegg; Barker, 1994), apresentada na seção 3.1.3 da
Unidade III.

**Critérios considerados:** valor para o negócio · necessidade dos usuários · risco · dependências ·
complexidade técnica · restrições legais.

> **Ressalva importante.** A priorização abaixo é uma **proposta da análise**, não uma decisão
> tomada. Conforme a Unidade III, a priorização não cabe ao analista isoladamente — ela envolve
> representantes do negócio, usuários, gestão e equipe técnica. Este documento organiza as
> informações e apresenta critérios para que essa decisão seja tomada, e deve ser levado a uma
> sessão de priorização com a Eventus.

---

## Must have — o produto não existe sem isso

| Req. | Descrição | Justificativa |
|---|---|---|
| RF-01 | Consultar catálogo de eventos | Porta de entrada de todo o fluxo |
| RF-03 | Cadastrar e autenticar participante | Pré-condição de quase tudo |
| RF-04 | Realizar inscrição | Razão de ser do sistema |
| RF-05 | Emitir comprovante de inscrição | Pedido direto dos participantes |
| RF-06 | Consultar as próprias inscrições | Substitui o contato manual com a organização |
| RF-07 | Cancelar inscrição | Dor explícita dos participantes |
| RF-08 | Detectar conflito de horário | Sem isso, vagas são ocupadas por quem não pode comparecer |
| RF-09 | Controlar automaticamente as vagas | **Dor central que motivou o projeto** |
| RF-11 | Criar e manter eventos | Sem evento cadastrado nada funciona |
| RF-12 | Painel de acompanhamento | Pedido direto dos organizadores |
| RF-14 | Registrar e confirmar pagamento | Bloqueia a operação de eventos pagos |
| RF-15 | Registrar e processar reembolso | Obrigação com efeito financeiro e legal |
| RF-18 | Emitir certificado | Pedido direto dos participantes |
| RF-21 | Notificar participantes | Sustenta RF-05, RF-10, RF-14 |
| RNF-02 | Integridade das vagas sob concorrência | Overbooking reproduz o problema da planilha |
| RNF-06 | Consistência de operações financeiras | Cobrar sem inscrever é incidente grave |
| RNF-07, 08, 09 | Autenticação, autorização, TLS | Piso de segurança |
| RNF-12 | Conformidade com a LGPD | Obrigação legal — não negociável |

## Should have — importante, mas a primeira versão sobrevive sem

| Req. | Descrição | Observação |
|---|---|---|
| RF-02 | Filtrar e pesquisar eventos | Torna-se Must à medida que o catálogo cresce |
| RF-10 | Gerenciar lista de espera | Alto valor, mas **bloqueado por GAP-03** |
| RF-13 | Gerenciar participantes de um evento | Exportação supre parcialmente no início |
| RF-16 | Consultar a própria programação | Palestrante pode receber a grade por outro meio na v1 |
| RF-17 | Consultar participantes das atividades | Pedido direto, mas **bloqueado por GAP-08** |
| RF-20 | Validar autenticidade de certificado | Certificado sem verificação perde valor comprobatório |
| RNF-10 | Trilha de auditoria | Deveria ser Must se o volume financeiro for relevante |
| RNF-16 | Acessibilidade WCAG 2.1 AA | Muito mais barato agora do que como retrofit |
| RNF-01, 03, 05 | Desempenho e disponibilidade | Devem virar acordo formal após validação dos limiares |

## Could have — desejável, entra se houver folga

| Req. | Descrição |
|---|---|
| RF-19 | Registro de presença — **condicional a GAP-04** |
| RNF-11 | MFA para perfis administrativos |
| RNF-15 | Meta de esforço de inscrição |
| RNF-17 | Compatibilidade ampliada de navegadores |
| — | Canais adicionais de notificação (SMS, WhatsApp) — depende de GAP-05 |

## Won't have (nesta versão)

| Item | Motivo |
|---|---|
| Aplicativo móvel nativo | Necessidade atendida por responsividade (RNF-17) a custo muito menor |
| Gamificação, chatbot, integração com redes sociais | Sem origem na elicitação |
| Avaliação do evento pelos participantes | Valor plausível, mas fora do escopo elicitado |
| Emissão de nota fiscal | Precisa antes ser confirmado com o financeiro |
| Check-in por QR code | Prematuro — depende de GAP-04 |

---

## Sequenciamento sugerido

O sequenciamento leva em conta **dependências**, e não apenas prioridade. Requisitos de mesma
prioridade podem estar em fases diferentes por dependerem uns dos outros.

**Fase 1 — Núcleo operacional (eventos gratuitos)**
RF-03 → RF-11 → RF-01 → RF-04 → RF-09 → RF-05 → RF-06 → RF-21
*Já elimina a planilha para toda a linha de eventos gratuitos.*
Bloqueios: nenhum.

**Fase 2 — Ciclo financeiro**
RF-14 → RF-07 → RF-15 → RNF-06 → RNF-10
Bloqueios: **GAP-01, GAP-02, GAP-06, AMB-03** precisam estar resolvidos antes do início.

**Fase 3 — Escala e experiência**
RF-08 → RF-10 → RF-02 → RF-12
Bloqueios: **GAP-03, GAP-07**.

**Fase 4 — Certificação e palestrantes**
RF-18 → RF-20 → RF-16 → RF-17 (→ RF-19, se aplicável)
Bloqueios: **GAP-04, GAP-08**.

---

## Riscos da priorização

1. **A Fase 2 não pode começar com lacunas abertas.** Quatro das seis pendências bloqueantes se
   concentram no ciclo financeiro. Iniciar essa fase antes de resolvê-las produzirá retrabalho em
   regras já implementadas.

2. **GAP-04 pode reordenar a Fase 4 inteira.** Se o certificado exigir presença comprovada, RF-19
   deixa de ser *Could have* e passa a bloquear RF-18 — invertendo a ordem e adicionando escopo de
   operação em campo não dimensionado.

3. **RNF-16 (acessibilidade) é o item mais sensível ao sequenciamento.** Classificado como
   *Should have* por priorização, mas seu custo cresce de forma desproporcional se adiado.
   Recomenda-se tratá-lo como restrição de construção desde a Fase 1, e não como entrega posterior.

4. **RNF-12 (LGPD) não é priorizável.** Está listado em *Must have* por completude, mas é
   obrigação legal — não entra em negociação de escopo.
