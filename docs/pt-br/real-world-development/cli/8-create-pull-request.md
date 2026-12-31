---
title: "Lição 8 - Criar e mesclar a solicitação de pull do recurso"
description: "Revise a filtragem, as instruções, a atualização da skill, o perfil de QA e os testes juntos, depois crie uma solicitação de pull e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

A implementação da filtragem, as atualizações das instruções, a atualização da skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em um branch. Agora é hora de revisar tudo em conjunto e abrir uma solicitação de pull. Você mesclou a solicitação de pull das classificações por estrelas manualmente; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, separaríamos o recurso, as atualizações das instruções, a atualização da skill e o agente de QA em várias solicitações de pull. Para simplificar o workshop, reunimos todo o fluxo de filtragem e qualidade em uma única conversa e branch, e todo esse trabalho será incluído nesta solicitação de pull.

Nesta lição, você:

- aprenderá o que é Agent Merge e como ele automatiza o ciclo de vida da mesclagem;
- examinará a alteração completa do recurso e as evidências de verificação;
- criará a solicitação de pull da filtragem;
- habilitará o Agent Merge somente depois da revisão e confirmará que a solicitação foi mesclada.

## Cenário

Durante o fluxo de filtragem, você usou o Copilot para planejar, implementar e verificar um recurso. Agora, a Tailspin Toys deseja automatizar o restante do trabalho da solicitação de pull, mantendo sob controle da pessoa desenvolvedora a autorização da mesclagem.

## Apresentação do Agent Merge

O **Agent Merge** automatiza o trabalho necessário para concluir uma solicitação de pull. Quando você o habilita, o Copilot resolve bloqueios da solicitação — corrige verificações de integração contínua que falharam, responde a comentários de revisão e faz rebase quando necessário — e, em seguida, habilita a mesclagem automática do GitHub quando o repositório permitir.

Até agora, você selecionou **Merge pull request** manualmente. O Agent Merge pode assumir essa responsabilidade. Revise o trabalho e confirme que está pronto antes de habilitar o Agent Merge.

## Usar o Agent Merge para gerenciar a solicitação de pull

Com todo o código criado, vamos revisar tudo em conjunto, criar a solicitação de pull e permitir que o Agent Merge gerencie o restante do processo.

1. Retorne ao Codespace.
2. Abra a caixa de diálogo do agente digitando `/agent`.
3. Selecione **Default** na lista de opções e pressione <kbd>Enter</kbd>.
4. Crie uma nova solicitação de pull usando o comando `/pr create`.
5. Ative o Agent Merge com `/pr agentmerge`.
6. O Copilot acompanhará o processo de integração contínua da solicitação de pull. Quando tudo for concluído com sucesso, ele realizará a mesclagem.
7. Confirme que recebeu uma mensagem do Copilot semelhante a "PR #14 was squash-merged successfully."

> [!IMPORTANT]
> O Agent Merge não contorna aprovações obrigatórias, proteção de branch, filas de mesclagem, configurações do repositório ou permissões ausentes. Se houver bloqueio, leia o motivo informado e conclua manualmente a mesclagem revisada quando o repositório permitir.

## Resumo e próximos passos

Você automatizou várias partes do processo de desenvolvimento, incluindo geração de código, testes e validação, além do processo de solicitação de pull. Você:

- aprendeu o que é Agent Merge e como ele automatiza o ciclo de vida da mesclagem;
- examinou a alteração completa do recurso e as evidências de verificação;
- criou a solicitação de pull da filtragem;
- habilitou o Agent Merge somente depois da revisão e confirmou que a solicitação foi mesclada.

A seguir, você [explorará outros comandos de barra úteis do Copilot CLI][next-lesson] para contexto, modelos, compartilhamento e delegação opcional ao agente de nuvem.

## Recursos

- [Gerenciar solicitações de pull com o Copilot CLI][manage-prs]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
