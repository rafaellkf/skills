# Criar ou corrigir tarefas de implementação

## Entrada e modo

Execute mediante solicitação explícita ou encaminhamento da coordenação. Identifique a pasta da funcionalidade ou da manutenção pelas [regras comuns](../SKILL.md#regras-comuns). Use uma única origem para o conjunto, conforme a [classificação do fluxo](criarDoc.md#escolher-o-fluxo).

- **Fluxo completo.** Conclua a revisão documental atual conforme [quando revisar](criarDoc.md#quando-revisar) e leia integralmente PRD, TechSpec e todos os Markdown complementares diretos.
- **Manutenção simples.** Use a solicitação, o código e os testes existentes para confirmar objetivo, limites, comportamento a preservar ou hipótese e verificação esperada. PRD e TechSpec são opcionais neste modo.

Inspecione o código, os testes e a configuração afetada para distinguir o trabalho entregue do que ainda falta. Confirme caminhos, dependências e comandos. Consulte a documentação oficial quando precisar confirmar uma API ou configuração ainda indefinida. Siga o [roteiro de esclarecimento](esclarecerProblema.md) e encaminhe decisões normativas à autoria e à revisão. Uma decisão necessária em aberto ou uma interrupção bloqueia a gravação.

## Geração inicial e correção de pendências

Quando `tarefas.md` estiver ausente, faça a geração inicial, observando a [retomada sem índice](#retomada-sem-índice). Se o índice existir, leia-o com os arquivos atuais e confirme a origem pelas referências. O índice é a fonte do progresso. Use a correção de pendências para um índice da mesma origem, mesmo que todos os itens estejam desmarcados. Se a origem for ambígua, esclareça antes de gravar. Se for diferente, preserve o conjunto, informe o bloqueio e indique outra pasta documental para o novo conjunto.

Na correção, preserve entradas `[x]`, IDs, arquivos, evidências e ordem relativa das concluídas. Ajuste, acrescente, remova ou reordene somente tarefas pendentes. Preserve os nomes e IDs das tarefas mantidas. Atribua a cada tarefa nova um número acima do maior do índice anterior. Siga a [avaliação do histórico](revisarTarefas.md#avaliar-o-histórico) para referências preservadas e entregas corretivas.

### Retomada sem índice

Se os documentos estiverem **em implementação** ou houver entregas parciais sem índice, use a revisão documental atual e reconstrua somente as pendências da cópia disponível. Preserve o status dos documentos quando o conteúdo continuar válido.

1. Procure arquivos de tarefas sem índice. Confira origem, dependências, registros de execução e eventuais conflitos. Preserve os arquivos. Se não puder reconstruir sem sobrescrever, misturar origens ou perder histórico, informe os caminhos e solicite reconciliação antes de gravar.
2. Compare cada requisito e critério aplicável com o código, a configuração e os testes. Registre no retorno qual evidência comprova cada entrega existente. Para uma entrega parcial, decomponha só o que falta, incluindo verificações ainda exigidas. Se as evidências forem inconclusivas, esclareça antes de declarar uma entrega pronta ou pendente.
3. Gere apenas tarefas abertas para as lacunas comprovadas. Use IDs novos para as pendências. Não tente adivinhar IDs, conclusões ou evidências do índice perdido. Confira a cobertura somando as entregas verificadas às novas tarefas e encaminhe o conjunto à revisão independente. Só inicie implementação mediante pedido explícito.

### Quando não restar trabalho

Se fontes, código e testes confirmarem que não há entregas a decompor, retorne **Sem tarefas** com a justificativa e as evidências. Sem índice existente, não crie índice nem tarefas artificiais.

Com índice existente, preserve as concluídas e remova somente pendências comprovadamente obsoletas conforme as regras de correção. Qualquer ajuste segue a [gravação e conferência](#decompor-e-gravar) abaixo. O índice pode ficar sem entradas nesse caso. Retorne **Sem tarefas** apenas quando não restar item pendente. Uma tarefa pendente cuja implementação pareça pronta continua exigindo auditoria do executor; não a descarte nem a marque como concluída.

## Decompor e gravar

1. Mapeie todos os RF, RN, RNF, CA e as decisões e restrições aplicáveis a entregas e verificações, inclusive as já comprovadas sem tarefa local. Referencie os IDs e as seções das fontes, inclusive dos complementos afetados. Na manutenção simples, vincule as tarefas ao comportamento ou à hipótese, sem inventar IDs.
2. Agrupe mudanças em entregas coesas e use apenas dependências diretas e necessárias. Indique como verificar cada entrega de forma objetiva. Reaproveite a cobertura existente. Antes de incluir uma nova camada, proteção ou teste de falha, vincule a tarefa à [necessidade atual ou ao cenário alcançável](../SKILL.md#simplicidade-e-cenários-reais) que a justifica. Confirme os comandos no projeto. Use dados sintéticos e isole integrações e serviços com doubles, fakes, ambiente isolado ou verificação controlada.
3. Prepare a proposta com o modelo e valide cobertura e [integridade](#integridade-do-conjunto) antes de gravar. Na geração inicial, numere a partir de `01` e deixe os itens pendentes. Use nomes minúsculos sem acentos, separados por hífen.
4. Registre o estado anterior dos arquivos afetados. Grave tarefas e, por último, o índice; remova somente arquivos de pendências obsoletas do índice anterior. Releia e confira a integridade.
5. Em falha de gravação ou conferência, recupere somente as alterações desta execução quando for seguro, preservando mudanças concorrentes. Informe o estado confirmado e a recuperação necessária. Um conjunto inconsistente impede a revisão e a implementação.

A geração escreve somente o conjunto local. Encaminhe alterações de fontes normativas, código e configuração aos seus fluxos próprios.

## Modelo canônico

Use `.local/tarefas/` para o índice e um Markdown por tarefa. Dê a cada tarefa um título com verbo no infinitivo e uma entrega identificável. Remova placeholders e instruções.

### Índice tarefas.md

~~~markdown
# Tarefas - <Nome da funcionalidade ou manutenção>

- [ ] [01-<título-em-kebab-case>.md](01-<título-em-kebab-case>.md)
- [ ] [02-<título-em-kebab-case>.md](02-<título-em-kebab-case>.md)
~~~

### Arquivo individual de tarefa

No fluxo completo, use os IDs e links para evitar transcrever regras e tabelas de teste. Agrupe critérios com a mesma verificação e explicite o resultado observável. Na manutenção simples, inclua o contexto necessário para executar a tarefa sem PRD ou TechSpec.

~~~markdown
# 01 - <Verbo no infinitivo e entrega>

## Objetivo

<Resultado técnico observável em uma frase.>

## Contexto

<Restrição ou fato do projeto que orienta a execução.>

## Dependências

Nenhuma.

## Referências

- <No fluxo completo: link relativo para ../../prd.md com os RF, RN, RNF e CA aplicáveis.>
- <No fluxo completo: link relativo para ../../techspec.md com a seção ou decisão aplicável.>
- <Na manutenção simples: solicitação, código e testes que definem o comportamento preservado ou a hipótese investigada.>

## Passos

- [ ] <Ação necessária para produzir a entrega>.

## Critérios de aceite

- [ ] <Resultado observável e IDs dos critérios aplicáveis, se houver>.

## Validação

- [ ] <Verificação específica da entrega ou referência precisa aos cenários da TechSpec>.
- [ ] Executar <comando direcionado e confirmado>.
~~~

Quando houver dependências, substitua `Nenhuma.` por links relativos para tarefas anteriores.

~~~markdown
## Dependências

- [01 - <Título da dependência direta>](01-<título-em-kebab-case>.md)
~~~

### Integridade do conjunto

- O índice tem um único H1 e pelo menos uma tarefa, exceto na [correção sem trabalho restante](#quando-não-restar-trabalho). Fora linhas vazias, use somente entradas `- [ ] [arquivo.md](arquivo.md)` ou `- [x] [arquivo.md](arquivo.md)`. Rótulo e destino são iguais e apontam diretamente para um arquivo `NN-<título-em-kebab-case>.md` da pasta. Cada arquivo com nome canônico aparece uma vez no índice.
- Cada tarefa tem ID único e segue o modelo, com o [registro de execução](implementarTarefas.md#auditar-e-registrar) quando já gravado. Na geração inicial, os IDs são sequenciais. Na correção, podem ter lacunas e a ordem do índice prevalece.
- **Dependências** contém `Nenhuma.` ou links relativos válidos para tarefas anteriores do índice. Uma tarefa concluída exige dependências concluídas.

## Saída

Retorne pelo [encerramento comum](criarDoc.md#encerramento), indicando o índice confirmado e o resultado da geração ou correção. Em bloqueio, preserve o conjunto e informe os caminhos existentes e a causa.

Com tarefas pendentes no fluxo completo, encaminhe o índice à [revisão independente](revisarTarefas.md). Na execução coordenada, deixe o encaminhamento à coordenação. Sem trabalho restante, apresente as evidências e encerre sem revisão de tarefas ou implementação, preservando o status dos documentos.
