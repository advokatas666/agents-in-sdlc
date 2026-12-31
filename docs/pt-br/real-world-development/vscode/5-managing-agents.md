---
title: "Exercício 5 - Monitoramento e gerenciamento de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

Ao colocar o GitHub Copilot no modo agente, ele trabalha de forma autônoma: explora a base de código, propõe alterações, edita arquivos e executa comandos. Como esse trabalho acontece na sua máquina em tempo real, o Copilot Chat no VS Code mostra cada chamada de ferramenta e cada edição de arquivo à medida que elas acontecem. Você pode revisar cada diff em linha, aceitar ou rejeitar alterações individuais e orientar a conversa com prompts adicionais para aprimorar ou ampliar o trabalho sem sair do editor.

Neste exercício, você:

- monitorará o trabalho do agente de acessibilidade em tempo real;
- revisará e aceitará as edições propostas;
- orientará o agente durante a sessão para adicionar um controle de modo claro junto ao modo de alto contraste.

## Cenário

O agente personalizado de acessibilidade usado no [Exercício 4][previous-lesson] está implementando o modo de alto contraste. Enquanto o trabalho está em andamento, a equipe de design fez uma solicitação adicional: gostaria de um controle de modo claro para pessoas que consideram o tema padrão muito escuro. Em vez de iniciar uma nova conversa do zero, você orientará a sessão existente para ampliar o trabalho.

## Monitorar o progresso do Copilot

A visualização do Copilot Chat mostra cada etapa executada pelo agente: arquivos explorados, comandos executados e edições propostas. Cada edição aparece em linha no chat, com um diff e controles **Keep** / **Undo**.

1. Retorne à visualização do Copilot Chat do Exercício 4.
2. Enquanto o agente trabalha, role o chat para acompanhar as chamadas de ferramentas. Você verá leituras de arquivos, edições e comandos de terminal que exigem execução.
3. Quando o agente propor uma edição de arquivo, o diff aparecerá em linha:
    - Selecione **Keep** para aceitar a alteração.
    - Selecione **Undo** para reverter a alteração e permitir que o agente faça outra tentativa.
4. Você também pode abrir o indicador **Files changed** no topo do chat para ver todo o conjunto de arquivos modificado pelo agente durante esta sessão.

> [!NOTE]
> Se uma chamada de ferramenta solicitar autorização — por exemplo, para executar um comando de terminal — o agente será pausado e mostrará um prompt **Allow**. Aprove apenas os comandos que você considera seguros.

5. Aguarde o agente concluir a implementação do modo de alto contraste. Você deverá ver uma mensagem final resumindo as alterações realizadas.

## Orientar o agente para adicionar o modo claro

Agora que o modo de alto contraste está implementado, você ampliará a conversa para adicionar um controle de modo claro. Como a sessão continuará no mesmo chat, o agente manterá todo o contexto do trabalho anterior, incluindo os componentes alterados, a abordagem de estilo e o padrão de armazenamento local.

1. Na entrada do Copilot Chat, envie este prompt de acompanhamento:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. O agente continuará de onde parou, explorará as alterações já feitas e proporá adições para o modo claro.
3. Revise cada nova edição à medida que ela aparecer, como fez com o modo de alto contraste. Use **Keep** ou **Undo** em cada diff.
4. Se o agente seguir uma direção indesejada — por exemplo, tentar refatorar o controle de modo de uma forma inadequada — interrompa-o com o botão **Stop** ao lado da entrada do chat e envie uma mensagem de esclarecimento.

> [!TIP]
> Orientar uma sessão em andamento é mais rápido do que começar do zero. Use prompts de acompanhamento para solicitar ajustes (“simplifique o CSS — use variáveis CSS em vez de duplicar seletores”), corrigir o rumo (“não adicione um terceiro controle; integre o modo claro ao painel de configurações existente”) ou ampliar o escopo (“adicione também atalhos de teclado aos dois controles”).

## Revisar o conjunto de trabalho

Antes de fazer o commit, revise rapidamente tudo o que o agente alterou.

1. Abra a visualização **Source Control** no VS Code.
2. Revise a lista completa de arquivos alterados. Você deverá ver atualizações em componentes Astro, estilos e testes relacionados.
3. Abra alguns arquivos alterados e examine os diffs. Confirme que os padrões de acessibilidade definidos pelo agente personalizado estão presentes: atributos ARIA, navegação por teclado, HTML semântico e persistência por meio do armazenamento local.
4. Quando estiver satisfeito, prepare e faça o commit das alterações pelo painel Source Control. Você as publicará na [próxima lição][next-lesson].

## Resumo e próximos passos

Você usou o modo agente do Copilot Chat para monitorar e orientar uma sessão em andamento, revisando cada edição conforme ela aparecia, aceitando ou rejeitando alterações e enviando prompts de acompanhamento para ampliar o trabalho sem perder o contexto.

Nesta lição, você explorou:

- como monitorar o trabalho de um agente em tempo real;
- como aceitar ou rejeitar edições individuais de arquivos;
- como orientar uma sessão em andamento com prompts de acompanhamento.

Na [próxima lição][next-lesson], você publicará o trabalho de acessibilidade como solicitação de pull e revisará as alterações produzidas pelo agente personalizado local ao longo do laboratório.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo agente][agent-mode]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iteração no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
