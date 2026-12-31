---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Quando uma tarefa precisa ser realizada de uma maneira específica — ou há informações de contexto que o Copilot deve conhecer — você deve garantir que esse contexto esteja acessível. Há várias formas de compartilhar contexto específico com o Copilot. Uma das principais são os [arquivos de instruções][instruction-files], usados para fornecer orientação sobre geração de código.

Neste exercício, você:

- explorará como o contexto específico do projeto, as diretrizes de programação e os padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções com escopo por caminho;
- gerará a primeira parte dos dados de filtragem (um helper de editoras) com as instruções **atuais**;
- adicionará um novo padrão global em `.github/copilot-instructions.md`;
- executará novamente o mesmo prompt e observará o código gerado adotar o novo padrão;
- fará o commit da atualização das instruções e da parte de filtragem em `main`, para que o Copilot possa usar a orientação atualizada no próximo exercício.

> [!CAUTION]
> O código gerado pode divergir de alguns padrões definidos. O Copilot não é determinístico. O objetivo deste exercício é observar a **tendência** de mudança no comportamento após a atualização das instruções, não reproduzir a saída caractere por caractere.

## Arquivos de instruções

### Cenário

Como em qualquer equipe de desenvolvimento organizada, a Tailspin Toys possui um conjunto de diretrizes e requisitos para suas práticas de desenvolvimento. Eles incluem:

- A camada de dados sempre precisa de testes unitários.
- A interface deve usar o tema escuro e uma aparência moderna.
- A documentação deve ser adicionada ao código na forma de comentários de documentação TSDoc.
- Um bloco de comentários deve ser adicionado ao início de cada arquivo, descrevendo a finalidade dele.

Ao usar arquivos de instruções, você garantirá que o Copilot tenha as informações necessárias para executar as tarefas de acordo com essas práticas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele compreenda melhor seu estilo de código e seus requisitos. Esse recurso poderoso ajuda a orientar o Copilot para obter sugestões e trechos de código mais relevantes. Você pode especificar convenções de código, bibliotecas e até os tipos de comentários preferidos. É possível criar instruções para todo o repositório ou para tipos específicos de arquivos e tarefas.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo enviado ao Copilot em **cada** solicitação relacionada ao repositório. Este arquivo deve conter informações do projeto — contexto relevante para a maioria das solicitações enviadas ao chat ou ao CLI. Pode incluir a pilha de tecnologias, uma visão geral do que está sendo criado, práticas recomendadas e outras orientações gerais.
- `.github/instructions/*.instructions.md`, arquivos criados para tarefas ou tipos de arquivos específicos. Use-os para fornecer diretrizes a linguagens específicas, como TypeScript ou Astro, ou a tarefas como criar um componente de interface ou um novo conjunto de testes unitários.

> [!NOTE]
> Ao trabalhar no IDE, os arquivos de instruções são usados apenas para geração de código no Copilot Chat — não para conclusões de código ou sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o agente de nuvem do Copilot usam tanto os arquivos no nível do repositório quanto os arquivos `*.instructions.md` (com frontmatter `applyTo`) ao gerar código.
>
> Por fim, o Copilot [dá suporte a arquivos de instruções que usam outros padrões][custom-instructions-support], incluindo arquivos `AGENTS.md` e `CLAUDE.md`.

### Práticas recomendadas para gerenciar arquivos de instruções

Uma conversa completa sobre como criar arquivos de instruções está além do escopo deste workshop. Entretanto, os exemplos fornecidos no projeto demonstram uma abordagem representativa. Em linhas gerais:

- Mantenha as instruções em `copilot-instructions.md` focadas em orientações do projeto, como uma descrição do que está sendo criado, a estrutura do projeto e os padrões globais de programação.
- Use os arquivos `*.instructions.md` para fornecer instruções específicas a tipos de arquivos (testes unitários, componentes Astro, camada de dados) ou a tarefas específicas.
- Use linguagem natural. Deixe as orientações claras. Forneça exemplos de como o código deve — e não deve — ser escrito.

Não existe uma única maneira correta de criar arquivos de instruções, assim como não existe uma única maneira correta de usar IA. Por meio da experimentação, você descobrirá o que funciona melhor para seu projeto.

> [!TIP]
> Todo projeto que usa o GitHub Copilot deve ter uma coleção robusta de arquivos de instruções. Ao explorar os arquivos deste projeto, talvez você veja instruções para vários tipos de tarefas, incluindo [atualizações de interface][ui-instructions] e [Astro][astro-instructions].
>
> O Copilot também pode ajudar a gerar arquivos de instruções. Cada interface expõe esse recurso de forma diferente (por exemplo, **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI). A lição correspondente indicará o procedimento relevante.
>
> Procura modelos ou um ponto de partida? Explore o [awesome-copilot][awesome-copilot], um repositório repleto de arquivos de instruções, agentes personalizados e outros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explore os arquivos de instruções personalizadas deste projeto

Reserve um momento para ler os arquivos de instruções incluídos neste repositório. Há um `copilot-instructions.md` principal e uma coleção de arquivos `*.instructions.md` para várias tarefas. Abra-os no editor ou na interface web do GitHub.

1. Abra `.github/copilot-instructions.md`.
2. Explore o arquivo, observando a breve descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**. Em **Code standards**, observe a orientação aninhada para **GitHub Actions Workflows**. Ela se aplica a todas as interações com o Copilot.
3. Abra a pasta `.github/instructions` e examine os arquivos. Observe as instruções para arquivos Astro, a camada de dados Drizzle, testes e muito mais.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início — ele define um glob (relativo à raiz do repositório) que determina quais arquivos recebem as instruções. Neste caso, qualquer arquivo de teste TypeScript (por exemplo, um que corresponda a `**/*.test.ts`) será incluído.
5. Observe as instruções específicas para criar testes unitários para este projeto.
6. Por fim, abra `.github/instructions/drizzle.instructions.md` e vá até o final. Observe os links para outros arquivos de instruções (como `unit-tests.instructions.md`) e arquivos existentes no projeto. Isso permite dividir conjuntos maiores de instruções em arquivos menores e reutilizáveis e apontar o Copilot para exemplos a serem seguidos durante a geração de código. Os caminhos são relativos ao arquivo de instruções, não à raiz do repositório.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de programação do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários de documentação TSDoc e cabeçalhos de comentários em nível de arquivo.

## Criar um branch para as alterações

Vamos seguir uma prática recomendada e criar um branch para as alterações.

1. Retorne ao codespace do exercício anterior.
2. Abra um novo terminal pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie e mude para um novo branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar o Copilot Chat **antes** de atualizar as instruções

> [!TIP]
> **Abrir o Copilot Chat**
>
> Antes de iniciar os exercícios abaixo, retorne ao codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo variam conforme o exercício — cada etapa indicará a seleção relevante.

Para observar o impacto das instruções personalizadas, comece enviando um prompt com o arquivo de instruções atual. Depois, você o atualizará e enviará o mesmo prompt novamente para ver a diferença.

1. Feche as abas abertas de exercícios anteriores para que o Copilot considere apenas o contexto desejado.
2. Abra `src/lib/publishers.ts` para que o Copilot saiba onde o helper deve ficar.
3. Selecione **Agent** no seletor de agentes da visualização Chat para permitir que o Copilot aplique alterações.

   ![Captura de tela mostrando o seletor de agente na visualização Chat](../../../_images/shared-chat-mode-selector.png)

4. Envie o seguinte prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. O Copilot explora o projeto e aplica atualizações de código, muitas vezes abrangendo o arquivo do helper e seus testes.
6. Observe que o helper proposto é uma função tipada que recebe um cliente `db` como primeiro argumento e retorna uma matriz tipada de editoras — isso vem das convenções da camada de dados em `.github/instructions/drizzle.instructions.md` (que se aplica a `src/lib/*.ts`).
7. Observe que o código proposto **não possui** comentários de documentação TSDoc nem cabeçalho de comentário em nível de arquivo.

> [!CAUTION]
> Como o Copilot é probabilístico, existe a possibilidade de ele adicionar comentários de documentação mesmo sem ser instruído. Nesse caso, não há problema — o objetivo continua sendo a melhora de consistência após a atualização das instruções.

## Adicionar um novo padrão ao repositório

Como destacado anteriormente, `.github/copilot-instructions.md` fornece informações do projeto ao Copilot. Vamos garantir que os padrões de programação do repositório estejam documentados para melhorar as sugestões de código.

1. Abra novamente `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**, que deve estar próxima da linha 27. Observe que ela documenta os padrões de programação do projeto, mas ainda não exige documentação no código — motivo pelo qual o helper gerado não tinha comentários de documentação.
3. Adicione estas linhas em Markdown imediatamente abaixo dos padrões existentes para instruir o Copilot a adicionar cabeçalhos de arquivo e comentários de documentação TSDoc:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

> [!TIP]
> Como vimos na lição anterior, os arquivos de instruções podem ser criados no nível do repositório (`.github/copilot-instructions.md`) para orientação global ou como arquivos `*.instructions.md` para linguagens, tipos de arquivos ou tarefas específicas. O arquivo no nível do repositório é o local adequado para padrões globais do projeto, como a regra de comentários de documentação que você acabou de adicionar.

## Execute novamente o prompt e observe a alteração

1. Retorne ao Copilot Chat e selecione **New Chat** para limpar o buffer.
2. Clique novamente em `src/lib/publishers.ts` para que o Copilot foque no arquivo correto.
3. Envie o **mesmo prompt** usado anteriormente:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observe que o arquivo proposto agora começa com um bloco de comentário semelhante a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Observe que a função proposta agora inclui um comentário TSDoc semelhante a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Você orientou o Copilot a seguir um novo padrão do projeto e aplicá-lo ao código real que será usado no próximo exercício.

## Fazer o commit das instruções e enviar o branch

Os arquivos de instruções são ativos comuns do repositório e são gerenciados da mesma forma que outros itens por meio do controle de versão. Vamos fazer o commit e enviar o branch ao repositório.

1. Abra uma nova janela de terminal pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
2. No terminal, confirme a atualização das instruções e as alterações do helper executando:

   ```bash
   git status
   ```

3. No terminal, prepare e faça o commit da atualização das instruções e de todos os arquivos alterados pelo Copilot para criar a base do helper:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. No terminal, envie o branch ao repositório:

   ```bash
   git push -u origin custom-instructions
   ```

## Criar e mesclar uma solicitação de pull

Com o branch enviado, devemos criar uma solicitação de pull e associá-la ao problema de padrão de documentação no backlog. Podemos fazê-lo manualmente, mas o Copilot pode executar o processo usando as ferramentas do GitHub já conectadas ao projeto. Vamos pedir ao Copilot que encontre o problema, crie a solicitação de pull que o resolve e, em seguida, faça a mesclagem.

> [!NOTE]
> Este é o primeiro exercício em que o Copilot realizará ações no GitHub em seu nome. O modelo do projeto já integra as ferramentas do GitHub ao workspace, portanto não há configuração adicional. Na primeira vez que o Copilot usar uma delas, o VS Code poderá solicitar que você entre no GitHub. Siga as instruções para permitir o acesso. Você aprenderá como essa conexão funciona (Model Context Protocol) em um exercício posterior.

1. Abra o Copilot Chat dentro do codespace.
2. Pressione <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir a visualização do Copilot Chat e confirme que **Agent** está selecionado no seletor de agentes.
3. Peça ao Copilot que encontre o problema relacionado à atualização dos arquivos de instruções e crie uma solicitação de pull a partir do branch atual. A solicitação deve destacar tanto as atualizações das instruções quanto a nova base do helper de editoras:

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. O Copilot começará a procurar o problema e criar a solicitação de pull.
5. Quando solicitado a **Allow** que o Copilot execute ações do GitHub em seu nome, revise o comando e selecione **Allow** conforme apropriado.
6. Depois que a solicitação de pull for criada, peça ao Copilot que a mescle e retorne seu branch local para `main` usando este prompt:

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Conforme solicitado a **Allow** que o Copilot execute ações do GitHub e comandos de shell em seu nome, revise o comando e selecione **Allow** conforme apropriado.

Você criou e mesclou uma solicitação de pull com a ajuda do GitHub Copilot.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções deste projeto e usou o Copilot Chat no VS Code para:

- enviar um prompt de geração de código e observar o que o Copilot produz com as instruções **atuais**;
- adicionar um novo padrão global em `.github/copilot-instructions.md`;
- executar novamente o mesmo prompt e observar o código proposto adotar o novo padrão;
- fazer o commit da atualização das instruções e da base do helper em `main`, para que o próximo exercício possa se basear nelas.

A seguir, você colocará essas instruções em prática no [modo agente][next-lesson] enquanto o Copilot adiciona um novo recurso à base de código.

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Práticas recomendadas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas para o Copilot][copilot-instructions-five-tips]
- [Instruções personalizadas pessoais para o GitHub Copilot][personal-instructions]
- [Awesome Copilot — uma coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
