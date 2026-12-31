---
title: "Exercício 3 - Testar o recurso com o servidor Playwright MCP"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Modo agente][previous-lesson] · [Próxima lição: Agentes personalizados →][next-lesson]

Você acabou de criar o recurso de filtragem com o modo agente. Antes de abrir uma solicitação de pull, deve confirmar que ele realmente funciona no navegador. Em vez de navegar pela aplicação manualmente, você conectará o **servidor Playwright MCP** e permitirá que o Copilot controle um navegador real para testar o recurso — depois, publicará o branch e abrirá a solicitação de pull.

Neste exercício, você:

- aprenderá o que é Model Context Protocol (MCP) e como servidores MCP ampliam o Copilot com novas ferramentas;
- adicionará o servidor Playwright MCP ao workspace;
- pedirá ao Copilot que o use para testar manualmente o recurso de filtragem em um navegador;
- publicará o branch e abrirá uma solicitação de pull para o trabalho de filtragem.

## O que é Model Context Protocol (MCP)?

O modo agente se torna muito mais poderoso quando pode ir além do editor. Model Context Protocol (MCP) é o mecanismo usado pelo Copilot: é um padrão que permite ao agente conversar com ferramentas e serviços externos.

![Diagrama mostrando o funcionamento interno do modo agente e como ele interage com contexto, LLM e ferramentas — incluindo ferramentas fornecidas por servidores MCP e extensões do VS Code](../../../_images/ex1-mcp-diagram.png)

O [Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) oferece aos agentes de IA uma forma de se comunicar com ferramentas e serviços externos. Ao usar MCP, esses agentes podem conversar em tempo real com ferramentas e serviços externos. Isso permite acessar informações atualizadas (por meio de resources) e realizar ações em seu nome (por meio de tools).

Essas ferramentas e recursos são acessados por meio de um servidor MCP, que atua como ponte entre o agente de IA e os serviços externos. O servidor MCP é responsável por gerenciar a comunicação entre o agente e as ferramentas externas, como APIs existentes ou ferramentas locais, incluindo pacotes npm. Cada servidor MCP representa um conjunto diferente de ferramentas e recursos que o agente pode acessar.

Alguns servidores MCP populares são:

- **[Servidor MCP do GitHub](https://github.com/github/github-mcp-server)**: fornece acesso a APIs para gerenciar repositórios, problemas e solicitações de pull no GitHub.
- **[Servidor MCP do Playwright](https://github.com/microsoft/playwright-mcp)**: oferece automação de navegador com Playwright, permitindo navegar em páginas, preencher formulários e selecionar elementos.

Há muitos outros servidores MCP disponíveis. O GitHub mantém um [registro MCP](https://github.com/mcp) para melhorar a descoberta e as contribuições ao ecossistema.

> [!CAUTION]
> Em relação à segurança, trate servidores MCP como qualquer outra dependência do projeto. Antes de usar um servidor MCP, revise cuidadosamente seu código-fonte, confira a publicação da pessoa ou organização responsável e considere as implicações de segurança. Use apenas servidores MCP confiáveis e tenha cautela ao conceder acesso a recursos ou operações sensíveis.

## Revisar a configuração do MCP

O arquivo `.vscode/mcp.json` configura os servidores MCP disponíveis neste workspace do VS Code.

1. Abra `.vscode/mcp.json` no codespace.
2. Você deverá ver um servidor `github` já configurado:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

Esta entrada `github` acompanha o modelo do projeto, razão pela qual o Copilot conseguiu ler o backlog de problemas no exercício anterior. Ela usa o [servidor MCP remoto do GitHub][remote-github-mcp-server]; não há nada para instalar localmente. O VS Code se conecta por HTTP e solicita autenticação no GitHub na primeira vez que o Copilot usa uma de suas ferramentas.

## Adicionar o servidor MCP do Playwright

Agora você adicionará um segundo servidor. O [servidor MCP do Playwright][playwright-mcp-server] fornece ao Copilot um navegador que ele pode controlar — exatamente o necessário para testar o recurso.

1. Em `.vscode/mcp.json`, adicione uma entrada `playwright` ao lado de `github` para que o arquivo fique assim:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. Salve o arquivo.

Diferentemente do servidor remoto `github`, `playwright` é um servidor **local**: o VS Code o inicia na máquina executando `npx @playwright/mcp@latest`. A opção `--headless` faz o Playwright executar o navegador sem uma janela visível, o que é necessário em um codespace sem área de trabalho gráfica.

> [!NOTE]
> O projeto Tailspin Toys já usa Playwright para testes ponta a ponta, portanto o navegador necessário já costuma estar instalado. Se o Copilot informar que falta um navegador, peça que execute `npx playwright install chromium` e tente novamente.

## Iniciar e autorizar o servidor

O VS Code inicia servidores MCP **sob demanda** — na primeira vez que o Copilot precisar das ferramentas de um servidor, o VS Code o inicia e solicita sua confirmação de confiança.

1. Em `.vscode/mcp.json`, uma ação **Start** aparece acima da entrada `playwright`. Selecione-a para iniciar o servidor agora e confirmar que a configuração está correta.
2. Se o VS Code pedir que você confirme que confia no servidor, revise a configuração e escolha confiar para que o servidor possa iniciar.

Iniciar manualmente é opcional. Se você pular esta etapa, o VS Code iniciará o servidor — e solicitará confiança — na primeira vez que o Copilot precisar das ferramentas na próxima etapa.

## Testar o recurso de filtragem

O [servidor MCP do Playwright][playwright-mcp-server] fornece ao Copilot um navegador real. Em vez de você navegar pela aplicação para verificar o trabalho, o agente pode abrir uma página, navegar, aplicar filtros e informar o resultado, resumindo o que observou. É a maneira mais rápida de confirmar que um recurso funciona como esperado sem sair da conversa.

Nos bastidores, o servidor MCP do Playwright trabalha a partir da [árvore de acessibilidade][playwright-mcp-server] da página, não de capturas de tela. Isso significa que o agente analisa elementos estruturados e rotulados — botões, links e itens de lista — da mesma forma que tecnologias assistivas fazem. Assim, uma rápida verificação funcional também funciona como uma análise básica de acessibilidade.

Com o servidor conectado e a aplicação em execução, peça ao Copilot que exercite o recurso de filtragem recém-criado:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

O Copilot iniciará um navegador pelo servidor MCP do Playwright, percorrerá cada etapa e informará o que encontrou. Compare o resumo com os critérios de aceitação no problema. Se algo estiver incorreto, faça perguntas adicionais ou peça ao agente que corrija o código antes de abrir a solicitação de pull.

> [!NOTE]
> A aplicação precisa estar em execução em `http://localhost:4321` para este teste. Se tiver parado o servidor de desenvolvimento, reinicie-o antes de enviar o prompt. Na primeira vez que o Copilot usar o servidor MCP do Playwright, talvez seja necessário baixar um navegador. Nesse caso, peça que execute `npx playwright install chromium` e tente novamente.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publicar o branch e criar uma solicitação de pull

Agora que você confirmou que o recurso funciona, está pronto para abrir uma solicitação de pull para que a equipe possa revisá-la. O primeiro passo é publicar o branch `filtering-vscode`.

1. Acesse o painel **Source Control** no codespace e revise as alterações feitas pelo Copilot.
2. Prepare as alterações selecionando o ícone **+**.
3. Gere uma mensagem de commit usando o botão **Sparkle**.

   ![Captura de tela do painel Source Control mostrando as alterações realizadas](../../../_images/ex3-source-control-changes.png)

4. Selecione **Publish** para enviar o branch ao repositório.

## Criar a solicitação de pull

Há várias formas de criar uma solicitação de pull, incluindo pelo github.com e pela interface de linha de comando (CLI) do GitHub. Como você já está trabalhando com o GitHub Copilot, vamos permitir que ele crie a solicitação de pull. O Copilot pode encontrar o problema relacionado e associar a solicitação a ele.

1. Acesse o painel Copilot Chat e selecione **New Chat** para iniciar uma nova sessão.
2. Confirme que **Agent** está selecionado no seletor de agentes para que o Copilot possa usar as ferramentas do GitHub.
3. Peça ao Copilot que crie uma solicitação de pull:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Quando solicitado, selecione **Continue** para permitir que o Copilot realize as tarefas necessárias para obter informações e executar operações. Na primeira vez que usar uma ferramenta do GitHub, talvez seja solicitado que você autentique no GitHub. Siga as instruções para permitir o acesso.
5. Observe o Copilot procurar entre os problemas, encontrar o correto e criar a solicitação de pull.
6. Selecione o link gerado pelo Copilot para revisar a solicitação de pull, mas **não a mescle ainda**.

## Resumo e próximos passos

Parabéns. Neste exercício, você:

- aprendeu o que é Model Context Protocol (MCP) e como servidores MCP ampliam o Copilot com novas ferramentas;
- adicionou o servidor Playwright MCP ao workspace;
- usou o servidor para testar manualmente o recurso de filtragem no navegador antes da entrega;
- publicou o branch e abriu uma solicitação de pull para o trabalho de filtragem.

Você usou um servidor MCP para **testar** um recurso — mas MCP é apenas uma forma de ampliar o Copilot. A seguir, vamos [criar um agente personalizado][next-lesson] para simplificar tarefas focadas, como revisões de acessibilidade.

## Recursos

- [O que é MCP e por que todos estão falando dele?][mcp-blog-post]
- [Servidor Microsoft Playwright MCP][playwright-mcp-server]
- [Servidor MCP do GitHub][github-mcp-server]
- [Registro MCP do GitHub][mcp-registry]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
