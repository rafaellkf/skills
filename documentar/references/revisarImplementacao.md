# Revisão geral da implementação

Na última tarefa ou em uma revisão avulsa com edição, o agente principal coordena as rodadas e aplica as correções. Quem receber apenas o papel de revisor executa [uma avaliação em leitura](#papel-do-revisor) e encerra.

## Preparar cada rodada

Mantenha a coordenação no contexto original. Para cada rodada, delegue a um novo revisor sem herdar a conversa. Envie somente o papel, o escopo completo, as instruções aplicáveis, as decisões confirmadas, os caminhos das fontes e a base de comparação disponível. Identifique alterações alheias. Omita justificativas informais, listas de correções e pareceres anteriores.

Se a delegação isolada estiver indisponível ou não for permitida, forneça o pedido preenchido para um chat novo no mesmo projeto e aguarde o retorno na conversa original. Uma autorrevisão não conta como rodada independente.

~~~text
$documentar Atue apenas como revisor independente da implementação de <escopo>.
Consulte <fontes e caminhos>. Considere <decisões e restrições confirmadas>.
Use <base de comparação e limites da entrega>. Revise o conjunto em leitura
e devolva o parecer completo nesta conversa.
~~~

## Papel do revisor

Siga as [regras comuns](../SKILL.md#regras-comuns) e o modo [somente análise](implementarTarefas.md#revisar-código-e-testes). Não delegue, não edite arquivos nem consulte pareceres anteriores. Leia as tarefas até `## Execução`. A coordenação fornece separadamente os fatos e decisões confirmadas dessa seção que forem necessários. Relate dúvidas à coordenação.

1. Reconstrua o comportamento esperado a partir do pedido, PRD, TechSpec, complementos, índice e tarefas disponíveis. Na manutenção simples, use o comportamento a preservar ou a hipótese em avaliação. Identifique lacunas que impeçam a análise.
2. Confira cada requisito, contrato e critério de aceite no código e nos testes atuais. Percorra os fluxos reais, inclusive limites, falhas e integrações. Avalie a [eficácia dos testes](../SKILL.md#eficácia-dos-testes) nas interações entre entradas e nos efeitos que o retorno pode ocultar. Cubra toda a entrega solicitada, incluindo execuções anteriores e trechos inalterados na última rodada. Use o diff apenas para orientar a inspeção.
3. Compare as entregas entre si. Investigue regressões, regras duplicadas, nomes inconsistentes, consultas repetidas e testes equivalentes. Confira a [necessidade de abstrações e tratamentos de falha](../SKILL.md#simplicidade-e-cenários-reais). Se uma simulação divergir da aplicação, indique o contrato ou a validação que impede o cenário e o que pode ser simplificado. Conforme o impacto, confira autorização, dados, concorrência e desempenho.
4. Retorne na conversa o escopo coberto, evidências, verificações e limitações. Para cada achado, indique localização, cenário, consequência e recomendação. Separe impedimentos de sugestões opcionais. Se nada encontrar, diga isso. Sinalize avaliações incompletas.

## Coordenar as correções

1. Confira a cobertura e a versão avaliada. Se a rodada for parcial ou o conteúdo tiver mudado durante a avaliação, resolva a causa e solicite outra rodada independente antes de concluir.
2. Confirme os achados nas fontes e no código. Agrupe causas repetidas, descarte falsos positivos com justificativa e não altere código por preferência de estilo. Separe correções autorizadas, decisões necessárias e recomendações fora do escopo.
3. Aplique em conjunto as correções independentes dentro dos [limites de autonomia](implementarTarefas.md#limites-de-autonomia). [Valide o código e os testes com edição](implementarTarefas.md#revisar-código-e-testes) de todas as entregas afetadas, reaproveitando verificações ainda válidas. Após qualquer correção, reinicie a contagem e faça outra revisão completa em contexto novo, mesmo que os testes tenham passado.
4. Quando só restarem decisões necessárias, [agrupe as perguntas](esclarecerProblema.md#rodadas) com impacto e recomendação. Pergunte antes se a resposta bloquear o trabalho. Preserve pendências entre rodadas sem repetir perguntas já resolvidas. Após a resposta, aplique o que foi autorizado e repita o ciclo se mudar a entrega ou os critérios. Mudanças materiais seguem as [revisões das fontes e tarefas](criarDoc.md#quando-revisar).

## Quando encerrar

Exija **uma rodada completa sem correções necessárias** sobre a versão final. Para entregas críticas ou complexas, como mudanças de autorização ou concorrência entre transações, exija **duas rodadas consecutivas** nessa condição, cada uma em contexto novo. Justifique a escolha pelo risco. Recomendações opcionais não reiniciam o ciclo.

Só conclua com as validações exigidas comprovadas e sem impedimentos ou decisões necessárias em aberto. Se um bloqueio persistir sem novas evidências, as correções se anularem ou não houver como avançar, interrompa sem declarar conclusão. Relate a causa, as tentativas e o que falta para retomar.
