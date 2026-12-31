# Revisar as tarefas de implementação

Use este guia no fluxo completo antes da implementação ou retomada. Confira o vínculo entre requisitos, entregas e verificações. Na manutenção simples, aplique a integridade e as validações dos guias de geração e implementação.

## Entrada e contexto

Receba o índice `.local/tarefas/tarefas.md` na pasta da funcionalidade. Siga as [regras comuns](../SKILL.md#regras-comuns), as condições de revisão e o encerramento. Na coordenação, conclua a revisão documental atual conforme [quando revisar](criarDoc.md#quando-revisar) antes de avaliar o conjunto.

Na coordenação, delegue a um revisor em contexto novo, sem histórico da geração nem pareceres anteriores. Envie o caminho do índice, o papel e a confirmação de que a revisão documental atual foi concluída nesta execução. Sem delegação, preencha o comando abaixo para um novo chat no mesmo projeto e aguarde o retorno.

~~~text
$documentar Atue apenas como revisor independente das tarefas de <caminho do índice tarefas.md>.
A coordenação já concluiu a revisão documental nesta execução. Confira as fontes atuais, grave o parecer local e retorne o resultado da revisão.
~~~

Quando receber esse papel, faça a avaliação diretamente, sem delegar outra vez. Preserve as tarefas e o progresso. Escreva apenas o parecer local da avaliação concluída. Se o material tiver mudado desde a revisão documental, informe a coordenação para renovar a revisão afetada.

## Fontes e avaliação

A pasta da funcionalidade fica dois níveis acima da pasta do índice, em `../..` a partir de `.local/tarefas/`. Leia o índice, todos os arquivos individuais de nome canônico ao lado dele, o PRD, a TechSpec e os Markdown complementares diretos. Siga somente links de tarefa que resolvam para arquivos individuais da pasta de tarefas.

Aplique a [integridade do conjunto](criarTarefas.md#integridade-do-conjunto). Consulte código, testes e configuração para avaliar cobertura e viabilidade. Alterações no conteúdo avaliado seguem as condições de nova revisão do guia comum.

### Avaliar o histórico

Preserve as tarefas concluídas como registro da entrega e das fontes da época, inclusive referências a requisitos retirados ou substituídos. Uma referência histórica isolada não bloqueia a revisão nem comprova atendimento ao requisito atual.

Na [retomada sem índice anterior](criarTarefas.md#retomada-sem-índice), verifique por conta própria no código e nos testes se as entregas sem tarefa local já estão atendidas. Não exija uma tarefa histórica para uma entrega comprovada. Registre lacunas sem cobertura.

Confira quais entregas continuam válidas nas fontes atuais. Se uma mudança afetar entrega concluída, exija tarefa corretiva explícita com referência à original, aos requisitos atuais e às verificações necessárias. Avalie a cobertura pelas entregas ainda válidas e pelas correções previstas, sem reabrir tarefas concluídas. Tarefas pendentes e comportamentos mantidos precisam de respaldo nas fontes vigentes.

### Impedimentos

Registre impedimentos demonstráveis, com localização, evidência e consequência:

- Requisito ou critério sem entrega correspondente ou verificação objetiva, mesmo com ID citado.
- Comportamento, contrato ou decisão sem respaldo nas fontes, ou tarefas de outra origem no índice.
- Tarefa que exige [tratamento ou teste de falha](../SKILL.md#simplicidade-e-cenários-reais) para um estado comprovadamente inalcançável no ponto avaliado.
- Índice, arquivo ou dependência que impeça a execução.
- Entrega ou verificação que exija decisão ainda aberta.

Agrupe achados da mesma causa. Encaminhe problemas de decomposição à correção de pendências. Decisões normativas voltam à autoria e à revisão documental antes do ajuste.

## Registrar o resultado

Com avaliação concluída, grave `.local/revisoes/revisao-tarefas.md` conforme as [regras dos pareceres](criarDoc.md#pareceres-e-alterações). Use **Pronta** sem impedimentos ou **Não pronta** com achados e encaminhamento. Liste índice, tarefas e documentos avaliados. Confira a gravação e retorne pelo encerramento comum.

## Conferência antes de implementar

No início da implementação ou na retomada, siga [quando revisar](criarDoc.md#quando-revisar). Avance com revisões documental e de tarefas **Pronta**, concluídas sobre o conteúdo atual. Na mesma execução, reaproveite-as conforme as regras comuns; dispense repetição por tarefa ou lote quando houver apenas o progresso previsto.

Com impedimentos, encaminhe problemas documentais à autoria e os restritos às tarefas à correção e revisão do conjunto. Preserve o progresso enquanto resolve o trabalho afetado.
