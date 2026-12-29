# Revisar a prontidão de PRD e TechSpec

Avalie se as fontes permitem gerar tarefas, com revisores de compreensão e técnico independentes. Registre impedimentos demonstráveis e encaminhe decisões ausentes à autoria.

## Entrada e isolamento

Para uma avaliação completa, receba a pasta com `prd.md`, `techspec.md` e os Markdown complementares diretos. Siga as [regras comuns](../SKILL.md#regras-comuns), o ciclo de status, as condições de revisão e o encerramento. Confira fontes legíveis e Base da TechSpec apontando para o PRD da pasta. Aceite o par **em validação**, **aprovado** ou **em implementação**; documentos em **rascunho**, **implementado** ou **obsoleto** precisam do encaminhamento de autoria previsto no ciclo de status.

A coordenação pode ficar no contexto solicitante. Abra um contexto novo para cada revisor, sem histórico da autoria ou do outro parecer. Passe somente pasta, papel e instruções aplicáveis. Os revisores leem as fontes documentais atuais e trabalham somente em leitura, sem consultar pareceres anteriores.

Ao receber um papel específico, execute apenas sua avaliação em leitura, sem delegar novamente. Se o pedido avulso abranger só um documento, avalie apenas esse documento e informe que a prontidão do par não foi verificada. Não altere status nem emita parecer de aprovação conjunta nesse caso. Ao receber a pasta para revisão completa, coordene os dois papéis e aguarde ambos. Eles podem trabalhar em paralelo.

## Modo manual

Sem delegação automática, entregue os comandos preenchidos para dois chats novos no mesmo repositório. Peça que os dois retornos completos sejam trazidos ao contexto de origem para consolidação. Aguarde ambos antes do veredito.

~~~text
$documentar Atue apenas como revisor de compreensão para <pasta>.
Retorne somente o parecer desse papel.
~~~

~~~text
$documentar Atue apenas como revisor técnico para <pasta>.
Retorne somente o parecer desse papel.
~~~

## Pareceres independentes

- **Compreensão:** use PRD, TechSpec e complementos documentais. Parafraseie problema, estado atual descrito, resultado esperado e fluxos. Identifique ambiguidades que levem a entregas, comportamentos, contratos ou testes diferentes. Avalie se os documentos se explicam sem preencher lacunas pela inspeção do código.
- **Técnico:** compare requisitos e critérios com solução, contratos e testes. Confirme fatos no código e na configuração. Confira arquitetura, reutilização, dados, estados de interface, integrações e plataforma quando afetados. Diferencie o existente do proposto.

Use o [encerramento comum](criarDoc.md#encerramento), identificando papel e pasta no resultado, fontes lidas em arquivos e achados em impedimentos. O revisor de compreensão inclui uma síntese curta no resultado. Esses retornos são avaliações individuais; somente a consolidação conclui a revisão documental.

## Critérios de avaliação

Cada achado identifica localização, evidência e consequência para definir ou executar tarefas. Problemas externos ao escopo só bloqueiam com efeito demonstrável sobre ele. Melhorias independentes não integram os achados de prontidão.

- **Contradição:** cite as afirmações incompatíveis, distinguindo fatos atuais de mudanças propostas.
- **Decisão ausente:** escolha necessária para entrega, comportamento, contrato, dependência ou teste. Marcações entre colchetes que comecem por `PENDENTE` no PRD ou na TechSpec são achados; em complemento, quando impedirem essa definição.
- **Complexidade desnecessária.** Aponte abstrações, estados ou tratamentos de falha sem requisito, restrição do projeto ou cenário plausível que os justifique. Se um recurso existente ou uma solução mais simples preservar os requisitos e as garantias do fluxo, indique o que pode ser retirado.
- **Relevância dos testes.** Confira se cada teste proposto verifica um comportamento esperado ou uma regressão plausível e tem um resultado observável. Para cenários de falha, identifique como a condição pode ocorrer nos fluxos, nas entradas ou nas dependências do sistema. Uma falha rara pode justificar um teste quando há um gatilho plausível e impacto relevante.
- **Risco de dados ou segurança:** perda, corrupção, cache indevido, exposição, falha de autorização ou efeito parcial plausível e sem tratamento.
- **Dependência sem responsável:** condição necessária à implementação ou ativação sem responsável por garanti-la.

## Consolidação e resultado

1. Confira uma avaliação concluída por papel, para a mesma pasta e fontes atuais. Retorno ausente ou incompleto impede concluir a revisão. Mudanças nas fontes seguem as [condições de nova revisão](criarDoc.md#quando-revisar).
2. Confira síntese e achados nas fontes. Agrupe causas repetidas e resolva divergências pelas evidências, preservando lacunas reais de compreensão. Se faltar sustentação para um parecer, solicite nova avaliação do papel; decisões ausentes voltam à autoria.
3. Com impedimentos, deixe o par **em validação**. Sem impedimentos, aprove os documentos **em validação** e preserve os status dos já **aprovado** ou **em implementação**, quando não houve alteração material. Altere somente status e data quando necessário.
4. Grave `.local/revisoes/revisao-documental.md` conforme as [regras dos pareceres](criarDoc.md#pareceres-e-alterações), incluindo a síntese de compreensão e os achados consolidados. Use **Pronta** sem impedimentos ou **Não pronta** com os achados e o encaminhamento.
5. Confira parecer e metadados antes de retornar. Em falha, informe o estado confirmado e bloqueie o avanço; um arquivo de revisão anterior não substitui o resultado desta avaliação.
