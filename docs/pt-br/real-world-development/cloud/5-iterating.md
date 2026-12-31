---
title: "Exercício 5: Iteração no trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciamento de agentes][previous-lesson] |
|:--|

## Revisão do trabalho

Durante este laboratório, você trabalhou com o GitHub Copilot em várias tarefas voltadas a melhorar a experiência do usuário e adicionar funcionalidades. Você pediu ao Copilot que adicionasse documentação ao código, criasse o recurso de jogos relacionados para a equipe de design iterar e implementasse recursos de acessibilidade, incluindo controles de modo de alto contraste e modo claro. Vamos explorar as alterações no código e, se necessário, fornecer feedback ao Copilot para aprimorar o trabalho.

### Cenário

Como foi destacado várias vezes, os fundamentos do design de software e do DevOps não mudam com a adoção da IA generativa. Sempre devemos revisar o código gerado e seguir nosso processo normal de DevOps. Com isso em mente, vamos revisar as sugestões do GitHub Copilot para criar a documentação, o recurso de jogos relacionados e os recursos de acessibilidade antes de habilitar a revisão para o restante da equipe.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem executa as tarefas de forma assíncrona e sem supervisão direta, algumas restrições de segurança foram estabelecidas para manter tudo seguro. Elas incluem:

- O Copilot tem acesso somente leitura ao repositório e acesso de escrita **somente** ao branch que utilizará para o código.
- O agente de nuvem é executado no GitHub Actions, em um ambiente separado e temporário.
- Os workflows do GitHub Actions exigem aprovação de uma pessoa antes da execução.
- [O acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), inclusive servidores MCP.

## Revisão da documentação gerada

Vamos começar explorando a primeira solicitação de pull gerada pelo agente de nuvem do GitHub Copilot — a adição de documentação ao código. Você realizará esta tarefa pela interface padrão de solicitações de pull no GitHub.com.

> [!NOTE]
> Ao explorar a solicitação de pull, talvez você veja um aviso informando que o GitHub Copilot foi bloqueado por um firewall. Isso **é esperado**, pois o Copilot tem acesso limitado a recursos externos por padrão, inclusive chamadas a servidores MCP externos. Se desejar, você pode [personalizar ou desativar o firewall do agente de nuvem do Copilot][agent-firewall].

1. Retorne ao repositório em github.com.
2. Selecione **Pull Requests** para abrir a lista de solicitações de pull.
3. Abra a solicitação de pull com um título semelhante a **Add missing documentation** ou outro título mais completo.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, a solicitação de pull terá a marca **[WIP]**. Nesse caso, aguarde o Copilot concluir o trabalho. Isso pode levar alguns minutos; use esse tempo para fazer uma pausa ou refletir sobre o que aprendeu até aqui.

4. Quando a solicitação estiver pronta, selecione a guia **Files changed** e revise as alterações.

    ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

5. Explore o código recém-atualizado, incluindo os novos comentários de documentação TSDoc e outra documentação. As alterações exatas podem variar.

    Ao examinar as alterações, procure comentários TSDoc, convenções de TypeScript e cabeçalhos de comentários. Eles vêm dos arquivos de instruções personalizados que você revisou no início do Exercício 2.

6. Depois de revisar as atualizações e confirmar que estão corretas, retorne à guia **Conversation** e role até a parte inferior.
7. Você verá um indicador de que alguns workflows aguardam aprovação.
8. Se houver workflows aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

9. Os workflows passarão para a fila de verificações da solicitação de pull. Se estiver tudo certo, as verificações do projeto passarão para a única aplicação Astro. Essa etapa pode levar alguns minutos.

## Solicitar alterações ao GitHub Copilot

Trabalhar com o Copilot em uma solicitação de pull não é uma via de mão única. Você também pode mencionar o Copilot em comentários — como faria com outras pessoas da equipe — na solicitação de pull ou em comentários dentro do código. O Copilot detectará esses comentários e iniciará uma nova sessão para resolvê-los. Como os resultados não são determinísticos, não fornecemos texto prescritivo sobre o que solicitar. Algumas ideias de alterações incluem:

- Adicionar cabeçalhos de comentário no início de cada arquivo de código, com uma breve descrição do que ele faz.
- Adicionar comentários de documentação TSDoc aos arquivos TypeScript e Astro.
- Criar um README que descreva a estrutura da aplicação Astro.

1. Adicione um comentário solicitando uma alteração na documentação gerada e mencione **@copilot**, como faria com qualquer outro usuário. Use uma das ideias acima ou sugira outra melhoria de documentação para a base de código.
2. Selecione **View Session** para acompanhar o trabalho do Copilot. Observe como ele inicia uma nova sessão para aplicar as alterações.
3. Selecione **Back to pull request** para retornar à solicitação de pull.

    ![Retornar à solicitação de pull](../../../_images/ex7-back-to-pr.png)

4. Depois que o Copilot concluir as alterações, um novo commit aparecerá na solicitação de pull.
5. Selecione a guia **Files changed** para revisar as alterações.

Continue iterando até ficar satisfeito. Quando estiver pronto, converta a solicitação de pull de rascunho para pronta e mescle-a no branch principal.

![Converter solicitação de pull em pronta](../../../_images/ex7-ready-for-review.png)

## Revisar o recurso de jogos relacionados

Vamos retornar à solicitação de pull criada pelo Copilot para resolver o problema que mostra jogos relacionados na página de detalhes.

1. Retorne ao repositório no GitHub.com.
2. Selecione a guia **Pull Requests**.
3. Selecione a solicitação de pull cujo título seja semelhante a **Show related games on the game details page**.
4. Selecione a guia **Files changed** para revisar o código gerado.
5. Depois de revisar as atualizações e confirmar que estão corretas, retorne à guia **Conversation** e role até a parte inferior.
6. Você verá um indicador de que alguns workflows aguardam aprovação.
7. Se houver workflows aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

8. Os workflows passarão para a fila de verificações da solicitação de pull. Se estiver tudo certo, as verificações do projeto passarão para a aplicação Astro. Essa etapa pode levar alguns minutos.
9. **Opcional:** você pode mudar para esse branch no Codespace e testar manualmente o recurso de jogos relacionados. Acesse o Codespace, abra o terminal e execute os comandos a seguir (substitua `<branch-name>` pelo nome do branch criado pelo Copilot, por exemplo **copilot/fix-8**):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

O Copilot criou o recurso de jogos relacionados. Assim como antes, você pode trabalhar iterativamente com o agente de nuvem solicitando alterações. Por exemplo, você pode pedir ao Copilot que ajuste quantos jogos relacionados são exibidos ou que adicione cabeçalhos de comentários e comentários TSDoc (lembre-se de que esse problema foi atribuído **antes** da atualização das instruções personalizadas). Como antes, faça essas solicitações em um novo comentário na guia **Conversation**. O Copilot detectará o comentário e iniciará uma nova sessão.

## Revisar os recursos de acessibilidade

Por fim, vamos revisar os recursos de acessibilidade implementados pelo agente personalizado de acessibilidade. Esta solicitação de pull deve incluir o modo de alto contraste atribuído no Exercício 3 e o modo claro solicitado no centro de controle no Exercício 4.

1. Retorne ao repositório no GitHub.com.
2. Selecione a guia **Pull Requests**.
3. Selecione a solicitação de pull cujo título seja semelhante a **Add high contrast mode to website**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, a solicitação de pull terá a marca **[WIP]**. Nesse caso, aguarde o Copilot concluir o trabalho.

4. Selecione a guia **Files changed** para revisar o código gerado.
5. Revise a implementação, prestando atenção especial a:
   - componentes de interface de alternância entre modos;
   - uso do armazenamento local para persistir preferências do usuário;
   - alterações em CSS ou estilo dos modos de alto contraste e claro;
   - atributos de acessibilidade (rótulos ARIA, navegação por teclado etc.);
   - código JavaScript/TypeScript que gerencia a alternância de modos.

6. Depois de revisar as atualizações e confirmar que estão corretas, retorne à guia **Conversation** e role até a parte inferior.
7. Você verá um indicador de que alguns workflows aguardam aprovação.
8. Se houver workflows aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

9. Os workflows passarão para a fila de verificações da solicitação de pull. Se estiver tudo certo, as verificações do projeto passarão para a aplicação Astro. Essa etapa pode levar alguns minutos.
10. **Opcional:** você pode mudar para esse branch no Codespace e testar manualmente os recursos de acessibilidade. Acesse o Codespace, abra o terminal e execute os comandos a seguir (substitua `<branch-name>` pelo nome do branch criado pelo Copilot):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Em seguida, inicie a aplicação e teste os controles de modo de alto contraste e claro no navegador para confirmar que funcionam como esperado e permanecem ativos após o recarregamento da página.

Observe como o agente personalizado de acessibilidade orientou o Copilot a implementar esses recursos seguindo práticas recomendadas de acessibilidade. Se identificar alguma preocupação ou oportunidade de melhoria, mencione **@copilot** em um comentário para solicitar alterações, como fez nas solicitações de pull anteriores.

## Exercício opcional — continue delegando

O agente de nuvem funciona melhor quando você pode entregar itens reais do backlog e direcionar a atenção para outras atividades. Para criar o hábito, registre alguns problemas adicionais no repositório e atribua-os ao Copilot. Algumas ideias:

- Criar um formulário de interesse de apoiadores na página de detalhes do jogo.
- Implementar paginação na lista de jogos.
- Adicionar validação de entrada e tratamento de erros aos helpers de acesso a dados.

## Resumo

Você concluiu o percurso do agente de nuvem. Ao longo destas lições, você:

- **inspecionou os arquivos de instruções personalizados fornecidos por este repositório** para observar seus efeitos no resultado do agente de nuvem;
- **atribuiu problemas ao agente de nuvem do Copilot** e acompanhou a configuração do ambiente, o planejamento e a execução assíncrona;
- **criou e usou um agente personalizado** para acessibilidade, adicionando controles de modo de alto contraste e claro;
- **usou a página de agentes do Copilot como centro de controle** para monitorar e orientar a sessão de acessibilidade durante a execução;
- **reviu e iterou nas solicitações de pull do agente de nuvem**, mencionando `@copilot` para solicitar alterações e aprovando workflows.

## Revisão e próximos passos

Você concluiu o percurso do agente de nuvem. Se quiser continuar explorando, os outros percursos complementam o que você praticou aqui:

- 🖥️ **[Percurso do VS Code](../../vscode/)** — explore o modo agente do Copilot Chat e a integração MCP diretamente no IDE.
- 💻 **[Percurso do CLI](../../cli/)** — realize duas alterações revisadas no terminal com os modos Plano e Autopilot, skills de agentes, um agente personalizado de QA, Playwright MCP, Agent Merge e uma conexão opcional de `/delegate` com o agente de nuvem.

No seu repositório, experimente estas próximas etapas:

- atribua ao agente de nuvem um problema de refatoração ou cobertura de testes;
- crie um agente personalizado para outra área;
- configure `copilot-setup-steps.yml` para outra pilha de tecnologias.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir problemas do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para o workflow de configuração do agente de nuvem][cloud-agent-best-practices]
- [Configuração do firewall do agente de nuvem do Copilot][agent-firewall]

---

| [← Lição anterior: Gerenciamento de agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
