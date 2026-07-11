# Fundamentos da Arquitetura de Software — Capítulo 1: Introdução

> Notas de estudo baseadas na 1ª edição (Richards & Ford), com anotações das diferenças trazidas pela 2ª edição.

## 1. O que é Arquitetura de Software

Arquitetura de software não se resume a diagramas de caixas e setas. O livro define arquitetura como a combinação de quatro pilares:

| Pilar                             | O que é                                                                                                    |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Estrutura**                     | O(s) estilo(s) arquitetural(is) usados (microsserviços, monolito em camadas, event-driven etc).            |
| **Características arquiteturais** | Os "-ilities" (escalabilidade, disponibilidade, segurança, performance...) que o sistema precisa suportar. |
| **Decisões arquiteturais**        | Regras/restrições que definem como o sistema é construído.                                                 |
| **Princípios de design**          | Diretrizes que orientam decisões de baixo nível, mas exigem julgamento para aplicar.                       |

## 2. As Leis da Arquitetura de Software

### Lei #1 — "Everything in software architecture is a trade-off"

Toda decisão arquitetural tem custo. Se parece que uma solução não tem trade-off, é sinal de que o trade-off ainda não foi identificado.

**Exemplo discutido:** padronização de observabilidade via MDC (Mapped Diagnostic Context) — ganha rastreabilidade/transparência do sistema, mas custa complexidade e manutenabilidade (e potencialmente performance, pelo overhead de contexto em cada log).

### Lei #2 — "Why is more important than how"

O motivo por trás de uma decisão importa mais que a mecânica dela. Decisão sem "porquê" documentado vira dívida arquitetural invisível — ninguém sabe se pode revisitá-la quando o contexto muda.

### Lei #3 (nova na 2ª edição, Cap. 27) — "Most architecture decisions aren't binary; they exist on a spectrum between extremes"

Decisões arquiteturais raramente são "ou isso, ou aquilo". Existem gradações — ex: não é "monolito OU microsserviço", existe modular monolith, service-based architecture etc no meio do espectro.

**Diferença entre Lei #1 e Lei #3:** a Lei #1 fala do **custo** de uma decisão (trade-off). A Lei #3 fala da **forma** da decisão em si — ataca o hábito de pensar em extremos binários quando na prática existe um gradiente de opções intermediárias.

**Corolários da Lei #1** (ambos vinculados à Lei #1; só o segundo é novo na 2ª edição):

- **Primeiro Corolário — "Missing Trade-Offs"** (já presente na 1ª edição): se você acha que achou uma decisão sem trade-off, é sinal de que ainda não identificou qual é o trade-off. É basicamente a Lei #1 reforçada como regra prática de investigação — sempre cave mais fundo antes de declarar "essa decisão não tem custo".

- **Segundo Corolário — "You Can't Do It Just Once"** (novo na 2ª edição): a análise de trade-off não é um evento único — não se faz, decide e arquiva pra sempre. O contexto muda (tecnologia evolui, escala do sistema muda), e o trade-off que justificava a decisão pode deixar de valer.

  **Exemplo discutido (MDC + Dynatrace):** a decisão de enriquecer logs com MDC foi validada com custo aceitável em volume baixo. Mas Dynatrace cobra por volume de log armazenado — conforme o sistema escala, o custo de armazenamento cresce proporcionalmente (ou pior) ao volume de log gerado. A decisão que fazia sentido antes pode precisar de revisão (ex: log sampling, MDC seletivo só em rotas críticas, ajuste de nível de log) — ilustra bem por que a análise de trade-off exige reavaliação contínua, idealmente monitorada por um fitness function de custo.

## 3. Decisão Arquitetural vs Princípio de Design

|             | Decisão Arquitetural                                 | Princípio de Design                                               |
| ----------- | ---------------------------------------------------- | ----------------------------------------------------------------- |
| Natureza    | Regra (**MUST**)                                     | Diretriz (**SHOULD**)                                             |
| Rigidez     | Alta — pouca margem de julgamento                    | Baixa — exige julgamento caso a caso                              |
| Verificável | Sim, geralmente binário/objetivo                     | Nem sempre — depende de interpretação                             |
| Exemplo     | "Toda comunicação serviço-a-serviço deve usar mTLS." | "Prefira o princípio do menor privilégio ao conceder permissões." |

## 4. Expectativas do Arquiteto (8 pontos)

1. Fazer decisões arquiteturais (não decisões de implementação).
2. Analisar continuamente a arquitetura (evitar erosão/drift).
3. Manter-se atualizado com tendências da indústria.
4. Garantir compliance com as decisões tomadas.
5. Ter exposição diversa (múltiplas tecnologias/domínios).
6. Ter conhecimento de domínio de negócio.
7. Possuir habilidades interpessoais.
8. Saber navegar a política organizacional.

**Discussão:** habilidades interpessoais tendem a ser o fator mais _visível_ que separa um arquiteto efetivo de um "arquiteto só no nome" — sem comunicação clara, mesmo a melhor decisão técnica não é adotada pelo time. Mas isso não substitui a exposição técnica diversa (#5): comunicar bem uma decisão ruim não resolve o problema.

## 5. Fitness Functions (Funções de Adequação Arquitetural)

Mecanismo objetivo para medir, de forma contínua, se a arquitetura ainda atende as características desejadas conforme o sistema evolui. Sem isso, características arquiteturais (ex: tempo de resposta de uma API) viram promessas de documento, não realidade verificável.

**Categorias:**

- Atômica vs holística (1 característica isolada vs combinação).
- Disparada vs contínua (roda sob demanda/CI vs monitoramento constante).
- Estática vs dinâmica (limite fixo vs limite adaptável ao contexto).
- Manual vs automatizada.

**Exemplos práticos:** ArchUnit bloqueando dependência cíclica, teste de performance no CI com threshold de latência, scan de segurança bloqueando dependência vulnerável.

## 6. Metodologias de Desenvolvimento (contexto complementar)

| Metodologia   | Essência                                                                                              |
| ------------- | ----------------------------------------------------------------------------------------------------- |
| **Waterfall** | Sequencial, fase por fase, pouca flexibilidade a mudança.                                             |
| **Scrum**     | Ágil, iterativo em sprints, papéis fixos (PO, SM, Dev Team), cerimônias.                              |
| **XP**        | Ágil com foco em disciplina técnica: pair programming, TDD, CI, refactoring constante.                |
| **Lean**      | Filosofia (não processo fixo): eliminar desperdício, decisão tardia, otimizar o fluxo todo.           |
| **Crystal**   | Família de metodologias ágeis que escala conforme tamanho/criticidade do projeto; pessoas > processo. |

**Relevância arquitetural:** decisão arquitetural rígida (estilo waterfall) trava time ágil, e vice-versa — a arquitetura precisa se adaptar à metodologia do time.

## 7. Diagrama — Relação entre os conceitos

```mermaid
flowchart TD
    A[Arquitetura de Software] --> B[Estrutura / Estilo]
    A --> C[Características Arquiteturais]
    A --> D[Decisões Arquiteturais]
    A --> E[Princípios de Design]
    D -->|verificado por| F[Fitness Functions]
    C -->|verificado por| F
    D -->|documentado via| G[ADR - registro do 'why']
```

## 8. Diferenças-chave: 1ª edição vs 2ª edição (registradas até este capítulo)

- **Lei #3** adicionada (Cap. 27 da 2ª ed.): decisões existem em espectro, não são binárias.
- **Segundo Corolário da Lei #1** adicionado: _You Can't Do It Just Once_ (o primeiro corolário, _Missing Trade-Offs_, já existia na 1ª edição).
- Panorama geral da obra (fora do escopo deste capítulo, mas mapeado): novo capítulo sobre Modular Monolith (Cap. 11), Architectural Patterns (Cap. 20), Intersections of Architecture (Cap. 26), seções novas de cloud/data topologies/team topologies/governança em cada estilo, e conteúdo sobre IA generativa aplicada à arquitetura.

## 9. Exemplos práticos: ADR e fitness function

### ADR (Architecture Decision Record)

Template do Michael Nygard — o mais usado, curto: título, status, contexto, decisão, consequências. Aplicado ao caso do MDC:

```markdown
# ADR-007: Padronização de Observabilidade via MDC

## Status

Aceito (2024-03-10)

## Contexto

Times reportam dificuldade em rastrear requisições através de múltiplos
serviços em produção. Logs isolados por serviço não permitem correlacionar
uma falha de ponta a ponta. Time de plataforma avaliou 3 opções: (1) manter
logs sem contexto correlacionado, (2) adotar tracing distribuído completo
(OpenTelemetry), (3) padronizar MDC com correlation-id propagado via header.

## Decisão

Adotar MDC (Mapped Diagnostic Context) em todos os serviços Java, injetando
correlation-id, user-id e request-id em cada log, propagados via header
HTTP x-correlation-id entre serviços.

## Consequências

- Positivo: rastreabilidade ponta-a-ponta sem precisar de infraestrutura de
  tracing completa; baixo custo de implementação inicial.
- Negativo: aumento de complexidade no código (filtros/interceptors em cada
  serviço); aumento de volume de log e, portanto, de custo de armazenamento
  no Dynatrace (ver ADR-012 para revisão desse custo em 2025).
- Neutro: decisão não impede migração futura para tracing distribuído
  completo — MDC pode coexistir com OpenTelemetry.
```

A seção Contexto guarda o "porquê" (Lei #2). O Status mostra quando uma decisão fica obsoleta — conecta direto com o corolário "You Can't Do It Just Once".

### Fitness function com ArchUnit

ArchUnit testa regra arquitetural como teste unitário comum, rodando no CI:

```java
@AnalyzeClasses(packages = "com.empresa.pedidos")
class ArchitectureTest {

    // domínio não pode depender de infraestrutura
    @ArchTest
    static final ArchRule domainNaoDependeDeInfra =
        noClasses().that().resideInAPackage("..domain..")
            .should().dependOnClassesThat().resideInAPackage("..infra..");

    // bloqueia dependência cíclica entre pacotes
    @ArchTest
    static final ArchRule semCiclos =
        slices().matching("com.empresa.pedidos.(*)..")
            .should().beFreeOfCycles();

    // services só podem ser chamados por controllers
    @ArchTest
    static final ArchRule apenasControllerChamaService =
        classes().that().resideInAPackage("..service..")
            .should().onlyBeAccessed().byAnyPackage("..controller..", "..service..");
}
```

Se alguém importar `infra` dentro de `domain`, o build quebra. Arquitetura protegida sem depender de review manual pegar o desvio.

## 10. Pontos em aberto / para revisitar

- Aprofundar Modular Monolith quando chegar no capítulo de estilos (ed.2, Cap. 11).
