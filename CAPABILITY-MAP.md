# Capability Map: Terminal onboarding

**Status:** aprovado

## Intenção

Transformar o setup No Mickey em um ambiente que ensina a si próprio por meio da construção progressiva de um aplicativo CLI útil, primeiro em Python e depois em TypeScript.

Fonte de intenção: [`docs/intent/terminal-onboarding.md`](docs/intent/terminal-onboarding.md).

## Módulos

| Module id | Responsabilidade | Depende de |
|---|---|---|
| `agent-handoff-cli` | Produto real para roadmap, fases, tarefas, bloqueios, eventos auditáveis e snapshots de handoff | — |
| `workshop-curriculum` | Transformar a construção incremental do CLI em uma jornada de aprendizagem Python | `agent-handoff-cli` |
| `onboarding-runner` | Conduzir, validar e registrar o progresso nas missões | `workshop-curriculum` |
| `typescript-curriculum` | Reproduzir a jornada validada usando TypeScript | `agent-handoff-cli`, `workshop-curriculum` |
| `parallel-handoff-reconciliation` | Combinar mudanças compatíveis entre branches e interromper diante de conflitos semânticos | `agent-handoff-cli` |

Não existem dependências cíclicas. Os IDs são estáveis e devem ser usados por specs, planos e tarefas posteriores.

## Sequência de entrega

A dependência de `workshop-curriculum` em `agent-handoff-cli` não significa adiar a ambientação até o produto ficar pronto. O contrato do produto é definido primeiro; sua implementação já acontece como uma jornada learning-first, produzindo simultaneamente software útil e evidências pedagógicas.

```text
agent-handoff-cli: contrato/spec aprovado
        ↓
implementação learning-first: missões M0–M15
        ├── produto CLI útil
        └── evidências em tasks/practice-log.md
                    ↓
workshop-curriculum: formalizar a jornada validada
                    ↓
onboarding-runner: automatizar condução, dicas e checks
                    ↓
validação da experiência automatizada
                   ↙ ↘
typescript-curriculum   parallel-handoff-reconciliation
```

A implementação learning-first é o modo de executar `agent-handoff-cli`, não um módulo adicional. A prática terminal começa em M0; o currículo formal reutilizável é extraído depois das dificuldades reais registradas.

A validação da experiência automatizada é um gate, não um módulo de software. Depois dela, a trilha TypeScript e a reconciliação paralela podem evoluir independentemente.

## Gates por etapa

### `agent-handoff-cli`

- possui contrato aprovado antes da implementação;
- é construído pelas missões learning-first de `tasks/todo.md`;
- resolve um handoff real pelo terminal;
- persiste estado, eventos e snapshots auditáveis;
- funciona com política explícita de escritor único;
- possui contrato CLI utilizável por humanos, agentes e scripts.

### `workshop-curriculum`

- transforma as missões praticadas e o `practice-log.md` em currículo reutilizável;
- decompõe a construção do produto em missões Python progressivas;
- associa cada missão a ferramentas, atalhos e resultados observáveis;
- pode ser concluído manualmente antes da existência do runner.

### `onboarding-runner`

- inicia, retoma e valida missões;
- oferece dicas opcionais e recuperação clara;
- verifica resultados sem capturar teclas nem substituir as ferramentas reais.

### Validação da experiência

- completar o aplicativo até o commit final sem mouse ou VS Code;
- repetir o fluxo sem dicas obrigatórias;
- registrar fricções, dicas usadas e pontos de abandono antes de expandir o escopo.

### `typescript-curriculum`

- reutiliza domínio, progressão e runner aprovados;
- troca apenas linguagem e ferramentas específicas da stack;
- não duplica lógica pedagógica desnecessariamente.

### `parallel-handoff-reconciliation`

- remove a limitação de escritor único;
- preserva autoria e eventos de branches diferentes;
- combina mudanças independentes;
- exige decisão humana em conflitos reais.

## Limites da primeira entrega

A primeira especificação cobre somente o produto `agent-handoff-cli` com operação sequencial, mas sua execução é obrigatoriamente learning-first. Ambientação, prática sem mouse e registro de fricções são requisitos transversais desde M0, não trabalho adiado.

Ficam para módulos posteriores:

- transformar a experiência manual validada em currículo formal reutilizável;
- instrutor automatizado do onboarding;
- trilha TypeScript;
- merge semântico entre branches;
- treinador integrado ao trabalho cotidiano;
- TUI, servidor ou sincronização remota.
