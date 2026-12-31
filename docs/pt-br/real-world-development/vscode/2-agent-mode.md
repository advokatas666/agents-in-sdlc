---
title: "Exercício 2 - Adicionar novas funcionalidades com o modo agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até as atualizações mais simples em uma aplicação normalmente exigem alterações em vários arquivos e operações como a execução de testes. Como pessoa desenvolvedora, seu fluxo costuma incluir localizar todos os arquivos necessários, fazer as alterações, executar os testes, depurar, descobrir qual arquivo ficou faltando, fazer outra atualização — e assim por diante.

É nesse ponto que o modo agente do Copilot entra em ação.

O modo agente do Copilot foi criado para atuar com mais autonomia no IDE. Ele se comporta de forma semelhante à de uma pessoa desenvolvedora: começa explorando a estrutura existente do projeto, realiza as atualizações necessárias, executa tarefas como testes e corrige automaticamente erros encontrados. Vamos ver como usar o modo agente para introduzir novas funcionalidades no site.

> [!NOTE]
> Embora os nomes sejam semelhantes, o modo agente e o agente de nuvem foram criados para experiências diferentes. O modo agente executa tarefas no seu IDE, permitindo ciclos rápidos de feedback e interação. O agente de nuvem foi concebido como uma pessoa programadora parceira, trabalhando de forma assíncrona como membro da equipe e interagindo por meio de problemas e solicitações de pull.

Neste exercício, você aprenderá como:

- o modo agente do Copilot explora o projeto, identifica arquivos relevantes e faz alterações coordenadas;
- o modo agente do GitHub Copilot implementa novos recursos na interface e na camada de dados;
- revisar alterações e testes gerados pelo modo agente antes da mesclagem no código.

## Cenário

À medida que a lista de jogos cresce, você deseja permitir que as pessoas filtrem por categoria e editora. Você já adicionou um helper de editoras no exercício anterior e agora concluirá o restante do trabalho na camada de dados, na interface e nos testes com o modo agente do Copilot.

## Executar o site Tailspin Toys

Antes de fazer alterações, vamos explorar o site Tailspin Toys para entender sua funcionalidade atual.

O site é uma plataforma de financiamento coletivo para jogos de tabuleiro com temática voltada a desenvolvedores. Ele permite listar jogos e mostrar detalhes sobre eles. O site é uma única aplicação Astro que renderiza suas páginas como HTML estático no momento da compilação. As páginas consultam diretamente um banco SQLite local no frontmatter por meio do Drizzle ORM — não há uma API backend separada nem framework de interface no lado do cliente. Helpers reutilizáveis de acesso a dados ficam em `src/lib/`, e a interatividade é adicionada por meio de um pequeno Astro `<script>` com escopo limitado, usando APIs DOM padrão.

### Iniciar o site

Para facilitar a execução do site, há uma tarefa `npm run dev` que inicia o único servidor de desenvolvimento Astro. Você pode executá-la no GitHub Codespace seguindo estes passos:

1. Retorne ao codespace. Você deverá estar de volta a `main` depois do exercício anterior.
2. Abra uma nova janela de terminal no Codespace pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie e mude para um novo branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Execute o seguinte comando para iniciar o site:

   ```bash
   npm run dev
   ```

   Quando o servidor de desenvolvimento Astro estiver pronto, você verá um banner com a URL, semelhante a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Se uma caixa de diálogo solicitar a abertura de uma janela do navegador para `http://localhost:4321`, feche-a selecionando o **x**.

5. Abra o site mantendo pressionadas as teclas <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) e selecione o endereço do servidor Astro `http://localhost:4321` no terminal.

> [!NOTE]
> Ao usar um codespace, selecionar no terminal um link para a URL localhost automaticamente redireciona para `https://<your-codespace-name>-4321.app.github.dev/`. Esse é um túnel privado para o codespace que hospeda o servidor web.

### Explorar o site

Com o site em execução, você pode explorar suas funcionalidades. Os principais recursos são:

- **Página inicial**: exibe uma lista de jogos de tabuleiro com títulos, imagens e descrições.
- **Página de detalhes do jogo**: ao selecionar um jogo, você será levado a uma página com mais informações, incluindo título, descrição, editora e categoria.

## Explorar o backlog com o Copilot

> [!TIP]
> **Abrir o Copilot Chat**
>
> Antes de iniciar os exercícios abaixo, retorne ao codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo podem variar conforme o exercício — cada etapa indicará a seleção relevante.

A implementação inicial do site está funcional, mas queremos aprimorá-la adicionando novas capacidades. Vamos começar revisando o backlog. Ao configurar o projeto a partir do modelo, um backlog de problemas foi criado automaticamente. Peça ao GitHub Copilot que mostre esses itens.

1. Selecione **Agent** no seletor de agentes da visualização Chat. O agente **Agent** planeja e implementa alterações em vários arquivos de forma autônoma, executa comandos no terminal e invoca ferramentas.

   ![Captura de tela mostrando o seletor de agente na visualização Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5** na lista de modelos disponíveis.

> [!CAUTION]
> Os autores deste workshop não indicam preferência por um modelo específico. Durante a criação do workshop, usamos Claude Sonnet 4.5 e, por isso, incluímos essa instrução. Esperamos que as sugestões de código sejam relativamente consistentes e proporcionem uma boa experiência. Porém, como os LLMs são probabilísticos, as sugestões podem diferir do indicado no workshop. Isso é normal e esperado.

> [!NOTE]
> Devido à natureza probabilística dos LLMs, o Copilot pode usar um comando MCP diferente, mas ainda deverá concluir a tarefa.

3. Pergunte ao Copilot sobre o backlog enviando o seguinte prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para executar o comando que lista todos os problemas.
5. Revise a lista de problemas gerada.

Observe como o Copilot também priorizou os itens com base no que considerou mais útil para a pessoa usuária.

## Revisar os arquivos de instruções

Antes de iniciar o agente para gerar código, é um bom momento para revisar o arquivo de instruções que fornecerá contexto ao Copilot. Você aproveitará o arquivo de [interface do usuário (UI)][ui-instructions], que contém contexto sobre como adicionar funcionalidades ao site.

1. No codespace, navegue até `.github/instructions/ui.instructions.md`.
2. Observe a orientação geral sobre como adicionar funcionalidades. Isso inclui:
   - uma visão geral da arquitetura;
   - princípios de design de componentes, testabilidade e acessibilidade;
   - links para arquivos de instruções específicos de vários tipos de arquivos, incluindo:
     - Astro;
     - Tailwind CSS;
     - Drizzle.

> [!TIP]
> Os arquivos de instruções permitem referenciar outros arquivos de instruções e arquivos do projeto. Os caminhos são relativos à localização do arquivo de instruções. Isso facilita reutilização, quebra conjuntos complexos em partes menores e fornece exemplos e modelos.

## Implementar a funcionalidade de filtragem

Para concluir a filtragem, serão necessárias pelo menos três atualizações na aplicação:

- adicionar ou aprimorar a lógica restante de filtragem na camada de dados (`src/lib/`);
- adicionar ou atualizar testes para o comportamento de filtragem;
- atualizar a página de listagem de jogos para incluir a interface de filtragem.

Além disso, os testes precisam ser executados e passar antes da mesclagem no código. O modo agente do Copilot pode executar essas tarefas. Vamos adicionar a funcionalidade.

1. Continue na conversa atual com o Copilot ou inicie uma nova selecionando **New Chat**.
2. Selecione **Add Context**, **Instructions** e **ui** como arquivo de instruções.

   ![Captura de tela mostrando um exemplo de seleção do arquivo de instruções da UI](../../../_images/ex3-select-instructions-file.png)

3. Confirme que **Agent** continua selecionado no seletor de agentes da visualização Chat.

   ![Captura de tela mostrando o seletor de agente na visualização Chat](../../../_images/shared-chat-mode-selector.png)

4. Confirme que **Claude Sonnet 4.5** continua selecionado como modelo.
5. Peça ao Copilot que implemente a funcionalidade com base no problema relacionado no backlog usando este prompt:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observe o Copilot começar explorando o projeto e localizando os arquivos associados ao recurso desejado. Ele encontrará os helpers da camada de dados e da interface, além dos testes. Em seguida, começará a modificar arquivos e executar testes.

   ![Captura de tela mostrando o Copilot explorando os arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> O Copilot realizará várias tarefas, como explorar o projeto, modificar arquivos e executar testes. Isso pode levar alguns minutos, dependendo da complexidade da tarefa e da base de código. Durante o processo, você verá aparecer os botões **Keep** e **Undo** no editor. Ao concluir, haverá uma opção **Keep** ou **Undo** para todas as alterações, portanto não é necessário selecioná-las enquanto o trabalho estiver em andamento.

7. Conforme solicitado pelo Copilot, selecione **Continue** para executar os testes.

   ![Captura de tela mostrando uma caixa de diálogo no painel do Copilot Chat solicitando confirmação para executar testes](../../../_images/ex3-agent-mode-run-tests.png)

8. Pode haver pausas e até falhas de testes durante o processo. Isso é normal. O Copilot alterna entre geração de código e testes até concluir a tarefa sem detectar erros.

   ![Captura de tela mostrando uma sessão completa do Copilot no modo agente](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Examine o código gerado em busca de possíveis problemas.

> [!CAUTION]
> Lembre-se de que sempre é importante revisar o código gerado pelo Copilot ou por qualquer ferramenta de IA.

10. Retorne ao navegador com o site em execução e explore a nova funcionalidade.
11. Depois de confirmar que tudo funciona e revisar o código, selecione **Keep** na janela do Copilot Chat.

## Resumo e próximos passos

Parabéns. Neste exercício, exploramos como usar o modo agente do GitHub Copilot para adicionar novos recursos ao site Tailspin Toys. Aprendemos como:

- o modo agente do GitHub Copilot implementa novos recursos na interface e na camada de dados;
- o modo agente explora o projeto, identifica arquivos relevantes e faz alterações coordenadas;
- revisar alterações e testes gerados pelo modo agente antes da mesclagem no código.

Agora vamos [testar o recurso com o servidor Playwright MCP][next-lesson] e abrir uma solicitação de pull.

### Exercício bônus — implementar paginação

À medida que a lista de jogos cresce, será necessário habilitar paginação. Usando o que aprendeu neste exercício, peça ao Copilot que atualize o site para implementar paginação. Algumas considerações:

- siga as práticas recomendadas existentes, incluindo o uso dos arquivos de instruções;
- decida como implementar a paginação, por exemplo, permitindo que a pessoa usuária selecione o tamanho da página ou fixando-o no código;
- ao criar o prompt, forneça ao Copilot a orientação necessária para implementar o resultado desejado;
- talvez seja necessário iterar com o GitHub Copilot, solicitar alterações e fornecer contexto. Esse é o fluxo normal ao trabalhar com o Copilot.

## Recursos

- [Modos ask, edit e agent do Copilot: o que fazem e quando usá-los][choose-mode]
- [Modo agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
