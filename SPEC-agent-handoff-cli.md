# Spec: `agent-handoff-cli`

**Status:** aprovado

## Rastreabilidade

- Intenção: [`docs/intent/terminal-onboarding.md`](docs/intent/terminal-onboarding.md)
- Mapa: [`CAPABILITY-MAP.md`](CAPABILITY-MAP.md)
- Module id: `agent-handoff-cli`

## Suposições confirmadas

1. A primeira plataforma é Ubuntu/Linux com Zsh e Git.
2. Python 3.12 é o baseline inicial.
3. Comandos, campos persistidos e códigos de erro são escritos em inglês; conteúdo do usuário aceita UTF-8.
4. Exatamente um roadmap existe por repositório na primeira versão.
5. `human:`, `agent:` e `script:` são convenções recomendadas para atores, sem restringir futuras integrações. Um ator válido possui de 1 a 128 caracteres após trim e não contém caracteres de controle.
6. Versões exatas das dependências serão verificadas em fontes oficiais e fixadas no `uv.lock` antes da implementação.
7. Arquivamento, reabertura de trabalho concluído e merge semântico ficam fora da primeira versão.

## Objetivo

Construir `no-mickey-handoff`, um CLI Python local e versionável para preservar o estado de uma implementação entre humanos, agentes e scripts.

O produto organiza:

```text
roadmap → fases → tarefas
```

E mantém três representações complementares:

- `roadmap.yaml`: plano e estado atual;
- `events.jsonl`: trace auditável das alterações;
- `snapshots/*.md`: checkpoints imutáveis de contexto.

### Usuários

- engenheiro trabalhando pelo terminal;
- agentes executando tarefas;
- scripts consultando ou atualizando o roadmap.

### Resultado esperado

Um novo participante deve conseguir responder:

- qual é o objetivo do projeto?
- em qual fase estamos?
- o que foi concluído?
- o que está em andamento?
- quais bloqueios estão abertos?
- quais são os próximos passos?
- quem alterou cada estado?
- a qual branch e commit o contexto pertence?

## Escopo funcional

### Roadmap

- exatamente um por repositório;
- título e objetivo obrigatórios;
- contém fases ordenadas;
- não pode ser apagado pelo CLI;
- arquivamento fica fora da primeira versão.

### Fases

- título obrigatório;
- descrição opcional;
- posição explícita;
- bloqueio opcional;
- estado calculado pelas tarefas;
- cancelamento preserva histórico e exige justificativa.

Estados expostos:

```text
planned | active | blocked | completed | cancelled
```

`planned`, `active` e `completed` são calculados pelas tarefas. Um bloqueio aberto ou um cancelamento explícito da fase prevalece sobre o estado calculado.

### Tarefas

Campos:

- ID imutável;
- título obrigatório;
- objetivo opcional;
- critérios de aceitação opcionais;
- comandos de verificação opcionais;
- escopo de arquivos opcional;
- posição na fase;
- estado;
- resumo de conclusão opcional;
- bloqueio aberto, quando aplicável;
- datas e atores das transições.

Estados:

```text
pending
in-progress
blocked
done
cancelled
```

Transições permitidas:

```text
pending ───────→ in-progress ───────→ done
   │                  │
   ├──→ blocked ←─────┤
   │                  │
   └──────────────→ cancelled
```

- `blocked` exige motivo;
- `unblock` retorna ao estado anterior;
- `cancelled` exige motivo;
- `done` e `cancelled` são terminais na primeira versão;
- não existe exclusão permanente.

### Ator

Comandos mutáveis exigem ator:

```bash
nm-handoff --actor agent:pi task start tsk_b72e
HANDOFF_ACTOR=agent:pi nm-handoff task start tsk_b72e
```

Precedência:

1. `--actor`;
2. `HANDOFF_ACTOR`;
3. falhar sem alterar arquivos.

Comandos somente de leitura não exigem ator.

## Persistência

```text
.handoff/
├── roadmap.yaml
├── events.jsonl
└── snapshots/
    └── <snapshot-id>.md
```

### `roadmap.yaml`

- fonte de verdade do estado atual;
- UTF-8;
- schema versionado;
- validado por Pydantic;
- carregado com parser YAML seguro;
- ordem de fases e tarefas determinística.

### `events.jsonl`

Cada linha representa um evento imutável:

```json
{
  "schema_version": 1,
  "event_id": "evt_c83f10...",
  "revision": 12,
  "occurred_at": "2026-08-18T15:20:00Z",
  "actor": "agent:pi",
  "type": "task.blocked",
  "entity": {
    "type": "task",
    "id": "tsk_b72e19..."
  },
  "change": {
    "from": "in-progress",
    "to": "blocked",
    "reason": "Schema pendente"
  },
  "git": {
    "branch": "feature/schema",
    "head_commit": "a1b2c3d",
    "working_tree_dirty": true
  },
  "resulting_state_sha256": "..."
}
```

O digest permite detectar alterações diretas em `roadmap.yaml` sem evento correspondente.

### Snapshots

- criados explicitamente;
- nunca sobrescritos pelo CLI;
- usam Markdown com frontmatter;
- apontam para snapshot anterior, último evento, revisão, branch e commit;
- registram estado atual, concluído recentemente, bloqueios e próximos passos;
- sua criação adiciona `snapshot.created` ao JSONL.

### IDs

UUIDs locais com prefixos tipados:

```text
rdm_...  roadmap
phs_...  phase
tsk_...  task
evt_...  event
snp_...  snapshot
```

Comandos aceitam prefixos não ambíguos.

### Consistência e interrupções

- toda entrada é validada antes da primeira escrita;
- antes de qualquer mutação, revisão e digest atuais devem corresponder ao último evento; divergência falha com exit code `6`;
- erros de uso ou domínio não alteram arquivos;
- estado atual é substituído atomicamente;
- interrupções entre estado e evento nunca podem passar silenciosamente;
- a próxima operação deve recuperar a transação ou bloquear e orientar `nm-handoff check`;
- um lock local impede duas mutações simultâneas na mesma worktree;
- o limite de escritor único entre branches será documentado.

## Interface pública

### Identidade

- pacote: `no-mickey-handoff`;
- comando: `nm-handoff`;
- módulo Python: `no_mickey_handoff`.

### Opções globais

```bash
nm-handoff [--repo PATH] [--actor ACTOR] [--format text|json] <command>
```

- `--repo`: repositório-alvo; por padrão, descoberto a partir do diretório atual;
- `--actor`: substitui `HANDOFF_ACTOR`;
- `--format`: `text` por padrão.

Os exemplos mutáveis abaixo pressupõem `HANDOFF_ACTOR=human:joser` na sessão; alternativamente, aceitam `--actor`.

### Inicialização e visão geral

```bash
nm-handoff init --title "Onboarding" --objective "..."
nm-handoff status
nm-handoff roadmap show
nm-handoff roadmap edit
nm-handoff check
```

### Fases

```bash
nm-handoff phase add "Persistência"
nm-handoff phase list
nm-handoff phase show phs_a91d
nm-handoff phase edit phs_a91d
nm-handoff phase move phs_a91d --before phs_b28f
nm-handoff phase block phs_a91d --reason "Decisão pendente"
nm-handoff phase unblock phs_a91d
nm-handoff phase cancel phs_a91d --reason "Escopo removido" --yes
```

Cancelar uma fase com tarefas abertas exige confirmação explícita e registra o cancelamento de cada tarefa afetada. Em um terminal interativo, a confirmação pode ser solicitada quando `--yes` estiver ausente; sem TTY, a ausência de `--yes` falha sem alterar arquivos.

### Tarefas

```bash
nm-handoff task add \
  --phase phs_a91d \
  --title "Implementar parser" \
  --objective "Disponibilizar comandos iniciais" \
  --acceptance "init cria os arquivos esperados" \
  --verification "uv run pytest tests/test_init.py" \
  --scope "src/no_mickey_handoff/cli.py"

nm-handoff task list
nm-handoff task show tsk_b72e
nm-handoff task edit tsk_b72e
nm-handoff task move tsk_b72e --before tsk_c83f
nm-handoff task start tsk_b72e
nm-handoff task block tsk_b72e --reason "Schema pendente"
nm-handoff task unblock tsk_b72e
nm-handoff task done tsk_b72e --summary "Parser e testes concluídos"
nm-handoff task cancel tsk_b72e --reason "Substituída por outra abordagem"
```

`--acceptance`, `--verification` e `--scope` podem ser repetidos. Os comandos de verificação são armazenados como contrato, mas nunca executados automaticamente na primeira versão.

### Histórico

```bash
nm-handoff history
nm-handoff history --entity tsk_b72e
nm-handoff history --actor agent:pi
nm-handoff history --since 2026-08-18T12:00:00Z
```

### Snapshots

```bash
nm-handoff snapshot create --summary "Parser concluído"
nm-handoff snapshot list
nm-handoff snapshot show snp_d94a
```

Criar snapshot também adiciona um evento `snapshot.created`.

### Saída estruturada

Sucesso:

```json
{
  "data": {},
  "meta": {
    "schema_version": 1
  }
}
```

Erro:

```json
{
  "error": {
    "code": "INVALID_TRANSITION",
    "message": "Task cannot transition from done to in-progress",
    "details": {
      "task_id": "tsk_b72e..."
    }
  }
}
```

Política:

- dados: `stdout`;
- diagnósticos: `stderr`;
- texto para humanos por padrão;
- JSON determinístico para agentes e scripts;
- listas possuem ordem estável;
- histórico aceita filtros e limite;
- mensagens de texto não são contrato de automação;
- campos JSON e códigos de erro são contrato público.

### Exit codes

| Código | Significado |
|---:|---|
| `0` | sucesso |
| `2` | uso ou argumentos inválidos |
| `3` | repositório inválido ou não inicializado |
| `4` | entidade não encontrada |
| `5` | conflito ou transição inválida |
| `6` | inconsistência persistida |
| `7` | ator ausente ou inválido |
| `1` | falha interna não classificada |

## Edição do plano

```bash
nm-handoff roadmap edit
nm-handoff phase edit phs_a91d
nm-handoff task edit tsk_b72e
```

Fluxo:

1. resolver e validar o ator;
2. criar arquivo temporário;
3. abrir `$EDITOR` sem interpolação por shell;
4. carregar e validar o conteúdo;
5. calcular diferenças semânticas;
6. persistir alteração;
7. registrar evento com resumo das mudanças.

Edições diretas em `roadmap.yaml` não são suportadas. `nm-handoff check` compara o digest atual com o último evento e reporta divergências.

## Tech stack

| Responsabilidade | Escolha |
|---|---|
| runtime | Python 3.12 |
| dependências e build | uv |
| CLI | Typer |
| modelos e validação | Pydantic 2 |
| YAML | PyYAML com carregamento seguro |
| JSONL e UUID | biblioteca padrão |
| testes | pytest + pytest-cov |
| lint e formatação | Ruff |
| tipos | basedpyright |
| automação do repositório | just |
| persistência | arquivos versionados; sem banco |

Versões exatas serão fixadas no lockfile. Mudanças de major version exigem revisão do contrato.

## Comandos de desenvolvimento

Executados a partir da raiz:

```bash
just setup
just test
just lint
just format-check
just typecheck
just build
just check
```

Equivalentes no pacote:

```bash
cd packages/no-mickey-handoff && uv sync --locked
cd packages/no-mickey-handoff && uv run pytest --cov=no_mickey_handoff --cov-branch
cd packages/no-mickey-handoff && uv run ruff check .
cd packages/no-mickey-handoff && uv run ruff format --check .
cd packages/no-mickey-handoff && uv run basedpyright
cd packages/no-mickey-handoff && uv build
cd packages/no-mickey-handoff && uv run nm-handoff --help
```

`just check` executará lint, format check, typecheck e testes.

## Estrutura do projeto

```text
CAPABILITY-MAP.md
SPEC-agent-handoff-cli.md
justfile

packages/
└── no-mickey-handoff/
    ├── pyproject.toml
    ├── uv.lock
    ├── README.md
    ├── src/
    │   └── no_mickey_handoff/
    │       ├── __init__.py
    │       ├── cli.py
    │       ├── models.py
    │       ├── services.py
    │       ├── repository.py
    │       ├── events.py
    │       ├── snapshots.py
    │       ├── git_context.py
    │       ├── rendering.py
    │       └── errors.py
    └── tests/
        ├── unit/
        ├── integration/
        ├── contract/
        └── fixtures/
```

Responsabilidades:

- `cli.py`: interface Typer e validação da borda;
- `models.py`: schemas persistidos e tipos;
- `services.py`: transições e regras de domínio;
- `repository.py`: leitura, escrita, lock e consistência;
- `events.py`: eventos e digest;
- `snapshots.py`: checkpoints Markdown;
- `git_context.py`: consultas somente leitura ao Git;
- `rendering.py`: saída humana e JSON;
- `errors.py`: erros e exit codes.

Novos módulos só serão criados quando essas responsabilidades realmente divergirem durante a implementação.

## Estilo de código

```python
from enum import StrEnum

from pydantic import BaseModel, Field


class TaskStatus(StrEnum):
    PENDING = "pending"
    IN_PROGRESS = "in-progress"
    BLOCKED = "blocked"
    DONE = "done"
    CANCELLED = "cancelled"


class Task(BaseModel):
    id: str
    title: str = Field(min_length=1, max_length=200)
    status: TaskStatus = TaskStatus.PENDING
    acceptance_criteria: list[str] = Field(default_factory=list)
    verification: list[str] = Field(default_factory=list)
```

Convenções:

- tipos explícitos em interfaces públicas;
- funções pequenas orientadas a uma regra;
- lógica de domínio independente do Typer;
- modelos de entrada separados dos modelos persistidos;
- timestamps UTC em ISO 8601;
- nenhuma captura genérica de exceções sem conversão para erro conhecido;
- comentários explicam decisões, não linhas evidentes.

## Estratégia de testes

### Unitários

- matriz completa de transições;
- cálculo de estado das fases;
- bloqueio, desbloqueio e cancelamento;
- resolução de prefixos;
- validação de atores;
- geração de eventos;
- digest determinístico.

### Integração

- leitura e escrita de YAML;
- append e validação de JSONL;
- snapshots;
- locks e interrupções simuladas;
- edição por `$EDITOR`;
- contexto de repositórios Git temporários.

### Contrato CLI

- exit codes;
- separação entre `stdout` e `stderr`;
- schemas JSON;
- ordenação estável;
- mensagens e códigos de erro;
- nenhum efeito após entrada inválida.

### Segurança e abuso

- YAML malformado ou perigoso;
- IDs e caminhos com tentativa de traversal;
- `.handoff` apontando para fora do repositório;
- arquivos acima dos limites aceitos;
- conteúdo com metacaracteres de shell;
- comandos de verificação nunca executados;
- snapshots existentes nunca sobrescritos.

Limites iniciais, medidos após decodificação UTF-8:

| Entrada | Limite |
|---|---:|
| ator | 128 caracteres |
| título | 200 caracteres |
| objetivo, descrição, motivo ou resumo | 4.000 caracteres por campo |
| critério de aceitação, comando de verificação ou item de escopo | 1.000 caracteres por item |
| itens em cada lista contratual | 100 |
| `roadmap.yaml` | 5 MiB |
| linha individual de `events.jsonl` | 1 MiB |
| snapshot individual | 5 MiB |

`events.jsonl` pode crescer sem limite total predeterminado, mas deve ser processado como stream; comandos de consulta aplicam limite de resultados sem carregar todo o histórico em memória.

### Cobertura

- mínimo de 90% de branches em domínio e persistência;
- 100% das transições permitidas e proibidas;
- pelo menos um teste end-to-end para o fluxo completo até snapshot.

## Threat model resumido

### Fronteiras não confiáveis

- argumentos e variáveis de ambiente;
- arquivos YAML/JSONL existentes;
- conteúdo produzido por humanos ou agentes;
- `$EDITOR`;
- saída do Git;
- caminhos e symlinks dentro do repositório.

### Ativos

- integridade do roadmap;
- auditabilidade dos eventos;
- imutabilidade dos snapshots;
- arquivos do repositório fora de `.handoff/`.

### Controles

- validação Pydantic nas bordas;
- YAML seguro;
- limites de tamanho;
- caminhos normalizados;
- nenhum `shell=True`;
- comandos Git com argumentos fixos;
- nenhuma execução automática de `verification`;
- nenhuma escrita fora de `.handoff/`;
- falha fechada diante de estado inconsistente.

## Boundaries

### Sempre fazer

- validar entrada e estado antes de escrever;
- exigir ator em mutações;
- registrar um evento por mudança;
- manter saída JSON compatível;
- preservar entidades canceladas;
- executar `just check` antes de commits;
- documentar alterações de schema.

### Perguntar antes

- adicionar dependências;
- mudar schema persistido;
- adicionar ou remover comandos e flags públicos;
- alterar exit codes ou JSON;
- executar conteúdo vindo de `verification`;
- introduzir migração automática;
- flexibilizar escritor único.

### Nunca fazer

- apagar eventos ou snapshots pelo fluxo normal;
- executar strings armazenadas como shell;
- aceitar YAML inseguro;
- escrever fora de `.handoff/`;
- esconder inconsistências;
- sobrescrever snapshot existente;
- registrar secrets deliberadamente;
- alterar arquivos após falha de validação;
- implementar merge “melhor esforço” que possa perder contexto.

## Critérios de aceitação

1. `nm-handoff init` cria uma estrutura válida em um repositório Git.
2. Uma tarefa contratual pode ser criada, iniciada, bloqueada, desbloqueada, concluída ou cancelada.
3. Transições inválidas falham sem alterar arquivos.
4. Toda mutação exige ator e produz exatamente um evento auditável por mudança de domínio.
5. Alteração direta no roadmap é detectada por `nm-handoff check`.
6. Um snapshot contém contexto, parent, evento, revisão, ator, branch e commit.
7. Snapshots existentes nunca são sobrescritos.
8. Todas as leituras relevantes oferecem texto e JSON estável.
9. Humanos, agentes e scripts conseguem operar o mesmo contrato.
10. O fluxo `init → phase → task → blocker → done → snapshot → check` funciona em teste end-to-end.
11. Interrupções não produzem inconsistência silenciosa.
12. O pacote pode ser instalado e executado por `uv`.
13. `just check` passa em checkout limpo.
14. A limitação de escritor único está visível na documentação e nos diagnósticos relevantes.

## Fora do escopo

- execução automática dos comandos de verificação;
- arquivamento e criação de um segundo roadmap;
- reabertura de tarefas concluídas ou canceladas;
- merge semântico entre branches;
- TUI;
- servidor ou sincronização remota;
- captura automática da atividade dos agentes;
- currículo e instrutor do onboarding.

## Questões abertas

Nenhuma questão funcional bloqueante. Versões exatas das dependências serão resolvidas com documentação oficial antes da implementação.

## Observação de processo

O skill `using-agent-skills` referencia `.agents/references/definition-of-done.md`, mas esse arquivo não existe no repositório. Isso não bloqueia esta especificação, porém deve ser corrigido antes da fase de implementação.
