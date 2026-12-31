---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Provavelmente, poucas organizações — ou nenhuma — não enfrentam dívidas técnicas. Isso pode incluir problemas de segurança não resolvidos, código legado que precisa ser atualizado ou solicitações de recursos que ficaram no backlog por falta de tempo. O agente de nuvem do GitHub Copilot foi criado para realizar tarefas como atualizar código e adicionar funcionalidades de maneira autônoma. Quando o agente conclui o trabalho, ele gera uma solicitação de pull em rascunho, pronta para revisão por uma pessoa desenvolvedora. Assim, é possível delegar tarefas tediosas, acelerar o processo de desenvolvimento e liberar pessoas desenvolvedoras para se concentrarem em atividades de maior alcance.

Neste exercício com o agente de nuvem do Copilot, você explorará:

- como personalizar o ambiente usado para gerar código;
- como garantir que as operações sejam realizadas com segurança;
- a importância de definir problemas com escopo claro;
- como atribuir problemas ao Copilot.

## Cenários

A Tailspin Toys deseja resolver parte da dívida técnica acumulada. Os contratados inicialmente responsáveis pela primeira versão do site deixaram a documentação em uma situação inadequada — ela está praticamente inexistente. Como primeiro passo, a equipe deseja que comentários de documentação TSDoc sejam adicionados a todas as funções exportadas da aplicação.

Além disso, a equipe de design está pronta para melhorar a descoberta de jogos. Ela deseja que a página de detalhes de cada jogo mostre jogos relacionados — outros títulos da mesma categoria — para que as pessoas possam continuar navegando. Não é necessário implementar uma solução totalmente aprimorada neste momento; basta que ela possa ser usada para testes de aceitação da experiência. Essa tarefa é um bloqueio, mas há outros problemas com prioridade mais alta no momento.

Ambos são exemplos de tarefas que podem rapidamente perder prioridade e são adequadas para serem atribuídas ao agente de nuvem do Copilot. O agente poderá trabalhar nelas de forma assíncrona, permitindo que a pessoa desenvolvedora se concentre em outras atividades e, depois, revise o trabalho do Copilot para garantir que tudo esteja correto.

## Apresentação do agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, assim como uma pessoa desenvolvedora faria. Como em uma colaboração humana, há várias formas de realizar o trabalho, incluindo a [atribuição de um problema do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot cria uma solicitação de pull em rascunho para acompanhar o progresso, configura um ambiente e começa a trabalhar na tarefa. Você pode acompanhar a sessão do Copilot enquanto ela está em execução ou depois da conclusão. Quando estiver pronto para revisar a solução proposta, o Copilot o mencionará na solicitação de pull.

## Importância de instruções bem definidas

Não há mágica no GitHub Copilot — não é possível pular o planejamento. Até operações aparentemente simples apresentam complexidade ao examinar suas diferentes camadas. Por isso, [defina o escopo das tarefas para o agente de nuvem do Copilot com cuidado][cloud-agent-best-practices]. Considere-o como uma pessoa programadora em dupla com IA: trabalhe por etapas, aprenda, faça experimentos e adapte-se conforme necessário. Os fundamentos do desenvolvimento de software não mudam com a IA generativa.

## Instruções personalizadas neste repositório

Os exercícios anteriores apresentaram as instruções personalizadas e como elas orientam o Copilot. Se você já trabalhou no exercício prático de instruções personalizadas, viu `.github/copilot-instructions.md` em ação. Caso contrário, este é um bom momento para dar uma rápida olhada. Antes de atribuir trabalho ao agente de nuvem do Copilot, examine em modo somente leitura os arquivos de instruções já incluídos neste repositório para observar seus efeitos posteriormente.

Abra os arquivos a seguir na interface web do GitHub do seu repositório ou em um codespace já iniciado:

- `.github/copilot-instructions.md` — revise a seção **Code standards**, especialmente as expectativas para convenções de TypeScript e comentários de documentação TSDoc.
- `.github/instructions/unit-tests.instructions.md` — observe o frontmatter `applyTo`, que define o escopo dessas instruções para arquivos `**/*.test.ts`.

Ao atribuir o problema `Code lacks documentation` ao agente de nuvem na próxima seção, observe a solicitação de pull resultante em busca de comentários TSDoc, convenções de TypeScript e cabeçalhos de comentários. Esses elementos vêm dos arquivos de instruções mostrados acima. Nós os veremos novamente ao revisar solicitações de pull em um exercício posterior.

## Configuração do ambiente de desenvolvimento para o agente de nuvem

A criação de código normalmente exige um ambiente específico e scripts de configuração para garantir que tudo esteja pronto. O mesmo vale ao atribuir tarefas ao Copilot, que executa as etapas de forma semelhante à de um engenheiro de software.

O agente de nuvem usa o [GitHub Actions][github-actions] como ambiente. É possível personalizar esse ambiente criando um [workflow especial de configuração][setup-workflow], definido em `.github/workflows/copilot-setup-steps.yml`, para ser executado antes que o agente comece o trabalho. Isso permite que ele tenha acesso às ferramentas e dependências necessárias. O workflow já foi pré-configurado para facilitar o laboratório e esta experiência de aprendizado. Ele garante acesso ao Node.js, às dependências do projeto, aos binários do navegador para testes ponta a ponta e ao banco SQLite migrado e preenchido para a única aplicação Astro:

```yaml
name: "Copilot Setup Steps"

# Permite testar as etapas a partir da guia "Actions" do repositório
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Concede apenas as permissões mínimas necessárias para cada etapa.
    permissions:
      # Para clonar o repositório como parte da configuração, por exemplo,
      # conceda acesso de leitura ao conteúdo. Caso não queira fazer isso,
      # o Copilot pode executar o processo automaticamente após as etapas.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuração de frontend / aplicação - aplicação Astro + Drizzle/libSQL
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra e prepara o banco SQLite local com dados de teste.
      - name: Set up the database
        run: npm run db:setup
```

O arquivo parece outro workflow do GitHub, mas possui alguns pontos importantes:

- Ele contém um único job chamado `copilot-setup-steps`. Esse job é executado no GitHub Actions antes o Copilot começar a trabalhar na solicitação de pull.
- Observe o gatilho `workflow_dispatch`, que permite executar o workflow manualmente pela guia **Actions** do repositório. Isso é útil para testar o workflow em vez de esperar que o Copilot o execute.

## Adição de documentação

Embora todos compreendam a importância da documentação, muitos projetos têm informações desatualizadas ou não têm documentação. Esse tipo de dívida técnica frequentemente fica sem tratamento, reduz a produtividade e dificulta a manutenção da base de código ou a integração de novas pessoas desenvolvedoras à equipe. Felizmente, o Copilot se destaca na criação de documentação, tornando este um problema adequado para atribuir ao agente de nuvem. Ele trabalhará em segundo plano para gerar a documentação necessária. Em um exercício futuro, você revisará o resultado.

1. Em uma nova guia do navegador, acesse seu repositório em github.com.
2. Selecione a guia **Issues**.
3. Selecione **New issue** para abrir a caixa de criação de problemas.
4. Selecione **Blank issue** para criar o problema em branco.
5. Defina o **Title** como `Code lacks documentation`.
6. Defina a **Description** como:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. Selecione **Create** para criar o problema.
8. À direita, selecione **Assign to Copilot** para abrir a caixa de atribuição.

  ![Atribuição do Copilot a um problema](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

  ![Detalhes da atribuição ao Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecione a guia **Pull Requests**.
11. Abra a solicitação de pull recém-gerada, que terá um título semelhante a `[WIP]: Code lacks documentation`. Se ela ainda não estiver na lista, aguarde alguns instantes e atualize a janela.
12. Depois de alguns minutos, o Copilot terá criado uma lista de tarefas.

> [!NOTE]
> A lista de tarefas do Copilot pode levar vários minutos para aparecer na solicitação de pull. Durante esse tempo, o Copilot cria o ambiente (executando o workflow mostrado anteriormente), analisa o projeto e determina a melhor abordagem para resolver o problema.

13. Revise a lista e as tarefas que serão executadas.
14. Role a linha do tempo da solicitação de pull até ver uma atualização indicando que o Copilot começou a trabalhar no problema.
15. Selecione o botão **View session**.

  ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Talvez seja necessário atualizar a janela para ver o indicador atualizado.

16. Percorra a sessão ao vivo e observe como o Copilot resolve o problema: ele explora o código, entende o estado, faz pausas para pensar e decidir o plano e cria código.

Essa etapa pode levar vários minutos. Um dos principais objetivos do agente de nuvem do Copilot é executar tarefas de forma assíncrona e liberar você para outras atividades. Aproveitaremos esse recurso atribuindo outra tarefa ao agente e, ao mesmo tempo, escrevendo código para adicionar recursos à aplicação.

## Adicionar uma seção de jogos relacionados à página de detalhes

Como vimos, uma grande vantagem do agente de nuvem do Copilot é a divisão do trabalho: você pode se concentrar em um conjunto de tarefas enquanto ele trabalha em outro. Embora adicionar uma seção de jogos relacionados para a equipe de design talvez não leve muito tempo, esse tempo pode ser usado em outras atividades. Vamos atribuir a tarefa ao agente de nuvem do Copilot.

1. Retorne ao repositório em github.com.
2. Selecione a guia **Issues**.
3. Selecione **New issue** para abrir a caixa de criação de problemas.
4. Selecione **Blank issue** para usar o modelo em branco.
5. Defina o **Title** como `Show related games on the game details page`.
6. Defina a **Description** como:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. Selecione **Create** para criar o problema.
8. À direita, selecione **Assign to Copilot** para abrir a caixa de atribuição.

  ![Atribuição do Copilot a um problema](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

Logo depois, você verá um conjunto de 👀 no primeiro comentário do problema, indicando que o Copilot está trabalhando nele.

![Emoji de olhos usado pelo Copilot para indicar que está trabalhando no problema](../../../_images/ex4-issue-eyes-emoji.png)

O Copilot está trabalhando diligentemente em sua segunda solicitação. O agente de nuvem funciona de forma semelhante a uma pessoa engenheira de software. Você não precisa monitorá-lo continuamente; basta revisá-lo ao concluir o trabalho. Agora, vamos direcionar a atenção para a criação e o uso de agentes personalizados.

## Resumo e próximos passos

Esta lição apresentou o [agente de nuvem do GitHub Copilot][copilot-agents]. Com o agente de nuvem, você pode atribuir problemas ao Copilot para execução assíncrona. É possível usar o Copilot para resolver dívidas técnicas, criar novos recursos ou migrar código de um framework para outro.

Você explorou estes conceitos:

- como personalizar o ambiente para gerar código;
- como garantir que as operações sejam realizadas com segurança;
- a importância de definir problemas com escopo claro;
- como atribuir problemas ao Copilot.

Com o agente de nuvem trabalhando em segundo plano, podemos agora criar e usar agentes personalizados. O [agente de nuvem do Copilot também pode usar servidores MCP][cloud-agent-mcp] e possui instruções personalizadas disponíveis, como vimos nos módulos anteriores.

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuir problemas do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para o workflow de configuração do agente de nuvem do Copilot][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
