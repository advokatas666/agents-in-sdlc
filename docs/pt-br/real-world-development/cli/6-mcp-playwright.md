---
title: "Lição 6 - Valide a funcionalidade com Playwright MCP"
description: "Inspecione ou configure o Playwright MCP no Copilot CLI e use-o para explorar o recurso de filtragem em um navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como já destacamos, escrever código não é apenas escrever código. Precisamos trabalhar com dados, serviços externos e disponibilizar automações adicionais ao Copilot. É nesse ponto que os servidores MCP entram em ação. Eles permitem que o Copilot vá além do que está integrado ao CLI e obtenha mais ferramentas e serviços.

Nesta lição, você:

- entenderá o que é Model Context Protocol (MCP) e como o Copilot CLI o usa;
- adicionará o servidor Playwright MCP caso ainda não esteja disponível;
- pedirá ao agente que controle um navegador e explore o recurso de filtragem.

## Cenário

Embora testes unitários e ponta a ponta sejam importantes, a validação de atualizações na interface exige interagir diretamente com ela. Você deseja permitir que o Copilot use o site como uma pessoa usuária faria, automatizando ainda mais as verificações e aumentando a confiança de que as alterações funcionam como esperado.

## O que é Model Context Protocol (MCP)?

O [Model Context Protocol (MCP)][mcp-blog-post] oferece aos agentes de IA uma forma de se comunicar com ferramentas e serviços externos. Ao usar MCP, os agentes podem se comunicar em tempo real com ferramentas e serviços externos. Assim, eles podem acessar informações atualizadas e realizar ações em seu nome.

Essas ferramentas e recursos são acessados por meio de um servidor MCP, que atua como ponte entre o agente de IA e os serviços externos. Cada servidor MCP representa um conjunto diferente de ferramentas e recursos que o agente pode acessar.

Alguns servidores MCP populares são:

- **[Servidor MCP do GitHub][github-mcp]**: fornece acesso às APIs para gerenciar repositórios, problemas e solicitações de pull no GitHub.
- **[Servidor MCP do Playwright][playwright-mcp-server]**: oferece recursos de automação de navegador com Playwright.

Há muitos outros servidores MCP disponíveis. O GitHub mantém um [registro MCP][mcp-registry] para facilitar a descoberta e contribuir com o ecossistema.

> [!CAUTION]
> Trate servidores MCP como qualquer outra dependência do projeto. Antes de usar um deles, revise o código-fonte, confira a publicação da pessoa ou organização responsável e considere as implicações de segurança.

## Adicionar o servidor MCP do Playwright

Se o servidor MCP do Playwright ainda não estiver disponível, adicione-o para que o Copilot possa interagir com o site como uma pessoa usuária.

> [!NOTE]
> Se o Playwright MCP já estiver configurado no Copilot CLI, pule estas etapas e continue na próxima seção.

1. Retorne ao Codespace.
2. Abra a caixa de diálogo para adicionar um servidor MCP digitando o seguinte comando no Copilot CLI:

   ```plaintext
   /mcp add
   ```

3. Em name, digite `playwright` e pressione <kbd>Tab</kbd>.
4. Confirme o tipo de servidor **STDIO** pressionando <kbd>Enter</kbd> e, depois, pressione <kbd>Tab</kbd>.
5. Cole o seguinte na caixa de diálogo **Command**:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Pressione <kbd>Control</kbd>+<kbd>S</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para salvar o novo servidor MCP.
7. Pressione <kbd>Esc</kbd> para sair da caixa de diálogo MCP.

## Pedir ao Copilot que explore o recurso pelo Playwright

Antes, você confirmou manualmente que a funcionalidade se comportava como esperado. Agora vamos usar o servidor MCP do Playwright disponível no Copilot para fazer o mesmo.

1. Use o seguinte prompt para instruir o Copilot a usar o Playwright MCP e validar a funcionalidade:

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Você não precisa informar explicitamente ao Copilot que use o servidor MCP, pois ele normalmente o identifica por conta própria. Ainda assim, como você sabe qual ferramenta deve usar, orientar o Copilot não é uma má ideia: isso ajuda a manter resultados consistentes e economiza alguns tokens.

2. Observe enquanto o Copilot lista as etapas realizadas no navegador para confirmar que a funcionalidade funciona.
3. Leia o relatório e confirme que tudo se comporta como esperado.

O Copilot iniciará o servidor, usará o Playwright para interagir com o site, interromperá o servidor e fornecerá um relatório.

## Resumo e próximos passos

Parabéns. Você usou o servidor Playwright MCP para explorar o recurso em um navegador real pelo Copilot CLI. Em resumo, você:

- aprendeu o que é Model Context Protocol (MCP) e como o Copilot CLI o usa;
- adicionou o servidor Playwright MCP caso ele não estivesse disponível;
- pediu ao agente que controlasse um navegador e explorasse o recurso de filtragem.

A seguir, você [criará um agente personalizado de QA][next-lesson] que reúne a skill e as ferramentas de navegador em uma função especializada.

## Recursos

- [O que é MCP e por que todos estão falando dele?][mcp-blog-post]
- [Servidor Microsoft Playwright MCP][playwright-mcp-server]
- [Adicionar servidores MCP ao Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
