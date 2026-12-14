# Cola de apresentação — FlowBoard API

Guia de consulta rápida para a apresentação: **o que falar**, **onde está no código** e **como demonstrar**.

> **Base:** código da `main` no commit `2685f46`. Números verificados em 13/12/2026: 75/75 testes unitários, 83,08% de cobertura de linhas no Domain (mínimo exigido: 80%) e 32/32 testes de integração. CI agendado da `main` com sucesso: [run 47894996828](https://github.com/renzovaz/flowboard-api/actions/runs/47894996828).
> Todos os caminhos são relativos à raiz do repositório. No VS Code, use **Ctrl+P** e digite o nome do arquivo; no GitHub, aperte **`t`**.

## Índice

1. [Como apresentar o FlowBoard](#parte-1--como-apresentar-o-flowboard)
2. [Arquitetura e organização do código](#parte-2--arquitetura-e-organização-do-código)
3. [As oito regras de negócio](#parte-3--as-oito-regras-de-negócio)
4. [Endpoints](#parte-4--endpoints)
5. [Banco de dados e concorrência](#parte-5--banco-de-dados-e-concorrência)
6. [Testes automatizados](#parte-6--testes-automatizados)
7. [DevOps e DevSecOps](#parte-7--devops-e-devsecops)
8. [CI/CD](#parte-8--cicd)
9. [Docker, deploy e rollback](#parte-9--docker-deploy-e-rollback)
10. [Observabilidade e segurança](#parte-10--observabilidade-e-segurança)
11. [Roteiro de fala](#parte-11--roteiro-de-fala)
12. [Perguntas do professor](#parte-12--perguntas-que-o-professor-pode-fazer)

---

## Parte 1 — Como apresentar o FlowBoard

### Fala de abertura (cerca de 1 minuto)

> "O FlowBoard é uma API REST para equipes ágeis organizarem o trabalho num quadro Kanban.
>
> O problema que ele ataca é comum: a equipe começa muita coisa e termina pouco, promete mais do que cabe na iteração e decide prioridades por opinião. O FlowBoard coloca regras automáticas nesses pontos. Ele limita o trabalho em andamento, só deixa uma tarefa começar quando ela está bem definida, controla a capacidade da equipe e ordena as funcionalidades por WSJF.
>
> Mas o objetivo principal do trabalho não é a aplicação: é o processo DevOps em volta dela. Todo código passa por Pull Request e pipeline, é testado automaticamente, vira uma imagem Docker versionada e é implantado e revertido pelo digest dessa imagem."

### Por que cada escolha (respostas curtas)

| Pergunta | O que falar |
|---|---|
| **Por que Kanban como núcleo?** | "O Kanban tem regras simples e objetivas, como as colunas e o limite de WIP, que dão para transformar em código e testar. Isso gera casos de teste bons para o pipeline." |
| **Como entra o SAFe?** | "Usamos só alguns conceitos do SAFe: o **Program Increment** com várias iterações, a última iteração reservada para inovação e planejamento (**IP**), as **Features priorizadas por WSJF** e a **capacidade da equipe**. Não implementamos o SAFe inteiro, como trens, ARTs ou papéis." |
| **Por que API REST, sem frontend?** | "O enunciado pede uma API, e o foco é DevOps. Uma interface gráfica teria mais trabalho de tela e pouco ganho para o pipeline. O Swagger serve como interface para demonstração." |
| **Por que C# e ASP.NET Core?** | "É a stack sugerida pela disciplina. O .NET 10 é LTS, com suporte longo, tem bom suporte a testes com xUnit e gera imagens Docker oficiais pequenas." |
| **Por que PostgreSQL?** | "É um banco relacional robusto e gratuito, com imagem Docker oficial. Ele oferece o lock `FOR UPDATE` e a coluna `xmin`, que usamos para garantir as regras mesmo com requisições simultâneas." |
| **Qual o foco DevOps/DevSecOps?** | "Automatizar e proteger o caminho do código até o ambiente. São testes em todo PR, a main protegida, verificação de segredos, de dependências e da imagem, um artefato rastreável por digest, deploy com smoke test e rollback em um comando." |

---

## Parte 2 — Arquitetura e organização do código

**Arquitetura:** uma única aplicação (monólito), organizada em **camadas por pastas** (ADR-025 em `docs/decisions.md`).

```
Requisição HTTP → Controller → Service → Domain (regras) ┐
                                       → Data (DbContext) ┴→ PostgreSQL
Erros em qualquer ponto → GlobalExceptionHandler → resposta Problem Details
```

### Pastas

| Pasta | Responsabilidade | O que tem dentro | Relação com as outras |
|---|---|---|---|
| `src/FlowBoard.Api/Controllers` | Receber HTTP | 4 controllers (Teams, ProgramIncrements, Features, Stories) | Chama os Services. Não tem regra de negócio. |
| `src/FlowBoard.Api/Contracts` | Formato de entrada e saída (DTOs) | `TeamRequest`, `StoryResponse`, `BoardResponse`... | Usados pelos Controllers e Services. |
| `src/FlowBoard.Api/Services` | Casos de uso | `TeamService`, `ProgramIncrementService`, `FeatureService`, `StoryService` | Orquestra: busca no banco, aplica as regras do Domain e salva. |
| `src/FlowBoard.Api/Domain/Entities` | Entidades | `Team`, `ProgramIncrement`, `Feature`, `Story`, `StoryStatus` | Guardam os dados e aplicam regras locais. |
| `src/FlowBoard.Api/Domain/Rules` | Regras de negócio puras | `KanbanWorkflow`, `WipPolicy`, `DefinitionOfReady`... | Não acessam o banco, por isso são testáveis sem infraestrutura. |
| `src/FlowBoard.Api/Domain/Exceptions` | Erros de negócio | `NotFoundException`, `ConflictException`, `BusinessRuleException`, `ErrorCodes` | Viram 404, 409 e 422 no handler global. |
| `src/FlowBoard.Api/Data` | Acesso ao banco | `FlowBoardDbContext`, `Configurations/`, `Migrations/`, `TeamLockExtensions` | Usado pelos Services. |
| `src/FlowBoard.Api/Infrastructure` | Recursos transversais | erros, health checks, logs, métricas, migrations na inicialização | Configurado no `src/FlowBoard.Api/Program.cs`. |
| `tests/FlowBoard.UnitTests` | Testes unitários | `Rules/`, `Entities/`, `Infrastructure/` | Testam o Domain sem banco. |
| `tests/FlowBoard.IntegrationTests` | Testes de integração | `Api/`, `Concurrency/`, `Persistence/`, `Infrastructure/` | Sobem a API e um PostgreSQL real. |
| `.github/workflows` | Pipelines | `.github/workflows/ci.yml`, `.github/workflows/release.yml` | GitHub Actions. |
| `deploy/` e `scripts/` | Implantação | `deploy/compose.yaml`, `scripts/deploy.sh`, `scripts/rollback.sh`, `scripts/smoke-test.sh`, `scripts/seed-demo.sh` | Usam a imagem do GHCR. |
| `docs/` | Documentação | ADRs, regras, erros, deploy, observabilidade, evidências | — |

### Mapa de navegação

| O que quero mostrar | Caminho | Classe / método | O que explicar |
|---|---|---|---|
| Ponto de entrada | `src/FlowBoard.Api/Program.cs` | pipeline de middlewares | Ordem: logs HTTP → tratamento de erros → Swagger → métricas → health → controllers |
| Registro de dependências | `src/FlowBoard.Api/Infrastructure/ServiceRegistration.cs` | `AddFlowBoard` | Registra os Services (injeção de dependência) |
| Entidade Team | `src/FlowBoard.Api/Domain/Entities/Team.cs` | `Team`, `GetWipLimit` | Equipe com capacidade e limites de WIP |
| Entidade PI | `src/FlowBoard.Api/Domain/Entities/ProgramIncrement.cs` | `ProgramIncrement`, `IpIteration`, `GetIterations` | Ciclo com N iterações; a última é IP |
| Entidade Feature | `src/FlowBoard.Api/Domain/Entities/Feature.cs` | `Feature`, `Wsjf`, `CostOfDelay` | WSJF é calculado, nunca armazenado |
| Entidade Story | `src/FlowBoard.Api/Domain/Entities/Story.cs` | `MoveTo`, `UpdatePlanning`, `Version` | Movimenta no quadro; RC1/RC2; `xmin` |
| Colunas do quadro | `src/FlowBoard.Api/Domain/Entities/StoryStatus.cs` | `enum StoryStatus` | Backlog, Ready, InProgress, Review, Done |
| Transições Kanban | `src/FlowBoard.Api/Domain/Rules/KanbanWorkflow.cs` | `EnsureCanMove`, `AllowedTransitions` | Só 5 transições permitidas |
| Limite de WIP | `src/FlowBoard.Api/Domain/Rules/WipPolicy.cs` | `EnsureCanEnter` | `currentCount >= limit` → 409 |
| Orquestração do WIP | `src/FlowBoard.Api/Services/StoryService.cs` | `ChangeStatusAsync` | Transação + lock + contagem + regra |
| Lock da equipe | `src/FlowBoard.Api/Data/TeamLockExtensions.cs` | `LockTeamsAsync` | `SELECT ... FOR UPDATE` |
| Persistência | `src/FlowBoard.Api/Data/FlowBoardDbContext.cs` | `FlowBoardDbContext` | 4 `DbSet` = 4 tabelas; nomes em snake_case |
| Mapeamento das tabelas | `src/FlowBoard.Api/Data/Configurations/StoryConfiguration.cs` | `Configure` | Chaves, FKs, índices, CHECK, `xmin` |
| Migration | `src/FlowBoard.Api/Data/Migrations/20261125171806_InitialSchema.cs` | `InitialSchema` | Cria o esquema |
| Endpoints de Stories | `src/FlowBoard.Api/Controllers/StoriesController.cs` | `ChangeStatus` | `PATCH /api/stories/{id}/status` |
| DTOs de Story | `src/FlowBoard.Api/Contracts/Stories/StoryContracts.cs` | `StoryRequest`, `ChangeStoryStatusRequest`, `StoryResponse` | Formato do JSON |
| Erros → HTTP | `src/FlowBoard.Api/Infrastructure/ErrorHandling/GlobalExceptionHandler.cs` | `TryHandleAsync` | Exceção → Problem Details |
| Health checks | `src/FlowBoard.Api/Infrastructure/HealthChecks/HealthCheckEndpoints.cs` | `MapFlowBoardHealthChecks` | `/health/live`, `/health/ready`, `/health` |

### Conceitos em linguagem simples

| Conceito | Explicação | No projeto |
|---|---|---|
| **Controller** | A "recepção": recebe a requisição HTTP, chama quem resolve e devolve a resposta. | `StoriesController.ChangeStatus` só chama `StoryService.ChangeStatusAsync`. |
| **Service** | O "gerente do caso de uso": busca dados, chama as regras, salva. | `StoryService` abre a transação, trava a equipe, conta o WIP e salva. |
| **Entity** | Objeto que representa algo do negócio e vira uma linha no banco. | `Story`, com propriedades de `private set`: só muda por métodos como `MoveTo`. |
| **DTO** | *Data Transfer Object*: o formato do JSON de entrada e saída, separado da entidade. | `StoryRequest` (entrada) e `StoryResponse` (saída), declarados como `record`. |
| **DbContext** | A "ponte" com o banco: cada `DbSet` é uma tabela. | `FlowBoardDbContext` com `Teams`, `ProgramIncrements`, `Features`, `Stories`. |
| **EF Core → PostgreSQL** | O Entity Framework Core traduz código C# (LINQ) em SQL e envia ao PostgreSQL pelo driver **Npgsql**. | `db.Stories.CountAsync(...)` vira um `SELECT COUNT(*)`. |
| **Injeção de dependência** | O ASP.NET cria os objetos e entrega a quem precisa. | `StoryService(FlowBoardDbContext db, ...)`: o construtor recebe o DbContext. |
| **`async`/`await`** | Espera o banco sem bloquear o servidor. | Quase todos os métodos dos Services. |

**Como as regras ficam separadas do banco:**

- as classes em `src/FlowBoard.Api/Domain/Rules` são `static` e recebem números prontos, como `WipPolicy.EnsureCanEnter(column, currentCount, limit, teamName)`;
- quem busca esses números no banco é o **Service**;
- por isso a regra é testada com um teste unitário de milissegundos, sem banco.

---

## Parte 3 — As oito regras de negócio

Os testes U01–U24 e I01–I16 aparecem como comentários `// Uxx` e `// Ixx` nos arquivos de teste.

### R1 — Fluxo Kanban

- **O que faz:** a Story anda `Backlog → Ready → InProgress → Review → Done`. A única volta permitida é `Review → InProgress` (retrabalho). `Done` é final.
- **Problema que evita:** pular etapas, como ir do Backlog direto para Done sem revisão.
- **Onde:** `src/FlowBoard.Api/Domain/Rules/KanbanWorkflow.cs` → `KanbanWorkflow.EnsureCanMove`, com a lista `AllowedTransitions`.
- **Usada em:** `Story.MoveTo` e `StoryService.ChangeStatusAsync`.
- **Testes:**
  - `tests/FlowBoard.UnitTests/Rules/KanbanWorkflowTests.cs` → `CanMove_ValidTransitions_ReturnsTrue` (U01) e `EnsureCanMove_InvalidTransitions_ThrowsInvalidTransition` (U02);
  - `tests/FlowBoard.IntegrationTests/Api/StoriesWorkflowTests.cs` → `MoveStory_SkippingColumns_Returns409InvalidTransition`.
- **Válido:** Story 6 em Ready → InProgress.
- **Inválido:** Story 1 em Done → Ready dá **409 `INVALID_TRANSITION`**.
- **Fala:** "As transições permitidas estão numa lista fixa no código. Qualquer outra é recusada com 409, inclusive mover para o mesmo status."

### R2 — Limite de WIP

- **O que faz:** cada equipe tem limite para `InProgress` e `Review`. Com a coluna cheia, a próxima Story é recusada. Backlog, Ready e Done não têm limite.
- **Problema que evita:** começar trabalho demais e terminar de menos.
- **Onde:**
  - `src/FlowBoard.Api/Domain/Rules/WipPolicy.cs` → `EnsureCanEnter`, na linha `if (currentCount >= limit.Value)`;
  - o limite de cada coluna vem de `Team.GetWipLimit`;
  - a contagem é feita em `StoryService.ChangeStatusAsync`, **depois do lock**.
- **Testes:**
  - `tests/FlowBoard.UnitTests/Rules/WipPolicyTests.cs` → `EnsureCanEnter_WhenColumnIsAtLimit_ThrowsWipLimitExceeded` (U04, o teste da falha controlada);
  - `tests/FlowBoard.IntegrationTests/Api/StoriesWorkflowTests.cs` → `MoveStory_WhenWipFull_Returns409WipLimitExceeded` (I05) e `MoveStory_WipLimitIsPerTeam` (I06);
  - `tests/FlowBoard.IntegrationTests/Concurrency/WipLimitConcurrencyTests.cs` → `ConcurrentMoves_NeverExceedWipLimit` (I14).
- **Válido:** equipe Alpha com InProgress 2/3, mover a Story 6 deixa a coluna em 3/3.
- **Inválido:** com 3/3, mover a Story 7 dá **409 `WIP_LIMIT_EXCEEDED`**.
- **Fala:** "Com limite 3 e 3 Stories na coluna, a quarta é recusada. A comparação é maior-ou-igual. E isso vale mesmo com requisições simultâneas, por causa do lock na equipe."

### R3 — Definition of Ready (DoR)

- **O que faz:** para entrar em `Ready`, a Story precisa de pontos, critérios de aceite (no mínimo 10 caracteres não brancos), equipe e iteração. O erro lista **todos** os itens faltantes.
- **Problema que evita:** começar uma tarefa mal definida.
- **Onde:** `src/FlowBoard.Api/Domain/Rules/DefinitionOfReady.cs` → `Ensure` e `GetMissingCriteria`. É chamada em `Story.MoveTo` quando o destino é `Ready`.
- **Testes:**
  - `tests/FlowBoard.UnitTests/Rules/DefinitionOfReadyTests.cs` → `Ensure_WhenPointsAndIterationMissing_ListsBoth` (U07);
  - `tests/FlowBoard.IntegrationTests/Api/StoriesWorkflowTests.cs` → `MoveToReady_WithoutDoR_Returns422WithMissingCriteria` (I07).
- **Válido:** uma Story completa vai para Ready.
- **Inválido:** a Story 10 ("Login com Microsoft") → Ready dá **422 `DEFINITION_OF_READY_NOT_MET`**, com `missingCriteria: [storyPoints, acceptanceCriteria, teamId, iteration]`.
- **Fala:** "A Story só fica pronta para começar quando está bem definida. A API devolve a lista completa do que falta, para corrigir tudo de uma vez."

### R4 — Story Points em Fibonacci

- **O que faz:** os pontos são 1, 2, 3, 5, 8 ou 13. Também podem ficar vazios enquanto a Story ainda não foi estimada.
- **Problema que evita:** estimativas falsamente precisas (como 4 ou 7) e Stories grandes demais.
- **Onde:** `src/FlowBoard.Api/Domain/Rules/StoryPointsPolicy.cs` → `Validate`, com `AllowedValues` e `MaxPoints = 13`. O banco repete a regra com a CHECK `ck_stories_story_points`, em `src/FlowBoard.Api/Data/Configurations/StoryConfiguration.cs`.
- **Testes:**
  - `tests/FlowBoard.UnitTests/Rules/StoryPointsPolicyTests.cs` → U09, U10 e `Validate_Above13_ThrowsStoryTooLarge` (U11);
  - `tests/FlowBoard.IntegrationTests/Persistence/PersistenceTests.cs` → `CheckConstraint_RejectsInvalidStoryPoints_EvenBypassingTheDomain`.
- **Válido:** 8 pontos.
- **Inválido:**
  - 4 pontos dá **422 `INVALID_STORY_POINTS`**;
  - 21 pontos dá **422 `STORY_TOO_LARGE`**.
- **Fala:** "Usamos Fibonacci porque, quanto maior a tarefa, maior a incerteza. Acima de 13, a Story deve ser dividida. O banco tem a mesma regra como segunda barreira."

### R5 — Capacidade por equipe e iteração

- **O que faz:** a soma dos pontos de uma equipe numa iteração do PI não pode passar da capacidade. Atingir exatamente o limite é permitido.
- **Problema que evita:** planejar mais do que a equipe consegue entregar.
- **Onde:**
  - `src/FlowBoard.Api/Domain/Rules/CapacityPolicy.cs` → `EnsureWithinCapacity` e `CalculateLoad`;
  - a soma é feita em `StoryService.EnsureCapacityAsync`, com lock, na criação e na edição da Story.
- **Consulta:** `GET /api/teams/{id}/capacity?programIncrementId=1` mostra a carga por iteração (`TeamService.GetCapacityAsync`).
- **Testes:**
  - `tests/FlowBoard.UnitTests/Rules/CapacityPolicyTests.cs` → `EnsureWithinCapacity_WhenLoadEqualsCapacity_Allows` (U12), `..._WhenExceeds_ThrowsCapacityExceeded` (U13) e `..._OnUpdate_DoesNotCountStoryTwice` (U14);
  - `tests/FlowBoard.IntegrationTests/Api/StoriesWorkflowTests.cs` → `CreateStory_OverCapacity_Returns409` (I08).
- **Válido:** a Alpha tem 13 de 20 pontos na iteração 1, e uma Story de 5 pontos leva a 18/20.
- **Inválido:** uma Story de 8 pontos levaria a 21/20 e dá **409 `CAPACITY_EXCEEDED`**.
- **Fala:** "Cada equipe tem uma capacidade em pontos por iteração. Antes de aceitar uma Story, a API soma o que já está planejado. Se passar do limite, recusa."

### R6 — Iteração IP

- **O que faz:** a última iteração do PI é a de Inovação e Planejamento (IP) e não aceita Stories. A iteração precisa estar entre 1 e o total de iterações.
- **Problema que evita:** ocupar o tempo reservado para inovação, planejamento e redução de débito técnico.
- **Onde:**
  - `src/FlowBoard.Api/Domain/Rules/IterationPolicy.cs` → `Validate`;
  - `ProgramIncrement.IpIteration` (sempre igual a `IterationCount`) e `GetIterations` (calcula as datas).
- **Testes:**
  - `tests/FlowBoard.UnitTests/Rules/IterationPolicyTests.cs` → `Validate_IpIteration_ThrowsIpIterationNotPlannable` (U15) e `GetIterations_AreCalculatedFromStartDate` (U17);
  - `tests/FlowBoard.IntegrationTests/Api/StoriesWorkflowTests.cs` → `CreateStory_InIpIteration_Returns422` (I09).
- **Válido:** iterações 1 a 4 de um PI com 5 iterações.
- **Inválido:**
  - iteração 5 dá **422 `IP_ITERATION_NOT_PLANNABLE`**;
  - iteração 9 dá **422 `INVALID_ITERATION`**.
- **Fala:** "No SAFe, a última iteração do PI é reservada. A API calcula qual é ela e recusa Stories ali. O PI não tem endpoint de edição, então o número de iterações não muda depois de criado."

### R7 — Priorização WSJF

- **O que faz:** calcula `WSJF = (Valor de negócio + Urgência + Redução de risco) ÷ Tamanho` e ordena as Features do maior para o menor. Em caso de empate, desempata por Cost of Delay ↓, `CreatedAt` ↑ e `Id` ↑.
- **Problema que evita:** priorizar por opinião.
- **Onde:**
  - `src/FlowBoard.Api/Domain/Rules/WsjfCalculator.cs` → `Calculate`, `CostOfDelay`, `Order` e `ValidateScale`, com a escala 1, 2, 3, 5, 8, 13, 20;
  - as propriedades `Feature.Wsjf` e `Feature.CostOfDelay`;
  - `FeatureService.ListByWsjfAsync`.
- **Testes:**
  - `tests/FlowBoard.UnitTests/Rules/WsjfCalculatorTests.cs` → `Calculate_ReturnsCostOfDelayDividedByJobSize` (U18) e `Order_TieBreaksByCostOfDelayThenCreatedAtThenId` (U19);
  - `tests/FlowBoard.IntegrationTests/Api/FeaturesTests.cs` → `GetFeatures_ReturnsOrderedByWsjfWithRank` (I03).
- **Exemplo real:** "Login social": (13 + 8 + 2) ÷ 3 = **7,67**, em 1º lugar; Notificações = 3,2; Relatórios = 1.
- **Inválido:** valor 4 fora da escala dá **422 `INVALID_WSJF_VALUE`**.
- **Fala:** "O WSJF prioriza o que traz mais valor por unidade de esforço. É calculado na hora, nunca gravado, e o desempate é determinístico, então a ordem nunca muda aleatoriamente."

### R8 — Progresso por pontos

- **O que faz:** calcula o progresso como pontos em Done ÷ pontos estimados × 100, geral, por Feature e por equipe. Stories sem pontos ficam fora da conta, mas são contadas em `unestimatedStories`.
- **Problema que evita:** medir progresso pelo número de tarefas (uma de 13 pontos não vale o mesmo que uma de 1 ponto).
- **Onde:**
  - `src/FlowBoard.Api/Domain/Rules/ProgressCalculator.cs` → `Calculate`, com arredondamento de 1 casa e 0% quando não há pontos;
  - `ProgramIncrementService.GetProgressAsync`.
- **Testes:**
  - `tests/FlowBoard.UnitTests/Rules/ProgressCalculatorTests.cs` → `Calculate_ExcludesUnestimatedStories` (U21) e `Calculate_WhenNoPoints_ReturnsZero` (U22);
  - `tests/FlowBoard.IntegrationTests/Api/StoriesWorkflowTests.cs` → `Story_FullFlowToDone_UpdatesPiProgress` (I04);
  - `tests/FlowBoard.IntegrationTests/Api/ProgramIncrementsTests.cs` → `GetProgress_ComputesOverallByFeatureAndByTeam`.
- **Exemplo real** (`GET /api/program-increments/1/progress`):
  - geral: 8 de 32 pontos = **25%**;
  - "Login social": 8 de 13 = **61,5%**, com 1 Story não estimada.
- **Fala:** "O progresso é medido por pontos concluídos, não por quantidade de tarefas. Assim uma Story grande pesa mais que uma pequena."

### RC1 e RC2 — restrições complementares

Não fazem parte das 8 regras originais. Foram criadas **para impedir que as regras sejam contornadas**, conforme `docs/business-rules.md` e o ADR-004.

| | O que faz | Brecha que fecha | Onde | Teste |
|---|---|---|---|---|
| **RC1** | Depois do Backlog, não se pode apagar pontos, critérios, equipe ou iteração (**422 `DEFINITION_OF_READY_VIOLATED`**). | Sem equipe, a Story sairia da contagem de WIP (R2). Sem iteração, sairia da capacidade (R5). | `Story.UpdatePlanning`, no bloco `if (Status != StoryStatus.Backlog)` | `UpdateStory_ClearTeamAfterBacklog_Returns422` (I11) |
| **RC2** | A equipe só pode mudar com a Story em Backlog ou Ready (**409 `TEAM_CHANGE_NOT_ALLOWED`**). | Uma Story em andamento "pularia" para uma equipe com WIP cheio. | `Story.UpdatePlanning`, primeiro `if` | `UpdateStory_ChangeTeamWhileInProgress_Returns409` (I10) |

---

## Parte 4 — Endpoints

Todos os endpoints estão em `src/FlowBoard.Api/Controllers/`. ★ marca os indicados para demonstrar no Swagger (`http://localhost:8080/swagger`).

| Método | Rota | Finalidade | Controller → Service | Regra |
|---|---|---|---|---|
| POST ★ | `/api/teams` | criar equipe | `TeamsController.Create` → `TeamService.CreateAsync` | faixas, nome único |
| GET | `/api/teams` | listar equipes | `TeamsController.List` → `ListAsync` | — |
| GET | `/api/teams/{teamId}` | buscar equipe | `Get` → `GetAsync` | — |
| PUT | `/api/teams/{teamId}` | alterar equipe | `Update` → `UpdateAsync` | faixas |
| GET ★ | `/api/teams/{teamId}/board` | quadro Kanban | `Board` → `GetBoardAsync` | R1, R2 |
| GET | `/api/teams/{teamId}/capacity?programIncrementId=` | carga por iteração | `Capacity` → `GetCapacityAsync` | R5, R6 |
| POST | `/api/program-increments` | criar PI | `ProgramIncrementsController.Create` → `ProgramIncrementService.CreateAsync` | R6, nome único |
| GET | `/api/program-increments` e `/{piId}` | listar e buscar PI | `List` e `Get` | — |
| GET ★ | `/api/program-increments/{piId}/progress` | progresso | `Progress` → `GetProgressAsync` | R8 |
| POST | `/api/program-increments/{piId}/features` | criar Feature | `FeaturesController.Create` → `FeatureService.CreateAsync` | R7 (escala) |
| GET ★ | `/api/program-increments/{piId}/features` | Features por WSJF | `ListByWsjf` → `ListByWsjfAsync` | R7 |
| GET e PUT | `/api/features/{featureId}` | buscar e alterar Feature | `Get` e `Update` | R7 |
| POST ★ | `/api/features/{featureId}/stories` | criar Story | `StoriesController.Create` → `StoryService.CreateAsync` | R4, R5, R6 |
| GET | `/api/stories/{storyId}` | buscar Story | `Get` → `GetAsync` | — |
| PUT | `/api/stories/{storyId}` | replanejar Story | `Update` → `UpdateAsync` | R4, R5, R6, RC1, RC2 |
| PATCH ★ | `/api/stories/{storyId}/status` | mover no quadro | `ChangeStatus` → `ChangeStatusAsync` | R1, R2, R3 |
| GET | `/health/live`, `/health/ready`, `/health` | saúde | `HealthCheckEndpoints` | — |
| GET | `/metrics` | métricas Prometheus (**só na 1.1.0**) | `src/FlowBoard.Api/Program.cs` → `MapMetrics` | — |

**Não existe DELETE**, por decisão de escopo: o histórico de trabalho não é apagado.

### Métodos HTTP

| Método | Uso | Exemplo |
|---|---|---|
| **GET** | ler, sem alterar nada | `GET /api/teams/1/board` |
| **POST** | criar | `POST /api/teams` → 201 |
| **PUT** | substituir os dados de um recurso | `PUT /api/stories/5` (planejamento completo) |
| **PATCH** | alterar só uma parte | `PATCH /api/stories/6/status` (só o status) |

### Códigos de resposta

| Código | Significado | Exemplo real |
|---|---|---|
| **200** OK | deu certo | mover Story, GET |
| **201** Created | recurso criado, com o cabeçalho `Location` | `POST /api/teams` |
| **400** Bad Request | JSON inválido ou malformado | status `"Doing"` → `VALIDATION_ERROR` |
| **404** Not Found | não existe | `GET /api/stories/999` → `RESOURCE_NOT_FOUND` |
| **409** Conflict | conflita com o estado atual | `WIP_LIMIT_EXCEEDED`, `CAPACITY_EXCEEDED`, `INVALID_TRANSITION`, `DUPLICATE_NAME`, `CONCURRENCY_CONFLICT` |
| **422** Unprocessable | dados bem formados, mas que violam uma regra | `DEFINITION_OF_READY_NOT_MET`, `INVALID_STORY_POINTS`, `IP_ITERATION_NOT_PLANNABLE` |
| **503** Unavailable | dependência fora do ar | banco parado → `DATABASE_UNAVAILABLE` |

Catálogo completo dos erros: `docs/errors.md`. Códigos no código: `src/FlowBoard.Api/Domain/Exceptions/ErrorCodes.cs`.

---

## Parte 5 — Banco de dados e concorrência

### Entidades e relacionamentos

```
ProgramIncrement 1 ── N Feature 1 ── N Story N ── 0..1 Team
```

| Tabela | Chave primária | Chave estrangeira | Destaques |
|---|---|---|---|
| `teams` | `id` | — | nome único; CHECK de capacidade (1–200) e WIP (1–20) |
| `program_increments` | `id` | — | nome único; CHECK de 2–6 iterações e 1–4 semanas |
| `features` | `id` | `program_increment_id` → `program_increments` | CHECK da escala WSJF |
| `stories` | `id` | `feature_id` → `features`; `team_id` → `teams` (opcional) | CHECK de pontos e status; índices `(team_id, status)` e `(team_id, iteration)` |

- As FKs usam `DeleteBehavior.Restrict`: não se apaga um "pai" com "filhos".
- As configurações estão em `src/FlowBoard.Api/Data/Configurations/*.cs`.

### Migrations

- A migration é o "histórico versionado" do esquema do banco, gerado pelo EF Core a partir das entidades. Arquivo: `src/FlowBoard.Api/Data/Migrations/20261125171806_InitialSchema.cs`.
- No deploy, a API aplica as migrations ao iniciar, porque o `deploy/compose.yaml` define `Database__ApplyMigrationsOnStartup: "true"`. O código está em `src/FlowBoard.Api/Infrastructure/Database/DatabaseSetup.cs`, no método `ApplyMigrationsIfEnabledAsync`.
- Se o banco ainda não respondeu, a API tenta até **20 vezes a cada 3 s**, registrando o evento 2004 `WaitingForDatabase` (ADR-027).
- **Regra de compatibilidade (ADR-008):** migrations só **adicionam**. O CI bloqueia migrations destrutivas com `scripts/ci/check-migrations.sh`.

### Docker e acesso ao banco

- O PostgreSQL roda na imagem `postgres:17-alpine` (`deploy/compose.yaml`, serviço `db`).
- Os dados ficam no **volume** `flowboard_pgdata`, que sobrevive à troca de contêineres.
- O banco **não expõe porta**: só a API o acessa, pela rede interna do Compose, com `Host=db`.
- A string de conexão vem da variável `ConnectionStrings__Default`, e a senha, de `deploy/.env`, que não vai para o Git.

### Banco indisponível

- `DatabaseExceptionClassifier.Classify` reconhece a falha de conexão e o `GlobalExceptionHandler` responde **503 `DATABASE_UNAVAILABLE`**, com o cabeçalho `Retry-After: 5` e o log 2001.
- O `/health/ready` também responde 503.
- Não há retry automático nas requisições (ADR-016): o erro é claro e imediato.

### Concorrência: a explicação para falar

> "Imagine duas pessoas movendo Stories ao mesmo tempo para uma coluna com 2 de 3. As duas leem '2', as duas acham que cabe, e a coluna fica com 4. Para evitar isso, antes de contar, a requisição **trava a linha da equipe** no banco com `SELECT ... FOR UPDATE`. A segunda requisição espera a primeira terminar e, quando conta, já vê 3 de 3 e é recusada."

| Mecanismo | Tipo | Onde | Para quê |
|---|---|---|---|
| `SELECT id FROM teams WHERE id = {teamId} FOR UPDATE` | **pessimista** (trava antes) | `src/FlowBoard.Api/Data/TeamLockExtensions.cs` → `LockTeamsAsync`, chamado em `StoryService.ChangeStatusAsync`, `CreateAsync` e `UpdateAsync` | WIP (R2) e capacidade (R5): regras que dependem de **outras** Stories |
| `xmin` | **otimista** (detecta depois) | `Story.Version` + `src/FlowBoard.Api/Data/Configurations/StoryConfiguration.cs` (`.HasColumnName("xmin").IsRowVersion()`) | Duas edições da **mesma** Story: a segunda recebe **409 `CONCURRENCY_CONFLICT`** |

- **`xmin`, em palavras simples:** o PostgreSQL muda esse número interno toda vez que a linha é alterada. O EF Core inclui `WHERE xmin = <valor lido>` no UPDATE. Se outra pessoa alterou antes, nenhuma linha é atualizada, e o EF lança `DbUpdateConcurrencyException`.
- **Provas:**
  - `tests/FlowBoard.IntegrationTests/Concurrency/WipLimitConcurrencyTests.cs` → `ConcurrentMoves_NeverExceedWipLimit` (I14): dispara 10 movimentações ao mesmo tempo com limite 3 e confere **exatamente 3 aceitas (200) e 7 recusadas (409)**. Durante o desenvolvimento, sem o lock, de 9 a 10 entravam.
  - `tests/FlowBoard.IntegrationTests/Persistence/PersistenceTests.cs` → `ConcurrentUpdatesOfSameStory_SecondSaveThrowsConcurrencyException` (`xmin`).

---

## Parte 6 — Testes automatizados

| Item | Resposta |
|---|---|
| **Framework** | **xUnit v3**, o padrão da comunidade .NET, com integração nativa ao `dotnet test` e ao GitHub Actions (logger `GitHubActionsTestLogger`). |
| **Unitário** | testa uma regra isolada, sem banco nem HTTP. É rápido (75 testes em menos de 1 s). Pasta `tests/FlowBoard.UnitTests`. |
| **Integração** | sobe a API inteira em memória (`WebApplicationFactory`) com um **PostgreSQL real** e faz chamadas HTTP. Pasta `tests/FlowBoard.IntegrationTests`. |
| **Testcontainers** | biblioteca que cria um contêiner `postgres:17-alpine` só para os testes e o descarta no final. Arquivo: `tests/FlowBoard.IntegrationTests/Infrastructure/ApiFixture.cs`. |
| **Organização** | um arquivo de teste por regra (`tests/FlowBoard.UnitTests/Rules/WipPolicyTests.cs`...). Nomes no padrão `Metodo_Cenario_ResultadoEsperado`. Os IDs `// U04`, `// I05` ligam os testes ao planejamento. |
| **Cobertura** | percentual de linhas do código executadas pelos testes. O CI mede **só o namespace `Domain`**, onde estão as regras, e falha se ficar abaixo de **80%** (`/p:Threshold=80`). Hoje está em **83,08% das linhas** (93,75% dos desvios). |
| **Como interpretar** | 83% significa que quase todo o código de regra é exercitado. Não significa "83% sem bugs": a cobertura mostra o que foi executado, não se tudo foi verificado. |
| **Falha interrompe o pipeline** | `dotnet test` retorna erro → a etapa falha → o job `build-test` falha → o ruleset bloqueia o merge. As etapas seguintes são puladas. |

**Testes representativos para mostrar:**

| Teste | Arquivo | O que prova |
|---|---|---|
| `EnsureCanEnter_WhenColumnIsAtLimit_ThrowsWipLimitExceeded` | `tests/FlowBoard.UnitTests/Rules/WipPolicyTests.cs` | a borda do WIP (alvo da falha controlada) |
| `Order_TieBreaksByCostOfDelayThenCreatedAtThenId` | `tests/FlowBoard.UnitTests/Rules/WsjfCalculatorTests.cs` | desempate determinístico |
| `MoveToReady_WithoutDoR_Returns422WithMissingCriteria` | `tests/FlowBoard.IntegrationTests/Api/StoriesWorkflowTests.cs` | DoR via HTTP |
| `ConcurrentMoves_NeverExceedWipLimit` | `tests/FlowBoard.IntegrationTests/Concurrency/WipLimitConcurrencyTests.cs` | concorrência |
| `Requests_WhenDatabaseStopped_Return503DatabaseUnavailable` | `tests/FlowBoard.IntegrationTests/Api/HealthTests.cs` | banco parado → 503 (I15/I16) |

**Rodar localmente** (o PostgreSQL de teste sobe sozinho via Docker):

```bash
export PATH="$HOME/.dotnet:$PATH"
dotnet test tests/FlowBoard.UnitTests          # 75 testes
dotnet test tests/FlowBoard.IntegrationTests   # 32 testes
```

---

## Parte 7 — DevOps e DevSecOps

| Tecnologia | O que faz | Como explicar | Onde |
|---|---|---|---|
| **Git** | versionamento | "Guarda cada mudança com autor e mensagem; dá para voltar a qualquer ponto." | histórico de commits |
| **GitHub** | repositório e colaboração | "Centraliza código, PRs, pipelines, releases e imagens." | https://github.com/renzovaz/flowboard-api |
| **Pull Requests + ruleset** | revisão e porta de entrada | "Na main só entra código por PR, com 3 checks verdes e 1 aprovação de outra pessoa." | Settings → Rules → `main-protection` |
| **GitHub Actions** | automação | "Roda o pipeline sozinho em cada PR, push e tag." | `.github/workflows/` |
| **xUnit + Testcontainers** | testes | "Verificam as regras a cada mudança, com banco real." | `tests/` |
| **Docker** | contêineres | "Empacota a API com tudo o que ela precisa e roda igual em qualquer máquina." | `Dockerfile` |
| **Docker Compose** | orquestração local | "Sobe a API e o banco juntos, com configuração versionada." | `deploy/compose.yaml` |
| **PostgreSQL** | banco de dados | "Guarda os dados e reforça as regras com CHECKs." | serviço `db` |
| **GHCR** | registro de imagens | "Guarda cada versão da imagem, identificada por digest." | aba Packages |
| **Gitleaks** | segredos | "Procura senhas e tokens nos commits." | `.github/workflows/ci.yml`, job `secret-scan` |
| **Push Protection** | segredos | "O GitHub recusa o push de um segredo conhecido." | configuração do repositório |
| **NuGet Audit** | dependências | "Quebra o build se um pacote tiver vulnerabilidade conhecida." | `Directory.Build.props` |
| **Trivy** | imagem | "Escaneia a imagem e impede publicar com falha CRITICAL ou HIGH." | `.github/workflows/ci.yml` e `.github/workflows/release.yml` |
| **Dependabot** | atualizações | "Abre PRs de atualização sozinho, e eles passam pelo mesmo pipeline." | `.github/dependabot.yml` |
| **.NET Analyzers** | qualidade | "Avisos de código viram erro de compilação." | `Directory.Build.props` (`TreatWarningsAsErrors`) |

### O fluxo completo

```
Commit (branch) → Pull Request → CI (build, testes, segurança, imagem)
   → Merge (ruleset: 3 checks + 1 aprovação) → tag vX.Y.Z → Release (CI de novo, Trivy, GHCR, digest)
   → deploy.sh (pull pelo digest, backup) → Smoke Test → versão ativa
                                               └─ falhou → rollback automático
```

> "Cada etapa só acontece se a anterior der certo. O Git obriga o código a passar pelos testes, os testes são a regra que o pipeline aplica, o artefato só nasce de código aprovado, e o deploy usa exatamente esse artefato."

### Por que o deploy é por script, e não automático pelo Actions?

> "Não temos servidor na nuvem; o ambiente é a máquina local. Para o GitHub Actions implantar aqui, precisaríamos de um *self-hosted runner* no PC. Num repositório público, isso permitiria que código de um fork rodasse na nossa máquina. Então o pipeline faz a **entrega contínua**, deixando a imagem pronta e escaneada no GHCR, e a **implantação** é um comando que puxa essa imagem pelo digest." (ADR-024)

---

## Parte 8 — CI/CD

### CI — `.github/workflows/ci.yml`

**Quando roda:**

- em `pull_request` e `push` para a `main`;
- toda segunda-feira às 06:00 UTC (`schedule`), para pegar CVEs novas;
- manualmente (`workflow_dispatch`);
- quando o release o chama (`workflow_call`).

| Job | Etapas | Obrigatório no ruleset |
|---|---|---|
| `build-test` | Checkout → Setup .NET → Restore (`--locked-mode` + NuGet Audit) → guarda de migrations → `dotnet format` → Build (avisos = erro) → **testes unitários + gate de 80%** → **testes de integração** → relatório de cobertura → Publish → **upload do artefato** | ✅ |
| `secret-scan` | Checkout com histórico completo → **Gitleaks** | ✅ |
| `docker-build` | Build da imagem → **smoke test** (API + PostgreSQL) → **Trivy** (SARIF para a aba Security + gate CRITICAL/HIGH) | ✅ |

**O que faz o pipeline falhar:**

- teste quebrado ou cobertura abaixo de 80%;
- aviso de compilação;
- formatação fora do padrão;
- lock file desatualizado;
- dependência vulnerável;
- migration destrutiva;
- segredo detectado;
- imagem que não sobe;
- vulnerabilidade CRITICAL/HIGH com correção disponível.

**Proteção da main** (ruleset `main-protection`):

- PR obrigatório;
- os 3 jobs acima precisam passar;
- branch atualizada antes do merge;
- **1 aprovação** (desde 05/12/2026, ADR-028);
- sem force push e sem bypass.

### Release — `.github/workflows/release.yml` (disparado por tag `v*.*.*`)

```
guard → verify → image → github-release
```

| Job | O que faz |
|---|---|
| `guard` | valida o formato `vX.Y.Z` e confere se o commit da tag **pertence à main** |
| `verify` | reutiliza o `.github/workflows/ci.yml` inteiro no commit da tag |
| `image` | recusa republicar uma versão existente → build local → **Trivy antes do push** → publica no GHCR com **SBOM** e **provenance** → gera o `release-manifest.json` (versão ↔ commit ↔ digest) |
| `github-release` | cria o GitHub Release com as notas do `CHANGELOG.md` e o manifesto |

### Conceitos

| Conceito | Explicação |
|---|---|
| **SemVer** | `MAIOR.MENOR.CORREÇÃO`. Por exemplo, 1.0.0 → 1.1.0 adicionou uma funcionalidade (`/metrics`) sem quebrar nada. |
| **Digest SHA256** | "Impressão digital" da imagem, calculada a partir do conteúdo. Mudou um byte, mudou o digest. |
| **Por que o deploy usa o digest** | A tag (`1.1.0`, `latest`) é um apelido que pode apontar para outra imagem. O digest garante que roda **exatamente** a imagem que passou no pipeline. |
| **Rollback** | Implanta de novo o **digest anterior**, lido de `deploy/state/deployments.log`, sem recompilar nada. |

**Versões publicadas:**

| Versão | Commit | Digest | Release |
|---|---|---|---|
| 1.0.0 | `5f57a14` | `sha256:268a1cb2…1970c` | https://github.com/renzovaz/flowboard-api/releases/tag/v1.0.0 |
| 1.1.0 | `b10094e` | `sha256:7e27a1fe…12f17` | https://github.com/renzovaz/flowboard-api/releases/tag/v1.1.0 |

### Falha controlada (PR #29)

| Pergunta | Resposta |
|---|---|
| Qual erro foi introduzido? | Em `WipPolicy.EnsureCanEnter`, a comparação `currentCount >= limit.Value` virou `currentCount > limit.Value`. Com limite 3, a coluna passaria a aceitar a 4ª Story. |
| Qual teste detectou? | **U04** `EnsureCanEnter_WhenColumnIsAtLimit_ThrowsWipLimitExceeded` e **U05** `GetWipLimit_ReviewColumn_UsesReviewLimit`, com a mensagem `Assert.Throws() Failure: No exception was thrown`. |
| Como ficou vermelho? | A etapa de testes unitários mostrou `Failed: 2, Passed: 73`, e o job `build-test` falhou: [run 45669612342](https://github.com/renzovaz/flowboard-api/actions/runs/45669612342). |
| Como a correção foi validada? | Um commit restaurou o `>=`, e a nova execução passou nos 3 jobs: [run 45669995935](https://github.com/renzovaz/flowboard-api/actions/runs/45669995935). |
| Por que não entrou na main? | `build-test` é check obrigatório, então o merge ficou bloqueado enquanto vermelho. Depois de corrigido, o PR foi **fechado sem merge**, porque era só uma demonstração. A branch `demo/ci-failure-wip-boundary` ficou preservada. |

**Falha real, não planejada:** [run 45668328481](https://github.com/renzovaz/flowboard-api/actions/runs/45668328481). O smoke test da imagem falhou porque a API iniciava antes do banco. A correção foi feita no [PR #28](https://github.com/renzovaz/flowboard-api/pull/28): a API passou a aguardar o banco. Os detalhes estão em `docs/evidence/ci-failure.md`.

---

## Parte 9 — Docker, deploy e rollback

| Conceito | No projeto | Arquivo |
|---|---|---|
| **Dockerfile multi-stage** | O estágio `build` usa o SDK para compilar. O estágio `runtime` leva **só** o runtime ASP.NET e os binários, sem SDK nem código-fonte. As imagens base são fixadas por digest. | `Dockerfile` |
| **Usuário não-root** | `USER $APP_UID` (usuário `app`, UID 1654). Se a aplicação for comprometida, o invasor não tem privilégio de administrador no contêiner. | `Dockerfile` |
| **HEALTHCHECK** | A cada 30 s chama `/health/ready`. Depois de 3 falhas seguidas, o contêiner fica `unhealthy`. | `Dockerfile` |
| **Compose de desenvolvimento** | **compila** a imagem localmente | `compose.yaml` |
| **Compose de deploy** | **baixa** a imagem do GHCR pelo digest (`IMAGE_REF`) | `deploy/compose.yaml` |
| **Contêineres** | `api` e `db` | `deploy/compose.yaml` |
| **Volume** | `flowboard_pgdata`: os dados sobrevivem a deploys e rollbacks | `deploy/compose.yaml` |
| **Variáveis de ambiente** | `POSTGRES_PASSWORD` (obrigatória, `${VAR:?}`), `SWAGGER_ENABLED`, `API_PORT` e `IMAGE_REF` | `deploy/.env.example`, `deploy/state/image.env` |
| **Endurecimento** | `read_only: true`, `cap_drop: [ALL]`, `no-new-privileges`, porta só em `127.0.0.1` e banco sem porta exposta | `deploy/compose.yaml` |

### Deploy passo a passo — `scripts/deploy.sh <versão>`

1. Pré-validação: confere se `docker`, `curl`, `jq` e `flock` estão instalados, se o `deploy/.env` existe com `POSTGRES_PASSWORD` preenchida e se não há o marcador `deploy/state/DEGRADED`.
2. **Resolve o digest** no `release-manifest.json` do GitHub Release.
3. **Pull** da imagem **antes** de mexer no que está rodando.
4. **Backup obrigatório** do banco, em `deploy/backups/`.
5. Sobe a nova versão.
6. **Smoke test** com `scripts/smoke-test.sh`: `/health/ready` responde 200, e a versão e o digest em execução são os esperados.
7. Se passou, grava a versão ativa em `deploy/state/current` e no `deployments.log`. Se falhou, faz **rollback automático** para a versão anterior.

Códigos de saída do script:

| Código | Significado |
|---|---|
| 0 | sucesso |
| 1 | falhou e a versão anterior foi restaurada |
| 2 | falhou na primeira implantação |
| 3 | crítico: o rollback automático também falhou |
| 4 | abortado antes de alterar o ambiente |

```bash
./scripts/deploy.sh 1.1.0
curl -s localhost:8080/health | jq '{status, version}'      # esperado: Healthy, 1.1.0
curl -s -o /dev/null -w '%{http_code}\n' localhost:8080/metrics   # esperado: 200
```

### Rollback — `scripts/rollback.sh`

Lê no `deploy/state/deployments.log` a implantação anterior e chama o mesmo núcleo do deploy com aquele **digest**. Também faz backup e smoke test. O banco **não** é revertido (ADR-008).

```bash
./scripts/rollback.sh
curl -s localhost:8080/health | jq '{status, version}'      # esperado: 1.0.0
curl -s -o /dev/null -w '%{http_code}\n' localhost:8080/metrics   # esperado: 404
cat deploy/state/deployments.log
```

Execuções reais documentadas em `docs/evidence/deploy-rollback.md`: implantação inicial, atualização, rollback e **rollback automático** com artefato errado (saída 1).

---

## Parte 10 — Observabilidade e segurança

| Recurso | O que é | Onde | Como mostrar |
|---|---|---|---|
| **Logs estruturados** | cada linha de log é um JSON com data em UTC, nível, mensagem e escopo | `src/FlowBoard.Api/Infrastructure/Observability/LoggingSetup.cs` (`AddJsonConsole`) | `compose logs api --no-log-prefix \| tail` |
| **Eventos de log** | IDs fixos: 1001 `StoryMoved`, 1002 `WipLimitRejected`, 1003 `CapacityExceeded`, 2001 `DatabaseUnavailable`, 2004 `WaitingForDatabase`, 3001 Swagger em produção | `src/FlowBoard.Api/Services/StoryService.cs`, `src/FlowBoard.Api/Infrastructure/ErrorHandling/GlobalExceptionHandler.cs`, `src/FlowBoard.Api/Infrastructure/Database/DatabaseSetup.cs`, `src/FlowBoard.Api/Infrastructure/ServiceRegistration.cs` | `docs/observability.md` |
| **TraceId** | identificador único de cada requisição; aparece na resposta de erro e no log | `src/FlowBoard.Api/Infrastructure/ErrorHandling/ProblemDetailsSetup.cs` | comparar o `traceId` da resposta com o do log |
| **Problem Details** | formato padrão de erro (RFC 9457): `type`, `title`, `status`, `detail`, mais `errorCode` e `traceId` | `src/FlowBoard.Api/Infrastructure/ErrorHandling/GlobalExceptionHandler.cs` | qualquer erro 4xx/5xx |
| `/health/live` | o processo está vivo? (não testa o banco) | `src/FlowBoard.Api/Infrastructure/HealthChecks/HealthCheckEndpoints.cs` | `curl localhost:8080/health/live` |
| `/health/ready` | está pronto para atender? (testa o PostgreSQL) | idem; usado pelo `HEALTHCHECK` e pelo smoke test | dá 503 com o banco parado |
| `/health` | relatório completo, com a **versão** | idem (`WriteReportAsync`) | `curl localhost:8080/health \| jq` |
| `/metrics` | métricas no formato Prometheus: HTTP e de fluxo (`flowboard_wip_current`, `flowboard_story_moves_total`, `flowboard_wip_rejections_total`, `flowboard_story_cycle_time_seconds`...) | `src/FlowBoard.Api/Infrastructure/Observability/FlowMetrics.cs` | **só na 1.1.0**; na 1.0.0 dá 404 |
| **Prometheus / Grafana** | **não implementados**: eram opcionais. O `/metrics` está pronto para um Prometheus coletar. | — | — |

### Demonstrar uma falha do PostgreSQL

```bash
compose() { docker compose -f deploy/compose.yaml --env-file deploy/.env --env-file deploy/state/image.env "$@"; }
compose stop db
curl -s localhost:8080/api/teams | jq                         # 503 DATABASE_UNAVAILABLE + traceId
curl -s -o /dev/null -w '%{http_code}\n' localhost:8080/health/ready   # 503
compose logs api --no-log-prefix | grep DatabaseUnavailable | tail -1     # mesmo traceId
compose start db                                                   # a API se recupera sozinha
```

O contêiner só aparece como `unhealthy` no `compose ps` depois de 3 checagens com falha, o que pode levar até cerca de 1,5 minuto.

### Segurança: resumo para falar

> "Nenhum segredo fica no repositório. O `.env` está no `.gitignore`, o exemplo tem a senha vazia e o Compose não sobe sem senha. O GitHub bloqueia o push de segredos (Push Protection) e o Gitleaks verifica os commits. O NuGet Audit verifica as dependências e o Trivy, a imagem. O contêiner roda sem root e com sistema de arquivos somente leitura. O pipeline usa o token temporário do GitHub com permissão mínima por job, e as actions são fixadas por SHA. Os erros nunca mostram stack trace."

---

## Parte 11 — Roteiro de fala

> **Antes da aula:**
>
> - Confirmar `curl -s localhost:8080/health` → `1.0.0`.
> - **Não** rodar o `scripts/seed-demo.sh`: os dados já existem.
> - Se ensaiaram e alteraram os dados, voltar ao estado inicial com:
>   `compose() { docker compose -f deploy/compose.yaml --env-file deploy/.env --env-file deploy/state/image.env "$@"; }; compose down -v; compose up -d --wait; ./scripts/seed-demo.sh`
>   **Atenção: isso apaga os dados de demonstração.**
> - Abrir no navegador: Actions, PR #29, PR #35, Release v1.1.0, GHCR e `/swagger`.

### 1. Abertura e problema — 1 min

- **O que falar:** a fala de abertura da [Parte 1](#parte-1--como-apresentar-o-flowboard).
- **O que abrir:** `README.md` no GitHub, seções "A aplicação" e "Tecnologias".
- **O que demonstrar:** a tabela das regras R1–R8.
- **O que preciso entender:** o foco é o processo DevOps; a aplicação é o "objeto" do pipeline.

### 2. Aplicação no ar — 1 min

- **O que falar:** "A aplicação roda a partir da imagem que o pipeline publicou: um contêiner da API e um do PostgreSQL."
- **O que abrir:** terminal na pasta do projeto.
- **O que demonstrar:** `compose ps` (os dois `healthy`) e `curl -s localhost:8080/health | jq` (versão `1.0.0`).
- **O que preciso entender:** o health check testa o banco, e a versão vem gravada no binário pelo pipeline.

### 3. Arquitetura — 1 min

- **O que falar:** "É um monólito em camadas. O Controller recebe o HTTP, o Service orquestra, as regras ficam no Domain sem acesso ao banco e o DbContext fala com o PostgreSQL."
- **O que abrir:**
  - `src/FlowBoard.Api/Controllers/StoriesController.cs` → `ChangeStatus`;
  - `src/FlowBoard.Api/Services/StoryService.cs` → `ChangeStatusAsync`.
- **O que demonstrar:** o Controller com uma linha só, e o Service com transação, lock e chamada à regra.
- **O que preciso entender:** a [Parte 2](#parte-2--arquitetura-e-organização-do-código).

### 4. Swagger e regras — 3 min

- **O que falar:** uma frase por regra, da [Parte 3](#parte-3--as-oito-regras-de-negócio).
- **O que abrir:** `http://localhost:8080/swagger` e o terminal.
- **O que demonstrar**, em ordem:
  1. `POST /api/teams` com um nome novo → 201;
  2. `GET /api/program-increments/1/features` → Login social 7,67;
  3. mover a Story 6 para InProgress → 3/3;
  4. mover a Story 7 → **409 `WIP_LIMIT_EXCEEDED`**;
  5. Story 10 → Ready → **422 `missingCriteria`**;
  6. criar uma Story de 8 pontos na Alpha, iteração 1 → **409 `CAPACITY_EXCEEDED` (21/20)**.
- **O que preciso entender:** a diferença entre 409 e 422, e o lock do WIP.

### 5. Testes — 1 min

- **O que falar:** "São 75 testes unitários e 32 de integração com PostgreSQL real. O pipeline exige 80% de cobertura nas regras, e hoje estamos em 83%."
- **O que abrir:**
  - `tests/FlowBoard.UnitTests/Rules/WipPolicyTests.cs`;
  - `tests/FlowBoard.IntegrationTests/Concurrency/WipLimitConcurrencyTests.cs`.
- **O que demonstrar:** o teste U04 e o I14, mostrando o código.
- **O que preciso entender:** unitário × integração, e o Testcontainers.

### 6. Git e colaboração — 1 min

- **O que falar:** "Usamos GitHub Flow: branch, PR, os três checks obrigatórios e, desde 5 de dezembro, uma aprovação de outra pessoa. O desenvolvimento foi individual até essa data, quando entraram o Eric e o Kaio."
- **O que abrir:** Pull requests → Closed e o PR #35, com a aprovação do `kelvinrsss`.
- **O que demonstrar:** os checks do PR e a revisão.
- **O que preciso entender:** ruleset, Conventional Commits e merge commit.

### 7. Pipeline verde — 1 min

- **O que falar:** "O CI roda sozinho em cada PR e push, em três jobs."
- **O que abrir:** Actions → CI → a execução mais recente da `main`.
- **O que demonstrar:** os 3 jobs, as etapas do `build-test`, o resumo de cobertura e os Artifacts.
- **O que preciso entender:** a [Parte 8](#parte-8--cicd).

### 8. Falha controlada — 1,5 min

- **O que falar:** a tabela "Falha controlada" da [Parte 8](#parte-8--cicd).
- **O que abrir:** PR #29 → Files changed, depois as runs 45669612342 (vermelha) e 45669995935 (verde).
- **O que demonstrar:** `Failed: 2, Passed: 73`, a mensagem do U04 e o merge bloqueado e fechado.
- **O que preciso entender:** o check obrigatório e por que o código nunca chegou à `main`.

### 9. Artefato — 1 min

- **O que falar:** "Uma tag gera a imagem, que é escaneada antes de publicar e fica no GHCR com digest, SBOM e provenance."
- **O que abrir:** Release v1.1.0 e o pacote no GHCR.
- **O que demonstrar:** a tabela versão ↔ commit ↔ digest e o `release-manifest.json`.
- **O que preciso entender:** tag × digest, e SemVer.

### 10. Deploy — 1 min

- **O que falar:** os passos do deploy, da [Parte 9](#parte-9--docker-deploy-e-rollback).
- **O que abrir:** terminal.
- **O que demonstrar:** `./scripts/deploy.sh 1.1.0` → backup → smoke test → SUCESSO. Depois, `/metrics` dá 200 e o quadro está igual.
- **O que preciso entender:** CD por *pull* e smoke test.

### 11. Rollback — 1 min

- **O que falar:** "Volta para o mesmo digest da 1.0.0, sem recompilar, e o banco fica intacto."
- **O que abrir:** terminal.
- **O que demonstrar:** `./scripts/rollback.sh` → `/metrics` dá 404 → `cat deploy/state/deployments.log`.
- **O que preciso entender:** migrations aditivas (ADR-008).

### 12. Falha em produção e segurança — 1,5 min

- **O que falar:** "Para detectar uma falha depois do deploy, desligo o banco." Depois, o resumo de segurança da [Parte 10](#parte-10--observabilidade-e-segurança).
- **O que abrir:** terminal e o `README.md`, seção "Segurança (DevSecOps)".
- **O que demonstrar:** o bloco "Demonstrar uma falha do PostgreSQL".
- **O que preciso entender:** health checks, Problem Details e traceId.

### 13. Fechamento — 30 s

- **O que falar:** "Um commit vira PR; o CI testa e escaneia; o ruleset só deixa entrar código aprovado; a tag gera uma imagem rastreável pelo digest; o deploy usa exatamente essa imagem, com smoke test e rollback em um comando; e health checks e logs mostram quando algo dá errado."

**Tempo total: cerca de 15 minutos.**

---

## Parte 12 — Perguntas que o professor pode fazer

### Arquitetura e C#

| Pergunta | Resposta |
|---|---|
| Por que monólito e não microsserviços? | "O domínio é pequeno e coeso: 4 entidades que dependem umas das outras na mesma transação, como WIP e capacidade. Microsserviços trariam rede, consistência distribuída e vários deploys sem nenhum ganho aqui. As camadas por pasta mantêm a organização (ADR-025)." |
| Por que não usar Repository Pattern? | "O `DbContext` do EF Core já faz o papel de repositório e de unidade de trabalho. Um repositório por cima seria só uma camada repetida. As regras ficam testáveis porque são classes puras no `src/FlowBoard.Api/Domain/Rules`, sem banco." |
| O que é injeção de dependência? | "O ASP.NET cria os objetos e entrega pelo construtor. O `StoryService` recebe o `FlowBoardDbContext` pronto. Os Services são registrados em `ServiceRegistration.AddFlowBoard`." |
| O que é `async`/`await`? | "Enquanto espera o banco, a thread fica livre para atender outras requisições." |
| Por que as propriedades das entidades têm `private set`? | "Para que só os métodos da entidade, como `MoveTo`, possam mudar o estado, sempre passando pelas regras." |

### API e banco

| Pergunta | Resposta |
|---|---|
| Por que 409 e não 400 no WIP? | "O pedido está bem formado; ele conflita com o estado atual. O 400 é para JSON inválido, e o 422 para dados que violam uma regra." |
| Por que não existe DELETE? | "Decisão de escopo: o histórico do trabalho não é apagado. As FKs também usam `Restrict`." |
| Como funciona a concorrência no WIP? | "A requisição abre uma transação e trava a linha da equipe com `FOR UPDATE`. Requisições simultâneas da mesma equipe esperam numa fila, e cada uma conta o WIP já atualizado. O teste I14 dispara 10 ao mesmo tempo e só 3 entram." |
| E o `xmin`? | "É a concorrência otimista para edições da mesma Story. Se duas pessoas editarem ao mesmo tempo, a segunda recebe 409 `CONCURRENCY_CONFLICT` em vez de sobrescrever." |
| E se uma migration falhar? | "A migration roda numa transação ao iniciar. Se for indisponibilidade do banco, a API tenta 20 vezes, a cada 3 s. Se for outro erro, a API não sobe, o smoke test do `scripts/deploy.sh` falha e o script volta automaticamente para a versão anterior. O script também faz backup antes, para recuperar o banco se precisar. Para evitar o problema, o CI bloqueia migrations destrutivas." |
| Como o projeto trata a indisponibilidade do banco? | "Responde 503 `DATABASE_UNAVAILABLE` com `Retry-After`, registra o log 2001 com o traceId e marca `/health/ready` como 503, o que deixa o contêiner `unhealthy`. Quando o banco volta, a API se recupera sozinha." |

### Kanban, SAFe e testes

| Pergunta | Resposta |
|---|---|
| O que é WIP e por que limitar? | "É o trabalho em andamento. Limitar força terminar antes de começar algo novo, o que reduz o tempo de entrega." |
| O que é a iteração IP? | "É a última iteração do PI no SAFe, reservada para inovação e planejamento. A API não deixa planejar Stories nela." |
| Por que o WSJF usa Fibonacci? | "É a escala relativa do SAFe: os valores são comparações, não medidas exatas, e os saltos crescem com a incerteza." |
| Qual a diferença entre teste unitário e de integração? | "O unitário testa uma regra isolada em milissegundos. O de integração sobe a API com um PostgreSQL real e testa via HTTP, incluindo SQL, transações e o lock." |
| 83% de cobertura significa o quê? | "Que 83% das linhas do Domain são executadas pelos testes. É uma métrica de alcance, não de garantia. Por isso também testamos as bordas, como o U04." |

### Git, CI/CD e Docker

| Pergunta | Resposta |
|---|---|
| Qual a diferença entre CI, Continuous Delivery e Continuous Deployment? | "**CI:** cada mudança é compilada e testada automaticamente. **Continuous Delivery:** toda versão aprovada fica pronta para produção, mas a implantação é uma decisão humana. **Continuous Deployment:** a implantação também é automática. Fazemos CI e Continuous **Delivery**." |
| Como provar que a versão implantada é a que passou no pipeline? | "O release registra versão ↔ commit ↔ digest no `release-manifest.json`. O `scripts/deploy.sh` resolve o digest por esse manifesto, baixa a imagem por ele, e o `scripts/smoke-test.sh` confere que o contêiner roda aquele digest e responde aquela versão no `/health`." |
| Por que GitHub Flow e não GitFlow? | "Com entregas pequenas e frequentes, uma `main` sempre implantável e branches curtas basta. O GitFlow tem `develop` e `release`, uma complexidade que não precisamos." |
| Por que multi-stage? | "A imagem final não tem SDK nem código-fonte: é menor e tem menos superfície de ataque." |
| Por que não-root? | "Se alguém explorar a aplicação, não ganha privilégios de administrador no contêiner." |

### DevSecOps

| Pergunta | Resposta |
|---|---|
| Qual a diferença entre Push Protection e Gitleaks? | "O Push Protection **impede** o push de segredos conhecidos. O Gitleaks **detecta** no CI o que passou, inclusive no histórico." |
| Onde ficam as credenciais do pipeline? | "O pipeline não usa token pessoal: só o `GITHUB_TOKEN`, temporário, com permissões mínimas declaradas por job. Por exemplo, `packages: write` só no job que publica." |
| E se o Trivy achar uma vulnerabilidade? | "Se for CRITICAL ou HIGH com correção disponível, o job falha. No release, a imagem nem é publicada, porque o scan roda antes do push." |
| Por que as actions são fixadas por SHA? | "Uma tag como `v4` pode ser movida para um código malicioso. O SHA é imutável. O Dependabot atualiza as actions por PR." |

### Limitações e melhorias (responder com honestidade)

| Limitação real | Melhoria possível |
|---|---|
| Não há **autenticação nem autorização**: qualquer cliente com acesso à porta usa a API (a porta só escuta em `127.0.0.1`). | JWT ou OAuth, com papéis. |
| O deploy é **local** e manual por script; não há ambiente em nuvem nem homologação. | Ambiente de staging e deploy por GitHub Environments com aprovação. |
| **Prometheus e Grafana não estão implementados**; só o `/metrics` (1.1.0). | Subir Prometheus e Grafana no Compose, com alertas. |
| Uma **única instância** da API; o lock funciona porque está no banco, mas não há balanceamento. | Múltiplas réplicas atrás de um proxy (o lock no banco já suporta). |
| O rollback **não reverte o banco** (por desenho: migrations aditivas). | Restauração a partir do backup do `scripts/deploy.sh`, se necessário. |
| A **colaboração** no GitHub é pequena: o desenvolvimento foi individual até 05/12/2026, e os demais integrantes entraram depois. | Mais PRs e revisões cruzadas. |
| Há **PRs do Dependabot abertos** aguardando revisão (a regra de 1 aprovação vale para eles também). | Revisar e mesclar as atualizações. |
| Sem frontend, sem DELETE e sem edição de PI. | Fora do escopo do trabalho. |
| O desenvolvimento teve apoio de IA. | Declarado em `docs/AI-ASSISTANCE.md`. |
