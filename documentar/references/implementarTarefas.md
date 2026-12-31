# Implementar tarefas ou revisar a implementação

Respeite as [regras comuns](../SKILL.md#regras-comuns) e as fontes normativas. Para revisar código já entregue, siga a [revisão avulsa](#revisão-avulsa-da-implementação). Executar pendências, criar documentos, gerar tarefas e fazer commits exigem pedidos próprios.

## Limites de autonomia

Consulte as confirmações explícitas do usuário na conversa, nas decisões da TechSpec e no histórico de execução. Se o escopo e o impacto forem os mesmos, mantenha a decisão sem perguntar de novo. O status `aprovado` da TechSpec indica apenas revisão documental.

[Peça confirmação](esclarecerProblema.md#rodadas) antes de mudar comportamento previsto, regras de negócio, contratos, permissões ou garantias de consistência sem autorização prévia. Faça o mesmo se houver risco concreto de piora relevante de desempenho. Explique o impacto e aguarde a resposta para a parte afetada.

### Consultas SQL e ORM

Com edição autorizada, decida como ler os dados dentro do escopo e das restrições explícitas. Distinga uma estimativa de duas consultas de um limite autorizado de duas. Só ultrapasse o limite com confirmação.

- **Leituras equivalentes.** Pode eliminar N+1, reutilizar uma leitura ainda válida, limitar colunas ou usar `EXISTS` para verificar existência. Confira os consumidores, inclusive chaves de relações, campos serializados e necessidade de reler dados atualizados.
- **Mudança de estratégia.** Para trocar subconsultas por junções, agregar no banco, processar em lotes, combinar ou adicionar leituras, compare resultados e custo com dados representativos em ambiente isolado. Conforme o risco, verifique nulos, duplicidades, ordem, paginação, escopos de acesso, concorrência e plano de execução.
- **Correção funcional.** Pode restaurar um requisito inequívoco já autorizado, mesmo que os registros retornados mudem. Demonstre o desvio e cubra a correção com um teste de regressão. Se for preciso decidir quem deve aparecer ou quais dados expor, consulte o usuário.

Essa autonomia não autoriza mudanças de esquema, índices, escrita ou exclusão de dados, isolamento entre usuários ou empresas, transações, bloqueios ou política de cache. Exija confirmação prévia para essas mudanças. Comprove e relate o resultado com inspeção e testes proporcionais ao risco. Se faltar evidência, deixe a otimização opcional como recomendação. Se a entrega depender da mudança, informe o impedimento.

## Revisão avulsa da implementação

**Por padrão, faça somente análise.** Pedidos como “revise”, “verifique” ou “sugira melhorias” não autorizam edições. Use o modo com edição apenas quando o usuário pedir que aplique mudanças, como em “revise e corrija”. Uma decisão técnica confirmada anteriormente não muda o modo da revisão.

Delimite as entregas pelo código, pelas referências e pelo índice, se disponível, mesmo com todas as tarefas concluídas. Confira o estado inicial e preserve documentos, pareceres e progresso. Não execute pendências.

Em análise, faça uma avaliação em leitura com os [critérios da revisão geral](revisarImplementacao.md#papel-do-revisor) e retorne os achados, sem iniciar o ciclo de correções. Com edição, coordene o [ciclo de revisão geral](revisarImplementacao.md) no escopo solicitado, mesmo sem índice. [Encerre](#encerrar) na conversa.

## Preparar a implementação

1. Use um único índice `.local/tarefas/tarefas.md` na pasta da funcionalidade ou manutenção. Se faltar, informe o caminho, sugira `$documentar gere as tarefas pendentes de <funcionalidade>` e pare. Valide a [integridade do conjunto](criarTarefas.md#integridade-do-conjunto) e os comandos de **Validação**. Sem pendências, avise e encerre.
2. Registre o estado inicial dos arquivos afetados com `git status --short`, o diff e a inspeção dos não rastreados. Sem Git, registre o conteúdo inicial.
3. [Identifique o fluxo](criarDoc.md#escolher-o-fluxo) pelas referências. Consulte fontes, código e testes. [Esclareça ambiguidades e decisões abertas](esclarecerProblema.md) conforme os [limites de autonomia](#limites-de-autonomia).

**Manutenção simples.** Confirme o comportamento a preservar ou a hipótese e a verificação esperada. Mudanças materiais voltam à autoria e ao fluxo completo antes da entrega afetada.

**Fluxo completo.** Antes de implementar ou auditar uma entrega retomada, conclua a [conferência prévia](revisarTarefas.md#conferência-antes-de-implementar) e passe PRD e TechSpec de **aprovado** para **em implementação**. Altere só status e data, confira a gravação e mantenha o status nas retomadas.

## Executar e retomar

O agente principal coordena a execução e acompanha o progresso pelo índice. Escolhe a primeira pendência com todas as dependências concluídas ou informa o impedimento. Confira escopo, dependências, critérios e conflitos nos arquivos individuais conforme necessário.

Na retomada, compare alterações e evidências com a tarefa. Faça o que falta ou audite a entrega pronta. Reaproveite registros individuais com evidências válidas mesmo com o índice desatualizado.

Se houver mudança material nas fontes ou na definição das tarefas durante a execução, suspenda o trabalho afetado, inclusive o delegado. Aplique as [condições de nova revisão](criarDoc.md#quando-revisar) antes de retomá-lo.

### Delegação e paralelismo

O agente principal implementa por padrão, mesmo em listas extensas. Respeite as permissões do ambiente, as instruções do projeto e os limites definidos pelo usuário. Sem suporte ou autorização para delegar, ou se o usuário pedir execução pelo próprio agente, implemente em série sem subagentes. Se pedir apenas execução sequencial, não execute tarefas simultâneas.

- **Delegue** tarefas ou partes delimitadas se o benefício compensar o custo de transmitir contexto, coordenar e conferir a entrega. Mesmo em série, você pode delegar a análise de logs e aplicar a correção.
- **Execute em paralelo** só se o ganho de tempo compensar a coordenação. Parta da tarefa escolhida, respeitando a ordem do índice e os recursos disponíveis. Inclua no lote apenas tarefas prontas e independentes de todas as já selecionadas. O agente principal pode executar uma e delegar as demais.

Execute em série se houver sobreposição de escrita, decisões interdependentes, disputa por recursos mutáveis ou isolamento insuficiente. Tarefas podem consultar a mesma dependência concluída, validada e estável. Valide alterações de contrato antes de iniciar a tarefa que depende dele.

### Implementação

**Antes de editar**, leia integralmente a tarefa, suas dependências e referências. Separe alterações preexistentes. Aplique os critérios de [simplicidade e cenários reais](../SKILL.md#simplicidade-e-cenários-reais) antes de escrever código ou testes. Siga a arquitetura, a geração de código e as verificações do projeto. Valide integrações com doubles, fakes ou ambiente isolado.

**Ao delegar**, use um contexto novo por tarefa, sem histórico da conversa. Defina escopo, resultado esperado e arquivos editáveis com seu estado inicial. Informe decisões, instruções do projeto, skills aplicáveis e caminhos do índice, da tarefa, das dependências e das fontes.

**Como subagente**, execute e teste apenas o trabalho atribuído. Não delegue nem edite o índice ou os arquivos de tarefas. Avise o agente principal se precisar ampliar o escopo ou resolver decisões pendentes. No [encerramento comum](criarDoc.md#encerramento), relate achados ou mudanças, arquivos, critérios comprovados, comandos, resultados e riscos residuais. Limite os logs aos trechos que explicam falhas.

## Auditar e registrar

O agente principal audita cada entrega e registra o progresso antes de liberar novas tarefas.

1. Compare os arquivos com o estado inicial. Confira atribuição, escopo, compatibilidade entre entregas e contratos afetados. Use o resumo do subagente para localizar evidências nos arquivos e resultados. Investigue lacunas e divergências.
2. [Revise o código e os testes](#revisar-código-e-testes) da tarefa no modo com edição e valide a entrega antes de registrá-la.
3. **Última pendência.** Aguarde as demais entregas e conclua o [ciclo de revisão geral](revisarImplementacao.md) antes de marcar a última tarefa, inclusive em manutenção simples ou retomada. Mantenha-a pendente se o ciclo ficar incompleto. Registre em `## Execução` as rodadas, decisões, correções e validações, sem criar pareceres em disco.
4. Comprove todos os passos, critérios e validações antes de marcá-los no arquivo individual. Mantenha uma única seção final `## Execução` com data AAAA-MM-DD, resumo, comandos, resultados e riscos residuais ou `Nenhum`. Inclua eventuais confirmações do usuário e atualize as evidências afetadas sem apagar o histórico. Só então marque a entrada no índice, preservando nome, link e ordem.

Se uma melhoria afetar uma entrega concluída, repita as validações pertinentes. Preserve o registro original e indique na seção `## Execução` da tarefa atual quais entregas foram revalidadas, com os comandos e resultados. Se uma regressão persistir, identifique a entrega e a falha, mantenha a tarefa atual pendente e não declare o conjunto concluído. Mudanças de requisitos que afetem entregas concluídas seguem o [fluxo de tarefas corretivas](revisarTarefas.md#avaliar-o-histórico).

Em caso de falha, bloqueio ou interrupção, preserve as mudanças e o progresso confirmado. Encerre a tarefa ou o lote antes de iniciar outro. Se o registro falhar, informe o estado do índice e os arquivos a recuperar.

## Revisar código e testes

- **Código.** Percorra o fluxo real. Identifique desvios desnecessários, duplicações, abstrações sem uso concreto, nomes ambíguos e responsabilidades que dificultam a leitura. O tamanho do método, por si só, não justifica dividi-lo.
- **Testes.** Confira [o gatilho da falha e o contrato simulado](../SKILL.md#simplicidade-e-cenários-reais). Antes de acrescentar uma proteção, verifique se o fluxo já trata a falha ou deve apenas propagá-la. Só remova um teste da entrega se os caminhos de entrada, os contratos e a cobertura restante comprovarem a redundância ou a impossibilidade do cenário. Preserve casos raros plausíveis, cobertura exigida e testes anteriores à entrega.
- **Eficácia.** [Confronte os dados e as verificações com regressões plausíveis](../SKILL.md#eficácia-dos-testes). Se uma passar despercebida, explique por que a suíte a aceitaria e qual resultado distinguiria a falha. Com edição autorizada no escopo, aplique o menor ajuste suficiente e execute os testes afetados.

**Somente análise.** Execute apenas verificações que não gravem arquivos. Se o comando puder escrever ou houver dúvida, pule a verificação e informe a limitação. Apresente na conversa os achados com localização, evidência, impacto e recomendação. Não altere arquivos.

**Com edição.** Aplique as correções solicitadas conforme os [limites de autonomia](#limites-de-autonomia), inclusive para [consultas SQL e ORM](#consultas-sql-e-orm). Restrinja as melhorias aos trechos da entrega em que haja benefício concreto e sejam preservados comportamento previsto, contratos, segurança e desempenho. Relate oportunidades fora do escopo apenas como recomendações. Confira o diff e valide a entrega com os comandos pertinentes do projeto e, com Git, `git diff --check`. Repita verificações insuficientes ou afetadas pelas correções. Informe o que não conseguiu comprovar.

## Encerrar

Limite o [encerramento comum](criarDoc.md#encerramento) ao escopo pedido. Informe entregas revisadas, melhorias aplicadas, arquivos alterados, validações, riscos e decisões pendentes. Com edição, informe o resultado das rodadas de revisão geral. Na implementação, confirme todos os itens `[x]` e a conclusão do ciclo antes de declarar a entrega concluída.
