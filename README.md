# No Mickey Setup

Um handbook vivo para construir um ambiente de engenharia de software **terminal-first**, orientado a agentes e operável integralmente por teclado.

> “No Mickey” é um trocadilho com Mickey Mouse: significa *sem depender do mouse*, não automatizar decisões sem supervisão.

## Objetivo

Substituir as superfícies do VS Code por ferramentas pequenas e combináveis, preservando:

- navegação rápida pelo projeto;
- leitura e edição de código com LSP;
- busca global e abertura rápida;
- revisão visual de diffs e operação de Git;
- execução e observação de testes, serviços e infraestrutura;
- coordenação de vários agentes sem disputa pelo mesmo diretório;
- sessões persistentes e recuperáveis;
- uma experiência coerente, exclusivamente pelo teclado.

## Arquitetura proposta

```text
WezTerm (renderização, teclado, clipboard)
└── Herdr (workspaces, tabs, panes, persistência, estado dos agentes)
    ├── agente A ── worktree A
    ├── agente B ── worktree B
    ├── Neovim ─── leitura, edição e LSP
    ├── lazygit ── revisão e operações Git
    └── shell ──── busca, navegação, tarefas e observabilidade
```

A regra mais importante é manter **um único dono para cada responsabilidade**. Em especial, não aninhar tmux/Zellij nem usar tabs do WezTerm como uma segunda camada de multiplexação.

## Documentação

1. [Princípios e critérios](docs/01-principios.md)
2. [Mapa de problemas e ferramentas](docs/02-mapa-de-ferramentas.md)
3. [Arquitetura e fluxo de trabalho](docs/03-arquitetura-e-workflow.md)
4. [Roadmap de adoção](docs/04-roadmap.md)
5. [Fontes da pesquisa](docs/05-fontes.md)
6. [Perfil e stack inicial](docs/06-perfil-e-stack-inicial.md)
7. [Decisões de arquitetura](docs/decisions/)

## Roadmap de estudo da aplicação

A primeira aplicação do projeto será o **`no-mickey-handoff`**, um CLI para registrar roadmap, fases, tarefas, bloqueios, histórico e snapshots de contexto. Ele não será construído primeiro para só depois virar material de estudo: sua própria implementação é a jornada de ambientação.

A prática começa em M0 e segue uma progressão de autonomia:

```text
implementação direta → trabalho pareado → agent-first → repetição autônoma
```

Em todas as etapas, o fluxo de trabalho esperado é:

```text
Herdr → shell → Neovim/LazyVim → testes → lazygit/Git → handoff
```

| Etapa | Missões | Foco de produto | Foco de aprendizagem | Gate |
|---|---|---|---|---|
| Entrar no terminal | M0–M1 | revisar e versionar as decisões | Herdr, Neovim, busca e lazygit sem mouse | produzir o primeiro commit sem VS Code |
| Primeiro código | M2–M4 | bootstrap Python, contrato CLI e `init` | uv, just, TDD, diagnostics e revisão de diff | entregar `init → roadmap.yaml → events.jsonl` |
| Persistência e plano | M5–M7 | consistência, fases e tarefas contratuais | delegar no Herdr, revisar agentes e operar o roadmap | preencher um roadmap apenas pelo terminal |
| Ciclo de trabalho | M8–M10 | transições, bloqueios e edição via `$EDITOR` | navegar entre módulos, corrigir testes e usar Neovim pelo CLI | executar teste → edição → diff → commit |
| Handoff | M11–M13 | histórico, snapshots, status e próximos passos | encerrar, reabrir e recuperar contexto sem conversa anterior | retomar uma sessão pelo snapshot versionado |
| Prova final | M14–M15 | hardening, E2E, build e documentação | revisão adversarial e fluxo completo sem assistência | concluir sem mouse, VS Code ou dicas obrigatórias |

### Como executar cada missão

1. Ler somente a missão atual em [`tasks/todo.md`](tasks/todo.md).
2. Respeitar o papel indicado: implementar, trabalhar em par, delegar ou revisar.
3. Escrever primeiro o teste falhando quando houver mudança de comportamento.
4. Executar a verificação focada e revisar o diff pelo terminal.
5. Registrar atritos, dicas e fallbacks em [`tasks/practice-log.md`](tasks/practice-log.md).
6. Criar um commit atômico e passar pelo checkpoint antes de avançar.

O agente não deve implementar automaticamente missões marcadas como diretas ou pareadas. Nas missões agent-first, o humano formula o contrato, acompanha o estado no Herdr, revisa o diff e executa os checks antes de integrar.

### Critério de conclusão

A jornada termina quando for possível abrir o workspace, localizar e editar código, executar testes, revisar mudanças, gerar um snapshot, criar um commit e retomar a sessão usando somente o terminal e sem dicas obrigatórias.

### Fontes da jornada

- [Intenção confirmada](docs/intent/terminal-onboarding.md): resultado, usuário, restrições e não objetivos.
- [Mapa de capacidades](CAPABILITY-MAP.md): relação entre produto, currículo, runner e evoluções futuras.
- [Especificação do CLI](SPEC-agent-handoff-cli.md): comportamento e critérios de aceitação do produto.
- [Plano learning-first](tasks/plan.md): dependências, riscos, checkpoints e estratégia de aprendizagem.
- [Missões executáveis](tasks/todo.md): tarefas M0–M15 com prática e verificação.
- [Registro de prática](tasks/practice-log.md): evidências usadas para formar o futuro currículo reutilizável.

A fundação documental está concluída; a implementação começa em M0. O currículo formal e o instrutor automatizado serão extraídos depois que a jornada manual produzir evidências reais.

## Estado atual

| Componente | Papel | Estado |
|---|---|---|
| WezTerm | emulador de terminal | adotado |
| Herdr | multiplexador e runtime dos agentes | adotado |
| Neovim + LazyVim | editor/revisor terminal | teste proposto |
| Zsh + Oh My Zsh | shell interativo | manter inicialmente |
| Yazi | explorador de arquivos | testar |
| lazygit | UI de Git e revisão | testar |
| fzf + ripgrep + fd | abertura, busca e seleção | testar |
| zoxide | navegação entre projetos | testar |
| delta + difftastic | leitura de diffs | testar |
| Worktrunk | worktrees para agentes paralelos | testar |
| mise + direnv + just | runtime, ambiente e tarefas | testar |
| chezmoi | distribuição dos dotfiles | instalado; confirmar adoção |

“Testar” não significa instalar tudo de uma vez. Cada ferramenta deve passar pelo critério de saída descrito no roadmap.

## Perfil confirmado

O primeiro alvo é Ubuntu/Linux com Zsh + Oh My Zsh, Python/FastAPI, TypeScript/Next.js e os agentes Pi, Codex, Claude Code e Kimi Code. Como ainda não há experiência com editores/TUIs modais, LazyVim será testado como ponte inicial. Detalhes e limites estão no [perfil da stack](docs/06-perfil-e-stack-inicial.md).

Próximas decisões:

- política de permissões/sandbox dos agentes;
- frequência de uso de Docker, Kubernetes e bancos SQL;
- desenvolvimento remoto e devcontainers;
- estratégia de dotfiles públicos e secrets;
- aceitar ou rejeitar LazyVim após tarefas reais em Python e TypeScript.

## Como registrar mudanças

- Ferramenta experimental entra no [mapa](docs/02-mapa-de-ferramentas.md).
- Ferramenta estrutural aceita ou rejeitada ganha um ADR em `docs/decisions/`.
- Configurações reproduzíveis irão para `config/` somente depois do teste manual.
- Toda adoção deve remover uma dor concreta; popularidade não é justificativa suficiente.
