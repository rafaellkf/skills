# Documentar uma funcionalidade

## Escolher o fluxo

Use o fluxo completo para módulos novos ou mudanças materiais. Uma mudança é material quando altera comportamento esperado, requisitos, regras de negócio, segurança, autorização, cache, integrações, compatibilidade, configuração de plataforma ou requisitos não funcionais. Compare com o comportamento especificado, independentemente do esforço ou da quantidade de arquivos.

Use a [manutenção simples](criarTarefas.md#entrada-e-modo) para restaurar comportamento especificado, refatorar internamente ou investigar uma hipótese sem mudança normativa. Se surgir mudança material, encaminhe à autoria antes de ajustar as tarefas.

## Coordenação

Aplique as [regras comuns](../SKILL.md#regras-comuns). Em um pedido genérico de documentação de funcionalidade, execute as etapas 1 a 4 sem exigir aprovação intermediária quando as decisões estiverem resolvidas. Em entrevistas e debates, aguarde a [confirmação da síntese](esclarecerProblema.md#encerrar-ou-retomar) para considerar as decisões resolvidas. Em manutenção simples, use diretamente o guia de tarefas. Para uma etapa isolada, respeite os limites do [pedido](../SKILL.md#escolher-a-etapa).

Se uma revisão encontrar um impedimento no fluxo coordenado, preserve o parecer e encaminhe o problema à autoria ou à geração de tarefas. Quando as fontes determinarem a solução, corrija automaticamente na etapa responsável e repita as revisões afetadas com revisores independentes. Por exemplo, complete uma omissão da TechSpec com base em um requisito já definido no PRD. Para uma dependência incorreta entre tarefas, ajuste as pendências e revise apenas o conjunto se as fontes continuarem válidas.

Quando faltar uma decisão, siga o [roteiro de esclarecimento](esclarecerProblema.md). Se o mesmo bloqueio persistir sem novas evidências ou a correção não for viável, pare e informe o que tentou, a causa e a decisão necessária. Não repita uma tentativa idêntica nem avance com parecer incompleto.

## Entrada e contextos

Autoria, coordenação e geração de tarefas podem compartilhar contexto. Cada revisor usa um contexto novo, sem histórico da autoria, da geração ou do outro parecer. A coordenação fica no contexto que conduz o fluxo. Sem delegação automática, entregue os comandos dos guias de revisão para chats novos e aguarde os resultados no contexto de origem.

## Ciclo de status

- **rascunho** indica autoria incompleta. **em validação** indica documento preparado para revisão. Em reavaliações favoráveis sem alteração material, preserve os estados **aprovado** e **em implementação**.
- Somente a [revisão documental](revisarDoc.md) atribui **aprovado**. O [executor](implementarTarefas.md) atribui **em implementação** no início da execução do fluxo completo. Concluir o índice não altera o status. Para reabrir documentos em estado **implementado** ou **obsoleto**, confirme primeiro o pedido explícito de atualização. Nesse caso, passe o documento para **em validação** antes da alteração material.
- Antes de uma alteração material autorizada em PRD ou TechSpec com status **aprovado** ou **em implementação**, passe o documento afetado para **em validação**. Se o PRD exigir atualizar a solução técnica, siga a [preparação da TechSpec](criarTechspec.md#preparar-uma-atualização). Para complementos de fontes aprovadas, passe os dois documentos para **em validação**.
- Marcações entre colchetes que comecem exatamente por `PENDENTE` são permitidas no PRD e na TechSpec apenas em **rascunho** ou **em validação**. Decisões relevantes em aberto impedem concluir a autoria e aprovar o par.

### Preparar o par para revisão

Prepare o par quando ambos os documentos estiverem disponíveis e a autoria estiver completa. Um pedido somente de PRD pode terminar sem TechSpec. Um documento associado em **rascunho** ou **obsoleto** precisa ser tratado pela autoria correspondente.

1. Confira se os dois documentos estão completos e coerentes, com as decisões relevantes fechadas.
2. Passe ambos para **em validação** e atualize a data. Cada guia altera apenas seu conteúdo; no associado, somente `Status:` e `Última atualização:`. Preserve o conteúdo do PRD em atualização exclusivamente técnica.
3. Confira os metadados antes de encaminhar à revisão.

## Quando revisar

Estas condições se aplicam ao fluxo completo. Na manutenção simples, siga as verificações dos guias de geração e implementação.

- Conclua a revisão documental antes de gerar tarefas e a revisão das tarefas antes de implementar. Aceite documentos **aprovado** ou **em implementação** com revisão atual favorável. Na ausência do índice em uma retomada, siga a [reconstrução de pendências](criarTarefas.md#retomada-sem-índice).
- Na mesma execução, aproveite as revisões concluídas enquanto o conteúdo avaliado permanecer materialmente igual. Correções editoriais, datas e progresso previsto não exigem nova revisão antes de cada tarefa ou lote.
- No uso avulso ou na retomada em outro chat, revise os documentos atuais antes de gerar tarefas; antes de implementar, revise documentos e tarefas atuais. Um status ou parecer salvo, isoladamente, não comprova essa avaliação.
- Mudança material nas fontes exige revisão documental, ajuste das tarefas afetadas e revisão do conjunto. Alteração apenas na definição das tarefas exige revisar o conjunto. Preserve as entregas concluídas.
- Se houver mudança material durante uma revisão, refaça as avaliações afetadas sobre o conteúdo atualizado antes de consolidar.

## Pareceres e alterações

Registre as revisões concluídas em `.local/revisoes/revisao-documental.md` e `.local/revisoes/revisao-tarefas.md`, na pasta da funcionalidade. Use o encerramento abaixo com data e fontes avaliadas. Resuma a cobertura sem recapitular cada cenário. Para cada achado, indique localização, evidência e consequência.

Os pareceres documentam a avaliação realizada. Preserve arquivos antigos até uma nova revisão concluída substituir o parecer correspondente. Dispense marcadores de desatualização: o avanço depende das condições de revisão acima e da conferência do resultado atual, inclusive sua gravação.

## 1. Autoria

Siga [criarPrd.md](criarPrd.md) e depois [criarTechspec.md](criarTechspec.md). Reutilize o conteúdo válido existente. Preserve o formato dos documentos antigos, salvo [migração solicitada](../SKILL.md#migração-sob-demanda). Use o [roteiro de esclarecimento](esclarecerProblema.md) para decisões abertas. Lacunas de produto descobertas na solução técnica voltam ao PRD. Ao concluir a autoria, prepare o par para revisão.

## 2. Revisão documental

Siga [revisarDoc.md](revisarDoc.md), com os revisores de compreensão e técnico separados. Avance com resultado **Pronta** e metadados conferidos. Com impedimentos, encaminhe à autoria antes das tarefas.

## 3. Geração ou ajuste de tarefas

Siga [criarTarefas.md](criarTarefas.md), no fluxo completo. Com tarefas pendentes, confira o índice e encaminhe à revisão. Sem trabalho restante, apresente as evidências e encerre sem tarefas artificiais.

## 4. Revisão de tarefas

Siga [revisarTarefas.md](revisarTarefas.md) com um revisor independente da geração. Repita a correção e a revisão conforme as [regras de coordenação](#coordenação). Encerre com o parecer e a localização do índice após a aprovação. A implementação depende de solicitação separada.

## Encerramento

Use estes quatro itens curtos em Markdown nos retornos dos guias:

- **Resultado:** conclusão da etapa; nas revisões, `Pronta` ou `Não pronta` somente após avaliação concluída. Informe bloqueio ou falha quando a etapa não puder ser concluída.
- **Arquivos:** caminhos confirmados das fontes e dos artefatos envolvidos, distinguindo os gravados; informe quando nenhum arquivo foi gerado.
- **Impedimentos:** achados ou causa do bloqueio, com evidências pertinentes; use `Nenhum` quando não houver.
- **Próxima ação:** próximo passo ou correção necessária.

Inclua as verificações realizadas quando pertinentes e preserve as justificativas relevantes nos documentos. Dispense histórico da entrevista e contratos de saída específicos para cada tipo de erro.
