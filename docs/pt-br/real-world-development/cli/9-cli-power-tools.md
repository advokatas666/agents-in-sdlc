---
title: "Lição 9 - Comandos de barra no GitHub Copilot CLI"
description: "Explore comandos de barra para gerenciar contexto, selecionar modelos, compartilhar sessões e delegar opcionalmente ao agente de nuvem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como em qualquer boa ferramenta de CLI, o GitHub Copilot CLI inclui vários comandos de barra para interação. Esses comandos expõem funcionalidades avançadas, informações internas e opções adicionais de configuração. Você já usou comandos como `/diff`, `/mcp`, `/skills`, `/agent` e `/pr`. Vamos explorar outros úteis.

Nesta lição, você:

- usará `/context` e `/compact` para entender como o Copilot gerencia o contexto da conversa;
- usará `/model` para explorar os modelos disponíveis;
- aprenderá como `/share` pode exportar ou compartilhar uma sessão;
- explorará comandos opcionais para trabalho paralelo, worktrees e delegação ao agente de nuvem.

## Cenário

Você concluiu o fluxo principal do CLI. Agora vamos analisar mais algumas capacidades: gerenciamento de contexto, troca de modelos, compartilhamento de sessões e delegação opcional ao [agente de nuvem do Copilot][about-cloud-agent].

## Explorar o contexto do Copilot CLI

Ao trabalhar em tarefas maiores ou mais complexas, você pode atingir o limite máximo da janela de contexto do modelo. O Copilot CLI compacta automaticamente a conversa quando necessário, e você pode examiná-la ou compactá-la com comandos de barra.

1. Retorne ao Codespace e, se o Copilot CLI não estiver aberto, inicie-o na raiz do repositório.
2. Digite:

   ```plaintext
   /context
   ```

3. Observe o modelo, o uso atual de tokens e como o contexto é dividido entre instruções do sistema, ferramentas, mensagens e espaço livre.
4. Compacte a conversa:

   ```plaintext
   /compact
   ```

5. Digite `/context` novamente e compare o resultado. Talvez não haja uma alteração grande se a conversa já for pequena.

> [!NOTE]
> O Copilot CLI compacta automaticamente o contexto quando a janela se aproxima do limite. Use `/compact` quando quiser escolher o momento. Use `/clear` ou `/new` ao mudar para uma tarefa não relacionada e desejar uma conversa limpa.

## Escolher seu modelo

Modelos diferentes têm diferentes pontos fortes, e pessoas desenvolvedoras também têm preferências diferentes. O Copilot CLI permite listar e selecionar o modelo a ser usado.

1. Digite:

   ```plaintext
   /model
   ```

2. Explore os modelos disponíveis e as informações de uso.
3. Mantenha o modelo atual, selecione outro ou pressione <kbd>Esc</kbd> para fechar a lista.

## Compartilhar uma sessão

Trabalhar em equipe e compartilhar aprendizados ajuda todas as pessoas a melhorar o uso das ferramentas de IA. O comando `/share` pode exportar uma sessão para um arquivo Markdown ou HTML, criar um link compartilhável ou publicar um gist do GitHub.

1. Digite `/help` e revise as opções de `/share` disponíveis em sua versão instalada.
2. Se quiser compartilhar esta sessão, escolha o destino adequado às suas necessidades, como `/share file` para exportação local em Markdown.
3. Revise o conteúdo exportado antes de enviá-lo a alguém ou publicá-lo. Exportações de sessão podem incluir prompts, respostas e detalhes do projeto.

A publicação de um link ou gist é opcional. Não publique conteúdo do repositório ou da conversa que sua equipe não pretenda compartilhar.

## Opcional: expandir ou delegar

O workshop principal está concluído. O Copilot CLI também oferece comandos para tarefas maiores:

- `/fleet` pode dividir subtarefas independentes entre subagentes e executá-las em paralelo;
- `/worktree` pode criar um worktree Git isolado para uma tarefa separada;
- `/delegate` pode enviar uma tarefa ao agente de nuvem do Copilot, que trabalha de forma assíncrona e pode abrir uma solicitação de pull.

Esses comandos são opcionais porque podem criar worktrees adicionais ou trabalho remoto. Antes de usá-los, inicie uma tarefa nova e bem definida e revise o resultado pelo fluxo normal. Para aprofundar o trabalho assíncrono com agentes, continue com o [workshop do agente de nuvem][cloud-workshop].

## Resumo e próximos passos

Usar comandos de barra no Copilot CLI permite configurá-lo, compartilhar sessões e entender o que acontece nos bastidores. Nesta lição, você:

- usou `/context` e `/compact` para entender como o Copilot gerencia o contexto da conversa;
- usou `/model` para explorar os modelos disponíveis;
- aprendeu como `/share` pode exportar ou compartilhar uma sessão;
- explorou comandos opcionais para trabalho paralelo, worktrees e delegação ao agente de nuvem.

Há mais comandos de barra disponíveis para explorar com o Copilot CLI. Vamos concluir o percurso [revisando o que aprendemos][next-lesson] e indicando próximos passos.

## Recursos

- [Referência de comandos do Copilot CLI][cli-reference]
- [Gerenciamento de contexto no Copilot CLI][context-management]
- [Sobre o agente de nuvem do Copilot][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
