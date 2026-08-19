# Matriz de Rastreabilidade

Conforme a Unidade I, a rastreabilidade permite relacionar cada requisito à sua origem, aos
artefatos de especificação, aos casos de teste e às funcionalidades implementadas. É também uma
das sete características de qualidade da ISO/IEC/IEEE 29148.

Esta matriz liga: **origem na elicitação → requisito → regra de negócio → história → critérios →
caso de uso → protótipo → pendência**.

---

## Requisitos funcionais

| RF | Origem | RN vinculadas | História | Critérios | Caso de uso | Protótipo | Pendências |
|---|---|---|---|---|---|---|---|
| RF-01 | E-PAR | RN-01, RN-05 | HU-01 | CA-01 | — | Tela 1 | — |
| RF-02 | DER | — | HU-01 | CA-01 | — | Tela 1 | — |
| RF-03 | DER | RN-11 | *(transversal)* | CA-02 | UC-01 (pré) | — | — |
| RF-04 | E-PAR / E-ORG | RN-01, 04, 05, 07, 11 | HU-02, HU-03 | CA-02, CA-03 | **UC-01** | Telas 2, 3 | GAP-06, AMB-03 |
| RF-05 | E-PAR | — | HU-04 | CA-04 | UC-01 | Tela 4 | GAP-05, AMB-02 |
| RF-06 | E-PAR | — | HU-05 | CA-05 | UC-03 (pré) | Tela 4 | — |
| RF-07 | E-PAR | RN-02, 03, 12⏳ | HU-06 | CA-06 | **UC-03** | Tela 4 | GAP-01, GAP-02, INC-02 |
| RF-08 | DER (INC-01) | RN-07, RN-08 | HU-08 | CA-08 | UC-01 (A2) | Tela 1 | GAP-07 |
| RF-09 | E-ORG | RN-05, 14⏳ | HU-12 | CA-12 | UC-01, UC-02, UC-03 | Tela 5 | GAP-06 |
| RF-10 | E-ORG | RN-06, 15⏳ | HU-07 | CA-07 | **UC-02** | Telas 1, 4 | GAP-03 |
| RF-11 | E-ORG / E-FIN | RN-01, 02, 03, 05, 06 | HU-11 | CA-11 | — | — | — |
| RF-12 | E-ORG | — | HU-13 | CA-13 | — | Tela 5 | AMB-01 |
| RF-13 | Stakeholders | — | HU-14 | CA-14 | — | Tela 5 | — |
| RF-14 | E-FIN | RN-01, 04, 14⏳ | HU-03, HU-15 | CA-03, CA-15 | **UC-01** | Tela 3 | GAP-06, AMB-03 |
| RF-15 | E-FIN | RN-03, 13⏳ | HU-16 | CA-16 | **UC-03** | — | GAP-02, INC-03 |
| RF-16 | Stakeholders | — | HU-17 | CA-17 | — | — | — |
| RF-17 | E-PAL | RN-10 | HU-18 | CA-18 | — | — | GAP-08 |
| RF-18 | E-PAR | RN-09, 13⏳ | HU-09 | CA-09 | — | Tela 4 | GAP-04 |
| RF-19 | DER *(condicional)* | RN-13⏳ | *(não escrita)* | — | — | — | **GAP-04** |
| RF-20 | DER | — | HU-09 | CA-09 | — | — | — |
| RF-21 | E-PAR + DER | — | HU-10 | CA-10 | UC-01, UC-02, UC-03 | — | GAP-05 |

---

## Requisitos não funcionais

| RNF | Categoria | Confiança | Requisitos afetados | Critérios | Origem |
|---|---|---|---|---|---|
| RNF-01 | Desempenho | 🟡 | RF-01, RF-02 | — | GAP-09 |
| RNF-02 | Desempenho / Integridade | 🟢 | RF-04, RF-09 | CA-02, CA-12 | GAP-09 |
| RNF-03 | Desempenho | 🟡 | RF-12 | CA-13 | AMB-01 |
| RNF-04 | Escalabilidade | 🟡 | RF-04 | — | GAP-09 |
| RNF-05 | Disponibilidade | 🟡 | transversal | — | GAP-09 |
| RNF-06 | Confiabilidade | 🟢 | RF-14, RF-15 | CA-15, UC-01/E1, UC-03/E1 | GAP-09 |
| RNF-07 | Segurança | 🟢 | RF-03 | CA-02 | GAP-09 |
| RNF-08 | Segurança | 🟢 | RF-13, RF-17 | CA-13, CA-14, CA-18 | GAP-09 |
| RNF-09 | Segurança | 🟢 | transversal | — | GAP-09 |
| RNF-10 | Auditoria | 🟢 | RF-07, 10, 14, 15 | CA-14, CA-15, CA-16 | GAP-09 |
| RNF-11 | Segurança | 🟡 | perfis administrativos | — | GAP-09 |
| RNF-12 | Conformidade | 🟢 | RF-13, RF-17 | CA-14 | GAP-09 |
| RNF-13 | Privacidade | 🟢 | RF-17 | CA-18 | GAP-08 |
| RNF-14 | Privacidade | 🟡 | transversal | — | GAP-09 |
| RNF-15 | Usabilidade | 🟡 | RF-04 | — | GAP-09 |
| RNF-16 | Acessibilidade | 🟢 | interfaces do participante | — | GAP-09 |
| RNF-17 | Compatibilidade | 🟡 | interfaces do participante | — | GAP-09 |
| RNF-18 | Integridade documental | 🟢 | RF-18, RF-20 | CA-09 | DER |

---

## Rastreabilidade reversa — das falas aos artefatos

Cada afirmação registrada na elicitação e onde ela foi parar.

| Fala do stakeholder | Virou |
|---|---|
| "Visualizar todos os eventos disponíveis em um único lugar" | RF-01, RF-02 → HU-01 → CA-01 → Tela 1 |
| "Receber um comprovante logo após a inscrição" | RF-05 → HU-04 → CA-04 · ambiguidade AMB-02 |
| "Cancelar minha inscrição sem entrar em contato" | RF-07 → HU-06 → CA-06 → UC-03 · conflito INC-02 |
| "Emitir meu certificado depois do evento" | RF-18, RN-09 → HU-09 → CA-09 · lacuna GAP-04 |
| "Inscrever-me em vários workshops no mesmo dia" | RN-08, RF-08 → HU-08 → CA-08 · inconsistência INC-01 |
| "Controlar automaticamente o número de vagas" | RF-09, RN-05, RNF-02 → HU-12 → CA-12 |
| "Quando um evento lotar, criar uma lista de espera" | RF-10, RN-06 → HU-07 → CA-07 → UC-02 · lacuna GAP-03 |
| "Nem todos os eventos permitem o cancelamento" | **RN-02** (regra, não requisito) · conflito INC-02 |
| "Acompanhar a quantidade de inscritos em tempo real" | RF-12 + RNF-03 → HU-13 → CA-13 → Tela 5 · ambiguidade AMB-01 |
| "Workshops no mesmo horário ocorrem simultaneamente" | RN-07 → RF-08 · ambiguidade AMB-04 |
| "Alguns eventos são gratuitos e outros exigem pagamento" | **RN-01** (regra) → RF-11, RF-14 |
| "Em alguns casos há reembolso, em outros não" | **RN-03** (regra) → RF-15 · lacuna GAP-02 |
| "Confirmar pagamentos antes de liberar determinadas inscrições" | **RN-04** (regra) → RF-14 · ambiguidade AMB-03 |
| "Consultar a lista de participantes das minhas atividades" | RF-17, RN-10, RNF-13 → HU-18 → CA-18 · lacuna GAP-08 |

**14 falas registradas · 14 rastreadas · 0 perdidas.**

Note que **4 das 14 falas viraram regras de negócio, não requisitos funcionais** — aplicando o
critério da Unidade I: *se continua válido sem o sistema, é regra de negócio*.

---

## Cobertura das pendências pelos artefatos

| Pendência | Aparece em |
|---|---|
| GAP-01 (prazo de cancelamento) | RN-12, HU-06, CA-06, UC-03/A2, Tela 4 |
| GAP-02 (reembolso) | RN-13, HU-06, HU-16, CA-06, CA-16, UC-03, Tela 2 |
| GAP-03 (lista de espera) | RN-15, HU-07, CA-07, **UC-02 inteiro**, Tela 4 |
| GAP-04 (certificado) | RN-13, HU-09, CA-09, RF-19, Tela 4 |
| GAP-05 (notificações) | RF-05, RF-21, HU-04, CA-04 |
| GAP-06 (reserva de vaga) | RN-14, HU-03, CA-03, **UC-01 passos 6-7 + A3 + E2**, **Tela 3 inteira** |
| GAP-07 (conflito de horário) | RF-08, CA-08, UC-01/A2 |
| GAP-08 (dados ao palestrante) | RN-10, RNF-13, HU-18, CA-18 |
| GAP-09 (ausência de RNFs) | **documento inteiro de RNFs** (18 requisitos) |
| AMB-01 ("tempo real") | ✅ resolvida — RNF-03, CA-13, Tela 5 |
| AMB-02 ("logo após") | ✅ resolvida — RF-05/RF-06, CA-04 |
| AMB-03 ("determinadas inscrições") | RN-04, CA-03, CA-15, UC-01/A4 |
| AMB-04 ("simultaneamente") | RN-07, RF-08 |
| INC-01 (dia × horário) | ✅ resolvida — RN-07 + RN-08 + RF-08, HU-08, CA-08, Tela 1 |
| INC-02 (autonomia × política) | RN-02, HU-06, CA-05, CA-11, UC-03/A1, Tela 2 |
| INC-03 (evento cancelado pela Eventus) | CA-16, UC-03/E2 |

---

## Números do projeto

| Artefato | Quantidade |
|---|---|
| Requisitos funcionais | 21 |
| Requisitos não funcionais | 18 |
| Regras de negócio confirmadas | 11 |
| Regras de negócio pendentes | 4 |
| Histórias de usuário | 18 |
| Critérios de aceitação (linhas GWT) | 79 |
| Casos de uso detalhados | 3 |
| Fluxos alternativos e de exceção mapeados | 27 |
| Wireframes | 5 |
| Questões em aberto (GAP + AMB + INC) | 16 |
| **Questões bloqueantes** | **6** |

### Leitura da matriz

Duas colunas contam a história do projeto:

**Coluna "Origem" dos RFs.** Doze requisitos vieram das entrevistas; **nove foram derivados na
análise** — entre eles autenticação, notificações, detecção de conflito e validação de
certificado, todos ausentes das falas dos stakeholders. É a evidência concreta do que a Unidade II
chama de *necessidades implícitas*: aquilo que os usuários consideram tão óbvio que não mencionam.

**Coluna "Confiança" dos RNFs.** Nenhum RNF veio dos stakeholders — a própria elicitação registra
essa ausência. Dos 18 derivados, **8 permanecem provisórios**. A matriz deixa isso explícito em
vez de apresentar 18 requisitos com aparência uniforme de acordo firmado.
