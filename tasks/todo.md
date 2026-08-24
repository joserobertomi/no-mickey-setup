# Task List: `agent-handoff-cli` learning-first

**Status:** aprovado para execução após os gates de pré-implementação

Cada missão atualiza também [`practice-log.md`](practice-log.md); esse arquivo de evidência não entra na contagem de arquivos do slice.

## Gates antes de M0

- [ ] confirmar que intent, mapa, spec e plano estão aprovados;
- [ ] corrigir separadamente a referência ausente `.agents/references/definition-of-done.md` antes de M2;
- [ ] manter VS Code fechado durante as missões de prática;
- [ ] pedir dicas somente quando necessário, registrando-as no log.

---

## M0: Abrir a estação de trabalho sem mouse

**Resultado de produto:** nenhum código; ambiente pronto para as missões.

**Prática terminal:** Herdr, shell, Neovim/LazyVim e ajuda contextual.

**Papel do usuário:** execução direta; o agente apenas orienta quando solicitado.

**Critérios de aceitação:**

- [ ] Abrir o repositório no Herdr e navegar entre tab, panes e workspace pelo teclado.
- [ ] Definir `EDITOR=nvim` e `VISUAL=nvim` para a sessão.
- [ ] Abrir, ler, salvar e fechar um Markdown no Neovim sem mouse ou VS Code.

**Verificação:**

```bash
printf 'EDITOR=%s\nVISUAL=%s\n' "$EDITOR" "$VISUAL"
git status --short
```

**Dependências:** nenhuma.

**Arquivos prováveis:** nenhum arquivo de produto.

**Escopo:** XS.

---

## M1: Revisar e versionar as decisões

**Resultado de produto:** spec alinhada à granularidade de eventos aprovada e savepoint documental criado.

**Prática terminal:** fd/fzf, ripgrep, Neovim, lazygit e commit atômico.

**Papel do usuário:** edição, revisão e commit diretos.

**Critérios de aceitação:**

- [ ] Cada entidade alterada possui evento próprio e eventos do comando compartilham `transaction_id`.
- [ ] `phase cancel` e edição semântica possuem exemplos inequívocos na spec.
- [ ] Intent, mapa, spec e planejamento são revisados e versionados em um commit documental.

**Verificação:**

```bash
git diff --check -- SPEC-agent-handoff-cli.md
rg -n 'transaction_id|phase.cancelled|roadmap.updated|phase.reordered|task.updated' SPEC-agent-handoff-cli.md
git status --short
git log -1 --oneline
```

**Dependências:** M0.

**Arquivos prováveis:**

- `SPEC-agent-handoff-cli.md`

**Escopo:** XS — 1 arquivo alterado; demais documentos apenas entram no savepoint já aprovado.

### Checkpoint A: Ambiente

- [ ] Herdr, Neovim e lazygit foram operados sem mouse.
- [ ] Nenhuma aba do VS Code foi aberta.
- [ ] Primeiro registro foi adicionado a `practice-log.md`.
- [ ] Humano revisou o commit antes de continuar.

---

## M2: Criar bootstrap Python reproduzível

**Resultado de produto:** pacote instalável com entry point `nm-handoff` e comandos raiz.

**Prática terminal:** source-driven research, criação de arquivos, modos do Vim, uv, just e histórico do shell.

**Papel do usuário:** implementação direta com dicas opcionais.

**Critérios de aceitação:**

- [ ] Dependências aprovadas foram verificadas em fontes oficiais e fixadas no lockfile.
- [ ] `nm-handoff --help` funciona pelo ambiente uv.
- [ ] Targets iniciais do `justfile` delegam ao pacote e o build passa.

**Verificação:**

```bash
cd packages/no-mickey-handoff && uv sync --locked
cd packages/no-mickey-handoff && uv run nm-handoff --help
cd packages/no-mickey-handoff && uv build
```

**Dependências:** M1 e correção da referência de Definition of Done.

**Arquivos prováveis:**

- `justfile`
- `packages/no-mickey-handoff/pyproject.toml`
- `packages/no-mickey-handoff/uv.lock`
- `packages/no-mickey-handoff/src/no_mickey_handoff/__init__.py`
- `packages/no-mickey-handoff/src/no_mickey_handoff/cli.py`

**Escopo:** M — 5 arquivos.

---

## M3: Implementar primeiro teste e contrato CLI

**Resultado de produto:** opções globais, validação de ator, envelopes text/JSON e exit codes iniciais.

**Prática terminal:** alternar código/teste, executar teste focado, diagnostics, quickfix e revisão de diff.

**Papel do usuário:** pareado; escrever o teste e o slice principal, usando o agente para explicar ou revisar.

**Critérios de aceitação:**

- [ ] `--repo`, `--actor` e `--format text|json` seguem precedência e validação.
- [ ] `status` em repositório não inicializado retorna exit code `3` sem alterar arquivos.
- [ ] Texto e JSON respeitam schemas, `stdout` e `stderr`.

**Verificação:**

```bash
cd packages/no-mickey-handoff
uv run pytest tests/contract/test_cli_contract.py -q
```

**Dependências:** M2.

**Arquivos prováveis:**

- `src/no_mickey_handoff/cli.py`
- `src/no_mickey_handoff/rendering.py`
- `src/no_mickey_handoff/errors.py`
- `tests/conftest.py`
- `tests/contract/test_cli_contract.py`

**Escopo:** M — 5 arquivos.

---

## M4: Entregar `init → roadmap.yaml → events.jsonl`

**Resultado de produto:** primeiro fluxo útil do CLI, com estado e evento inicial auditável.

**Prática terminal:** navegação entre módulos, busca global, inspeção de YAML/JSONL, testes e lazygit.

**Papel do usuário:** pareado; implementar partes pequenas e revisar todas as partes sugeridas pelo agente.

**Critérios de aceitação:**

- [ ] `init` cria `roadmap.yaml`, `events.jsonl` e `snapshots/` em repositório Git.
- [ ] Roadmap e evento contêm IDs tipados, UTC, revisão, digest, ator e contexto Git.
- [ ] Segunda inicialização falha sem modificar o estado existente.

**Verificação:**

```bash
cd packages/no-mickey-handoff
uv run pytest tests/integration/test_init.py -q
```

**Dependências:** M3.

**Arquivos prováveis:**

- `src/no_mickey_handoff/cli.py`
- `src/no_mickey_handoff/models.py`
- `src/no_mickey_handoff/repository.py`
- `src/no_mickey_handoff/git_context.py`
- `tests/integration/test_init.py`

**Escopo:** M — 5 arquivos.

### Checkpoint B: Edição

```bash
just check
just build
```

- [ ] localizar, editar e testar sem VS Code;
- [ ] explicar o papel de cada arquivo persistido;
- [ ] revisar e commitar o primeiro slice funcional pelo terminal;
- [ ] registrar atalhos difíceis e dicas usadas.

---

## M5: Tornar mutações consistentes e detectáveis

**Resultado de produto:** lock, revisão, digest, transação, eventos agrupados e `check` fail-closed.

**Prática terminal:** formular contrato para agente, delegar no Herdr, observar estado, revisar código crítico e executar checks.

**Papel do usuário:** agent-first; delegar implementação, revisar integralmente e corrigir pelo menos um trecho quando necessário.

**Critérios de aceitação:**

- [ ] Toda mutação valida revisão e digest antes de escrever.
- [ ] Lock impede escritores simultâneos na mesma worktree.
- [ ] Interrupção ou alteração direta resulta em estado recuperável ou exit code `6`, nunca sucesso silencioso.

**Verificação:**

```bash
cd packages/no-mickey-handoff
uv run pytest tests/integration/test_consistency.py -q
```

**Dependências:** M4.

**Arquivos prováveis:**

- `src/no_mickey_handoff/repository.py`
- `src/no_mickey_handoff/events.py`
- `src/no_mickey_handoff/cli.py`
- `src/no_mickey_handoff/errors.py`
- `tests/integration/test_consistency.py`

**Escopo:** M — 5 arquivos.

---

## M6: Entregar fases ordenadas

**Resultado de produto:** criar, listar, consultar e mover fases com saída text/JSON.

**Prática terminal:** TDD, busca de símbolos, navegação LSP e correções pequenas sem delegação.

**Papel do usuário:** implementação direta ou pareada.

**Critérios de aceitação:**

- [ ] `phase add`, `list` e `show` funcionam em texto e JSON.
- [ ] `phase move --before` mantém posições determinísticas.
- [ ] Prefixos ausentes ou ambíguos retornam erros estáveis.

**Verificação:**

```bash
cd packages/no-mickey-handoff
uv run pytest tests/integration/test_phases.py -q
```

**Dependências:** M5.

**Arquivos prováveis:**

- `src/no_mickey_handoff/models.py`
- `src/no_mickey_handoff/services.py`
- `src/no_mickey_handoff/repository.py`
- `src/no_mickey_handoff/cli.py`
- `tests/integration/test_phases.py`

**Escopo:** M — 5 arquivos.

---

## M7: Entregar tarefas contratuais

**Resultado de produto:** criar, listar, consultar e ordenar tarefas dentro de uma fase.

**Prática terminal:** repetir teste → código → teste, usar rg/fzf/LSP e criar commit atômico.

**Papel do usuário:** implementação direta com revisão do agente sob demanda.

**Critérios de aceitação:**

- [ ] Título é obrigatório; objetivo, acceptance, verification e scope são opcionais e limitados.
- [ ] Opções repetidas são persistidas em ordem estável.
- [ ] `task list`, `show` e `move` funcionam em texto e JSON.

**Verificação:**

```bash
cd packages/no-mickey-handoff
uv run pytest tests/integration/test_task_contracts.py -q
```

**Dependências:** M6.

**Arquivos prováveis:**

- `src/no_mickey_handoff/models.py`
- `src/no_mickey_handoff/services.py`
- `src/no_mickey_handoff/repository.py`
- `src/no_mickey_handoff/cli.py`
- `tests/integration/test_task_contracts.py`

**Escopo:** M — 5 arquivos.

### Checkpoint C: Agent-first

```bash
just check
```

- [ ] formular uma tarefa para agente com resultado, escopo e checks;
- [ ] acompanhar pelo Herdr sem alternar panes compulsivamente;
- [ ] revisar diff e testes sem confiar no resumo do agente;
- [ ] preencher um roadmap usando somente `nm-handoff`.

---

## M8: Implementar transições de tarefa

**Resultado de produto:** `start`, `done` e `cancel` baseados em matriz explícita.

**Prática terminal:** navegar entre modelo, serviço e testes; interpretar falhas e seguir referências.

**Papel do usuário:** misto; implementar uma parte e delegar outra sob contrato explícito.

**Critérios de aceitação:**

- [ ] Todas as transições permitidas produzem estado e evento corretos.
- [ ] `done` e `cancelled` são terminais.
- [ ] Transições inválidas falham sem alterar roadmap ou eventos.

**Verificação:**

```bash
cd packages/no-mickey-handoff
uv run pytest tests/integration/test_task_transitions.py -q
```

**Dependências:** M7.

**Arquivos prováveis:**

- `src/no_mickey_handoff/models.py`
- `src/no_mickey_handoff/services.py`
- `src/no_mickey_handoff/repository.py`
- `src/no_mickey_handoff/cli.py`
- `tests/integration/test_task_transitions.py`

**Escopo:** M — 5 arquivos.

---

## M9: Implementar bloqueios e cancelamento de fase

**Resultado de produto:** bloquear/desbloquear tarefas e fases e cancelar fase transacionalmente.

**Prática terminal:** revisar mudanças de domínio, executar testes focados e comparar eventos gerados.

**Papel do usuário:** misto; revisar eventos e implementar ao menos uma transição diretamente.

**Critérios de aceitação:**

- [ ] Bloqueios exigem motivo e `unblock` restaura o estado anterior.
- [ ] Bloqueio ou cancelamento explícito prevalece no estado da fase.
- [ ] `phase cancel` agrupa eventos por `transaction_id` e exige confirmação ou `--yes`.

**Verificação:**

```bash
cd packages/no-mickey-handoff
uv run pytest tests/integration/test_blockers_and_cancellation.py -q
```

**Dependências:** M8.

**Arquivos prováveis:**

- `src/no_mickey_handoff/models.py`
- `src/no_mickey_handoff/services.py`
- `src/no_mickey_handoff/repository.py`
- `src/no_mickey_handoff/cli.py`
- `tests/integration/test_blockers_and_cancellation.py`

**Escopo:** M — 5 arquivos.

---

## M10: Usar Neovim por meio do `$EDITOR`

**Resultado de produto:** `roadmap edit`, `phase edit` e `task edit` com diff semântico auditável.

**Prática terminal:** dogfooding do Neovim, recuperação de YAML inválido e manutenção de contexto no terminal.

**Papel do usuário:** implementação direta.

**Critérios de aceitação:**

- [ ] Ator é validado antes de abrir o editor.
- [ ] Conteúdo inválido ou editor com falha não altera o repositório.
- [ ] Cada entidade alterada recebe evento com o mesmo `transaction_id`.

**Verificação:**

```bash
cd packages/no-mickey-handoff
uv run pytest tests/integration/test_editor_workflows.py -q
```

**Dependências:** M9.

**Arquivos prováveis:**

- `src/no_mickey_handoff/editor.py`
- `src/no_mickey_handoff/services.py`
- `src/no_mickey_handoff/events.py`
- `src/no_mickey_handoff/cli.py`
- `tests/integration/test_editor_workflows.py`

**Escopo:** M — 5 arquivos.

### Checkpoint D: Memória muscular

```bash
just check
```

- [ ] executar teste → edição → diff → commit sem VS Code;
- [ ] usar ajuda apenas por iniciativa própria;
- [ ] abrir o Neovim pelo próprio `nm-handoff`;
- [ ] registrar quais sequências já ocorrem sem consulta.

---

## M11: Consultar histórico em streaming

**Resultado de produto:** `history` com filtros, limite e saída estruturada sem carregar o JSONL inteiro.

**Prática terminal:** delegar slice maior, revisar streaming e usar ferramentas textuais para inspecionar eventos.

**Papel do usuário:** agent-first com revisão integral.

**Critérios de aceitação:**

- [ ] `history` filtra por entidade, ator e data.
- [ ] O arquivo é processado como stream e respeita limite de resultados.
- [ ] Linha inválida ou acima de 1 MiB falha com diagnóstico consistente.

**Verificação:**

```bash
cd packages/no-mickey-handoff
uv run pytest tests/integration/test_history.py -q
```

**Dependências:** M10.

**Arquivos prováveis:**

- `src/no_mickey_handoff/events.py`
- `src/no_mickey_handoff/repository.py`
- `src/no_mickey_handoff/rendering.py`
- `src/no_mickey_handoff/cli.py`
- `tests/integration/test_history.py`

**Escopo:** M — 5 arquivos.

---

## M12: Criar snapshots auditáveis

**Resultado de produto:** snapshot Markdown imutável com eventos e contexto Git.

**Prática terminal:** revisar histórico, navegar por commits, comparar Markdown gerado e validar estado dirty.

**Papel do usuário:** agent-first; formular o contrato e revisar conteúdo e código.

**Critérios de aceitação:**

- [ ] Snapshot contém ID, parent, último evento, revisão, ator, branch, commit e dirty state.
- [ ] `snapshot.created` referencia o arquivo e participa da transação.
- [ ] Colisão ou sobrescrita falha sem alterar snapshot existente.

**Verificação:**

```bash
cd packages/no-mickey-handoff
uv run pytest tests/integration/test_snapshot_creation.py -q
```

**Dependências:** M11.

**Arquivos prováveis:**

- `src/no_mickey_handoff/snapshots.py`
- `src/no_mickey_handoff/git_context.py`
- `src/no_mickey_handoff/repository.py`
- `src/no_mickey_handoff/cli.py`
- `tests/integration/test_snapshot_creation.py`

**Escopo:** M — 5 arquivos.

---

## M13: Retomar por status e snapshots

**Resultado de produto:** status, roadmap show, snapshot list/show e próximos passos determinísticos.

**Prática terminal:** encerrar/detach, reabrir/attach e recuperar contexto somente pelos artefatos.

**Papel do usuário:** conduzir o teste de retomada; agente apenas responde dúvidas.

**Critérios de aceitação:**

- [ ] `status` mostra fase ativa, trabalho atual, bloqueios e próximas tarefas.
- [ ] `roadmap show`, `snapshot list` e `snapshot show` funcionam em texto e JSON.
- [ ] Uma nova sessão retoma corretamente o trabalho pelo último snapshot.

**Verificação:**

```bash
cd packages/no-mickey-handoff
uv run pytest tests/integration/test_status_and_snapshot_reads.py -q
```

**Dependências:** M9 e M12.

**Arquivos prováveis:**

- `src/no_mickey_handoff/services.py`
- `src/no_mickey_handoff/snapshots.py`
- `src/no_mickey_handoff/rendering.py`
- `src/no_mickey_handoff/cli.py`
- `tests/integration/test_status_and_snapshot_reads.py`

**Escopo:** M — 5 arquivos.

### Checkpoint E: Retomada

- [ ] gerar snapshot real do próprio desenvolvimento;
- [ ] detach/attach ou iniciar nova sessão;
- [ ] retomar sem consultar a conversa anterior;
- [ ] confirmar que bloqueios e próximos passos estão claros.

---

## M14: Endurecer fronteiras adversarialmente

**Resultado de produto:** limites, proteção contra traversal/symlinks, YAML seguro e nenhuma execução acidental de shell.

**Prática terminal:** delegar revisão adversarial, interpretar achados, localizar fronteiras e comprovar correções.

**Papel do usuário:** decidir sobre achados e validar evidências; agente atua como revisor adversarial.

**Critérios de aceitação:**

- [ ] Nenhuma entrada escreve fora de `.handoff/` ou executa shell armazenado.
- [ ] Limites são aplicados antes de alocação ou escrita perigosa.
- [ ] YAML inseguro, symlinks externos e metacaracteres falham de forma fechada.

**Verificação:**

```bash
cd packages/no-mickey-handoff
uv run pytest tests/security/test_untrusted_inputs.py -q
```

**Dependências:** M10, M11 e M12.

**Arquivos prováveis:**

- `src/no_mickey_handoff/models.py`
- `src/no_mickey_handoff/repository.py`
- `src/no_mickey_handoff/git_context.py`
- `src/no_mickey_handoff/editor.py`
- `tests/security/test_untrusted_inputs.py`

**Escopo:** M — 5 arquivos.

---

## M15: Repetir o fluxo completo autonomamente

**Resultado de produto:** E2E, documentação, build e checks finais.

**Prática terminal:** conduzir sozinho workspace → navegação → teste → correção → revisão → snapshot → commit → retomada.

**Papel do usuário:** execução autônoma; agente só responde se solicitado.

**Critérios de aceitação:**

- [ ] O fluxo `init → phase → task → block → done → snapshot → check` passa em E2E.
- [ ] READMEs documentam instalação, comandos, segurança, JSON e escritor único.
- [ ] A repetição termina sem mouse, VS Code ou dicas obrigatórias.

**Verificação:**

```bash
just check
just build

cd packages/no-mickey-handoff
uv run pytest tests/e2e/test_full_handoff_flow.py -q
```

**Dependências:** M13 e M14.

**Arquivos prováveis:**

- `README.md`
- `justfile`
- `packages/no-mickey-handoff/README.md`
- `packages/no-mickey-handoff/pyproject.toml`
- `packages/no-mickey-handoff/tests/e2e/test_full_handoff_flow.py`

**Escopo:** M — 5 arquivos.

### Checkpoint F: Autonomia

```bash
just check
just build
git diff --check
```

- [ ] cobertura de branches ≥90% em domínio e persistência;
- [ ] todas as transições permitidas e proibidas testadas;
- [ ] nenhum achado crítico de segurança;
- [ ] nenhum uso de mouse ou VS Code;
- [ ] nenhum passo dependente de dica obrigatória;
- [ ] snapshot e commit finais revisados;
- [ ] humano aprova o produto antes de iniciar `workshop-curriculum` formal.
