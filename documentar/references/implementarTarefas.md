# Implementar tarefas

Use este guia somente mediante solicitação explícita de implementação. Execute os itens pendentes de um único `tarefas.md`, preservando ordem, fontes normativas e trabalho alheio. Autoria, geração de tarefas e commits dependem de solicitações próprias; revisões necessárias seguem as regras abaixo.

## Preparar

1. Receba o índice `.local/tarefas/tarefas.md` na pasta da funcionalidade ou da manutenção. Se faltar o índice, informe o caminho esperado e proponha `$documentar gere as tarefas pendentes de <funcionalidade>`. Não crie uma lista implícita para executar. Siga as [regras comuns](../SKILL.md#regras-comuns). Valide a [integridade do conjunto](criarTarefas.md#integridade-do-conjunto) e os comandos de **Validação**. Sem entradas ou com todos os itens concluídos, informe que não há pendências e encerre.
2. Identifique a origem pelas referências e pela [classificação do fluxo](criarDoc.md#escolher-o-fluxo). Esclareça uma origem ambígua. Registre o estado inicial dos arquivos afetados para comparar as mudanças desta execução. Com Git, use `git status --short`, o diff e a inspeção dos arquivos afetados fora do rastreamento. Sem Git, inspecione e registre o conteúdo inicial desses arquivos.
3. Consulte fontes, código e testes. No fluxo completo, siga a [conferência antes de implementar](revisarTarefas.md#conferência-antes-de-implementar). Na manutenção simples, confirme o comportamento a preservar ou a hipótese e a verificação esperada. Use o [roteiro de esclarecimento](esclarecerProblema.md) para decisões abertas. Mudanças materiais voltam à autoria e ao fluxo completo antes da entrega afetada.
4. No fluxo completo, após as revisões atuais, passe PRD e TechSpec de **aprovado** para **em implementação** antes de executar a primeira tarefa ou auditar uma entrega retomada. Altere somente status e data, confira a gravação e preserve esse status nas retomadas.

## Executar e retomar

Execute pelo próprio agente, uma tarefa por vez. Escolha a primeira pendente na ordem do índice cujas dependências estejam concluídas. Se nenhuma estiver pronta, informe o impedimento.

Leia integralmente a tarefa, suas dependências e referências. Identifique os arquivos afetados e separe as alterações preexistentes antes de editar. Siga a arquitetura, a geração de código e as verificações do projeto. Valide integrações com doubles, fakes ou ambiente isolado.

Na retomada, compare as alterações e as evidências com a tarefa. Com atribuição clara, faça o que falta ou audite a entrega já pronta. Se a atribuição for incerta, preserve as alterações e esclareça o impedimento antes de continuar o trabalho afetado.

Reaproveite as revisões durante o progresso previsto. Se surgir mudança material nas fontes ou na definição das tarefas, siga as condições de nova revisão do guia comum.

## Delegação opcional

Use subagentes de implementação somente quando o usuário solicitar. Sem suporte à delegação, mantenha a execução sequencial. A independência das revisões segue seus próprios guias.

- Delegue tarefas prontas e independentes, com um contexto separado por tarefa. Defina os arquivos de cada subagente, sem sobreposição de escrita nem conflito de contratos, decisões ou recursos mutáveis. Com dependências compartilhadas ou isolamento insuficiente, execute em série.
- Forneça índice, tarefa, dependências, fontes, estado inicial dos arquivos, limites, instruções do projeto e skills aplicáveis. O subagente escreve apenas nos arquivos atribuídos; o executor mantém o progresso.
- Peça o retorno pelo [encerramento comum](criarDoc.md#encerramento), incluindo comandos e resultados, critérios comprovados e riscos residuais. Audite as entregas antes de abrir o próximo lote.

## Auditar e registrar

1. Ao concluir cada tarefa ou lote, compare os arquivos alterados com o estado inicial. Confira a atribuição das mudanças e sua relação com o escopo.
2. Comprove passos, critérios e validações com evidência objetiva. Revise as responsabilidades e os contratos afetados. Execute as verificações pertinentes do projeto e, se houver Git, use `git diff --check`. Repita as verificações insuficientes.
3. Para cada tarefa comprovada, marque passos, critérios e validações no arquivo individual. Grave ou atualize uma única seção final `## Execução`, com data AAAA-MM-DD, resumo, comandos, resultados e riscos residuais ou `Nenhum`. Depois marque a entrada correspondente no índice, preservando nome, link e ordem.

Em falha, bloqueio ou interrupção, preserve as alterações e o progresso confirmado e encerre a tarefa ou lote antes de iniciar outro. Se o registro falhar, informe o estado do índice e os arquivos a recuperar. Na retomada, audite as pendências e reaproveite registros individuais cujas evidências continuem válidas.

## Encerrar

Use o encerramento comum para informar tarefas concluídas, validações, arquivos alterados e riscos residuais. Confirme que todos os itens estão `[x]` quando o índice estiver completo. Restrinja a conclusão ao escopo da lista.
