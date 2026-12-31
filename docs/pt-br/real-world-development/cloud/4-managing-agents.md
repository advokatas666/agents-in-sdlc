---
title: "Exercício 4 - Monitoramento e gerenciamento de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos últimos exercícios, você pediu ao agente de nuvem do Copilot que assumisse três tarefas separadas para melhorar a experiência do usuário e adicionar funcionalidades. Embora o agente de nuvem tenha sido criado para operar de forma assíncrona e autônoma, a capacidade de monitorar essas tarefas continua importante.

Há várias ferramentas disponíveis para gerenciar tarefas atribuídas ao agente de nuvem, incluindo a [página de agentes][agents-page] no GitHub.com. Nesse centro de controle, você pode ver todas as tarefas de agentes com solicitações de pull abertas. É possível explorar as operações realizadas e até orientar uma sessão em andamento para ajudar a direcionar o trabalho.

Nesta lição, você:

- explorará a página de agentes para monitorar tarefas do agente de nuvem;
- orientará uma sessão em andamento para solicitar funcionalidade adicional.

## Cenário

Depois de atribuir ao agente a tarefa de criar um modo de alto contraste, a equipe decidiu que seria conveniente adicionar um modo claro. Como o trabalho já estava em andamento para atualizar o estilo do site e adicionar controles de alternância, parecia lógico incluir essa funcionalidade. Você deseja orientar o trabalho do agente para que ele adicione o modo claro além do modo de alto contraste.

## Revisar as tarefas do agente de nuvem do Copilot

Vamos verificar o estado atual de todas as tarefas atribuídas ao agente de nuvem do Copilot.

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel esquerdo. Você deverá ver as tarefas atribuídas ao Copilot, incluindo:
    - atualização da documentação da base de código;
    - geração de APIs para modificar jogos;
    - adição de um modo de alto contraste ao site.
3. Selecione uma das tarefas em execução. Revise as tarefas realizadas pelo Copilot. Elas podem incluir:
    - criação de um checkout do código no repositório;
    - criação do ambiente de trabalho do Copilot;
    - configuração de servidores MCP;
    - execução de várias etapas para concluir a tarefa atribuída.

> [!NOTE]
> As etapas exibidas podem variar de acordo com o estado do trabalho do Copilot e com a abordagem adotada.

4. Observe também o painel de solicitações de pull à direita. Ele permite ver a solicitação de pull e os arquivos alterados para facilitar o monitoramento.

## Orientar o agente de nuvem

Agora que você viu as tarefas ativas, vamos pedir ao Copilot que inclua o controle de modo claro enquanto ele trabalha no modo de alto contraste.

1. Selecione a sessão relacionada à adição do modo de alto contraste. O título exato varia de acordo com o nome escolhido pelo Copilot e com o estado atual do trabalho.

    ![Sessão de acessibilidade no centro de controle](../../../_images/ex6-accessibility-session.png)

2. Observe a sessão por alguns minutos, até ela indicar que concluiu a configuração e iniciou o trabalho. Esse estado será evidente por mensagens semelhantes às mostradas abaixo.
3. Na caixa de diálogo **Steer active session while Copilot is working**, adicione o seguinte prompt:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Captura de tela da tarefa do agente de nuvem na página de agentes, com a caixa de diálogo de orientação ativa destacada](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece o prompt e o incorpora ao fluxo de trabalho.

## Deixe o Copilot concluir o trabalho

Como antes, o Copilot começará a trabalhar na tarefa atualizada e incorporará o novo pedido ao fluxo depois de concluir a etapa específica em que estava trabalhando quando você enviou a mensagem.

Como antes, isso levará alguns minutos. Aproveite esse tempo para fazer uma pausa e refletir sobre tudo o que aprendeu e explorou.

## Resumo e próximos passos

Esta lição apresentou a página de agentes do Copilot, seu centro central para monitorar e orientar tarefas do agente de nuvem do GitHub Copilot. Com esse centro de controle, você pode acompanhar todas as tarefas ativas e concluídas, revisar o trabalho realizado e até redirecionar tarefas em andamento para ajustar o escopo ou fornecer orientação adicional.

Você explorou estes conceitos:

- como usar o centro de controle e a página de agentes para monitorar tarefas do agente de nuvem;
- como redirecionar uma sessão em andamento para solicitar funcionalidade adicional.

Com o Copilot concluindo o trabalho nos recursos de acessibilidade, podemos agora direcionar nossa atenção para [iterar nas solicitações de pull criadas pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iteração no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
