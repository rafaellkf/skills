# Documentar

A [skill `$documentar`](documentar/SKILL.md) transforma uma funcionalidade em requisitos, especificação técnica e tarefas revisadas. Você pode pedir o fluxo completo ou uma etapa por vez. **A implementação só começa com um pedido explícito.**

## Instalar no projeto

Você precisa do Codex e do Node.js com `npx`. Se o projeto já contém a skill completa em `.agents/skills/documentar/`, vá para [Usar no Codex](#usar-no-codex). Para instalar do [GitHub](https://github.com/rafaellkf/skills), execute **na raiz do projeto de destino**.

```sh
npx skills add https://github.com/rafaellkf/skills --skill documentar -a codex -p --copy
npx skills list
```

O comando instala uma cópia no projeto para o Codex. Com `--copy`, a lista pode mostrar `Agents: not linked`. Confira se `.agents/skills/documentar/` contém `SKILL.md`, `agents/openai.yaml` e os nove guias em `references/`.

### Preparar o Git

Versione `.agents/skills/documentar/` e `skills-lock.json` para compartilhar a mesma versão com a equipe. Na estrutura padrão, inclua a regra abaixo no `.gitignore` do projeto.

```gitignore
/docs/**/.local/
```

A skill verifica se o Git ignora os arquivos de trabalho antes de gravá-los. Se a pasta já contiver arquivos rastreados, a regra sozinha não resolve o problema. Confira os caminhos com `git ls-files -- docs/frete/.local/` e revise o que deve permanecer versionado.

## Atualizar a skill

Na raiz do projeto, consulte a versão disponível com `check` e aplique a atualização com `update`.

```sh
npx skills check documentar -p --source rafaellkf/skills
npx skills update documentar -p --source rafaellkf/skills
```

Revise as mudanças com `git diff -- .agents/skills/documentar skills-lock.json` e versione os arquivos atualizados. Atualizar a skill preserva os documentos existentes. Para mudar o formato de um documento, peça uma [migração](#migrar-documentos).

## Usar no Codex

Abra o projeto no Codex e envie um pedido com `$documentar` no chat.

### Fluxo completo

```text
$documentar Documente o frete grátis em docs/frete. Hoje cobramos R$ 10 por
compra. O frete deve ser gratuito quando o subtotal após descontos atingir
R$ 100 ou mais. Abaixo disso, mantenha a taxa de R$ 10. Cubra os casos de
R$ 99, R$ 100 e R$ 101 nos critérios de aceite.
```

No [fluxo completo](documentar/references/criarDoc.md), o PRD define as regras e os exemplos de aceite. A TechSpec relaciona cada requisito à solução e aos testes. As tarefas indicam o que fazer e apontam para os critérios e verificações sem copiar os cenários.

A skill revisa os documentos antes de gerar as tarefas e depois revisa o planejamento. Corrige o que as fontes já determinam e repete as revisões afetadas. Se faltar uma decisão, pergunta. Para requisitos pouco definidos, inicia uma [entrevista](documentar/references/esclarecerProblema.md).

### Uma etapa por vez

Os pré-requisitos de revisão continuam valendo ao pedir etapas isoladas ou retomar em outro chat.

#### 1. Esclarecer o problema

Peça um esclarecimento pontual ou um debate. Ambos ficam na conversa.

```text
$documentar Ajude-me a definir a regra de frete grátis. O limite é R$ 100,
mas ainda precisamos decidir se os cupons entram no cálculo. Por enquanto,
quero apenas esclarecer os requisitos.
```

```text
$documentar Quero oferecer frete grátis a partir de R$ 100 antes dos
descontos. Entreviste-me e debata essa regra comigo antes de criar o PRD.
```

Em entrevistas e debates, a skill investiga o projeto, agrupa perguntas e recomenda respostas quando há evidência. Aguarda sua confirmação da síntese antes de avançar.

#### 2. Criar o PRD

O [PRD](documentar/references/criarPrd.md) descreve o comportamento esperado e os critérios de aceite em `prd.md`.

```text
$documentar Crie apenas o PRD em docs/frete. Considere o subtotal após
descontos. A partir de R$ 100 o frete é grátis. Abaixo disso custa R$ 10.
Inclua critérios para valores abaixo, iguais e acima do limite.
```

#### 3. Criar a TechSpec

A [TechSpec](documentar/references/criarTechspec.md) registra em `techspec.md` as decisões técnicas e o alcance das suas autorizações. O status `aprovado` indica apenas aprovação documental.

```text
$documentar Crie a TechSpec com base em docs/frete/prd.md. Localize o
cálculo atual no código e descreva como ajustar a regra e testar o limite.
```

#### 4. Revisar os documentos

Na [revisão documental](documentar/references/revisarDoc.md), um revisor avalia a clareza dos documentos e outro compara a solução com o código e os testes. Cada um parte das fontes em [contexto novo](https://drensin.medium.com/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874).

```text
$documentar Revise o PRD e a TechSpec de docs/frete. Confira se ambos usam
o subtotal após descontos e se a solução cobre o valor exato de R$ 100.
```

A revisão avulsa registra o parecer e atualiza os metadados sem reescrever o conteúdo. Em qualquer etapa com revisão independente, se faltar delegação automática, execute cada pedido fornecido em um chat novo do projeto e traga os pareceres completos ao chat de origem.

#### 5. Gerar ou ajustar tarefas

A [geração de tarefas](documentar/references/criarTarefas.md) produz um índice em `.local/tarefas/tarefas.md` e um arquivo por tarefa. Se o índice já existir, a skill preserva as entregas concluídas.

```text
$documentar Gere as tarefas de docs/frete com base no PRD e na TechSpec.
Indique as dependências e como verificar cada entrega.
```

#### 6. Revisar as tarefas

A [revisão independente](documentar/references/revisarTarefas.md) verifica a cobertura dos requisitos, a ordem das dependências e as formas de validação.

```text
$documentar Revise docs/frete/.local/tarefas/tarefas.md. Verifique se as
tarefas cobrem o efeito dos cupons e os testes no limite de frete grátis.
```

#### 7. Implementar e retomar

A [implementação](documentar/references/implementarTarefas.md) segue a ordem das dependências. Para retomar, repita o pedido com o mesmo índice.

```text
$documentar Implemente as tarefas pendentes de docs/frete/.local/tarefas/tarefas.md.
```

O agente principal implementa por padrão. Ele pode [delegar ou paralelizar](documentar/references/implementarTarefas.md#delegação-e-paralelismo) quando permitido e vantajoso. Só executa em paralelo tarefas independentes, prontas e sem conflitos.

```text
$documentar Implemente as tarefas pendentes de docs/frete.
Execute em paralelo as tarefas independentes quando houver benefício.
```

```text
$documentar Implemente as tarefas pendentes de docs/frete em sequência,
sem delegar a implementação.
```

Cada tarefa registra suas verificações. Antes de concluir a última, um revisor independente examina [toda a implementação](documentar/references/revisarImplementacao.md), inclusive entregas anteriores. Após correções, a skill revalida o que mudou e repete a revisão em contexto novo. É necessária uma rodada sem correções, ou duas consecutivas em entregas críticas ou complexas.

Decisões pendentes, falhas de validação ou revisão incompleta impedem a conclusão. Mudanças relevantes nas fontes ou tarefas exigem [nova revisão](documentar/references/criarDoc.md#quando-revisar). O histórico das entregas concluídas é preservado. Um commit exige pedido próprio.

#### 8. Revisar a implementação

Você pode pedir uma [revisão do código entregue](documentar/references/implementarTarefas.md#revisão-avulsa-da-implementação) mesmo com todas as tarefas concluídas.

```text
$documentar Revise as tarefas implementadas de docs/frete.
```

**A revisão avulsa é somente leitura por padrão.** Você recebe os achados, as recomendações e as verificações omitidas por risco de escrita. Para aplicar correções, peça explicitamente.

```text
$documentar Revise a implementação de docs/frete, corrija o cálculo para
que o frete seja grátis a partir de R$ 100 após descontos, inclusive no
limite, e cubra a correção com um teste.
```

Com edição autorizada, a skill aplica a revisão geral ao escopo pedido, mesmo sem índice. Preserva os documentos e o progresso das tarefas.

### Simplicidade e cenários reais

A skill [prioriza o fluxo existente](documentar/SKILL.md#simplicidade-e-cenários-reais) e preserva casos raros plausíveis. Se a consulta de itens sempre devolve uma lista ou lança uma exceção, simular `null` não justifica uma nova proteção no cálculo.

### Eficácia dos testes

A skill procura [erros que a suíte deixaria passar](documentar/SKILL.md#eficácia-dos-testes). Por exemplo, se o cliente só deve ser avisado ao conquistar frete grátis, compare dois carrinhos que chegam a R$ 100, um vindo de R$ 99 e outro de R$ 101. Apenas o primeiro deve gerar o aviso.

### Autonomia em SQL e ORM

Na implementação e na revisão com edição, o agente pode [otimizar leituras](documentar/references/implementarTarefas.md#consultas-sql-e-orm) e corrigir desvios de requisitos explícitos já autorizados. Por exemplo, pode eliminar uma consulta por pedido ou corrigir um filtro que exclui o subtotal exato de R$ 100. Ele verifica o resultado e relata as evidências.

```text
$documentar Revise e corrija a listagem de pedidos com frete grátis.
Elimine consultas repetidas e preserve os filtros de acesso e a paginação.
```

Se a TechSpec estimar duas consultas, o agente pode usar uma terceira após comprovar a necessidade e avaliar o custo. Se você fixou um limite de duas, ele precisa consultar você antes de ultrapassá-lo. Mudanças de regras, permissões, esquema, índices, escrita ou transações também exigem autorização prévia. Uma otimização opcional sem evidência suficiente fica como recomendação.

## Arquivos gerados

Com a pasta padrão `docs/frete/`, o resultado de um fluxo com tarefas pode ficar assim.

```text
docs/frete/
├── prd.md
├── techspec.md
└── .local/
    ├── revisoes/
    │   ├── revisao-documental.md
    │   └── revisao-tarefas.md
    └── tarefas/
        ├── tarefas.md
        └── 01-ajustar-calculo-do-frete.md
```

Dos documentos gerados, versione apenas `prd.md` e `techspec.md`. Os pareceres, as tarefas e o progresso ficam na máquina de quem executou o fluxo.

## Outros usos

### Reconstruir pendências após um clone

Se os documentos estiverem em implementação e você não tiver o índice local, peça a reconstrução antes de implementar. A skill compara os requisitos com o código e os testes. Se tudo estiver atendido, ela informa **Sem tarefas** e apresenta as evidências.

```text
$documentar Reconstrua apenas as tarefas pendentes de docs/frete.
Acabei de clonar o projeto e não tenho o índice local.
```

### Migrar documentos

A [migração sob demanda](documentar/SKILL.md#migração-sob-demanda) aplica o modelo atual aos arquivos indicados. Uma mudança apenas de formato preserva o status, os requisitos e seus identificadores.

```text
$documentar Migre apenas docs/frete/prd.md para o modelo atual.
Preserve as regras, os IDs e os vínculos com os critérios de aceite.
```

### Planejar manutenção simples

Para uma refatoração sem mudança de comportamento, a skill pode gerar tarefas diretamente, sem exigir PRD e TechSpec.

```text
$documentar Gere tarefas de manutenção em docs/refatorar-frete para extrair
a taxa fixa para uma constante nomeada. Preserve a interface e os valores
de frete atuais.
```
