---
title: "Lição 2 - Adicionar classificações por estrelas: uma vitória rápida"
description: "Use o Copilot CLI para fazer uma pequena alteração nos cartões dos jogos, revise-a em um navegador encaminhado e mescle-a como sua primeira solicitação de pull."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Agora que você instalou o Copilot CLI e tentou uma conversa, é hora de fazer sua primeira alteração no projeto. Vamos mantê-la pequena: os jogos já têm uma classificação por estrelas em seus dados, mas os cartões de jogos na página inicial ainda não a exibem. Você pedirá ao agente que a mostre, revisará a alteração e mesclará sua primeira solicitação de pull.

Nesta lição, você:

- iniciará uma conversa focada do Copilot em um branch de recurso;
- solicitará ao agente que faça uma pequena alteração no projeto;
- revisará a alteração com `/diff`;
- executará a aplicação para confirmar a alteração em um navegador encaminhado;
- abrirá e mesclará sua primeira solicitação de pull.

## Cenário

Cada jogo da Tailspin Toys pode ter uma classificação por estrelas, e ela já aparece na página de detalhes do jogo. Porém, os cartões de jogos na página inicial mostram apenas o título, a categoria, a editora e a descrição. Como aquecimento, você fará o agente exibir a classificação existente em cada cartão — uma alteração pequena e independente, perfeita para sua primeira sessão.

## Anatomia de uma conversa

Uma **conversa** é onde você trabalha com o Copilot CLI em uma tarefa. Diferentemente do aplicativo Copilot, uma conversa comum no CLI usa o repositório e o branch Git atualmente ativos no terminal, em vez de criar um worktree dedicado. Conversas salvas permitem retornar à mesma discussão posteriormente, enquanto os arquivos e o branch continuam sendo estado Git comum no disco.

Dentro de uma conversa, você verá três elementos: seus prompts e as respostas do agente, a atividade das ferramentas enquanto o agente explora e edita arquivos e as alterações que você pode inspeccionar com `/diff`.

## Iniciar uma conversa e solicitar nossa alteração

Vamos iniciar uma nova conversa para implementar o recurso.

1. Retorne ao Codespace.
2. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Se o Copilot ainda não estiver aberto, inicie-o com o seguinte comando:

   ```bash
   copilot --yolo
   ```

4. Confirme que uma nova sessão foi iniciada usando o comando de barra `/new` e pressionando <kbd>Enter</kbd>.
5. Use o seguinte prompt para solicitar a alteração:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

O Copilot explora o projeto, localiza os arquivos usados para exibir detalhes dos jogos e cria o código necessário. Você acabou de adicionar um novo recurso com o Copilot CLI.

## Revisar o diff

Todas as alterações geradas por IA devem ser revisadas antes da mesclagem, mesmo as pequenas. Vamos examinar as alterações diretamente no Copilot CLI.

1. Digite `/diff` e examine todos os arquivos alterados.
2. Confirme que o cartão do jogo mostra a classificação numérica quando ela existe e `No rating yet` quando `starRating` é `null`.
3. Confirme que os testes abrangem ambos os estados.
4. Revise os resultados das verificações executadas pelo Copilot e peça que ele corrija quaisquer falhas.
5. Depois de concluir a revisão, pressione <kbd>Esc</kbd> para sair da tela de diff.

> [!NOTE]
> Como o Copilot, assim como todas as ferramentas de IA generativa, é probabilístico e não determinístico, seu código exato pode variar. Revise o comportamento em vez de esperar uma implementação exata.

## Verificar as alterações

É claro que não devemos apenas ler o código e presumir que ele funciona. Vamos pedir ao Copilot que inicie o site para examinarmos a interface atualizada no navegador encaminhado pelos Codespaces.

1. Peça ao Copilot que inicie a aplicação:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Quando os Codespaces informarem que a porta `4321` está disponível, selecione **Open in Browser**.
3. Confirme que os cartões mostram as classificações em uma escala de cinco.
4. Retorne ao Copilot e peça que ele interrompa o servidor iniciado:

   ```plaintext
   Stop the development server you started.
   ```

## Abrir e mesclar sua primeira solicitação de pull

Você criou o recurso. Agora é hora de criar uma solicitação de pull para mesclar o novo código no projeto.

1. Peça ao agente padrão que faça commit da alteração:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Digite `/pr create`. O Copilot CLI envia o commit existente ao criar a solicitação de pull e mostra a URL dela.
3. Abra a solicitação de pull mantendo pressionadas as teclas <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) e selecione a URL exibida pelo Copilot CLI.
4. Revise os arquivos alterados e as verificações.
5. Quando estiver pronto, selecione **Merge pull request** e confirme a mesclagem.
6. Retorne ao Codespace e saia do Copilot CLI com `/exit`.
7. Atualize o `main` local:

   ```bash
   git checkout main
   git pull
   ```

## Resumo e próximos passos

Parabéns. Você entregou sua primeira alteração usando o GitHub Copilot CLI. Especificamente, você:

- iniciou uma conversa focada do Copilot em um branch de recurso;
- orientou o agente a fazer uma pequena alteração nos cartões dos jogos;
- revisou a alteração com `/diff`;
- executou a aplicação para confirmar a classificação em um navegador encaminhado;
- abriu e mesclou sua primeira solicitação de pull.

A seguir, você [começará pelo problema de filtragem e usará os modos Plan e Autopilot][next-lesson] para criar um recurso maior.

## Recursos

- [Sobre o GitHub Copilot CLI][about-copilot-cli]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
