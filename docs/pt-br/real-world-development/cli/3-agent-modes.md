---
title: "Lição 3 - Modos do agente: Plan e Autopilot"
description: "Use o modo Plan para concordar com uma abordagem, o modo Autopilot para criar a filtragem a partir de um problema e o modo Interactive para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Começamos adicionando um pequeno recurso ao projeto. Alterações maiores exigem um processo mais robusto. Felizmente, o GitHub Copilot CLI foi criado para funcionar com o fluxo existente de uma organização e garantir que construamos as coisas certas da maneira correta. Esta é a primeira de várias lições em que você seguirá um processo típico de desenvolvimento baseado em agentes: começará por um problema para gerar um novo recurso, garantir que o código seja válido, confirmar que o recurso se comporta como esperado e, por fim, mesclá-lo ao projeto.

> [!NOTE]
> Você usará a mesma conversa e o mesmo branch ao continuar o fluxo do recurso. Normalmente, seriam usados branches ou solicitações de pull diferentes para tipos de arquivos distintos, mas simplificaremos aqui para nos concentrarmos nos conceitos principais.

Nesta lição, você:

- iniciará uma nova conversa do Copilot a partir de um problema do GitHub;
- definirá os requisitos no modo Plan;
- implementará o novo recurso no modo Autopilot;
- revisará o código;
- validará manualmente o recurso em um navegador encaminhado.

Ao continuar com esse recurso, você atualizará as instruções do repositório, personalizará a skill existente `quality-checks`, adicionará validação com MCP, criará um agente de QA e abrirá a solicitação de pull do recurso.

## Cenário

O catálogo da Tailspin Toys está crescendo, e os visitantes precisam filtrar os jogos por categoria e editora. O problema no backlog descreve o recurso, mas detalhes como a combinação de categorias precisam ser definidos antes da implementação. Você usará o modo Plan para resolver essas decisões e, depois, autorizará uma implementação limitada com o modo Autopilot.

## Contexto

Introduzir agentes de IA no fluxo de desenvolvimento não altera os fundamentos. Na verdade, esses fundamentos se tornam ainda mais importantes. A maioria das pessoas desenvolvedoras segue um fluxo semelhante a:

1. Começar por um problema registrado que descreve o que precisa ser feito.
2. Criar um plano do que precisa ser desenvolvido.
3. Criar e revisar o código.
4. Executar testes para validar o código.
5. Validar manualmente a nova funcionalidade.
6. Criar uma solicitação de pull.
7. Depois da revisão do código e do sucesso da integração contínua, mesclar o código.

> [!NOTE]
> Os detalhes exatos variam conforme a equipe e a organização, mas a maioria segue uma variação do fluxo mostrado acima.

Ao seguir essa abordagem padrão, você garante que o código gerado por IA atende aos requisitos e passa pelo mesmo processo de validação que o código escrito manualmente.

## Modos de conversa

O **modo de conversa** controla o nível de autonomia do agente. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre os modos:

- **Interactive**: você e o agente trabalham juntos. O agente sugere alterações e aguarda sua entrada antes de continuar.
- **Plan**: o agente cria primeiro um plano e fica impedido de editar arquivos do projeto.
- **Autopilot**: o agente trabalha de forma autônoma, escrevendo código, executando testes e iterando até concluir a tarefa.

Comece no modo Plan, revise o plano e use o modo Autopilot para implementá-lo.

## Começar pelo problema

Antes de iniciar o trabalho de filtragem, retorne ao Codespace e confirme que o repositório e o terminal estão prontos.

1. Retorne ao Codespace. Se estiver parado, reinicie-o antes de continuar.
2. Confirme que a solicitação de pull das classificações por estrelas foi mesclada.
3. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Atualize `main` e crie um branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicie o Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pressione <kbd>Tab</kbd> duas vezes para abrir a guia **Issues**.
7. Pressione <kbd>A</kbd> para mostrar todos os problemas.
8. Use as teclas de direção para destacar o problema chamado **Allow users to filter games by category and publisher**.
9. Pressione <kbd>C</kbd> para adicionar o problema ao prompt e retornar à guia **Session**.

Observe que o prompt agora começa com `#7` ou um número semelhante. O caractere `#` permite incorporar um problema ou uma solicitação de pull do GitHub ao contexto.

## Planejar o recurso de filtragem

O planejamento permite definir a abordagem para implementar um recurso ou executar tarefas antes de entregá-las ao Copilot. Para qualquer trabalho complexo, vale a pena reservar um tempo para planejar. Vamos mudar para o modo Plan e pedir ao Copilot que crie o plano.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para mudar ao modo Plan. Confirme que o indicador abaixo do prompt mostra **Plan**.
2. Depois da referência ao problema adicionada na etapa anterior, insira este prompt:

   ```plaintext
   Create a plan for implementing this feature.
   ```

O Copilot começará a criar o plano. Primeiro, ele explorará o projeto e, em seguida, determinará a melhor abordagem.

3. Ao longo do processo, o Copilot poderá fazer perguntas sobre o funcionamento da filtragem. Responda com base em suas preferências. Não há respostas erradas aqui.
4. Quando o plano estiver concluído, pressione <kbd>Control</kbd>+<kbd>E</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandir o plano.
5. Role para cima e para baixo para revisar o plano.
6. Peça ao Copilot que revise qualquer parte do plano que não corresponda às suas decisões.

## Aprovar o modo Autopilot

Com o plano escrito e revisado, é hora de implementá-lo. Vamos permitir que o Copilot faça o trabalho usando o modo Autopilot.

O modo Autopilot permite que o Copilot itere sobre o problema até considerar que a tarefa está concluída.

1. Selecione **Accept plan and build on autopilot (recommended)** ou a opção com nome semelhante em sua versão instalada.
2. Confirme que o indicador abaixo do prompt mostra **Autopilot**.
3. Observe o Copilot iterar sobre o plano, gerar código e executar testes.

> [!NOTE]
> A aprovação pode iniciar a implementação imediatamente, por isso revise o plano primeiro. Se o Copilot informar dependências ausentes ou conflito de porta, resolva o problema de configuração antes de considerar as verificações concluídas.

## Revisar e verificar a implementação

Depois que o código é gerado, ele precisa ser revisado antes da mesclagem, como qualquer outro código. Vamos revisar o código e executar o site para confirmar que tudo está correto.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Interactive. Confirme que o indicador não mostra mais **Plan** nem **Autopilot**.
2. Digite `/diff` e examine a implementação da filtragem e os testes.
3. Compare o resultado com o problema e as decisões tomadas durante o planejamento.
4. Depois de revisar o código, pressione <kbd>Esc</kbd> para sair da visualização de diff.
5. Revise a saída das verificações do projeto e peça ao Copilot que resolva qualquer falha.

## Explorar a nova funcionalidade

O código parece correto — mas será que ele funciona? Vamos iniciar a aplicação como antes e abrir o site pela porta encaminhada dos Codespaces.

1. Peça ao Copilot que inicie a aplicação:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Quando os Codespaces informarem que a porta `4321` está disponível, selecione **Open in Browser**.
3. Teste a filtragem por categoria, por editora e pelas combinações definidas no plano.
4. Confirme que o comportamento de redefinição e de resultados vazios corresponde ao problema e às suas decisões.
5. Retorne ao Codespace e peça ao Copilot que interrompa o servidor de desenvolvimento iniciado.

## Resumo e próximos passos

Você usou diferentes modos de conversa para criar e revisar um recurso. Nesta lição, você:

- iniciou uma nova conversa do Copilot a partir de um problema do GitHub;
- definiu requisitos no modo Plan;
- implementou o novo recurso no modo Autopilot;
- reviu o código;
- validou manualmente o recurso em um navegador encaminhado.

A seguir, vamos aprofundar a geração de código e garantir que ela siga as práticas documentadas por meio de [instruções personalizadas][next-lesson].

## Recursos

- [Autopilot no GitHub Copilot CLI][autopilot]
- [Referência de comandos do Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
