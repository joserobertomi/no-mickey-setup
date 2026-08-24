# Implementation Plan: `agent-handoff-cli` learning-first

**Status:** aprovado

## Rastreabilidade

- Intenção: [`../docs/intent/terminal-onboarding.md`](../docs/intent/terminal-onboarding.md)
- Mapa: [`../CAPABILITY-MAP.md`](../CAPABILITY-MAP.md)
- Spec: [`../SPEC-agent-handoff-cli.md`](../SPEC-agent-handoff-cli.md)
- Task list: [`todo.md`](todo.md)
- Registro de prática: [`practice-log.md`](practice-log.md)

## Visão geral

Implementar `agent-handoff-cli` como uma sequência de missões práticas pelo terminal. Cada missão entrega um slice funcional do produto e exercita o fluxo Herdr → shell → Neovim/LazyVim → testes → lazygit/Git. O agente começa como instrutor, passa a parceiro e depois recebe trabalho delegado; o usuário continua responsável por formular, navegar, revisar, validar e integrar.

A implementação do produto não será concluída antes da ambientação. A prática começa na Missão 0 e gera evidências para o futuro módulo `workshop-curriculum`.

## Baseline observado

Disponíveis no ambiente durante o planejamento:

- Herdr 0.7.5;
- Neovim 0.12.5 com configuração LazyVim;
- fzf, ripgrep, fd, lazygit, uv, zoxide e Yazi;
- integrações Herdr para Pi, Claude, Codex e Kimi;
- Git 2.43.0.

Pendências observadas:

- `just` não está instalado;
- `$EDITOR` e `$VISUAL` não estão definidos;
- `docs/06-perfil-e-stack-inicial.md` preserva um inventário anterior e não representa esse baseline atual;
- `.agents/references/definition-of-done.md`, referenciado pelos skills, não existe.

## Suposições

1. As fontes aprovadas serão commitadas antes de iniciar código.
2. `tasks/todo.md` é o task list target; não há tracker externo configurado.
3. Cada slice usa TDD: teste falhando antes da implementação.
4. Repositórios Git sem commits são aceitos com `head_commit: null`.
5. Interrupções usam fail-closed inicialmente: detectar e bloquear é obrigatório; reparar automaticamente é opcional.
6. Cada entidade alterada produz um evento; eventos do mesmo comando compartilham `transaction_id`.
7. Dependências e atalhos específicos serão confirmados em fontes oficiais antes do primeiro uso.
8. Nenhum comando de verificação armazenado pelo produto será executado automaticamente.
9. O plano é predominantemente sequencial porque os slices compartilham `cli.py`, `models.py` e `repository.py`.

## Contrato de aprendizagem

Cada missão possui quatro dimensões:

- **Resultado de produto:** comportamento funcional entregue.
- **Prática terminal:** ferramentas, movimentos e superfícies exercitados.
- **Papel do usuário:** implementação direta, pareada, delegação ou revisão.
- **Evidência:** checks técnicos e observações em `practice-log.md`.

Progressão:

```text
direto → pareado → agent-first → repetição autônoma
```

O agente não deve implementar automaticamente uma missão inteira quando o papel definido for direto ou pareado. Quando houver delegação, o usuário deve formular o contrato, acompanhar pelo Herdr, revisar o diff e executar os checks.

## Decisões de arquitetura

- O produto fica em `packages/no-mickey-handoff/` e expõe `nm-handoff`.
- Python 3.12, uv, Typer, Pydantic 2, PyYAML, pytest, Ruff e basedpyright formam a stack inicial, sujeita a confirmação oficial e lockfile.
- `roadmap.yaml` é o estado atual; `events.jsonl` é a auditoria; snapshots Markdown são checkpoints de contexto.
- Mutações usam lock, revisão, digest e transação fail-closed.
- Texto é a saída humana; JSON versionado é o contrato para agentes e scripts.
- Operação entre branches permanece single-writer nesta entrega.
- O desenho começa simples; módulos adicionais só surgem quando responsabilidades realmente divergirem.

## Grafo de dependências

```text
M0 Ambiente e teclado
 │
 ▼
M1 Contrato e savepoint
 │
 ▼
M2 Bootstrap
 │
 ▼
M3 Contrato CLI
 │
 ▼
M4 init ponta a ponta
 │
 ▼
M5 Consistência
 │
 ▼
M6 Fases
 │
 ▼
M7 Tarefas
 │
 ▼
M8 Transições
 │
 ▼
M9 Bloqueios
 │
 ▼
M10 $EDITOR
 │
 ▼
M11 Histórico
 │
 ▼
M12 Snapshots
 │
 ▼
M13 Status e retomada
 │
 ▼
M14 Hardening
 │
 ▼
M15 Repetição autônoma
```

## Índice de missões

### Fase 0 — Entrar no terminal

- [ ] M0: abrir a estação de trabalho sem mouse;
- [ ] M1: revisar e versionar as decisões pelo terminal.

### Checkpoint A — Ambiente

- [ ] navegar entre Herdr, shell, Neovim e lazygit;
- [ ] produzir um commit documental sem VS Code ou mouse.

### Fase 1 — Primeiro código

- [ ] M2: criar bootstrap Python reproduzível;
- [ ] M3: implementar primeiro teste e contrato CLI;
- [ ] M4: entregar `init → roadmap.yaml → events.jsonl`.

### Checkpoint B — Edição

- [ ] localizar, editar e testar sem VS Code;
- [ ] revisar o primeiro slice funcional no lazygit.

### Fase 2 — Persistência e plano

- [ ] M5: implementar consistência e recuperação fail-closed;
- [ ] M6: entregar fases ordenadas;
- [ ] M7: entregar tarefas contratuais.

### Checkpoint C — Agent-first

- [ ] formular e delegar uma tarefa no Herdr;
- [ ] revisar criticamente o resultado pelo terminal;
- [ ] preencher um roadmap usando somente `nm-handoff`.

### Fase 3 — Ciclo de trabalho

- [ ] M8: implementar transições de tarefa;
- [ ] M9: implementar bloqueios e cancelamentos;
- [ ] M10: usar Neovim por meio do `$EDITOR`.

### Checkpoint D — Memória muscular

- [ ] executar o ciclo teste → edição → diff → commit;
- [ ] consultar ajuda por iniciativa própria, sem dicas obrigatórias.

### Fase 4 — Handoff

- [ ] M11: consultar histórico em streaming;
- [ ] M12: criar snapshots auditáveis;
- [ ] M13: retomar por status e snapshots.

### Checkpoint E — Retomada

- [ ] encerrar e reabrir a sessão;
- [ ] retomar o contexto somente pelos artefatos versionados.

### Fase 5 — Prova final

- [ ] M14: endurecer fronteiras com revisão adversarial;
- [ ] M15: repetir o fluxo completo autonomamente.

### Checkpoint F — Autonomia

- [ ] nenhum uso de VS Code;
- [ ] nenhum uso necessário de mouse;
- [ ] nenhum passo depende de dica obrigatória;
- [ ] `just check` e build passam;
- [ ] fluxo termina em snapshot e commit revisados.

## Paralelização

### Seguro ou parcialmente seguro

| Trabalho | Quando | Condição |
|---|---|---|
| atualização da spec em M1 | imediatamente | não editar arquivos de bootstrap |
| pesquisa oficial de M2 | em paralelo a M1 | não gerar lockfile antes de consolidar versões |
| revisão adversarial de testes | após M5 | atuar em arquivos novos e não modificar implementação |
| documentação preliminar de M15 | após M13 | não afirmar comportamento ainda não verificado |

### Sequencial

- M2–M5 estabelecem pacote, interface e persistência.
- M6–M10 compartilham modelos, serviços, repositório e CLI.
- M11–M13 formam uma cadeia: histórico → snapshot → retomada.
- M14 depende de todas as fronteiras existentes.
- M15 valida o produto consolidado.

Paralelismo de implementação não é objetivo desta primeira trilha. Quando houver agente adicional, priorizar revisão isolada em vez de dois escritores sobre os mesmos módulos.

## Riscos e mitigações

| Risco | Impacto | Mitigação |
|---|---|---|
| transformar prática em implementação automática | Alto | papel do usuário explícito por missão e practice log obrigatório |
| abandonar o terminal sob fricção | Alto | poucos atalhos por missão, ajuda sob demanda e repetição nos checkpoints |
| YAML e JSONL divergirem | Alto | M5 cedo, digest, lock, transação e testes de interrupção |
| schema JSON estabilizar errado | Alto | contrato e golden tests em M3 antes dos demais comandos |
| edição pelo `$EDITOR` perder auditoria | Alto | diff semântico e eventos agrupados em M10 |
| Git sem commit, detached ou dirty | Médio | fixtures reais em M4 e M12 |
| JSONL crescer indefinidamente | Médio | streaming e limite de resultados em M11 |
| dependências incompatíveis | Médio | source-driven e lockfile em M2 |
| entrada escrever fora do repositório | Alto | validação contínua e gate adversarial em M14 |
| `cli.py` concentrar responsabilidades | Médio | extrair somente quando houver fronteira demonstrada |
| escritor único ser ignorado | Médio | documentação e diagnóstico explícitos em M15 |

## Verificação por missão

Cada missão precisa concluir:

1. teste focado;
2. `just check` no checkpoint correspondente;
3. revisão do diff;
4. registro curto em `practice-log.md`;
5. commit atômico antes da próxima missão.

## Questões não bloqueantes

- A configuração persistente de `$EDITOR` pertence ao futuro trabalho de dotfiles; nesta trilha, a configuração pode começar por sessão.
- A referência de Definition of Done deve ser corrigida em mudança documental separada antes de implementar M2.
- O baseline de ferramentas poderá ser documentado sem sobrescrever o inventário histórico existente.
