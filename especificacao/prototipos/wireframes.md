# Protótipos de Baixa Fidelidade — Wireframes

Conforme a seção 3.2.4 da Unidade III, protótipos **não substituem os requisitos** — eles
complementam a especificação, tornando mais fácil compreender como as funcionalidades serão
apresentadas ao usuário e permitindo validação precoce junto aos stakeholders.

**Nível de fidelidade adotado: baixo (wireframe).** A escolha é deliberada. Protótipos de baixa
fidelidade são adequados para *discutir ideias e explorar alternativas*, que é exatamente a
situação atual do projeto: com 6 pendências bloqueantes em aberto, investir em alta fidelidade
significaria detalhar visualmente telas cujo comportamento ainda pode mudar.

> ⚠️ Regiões marcadas com `[?]` dependem de decisão pendente e devem ser tratadas como
> **perguntas visuais** nas sessões de validação — não como definições.

---

## Tela 1 — Catálogo de eventos
`HU-01` · `RF-01` `RF-02`

```
┌──────────────────────────────────────────────────────────────────────┐
│  EVENTUS                          [ Meus eventos ]  [ Entrar ]       │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Eventos disponíveis                                                 │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ 🔍 Buscar por título...                                        │  │
│  │ Tipo: [ Todos    ▾ ]  Período: [ ____ ] a [ ____ ]             │  │
│  │ Cobrança: ( ) Todos  ( ) Gratuitos  ( ) Pagos                  │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ Congresso Brasileiro de Inovação 2026        ● 42 vagas        │  │
│  │ 12–14 mar 2026 · 09:00 · Centro de Convenções                  │  │
│  │ Congresso · R$ 250,00                                          │  │
│  │                                        [ Ver detalhes ]        │  │
│  ├────────────────────────────────────────────────────────────────┤  │
│  │ Workshop: Métricas de Produto                 ⛔ LOTADO        │  │
│  │ 12 mar 2026 · 14:00–16:00 · Sala 3                             │  │
│  │ Workshop · Gratuito                                            │  │
│  │                              [ Entrar na lista de espera ]     │  │
│  ├────────────────────────────────────────────────────────────────┤  │
│  │ Workshop: Pesquisa com Usuários               ● 8 vagas        │  │
│  │ 12 mar 2026 · 14:00–16:00 · Sala 5                             │  │
│  │ Workshop · Gratuito                                            │  │
│  │                                        [ Ver detalhes ]        │  │
│  ├────────────────────────────────────────────────────────────────┤  │
│  │ Seminário de Liderança            ✖ Inscrições encerradas      │  │
│  │ 28 fev 2026 · 19:00 · On-line                                  │  │
│  └────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

**Decisões que este wireframe torna discutíveis**

- A situação das vagas aparece **no catálogo**, não só na página do evento — o participante
  descobre que está lotado antes de investir esforço na navegação.
- Os dois workshops das 14h no dia 12 são deliberados: expõem visualmente
  [INC-01](../../analise/04-lacunas-ambiguidades-inconsistencias.md#inc-01). Ao ver esta tela, o
  organizador entende de imediato por que existe RF-08 e o que o participante enfrenta ao escolher.
- Três estados distintos (disponível, lotado, encerrado) — a elicitação só descrevia o primeiro.

---

## Tela 2 — Detalhe do evento e inscrição
`HU-02` `HU-03` · `RF-04` `RF-14`

```
┌──────────────────────────────────────────────────────────────────────┐
│  ‹ Voltar ao catálogo                                                │
├──────────────────────────────────────────────────────────────────────┤
│  Congresso Brasileiro de Inovação 2026                               │
│  12–14 mar 2026 · 09:00–18:00 · Centro de Convenções                 │
│                                                                      │
│  ┌──────────────────────────────┬───────────────────────────────┐    │
│  │ Sobre o evento               │  Inscrição                    │    │
│  │                              │                               │    │
│  │ Lorem ipsum descrição do     │  Valor: R$ 250,00             │    │
│  │ evento, programação e        │  ● 42 vagas restantes         │    │
│  │ palestrantes convidados.     │                               │    │
│  │                              │  ┌─────────────────────────┐  │    │
│  │ Programação:                 │  │ ⚠ ATENÇÃO               │  │    │
│  │  • 12/03 — Abertura          │  │ Este evento NÃO permite │  │    │
│  │  • 13/03 — Painéis           │  │ cancelamento após a     │  │    │
│  │  • 14/03 — Encerramento      │  │ inscrição.              │  │    │
│  │                              │  └─────────────────────────┘  │    │
│  │                              │                               │    │
│  │                              │  [?] Reembolso: conforme     │    │
│  │                              │      política do evento      │    │
│  │                              │                               │    │
│  │                              │  [   INSCREVER-ME   ]         │    │
│  └──────────────────────────────┴───────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────────┘
```

**Decisões que este wireframe torna discutíveis**

- O aviso sobre a política de cancelamento aparece **antes da inscrição**, em destaque. Esta é a
  materialização visual da resolução de
  [INC-02](../../analise/04-lacunas-ambiguidades-inconsistencias.md#inc-02): o participante não
  descobre a restrição apenas quando tenta cancelar.
- `[?]` A redação da política de reembolso depende de
  [GAP-02](../../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-02).

---

## Tela 3 — Inscrição pendente de pagamento
`HU-03` · `UC-01` · ⚠️ **inteiramente dependente de [GAP-06](../../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-06)**

```
┌──────────────────────────────────────────────────────────────────────┐
│  Inscrição registrada — aguardando pagamento                         │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Congresso Brasileiro de Inovação 2026                               │
│  Inscrição nº 2026-000431                                            │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │  [?] ⏱  Sua vaga está reservada até 14/02 às 18:32             │  │
│  │      Após esse horário a vaga volta a ficar disponível.         │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  Valor: R$ 250,00                                                    │
│                                                                      │
│  Forma de pagamento:                                                 │
│   ( ) PIX      ( ) Cartão de crédito      ( ) Boleto [?]             │
│                                                                      │
│                                    [   PAGAR AGORA   ]               │
│                                                                      │
│  Situação: ● Pendente de pagamento                                   │
└──────────────────────────────────────────────────────────────────────┘
```

**Este é o wireframe mais importante do conjunto — porque pode não existir.**

Todo o bloco `[?]` do contador de reserva só faz sentido se a Eventus decidir que a vaga é
reservada ao iniciar o pagamento. Se a decisão for a oposta, esta tela some e é substituída por um
aviso do tipo *"sua vaga só será garantida após a confirmação do pagamento"* — uma experiência
completamente diferente.

O boleto está marcado `[?]` pelo motivo levantado em GAP-06, pergunta 3: a compensação leva dias,
e um contador de reserva de horas é incompatível com ele. **Levar este desenho à reunião torna a
contradição visível em segundos** — o que dificilmente aconteceria lendo a lacuna em texto.

---

## Tela 4 — Minhas inscrições
`HU-05` `HU-06` `HU-09` · `RF-06` `RF-07` `RF-18`

```
┌──────────────────────────────────────────────────────────────────────┐
│  Minhas inscrições                                                   │
├──────────────────────────────────────────────────────────────────────┤
│  [ Ativas ]  [ Encerradas ]  [ Canceladas ]                          │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ Congresso Brasileiro de Inovação 2026        ✔ Confirmada      │  │
│  │ 12–14 mar 2026 · Centro de Convenções                          │  │
│  │ [ Comprovante ]    ⓘ Este evento não permite cancelamento      │  │
│  ├────────────────────────────────────────────────────────────────┤  │
│  │ Workshop: Pesquisa com Usuários              ✔ Confirmada      │  │
│  │ 12 mar 2026 · 14:00–16:00 · Sala 5                             │  │
│  │ [ Comprovante ]    [ Cancelar inscrição ]                      │  │
│  │ [?] Cancelamento permitido até __/__ às __:__                  │  │
│  ├────────────────────────────────────────────────────────────────┤  │
│  │ Workshop: Métricas de Produto          ⏳ Lista de espera      │  │
│  │ 12 mar 2026 · 14:00–16:00 · Sala 3                             │  │
│  │ [?] Sua posição na fila: 3º                                    │  │
│  │ [ Sair da lista de espera ]                                    │  │
│  ├────────────────────────────────────────────────────────────────┤  │
│  │ Seminário de Liderança                       ✔ Encerrado       │  │
│  │ 28 fev 2026 · On-line                                          │  │
│  │ [?] [ Emitir certificado ]                                     │  │
│  └────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

**Decisões que este wireframe torna discutíveis**

- Cada situação de inscrição oferece **ações diferentes**. A ausência do botão "Cancelar" no
  primeiro item, com a explicação ao lado, é a aplicação de RN-02 e CA-05.
- `[?]` A data-limite de cancelamento depende de
  [GAP-01](../../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-01).
- `[?]` Exibir a posição na fila pressupõe FIFO transparente —
  [GAP-03](../../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-03).
- `[?]` O botão "Emitir certificado" pressupõe elegibilidade automática. Se
  [GAP-04](../../analise/04-lacunas-ambiguidades-inconsistencias.md#gap-04) exigir presença
  comprovada, este botão pode aparecer **desabilitado com o motivo** — outra tela, outro fluxo,
  outro módulo no escopo.

---

## Tela 5 — Painel do organizador
`HU-13` · `RF-12` `RNF-03`

```
┌──────────────────────────────────────────────────────────────────────┐
│  Painel · Congresso Brasileiro de Inovação 2026                      │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐            │
│  │    158    │ │     42    │ │     11    │ │      6    │            │
│  │ Inscritos │ │   Vagas   │ │ Pendentes │ │  Cancela- │            │
│  │           │ │restantes  │ │ pagamento │ │  mentos   │            │
│  └───────────┘ └───────────┘ └───────────┘ └───────────┘            │
│                                                                      │
│  ┌───────────┐                                                       │
│  │      0    │      Atualizado há 12 segundos ⟳                      │
│  │  Lista de │      (atualização automática — RNF-03: máx. 30s)      │
│  │  espera   │                                                       │
│  └───────────┘                                                       │
│                                                                      │
│  Ocupação: ████████████████████░░░░░  79% (158/200)                  │
│                                                                      │
│  [ Ver relação de inscritos ]     [ Exportar ]                       │
└──────────────────────────────────────────────────────────────────────┘
```

**Decisões que este wireframe torna discutíveis**

- O rodapé "Atualizado há 12 segundos" é a tradução visual de
  [AMB-01](../../analise/04-lacunas-ambiguidades-inconsistencias.md#amb-01). Ao ver isso, o
  organizador consegue dizer se 30 segundos atendem — pergunta muito mais fácil de responder do
  que *"o que você quis dizer com tempo real?"*.
- Os indicadores incluem "pendentes de pagamento", que **não foi pedido** por nenhum organizador,
  mas decorre de RN-04: sem ele, o número de inscritos engana quem toma decisão sobre a ocupação.

---

## Como usar estes wireframes na validação

1. **Levar a Tela 3 primeiro.** É a que expõe a maior pendência técnica (GAP-06) e a incompatibilidade entre boleto e reserva temporária.
2. **Usar a Tela 1 para validar INC-01.** Os dois workshops às 14h tornam concreta a discussão sobre conflito de horário.
3. **Usar a Tela 2 para validar INC-02.** Perguntar aos organizadores: *"este aviso está adequado? O participante deveria saber disso antes de se inscrever?"*
4. **Usar a Tela 4 para validar GAP-01, GAP-03 e GAP-04 de uma vez.** As três marcações `[?]` estão lado a lado na mesma tela.
5. **Usar a Tela 5 para fechar AMB-01.** Perguntar: *"12 segundos de defasagem atrapalha alguma decisão sua?"*

> **Observação sobre o formato.** Os wireframes estão em texto (ASCII) propositalmente: são
> versionáveis em Git, revisáveis em *diff* e não dependem de ferramenta proprietária. Para as
> sessões de validação com stakeholders, recomenda-se transpô-los para uma ferramenta de
> prototipação, mantendo o mesmo nível de fidelidade — e, principalmente, mantendo as marcações
> `[?]` visíveis, que são o objetivo real destas telas.
