# Intenção: onboarding terminal-first

**Status:** confirmada

## Resultado desejado

Criar um onboarding híbrido no qual a pessoa constrói um aplicativo CLI básico usando somente o terminal.

## Declaração de intenção

- **Usuário:** inicialmente o autor do setup; depois, pessoas com dificuldades semelhantes de ambientação.
- **Por que agora:** o mouse e o VS Code ainda vencem por hábito, apesar da preferência por um fluxo terminal-first consistente entre ambientes.
- **Experiência:** um projeto-oficina conduzido por um instrutor CLI, com uma missão por vez, validação automática e dicas opcionais.
- **Caminho de aprendizagem:** ensinar primeiro as ferramentas e os atalhos opinativos deste setup; depois, transferir gradualmente os hábitos para projetos reais.
- **Sucesso:** conseguir construir novamente o aplicativo, da abertura do projeto ao commit final, sem mouse, VS Code ou dicas obrigatórias. A ajuda continua disponível, mas é consultada por iniciativa da pessoa.
- **Restrição:** introduzir as ferramentas e os atalhos progressivamente, praticando fluxos completos em vez de comandos isolados.

## Fora do escopo inicial

- monitorar ou interferir no trabalho cotidiano;
- impedir tecnicamente o uso do mouse ou de interfaces gráficas;
- oferecer vários caminhos ou ferramentas alternativas para a mesma tarefa;
- construir uma TUI própria antes de validar o projeto-oficina e o instrutor CLI;
- substituir o julgamento da pessoa sobre quando consultar ajuda.

## Direção escolhida e trade-off

O formato híbrido começa apenas com **projeto-oficina + instrutor CLI**. Essa combinação oferece um ambiente seguro para repetição, feedback imediato e aderência ao setup sem assumir, no primeiro momento, a complexidade de observar o trabalho real.

A integração com a rotina poderá ser avaliada depois que o onboarding inicial demonstrar que forma memória muscular e reduz a dependência do mouse e do VS Code.

Este documento registra intenção, não uma especificação de implementação.
