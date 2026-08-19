# Sistema de Gestão de Eventos — Eventus
### Análise e Especificação de Requisitos com apoio de Inteligência Artificial Generativa

Atividade prática da disciplina **Engenharia de Requisitos com Inteligência Artificial
Generativa** (Unidade III, seção 3.4).

A partir de um documento produzido na etapa de **elicitação**, este repositório contém a análise
crítica das informações levantadas e os artefatos de especificação selecionados para representar
a solução — elaborados com a GenAI como **ferramenta de apoio à decisão**, e não como geradora
automática de documentação.

---

## Estrutura do repositório

```
.
├── README.md                          ← reflexão sobre o uso da IA (seção 3.4.4)
│
├── elicitacao/
│   └── documento-elicitacao.md        ← entrada da atividade (inalterada)
│
├── analise/
│   ├── 01-requisitos-funcionais.md            21 RFs rastreados até a origem
│   ├── 02-requisitos-nao-funcionais.md        18 RNFs, com marcador de confiança
│   ├── 03-regras-de-negocio.md                11 confirmadas + 4 pendentes
│   ├── 04-lacunas-ambiguidades-inconsistencias.md   16 questões em aberto
│   ├── 05-revisao-qualidade-iso29148.md       checklist de qualidade aplicado
│   └── 06-priorizacao.md                      MoSCoW + sequenciamento
│
└── especificacao/
    ├── 01-historias-de-usuario.md             18 histórias
    ├── 02-criterios-de-aceitacao.md           79 critérios Dado–Quando–Então
    ├── 03-casos-de-uso.md                     3 fluxos críticos detalhados
    ├── 04-matriz-rastreabilidade.md           origem → requisito → artefato
    └── prototipos/
        └── wireframes.md                      5 telas de baixa fidelidade
```

**Sugestão de leitura:** comece pelas
[lacunas e ambiguidades](analise/04-lacunas-ambiguidades-inconsistencias.md) — é o documento que
melhor mostra o que a análise acrescentou à elicitação.

---

## 1. Ferramenta de GenAI utilizada

**Claude (Anthropic)**, modelo Opus, operado via Claude Code em sessão de trabalho sobre os
arquivos deste repositório.

O modelo teve acesso ao material didático das três unidades da disciplina e ao documento de
elicitação. Isso é relevante metodologicamente: **fornecer contexto do domínio antes de pedir
sugestões** é justamente a boa prática recomendada na seção 2.3.1 da Unidade II, e a diferença
na qualidade das respostas foi perceptível.

---

## 2. Artefatos escolhidos

| Artefato | Quantidade | Papel no projeto |
|---|---|---|
| Catálogo de requisitos classificados (RF / RNF / RN) | 21 + 18 + 15 | Base de rastreabilidade |
| Registro de lacunas, ambiguidades e inconsistências | 16 questões | O que ainda precisa ser decidido |
| Histórias de usuário | 18 | Comunicação centrada no valor ao usuário |
| Critérios de aceitação (Dado–Quando–Então) | 79 | Verificabilidade e base para testes |
| Casos de uso | 3 | Detalhamento dos fluxos com muitas exceções |
| Protótipos de baixa fidelidade | 5 telas | Validação precoce com stakeholders |
| Matriz de rastreabilidade | — | Liga origem → requisito → artefato |
| Priorização MoSCoW e sequenciamento | — | Ordem de implementação e riscos |

---

## 3. Por que esses artefatos foram considerados os mais adequados

A escolha não foi de um formato, mas de uma **combinação complementar** — exatamente o arranjo
ilustrado na Figura 4 da Unidade III, em que uma necessidade evolui de história de usuário para
critérios de aceitação e protótipo.

### Histórias de usuário — porque o insumo já vinha nesse formato

O documento de elicitação é composto essencialmente de falas em primeira pessoa: *"gostaria de…"*,
*"precisamos…"*, *"seria interessante…"*. Cada uma já traz implicitamente ator, desejo e
benefício. Convertê-las em histórias preserva o **porquê** de cada demanda, o que é decisivo neste
projeto: com quatro grupos de interesses divergentes e um escopo que não cabe na primeira versão,
priorizar exige saber o que se perde ao adiar cada item.

### Critérios de aceitação — porque as falas eram subjetivas demais

Este foi o artefato de maior retorno. Expressões como *"em tempo real"*, *"logo após a inscrição"*
e *"de forma rápida"* atravessam toda a elicitação e não permitem escrever um único teste
objetivo. Traduzi-las para Dado–Quando–Então forçou a explicitação de comportamentos que ninguém
havia declarado.

O dado mais revelador: **cerca de 60% dos 79 critérios descrevem exceções, não o caminho feliz**.
Isso confirma na prática o que a Unidade II afirma — stakeholders descrevem espontaneamente apenas
o fluxo principal. Nenhuma entrevista mencionou evento que lota durante o preenchimento, pagamento
confirmado após a vaga expirar, ou duas pessoas disputando a última vaga.

### Casos de uso — apenas três, e por decisão explícita

A Unidade III observa que casos de uso demandam mais tempo de elaboração. Aplicando esse critério
como filtro, foram detalhados somente os fluxos com **alta densidade de exceções e efeito
financeiro ou sobre direitos do participante**: inscrição em evento pago, lista de espera e
cancelamento com reembolso.

A decisão se pagou: os três cenários mais graves de todo o projeto — pagamento confirmado após a
expiração da vaga, múltiplas vagas liberadas ao mesmo tempo, e a Eventus cancelando um evento —
só apareceram porque esses fluxos foram detalhados. **Nenhum deles constava das nove observações
do documento de elicitação.** Uma história de usuário não tem estrutura para expor nada disso.

### Protótipos de baixa fidelidade — para tornar as pendências discutíveis

A fidelidade baixa foi deliberada. Com 6 pendências bloqueantes em aberto, detalhar visualmente
telas cujo comportamento ainda pode mudar seria desperdício.

O caso mais claro é a Tela 3 (inscrição pendente de pagamento): ela expõe visualmente uma
contradição que o texto escondia — um contador de "sua vaga está reservada até 18:32" é
**incompatível com pagamento por boleto**, que leva dias para compensar. Perguntar *"como deve
funcionar a reserva de vaga?"* rende respostas vagas; mostrar o desenho com o boleto ao lado do
cronômetro produz a discussão certa em segundos.

### Registro de lacunas — o artefato que faltava

Não estava na lista sugerida pelo enunciado, mas tornou-se central. O documento de elicitação
termina com nove observações não resolvidas, e transformá-las em perguntas endereçadas — com
responsável, impacto e decisão provisória — foi o que permitiu que a especificação avançasse sem
inventar respostas.

### O que foi deixado de fora

Modelo entidade-relacionamento, diagrama de classes e definição de arquitetura foram sugeridos
pela IA e **descartados**: são artefatos de projeto da solução, não de especificação de requisitos.
A atividade pede o quê, não o como.

---

## 4. Como a Inteligência Artificial Generativa apoiou a atividade

| Etapa | Apoio da IA | O que coube a mim |
|---|---|---|
| Classificação inicial | Triagem de cada fala em RF, RNF ou RN | Reclassificar; 4 das 14 falas eram regras de negócio disfarçadas de requisito |
| Derivação de RNFs | Gerar candidatos por categoria de atributo de qualidade | Separar obrigação real de suposição; marcar 8 dos 18 como provisórios |
| Lacunas | Desdobrar cada observação em perguntas acionáveis | Definir responsável, impacto e decisão provisória de cada uma |
| Cenários de exceção | Propor situações não mencionadas nas entrevistas | Verificar aderência ao domínio e descartar as irrelevantes |
| Revisão de qualidade | Aplicar o checklist da ISO/IEC/IEEE 29148 requisito a requisito | Decidir as reescritas; 5 requisitos foram reformulados |
| Redação dos artefatos | Primeiras versões de histórias, critérios e casos de uso | Revisar, ajustar e marcar todo pressuposto não confirmado |

**Onde a IA rendeu mais:** derivação de RNFs e geração de cenários de exceção — precisamente as
duas áreas em que o esquecimento humano é mais provável e em que o documento de elicitação era
declaradamente omisso.

**Onde rendeu menos:** qualquer ponto que exigisse conhecimento do negócio da Eventus. Aí ela não
disse "não sei" — ela preencheu.

---

## 5. Sugestões aproveitadas, modificadas e descartadas

### ✅ Aproveitadas

| Sugestão | Por quê |
|---|---|
| Lista de RNFs por categoria de atributo de qualidade | O documento declarava a ausência total desses requisitos; a IA cobriu sistematicamente as categorias |
| Estrutura Dado–Quando–Então | Padronizou 79 critérios e tornou cada um testável |
| Cenários de exceção: evento lotado durante a inscrição, conflito de horário, pagamento pendente | Nenhum aparecia nas entrevistas; todos são reais no domínio |
| Checklist ISO/IEC/IEEE 29148 como triagem preliminar | Localizou os requisitos frágeis com rapidez, deixando o julgamento comigo |
| Modelar políticas divergentes como atributo do evento | Resolveu INC-02 sem escolher entre participantes e organizadores |

### ✏️ Modificadas

**Números inventados viraram perguntas.** A IA propôs *"cancelamento permitido até 48 horas antes"*
e *"reembolso integral em até 7 dias"*. Nenhum dos dois valores existe no documento de elicitação —
que, ao contrário, registra explicitamente que essas definições estão **pendentes**. Foram
convertidos em [GAP-01](analise/04-lacunas-ambiguidades-inconsistencias.md#gap-01) e
[GAP-02](analise/04-lacunas-ambiguidades-inconsistencias.md#gap-02), e a especificação passou a
referenciar *"o prazo configurado para o evento"* em vez de qualquer número.

**Emissão automática de certificado virou parâmetro.** A IA assumiu emissão automática ao fim do
evento. O documento diz que isso não foi definido. Passou a critério de elegibilidade
parametrizável, e o registro de presença (RF-19) ficou marcado como **requisito condicional** —
porque essa decisão não muda um parâmetro, ela adiciona ou remove um módulo inteiro do escopo.

**Limiares de desempenho ganharam marcador de confiança.** Valores como "2 segundos" e "99,9% de
disponibilidade" foram mantidos por serem plausíveis, mas marcados 🟡 e explicitamente rotulados
como hipóteses a validar. Os 8 requisitos com esse marcador formam, juntos, uma pauta de reunião.

**"Fácil de usar" virou requisito mensurável.** A IA propôs *"o sistema deve ser fácil de usar"* —
o exemplo canônico de requisito não verificável, citado na própria Unidade II. Reformulado como
RNF-15: conclusão da inscrição em no máximo 3 interações.

### ❌ Descartadas

| Sugestão | Motivo |
|---|---|
| Caso de uso para todas as funcionalidades | Custo alto, retorno baixo; mantidos apenas os 3 fluxos críticos |
| Aplicativo móvel nativo | Sem origem na elicitação; a necessidade real é atendida por responsividade (RNF-17) |
| Gamificação, chatbot, integração com redes sociais | Sem qualquer origem nas entrevistas |
| Emissão de nota fiscal | Plausível no domínio, mas não elicitado — virou **pergunta** ao financeiro |
| Check-in por QR code | Prematuro: depende de GAP-04. Se a presença não for exigida, o requisito não existe |
| Modelo ER, diagrama de classes, escolha de stack | Artefatos de projeto da solução, não de especificação |
| "O sistema deve ser rápido e responsivo" | Não verificável |

---

## 6. O que eu tiro dessa experiência

**A IA acelera a cobertura, não a decisão.** Ela foi excelente em varrer categorias que eu poderia
esquecer — as 18 categorias de RNF, os cenários de exceção, os 79 critérios. Foi ruim em admitir
o que não sabia.

**O padrão de falha tem forma reconhecível: a IA preenche lacunas com valores plausíveis em vez de
sinalizá-las.** Dos 12 itens descartados na revisão de qualidade, 10 vieram da IA. Os dois mais
perigosos — os prazos de cancelamento e reembolso — eram números completamente inventados,
apresentados com a mesma fluência e confiança dos requisitos legítimos. **Nada no texto os
distinguia.** Só o cruzamento com o documento de origem revelou que não tinham fonte.

Isso é especialmente traiçoeiro nesta atividade, porque o documento de elicitação **lista
explicitamente** o que ficou indefinido. A IA tinha essa informação disponível e ainda assim
preencheu as lacunas. A conclusão é que não basta dar contexto ao modelo — é preciso verificar
ativamente cada afirmação contra a fonte.

**Regra que adotei e mantive:** *todo número que entra na especificação precisa apontar para uma
fonte. Sem fonte, vira pergunta — nunca requisito.*

**O resultado mais valioso não foram os requisitos, foram as perguntas.** Três questões que **não
constavam das nove observações do documento** emergiram da análise crítica:

1. **O que acontece se o pagamento for confirmado depois da vaga expirar, com o evento já lotado?**
   Dinheiro recebido de alguém que não terá vaga.
2. **É juridicamente sustentável ter eventos com cancelamento totalmente vedado?**
   O art. 49 do Código de Defesa do Consumidor prevê direito de arrependimento, e nenhum
   stakeholder levantou o tema.
3. **E quando é a Eventus que cancela o evento?**
   Toda a elicitação trata do participante cancelando sua inscrição. Ninguém falou do caso
   inverso — que é corriqueiro e afeta reembolso, notificação e certificado.

Nenhuma das três foi respondida aqui, e nenhuma deveria ter sido. **Levá-las de volta aos
stakeholders é o resultado da análise.**

---

## Referências

- IEEE Computer Society. *SWEBOK: Software Engineering Body of Knowledge*, 2024.
- ISO/IEC/IEEE 29148 — *Requirements engineering*.
- SOMMERVILLE, I. *Engenharia de Software*, 2019.
- CLEGG, D.; BARKER, R. *Case Method Fast-Track: A RAD Approach*, 1994 (MoSCoW).
- Material didático da disciplina — Unidades I, II e III.
