---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] do GitHub Copilot permitem criar assistentes de IA especializados para tarefas ou áreas específicas do fluxo de desenvolvimento. Ao definir agentes por meio de arquivos Markdown na pasta `.github/agents` do repositório, você pode fornecer ao Copilot instruções específicas, práticas recomendadas, padrões de código e conhecimento de domínio que orientam a execução de determinado trabalho com mais eficácia. As equipes podem registrar sua experiência em agentes reutilizáveis — um agente de acessibilidade que aplica conformidade com as [WCAG][wcag], um agente de segurança que segue práticas de codificação segura ou um agente de testes que mantém padrões consistentes.

Os agentes personalizados são definidos por arquivos Markdown na pasta `.github/agents` do projeto ou globalmente em `~/.copilot/agents`. Cada arquivo tem frontmatter YAML com pelo menos os campos `name` e `description`, seguido de um prompt Markdown que define o comportamento, a expertise e as instruções do agente.

### Agentes personalizados em comparação com skills de agentes

Há alguma sobreposição lógica entre agentes personalizados e [skills de agentes][agent-skills-concept]. Ambos são definidos principalmente por arquivos Markdown e indicam à IA como realizar operações. A separação mais clara é: um **agente personalizado** é o trabalhador, e as **skills** são ferramentas.

Os agentes personalizados possuem sua própria janela de contexto e foram criados para orquestrar skills — e até outros agentes — durante o trabalho. Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site com base nas diretrizes de acessibilidade; como parte desse trabalho, ele pode chamar skills, como uma skill de fluxo de solicitações de pull ou uma que executa e gerencia testes.

> [!NOTE]
> Não existe uma única maneira “certa” de criar um agente personalizado. Como em qualquer uso de IA, teste e itere para descobrir o que funciona em seus ambientes e cenários.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Cenário

A Tailspin Toys está comprometida em garantir que sua plataforma de financiamento coletivo seja acessível a todas as pessoas, independentemente de capacidades ou preferências visuais. Comentários recentes destacaram que algumas pessoas consideram difícil ler o tema escuro atual devido ao contraste insuficiente entre texto e fundo. Para resolver essa preocupação de acessibilidade, a equipe de design solicitou um modo de alto contraste que possa ser ativado e desativado.

Como a acessibilidade é fundamental, você deseja garantir que a implementação seja feita o mais rápido possível. Você utilizará um agente personalizado para gerar a funcionalidade.

Neste exercício, você:

- revisará um agente personalizado de acessibilidade existente;
- usará o agente de acessibilidade no Copilot Chat para implementar o modo de alto contraste.

## Revisar o agente personalizado de acessibilidade

Um agente personalizado para acessibilidade já foi criado para você. Vamos revisar seu conteúdo para entender como ele orientará o Copilot.

Retorne ao codespace, abra um terminal e mude para um branch novo a partir de `main` para o trabalho de acessibilidade (a solicitação de pull da filtragem do Exercício 3 permanecerá separada):

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios para agentes personalizados.

3. Em seguida, examine as seções seguintes, que destacam:
   - responsabilidades principais ao gerar código para um site acessível;
   - práticas recomendadas de acessibilidade;
   - exemplos de código em HTML, CSS e JavaScript;
   - uma lista de armadilhas e erros comuns.

## Usar o agente personalizado no Copilot Chat

O VS Code apresenta todos os agentes personalizados definidos em `.github/agents` no seletor de agentes na parte inferior da visualização do Copilot Chat. Você pode selecionar um agente personalizado para limitar uma sessão às instruções e ferramentas desse agente.

> [!TIP]
> **Abrir o Copilot Chat**
>
> Antes de iniciar os exercícios, retorne ao codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo podem variar — cada etapa indicará a seleção relevante.

1. Selecione **Agent** no seletor de agentes da visualização Chat, caso ainda não esteja selecionado.

   ![Captura de tela mostrando o seletor de agente na visualização Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione o seletor de agentes na parte inferior da visualização do chat. Ele mostra o agente ativo — por padrão, **default**.
3. Selecione **Accessibility agent** na lista de agentes disponíveis.
4. Envie o seguinte prompt ao agente de acessibilidade:

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. O Copilot Chat começará a trabalhar: explorará a base de código, proporá alterações e aplicará edições aos arquivos do projeto. Cada alteração aparecerá em linha no chat, com o caminho do arquivo e um diff para revisão.
6. À medida que as edições forem aplicadas, o indicador **Files changed** será atualizado para mostrar o conjunto de arquivos alterado pelo agente.

> [!NOTE]
> Esse processo pode levar alguns minutos. O Copilot fará alterações reais no repositório — editará arquivos existentes, como componentes Astro e CSS, além dos testes relacionados.

Você revisará e orientará esse trabalho em andamento no próximo exercício.

## Resumo e próximos passos

Esta lição apresentou os [agentes personalizados][custom-agents] do GitHub Copilot, assistentes de IA especializados para tarefas e áreas específicas. Com agentes personalizados, você pode registrar a experiência e os padrões da equipe em agentes reutilizáveis que orientam o Copilot a executar determinado tipo de trabalho com mais eficácia.

Você explorou estes conceitos:

- como agentes personalizados são definidos;
- como usar um agente personalizado no modo agente do Copilot Chat.

A seguir, você [monitorará e orientará o trabalho do agente][next-lesson], revisando as alterações conforme elas acontecem e adicionando um controle de modo claro à mesma sessão.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Criar agentes personalizados no IDE][creating-custom-agents-ide]
- [Agentes personalizados no VS Code][custom-agents-vscode]
- [Configuração de agentes personalizados][custom-agents-config]
- [Agentes personalizados no awesome-copilot][awesome-copilot-agents]

---

| [← Lição anterior: Testar o recurso com o servidor Playwright MCP][previous-lesson] | [Próxima lição: Monitoramento e gerenciamento de agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
