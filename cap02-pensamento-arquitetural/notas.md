# Fundamentos da Arquitetura de Software — Capítulo 2: Pensamento Arquitetural

> Notas baseadas na 1ª edição (Richards & Ford). Seções do capítulo: Architecture Versus Design, Strategic Versus Tactical Decisions, Level of Effort, The Significance of Trade-Offs, Technical Breadth, The 20-Minute Rule, Developing a Personal Radar, Analyzing Trade-Offs, Understanding Business Drivers, Balancing Architecture and Hands-On Coding.

## 1. Arquitetura vs design: o critério real

A linha entre decisão arquitetural e decisão de design não é organizacional (quem decide), é sobre escopo e reversibilidade:

- **Decisão arquitetural (estratégica):** difícil de reverter, afeta múltiplas partes do sistema. Ex: comunicação síncrona vs assíncrona entre serviços.
- **Decisão de design (tática):** localizada, fácil de mudar depois. Ex: qual biblioteca de validação usar dentro de um serviço.

A linha é fluida — uma escolha "de design" pode virar arquitetural se o impacto se espalhar pelo sistema. É por isso que o livro trata como estratégico vs tático em vez de um limite fixo.

Isso não anula o ponto de proximidade entre arquiteto e time de dev — só é um tema diferente do capítulo, tratado mais adiante em "Balancing Architecture and Hands-On Coding" (seção 6 destas notas).

## 2. Nível de esforço (Level of Effort)

Nem toda decisão arquitetural exige o mesmo grau de formalidade. Decisão de alto impacto (ex: escolher estilo arquitetural do sistema) merece ADR completo, análise de trade-off documentada, discussão com stakeholders. Decisão de baixo impacto não precisa do mesmo peso — formalizar demais uma decisão pequena é desperdício, característica que conecta com a filosofia Lean discutida no capítulo 1.

## 3. Trade-off: da lei à prática

A Lei #1 (cap. 1) diz que trade-off sempre existe. O capítulo 2 operacionaliza isso: ensina como caçar o trade-off, não só reconhecer que ele existe.

Técnicas do capítulo:

- Resistir à solução óbvia de primeira — geralmente esconde trade-off não avaliado.
- Listar prós e contras de forma explícita antes de decidir.
- Desconfiar de "best practice" tratada como resposta universal — toda prática depende do contexto (volta à Lei #3, decisões em espectro).

**Exemplo aplicado (discutido):** ao avaliar uma solução, pesar fatores como capacidade técnica do time, tempo e orçamento para decidir o que se está disposto a abrir mão (ex: segurança) em favor do requisito mais crítico no momento (ex: desempenho).

## 4. Amplitude técnica (technical breadth)

Arquiteto precisa de perfil T-shaped: amplitude ampla (conhecer várias tecnologias, dá opções de solução) + profundidade em pelo menos uma área (mantém credibilidade técnica).

Duas práticas do livro pra sustentar isso ao longo da carreira:

- **The 20-Minute Rule:** reservar um tempo curto e regular (ex: 20 minutos por dia) para explorar tecnologia nova, sem virar rabbit hole. Constrói amplitude aos poucos, de forma sustentável.
- **Personal Radar:** manter um radar tecnológico pessoal (inspirado no Tech Radar da ThoughtWorks) — categorizar tecnologias que está observando, testando, adotando ou evitando. Dá estrutura pra aprendizado contínuo em vez de aprendizado aleatório.

**Discussão:** amplitude dá "cartas na manga" para propor soluções diferentes conforme o contexto do time/empresa. Profundidade deve ser mantida ativamente — geralmente é o que trouxe o arquiteto até ali na carreira, exige esforço consciente pra não se perder.

## 5. Entender drivers de negócio

Arquiteto que não entende a dor de negócio traduz mal os requisitos em características arquiteturais, e perde embasamento pra defender trade-offs perante stakeholders. Entender o "porquê" do negócio dá credibilidade à decisão técnica — conecta direto com a Lei #2 (why > how) do capítulo 1.

## 6. Evitar o "arquiteto de torre de marfim"

Acontece quando o arquiteto se distancia do lado técnico/hands-on. Sintomas: decisões desconectadas da realidade de implementação, perda de credibilidade com o time.

Técnicas para evitar:

- Participar de code review.
- Criar POCs (provas de conceito) para validar decisões antes de impor.
- Atuar ocasionalmente em débito técnico ou correção de bugs.

**Discussão:** essa seção conecta com a prática de atuar como uma espécie de tech lead — presente no time, mentor, mas sem abrir mão da visão estrutural da arquitetura.

## 7. Diagrama — Do princípio à prática

```mermaid
flowchart LR
    A[Lei 1: tudo e trade-off] --> B[Cap 2: como cacar o trade-off]
    B --> C[Listar pros/contras]
    B --> D[Desconfiar de best practice universal]
    E[Amplitude tecnica] --> F[20-Minute Rule]
    E --> G[Personal Radar]
    H[Evitar torre de marfim] --> I[Code review]
    H --> J[POCs]
    H --> K[Atuar em debito tecnico]
```
