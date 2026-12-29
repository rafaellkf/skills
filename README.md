# Documentar

A [skill `$documentar`](documentar/SKILL.md) ajuda a transformar uma funcionalidade de software em requisitos, especificação técnica e tarefas revisadas. Você pode pedir o fluxo completo ou trabalhar em uma etapa por vez. **A implementação só começa com um pedido explícito.**

## Instalar no projeto

Use o Codex e o Node.js com `npx`. Execute os comandos de instalação e atualização no terminal, **na raiz do projeto que vai usar a skill**. Se você clonou um projeto que já contém `.agents/skills/documentar/SKILL.md` e os guias, pode ir direto para [Usar no Codex](#usar-no-codex).

Instale a skill diretamente do repositório [rafaellkf/skills no GitHub](https://github.com/rafaellkf/skills).

```sh
npx skills add https://github.com/rafaellkf/skills --skill documentar -a codex -p --copy
```

A opção `-a codex` seleciona o Codex, `-p` instala no projeto e `--copy` copia os arquivos sem depender de um link simbólico. Confira se `documentar` aparece na lista do projeto.

```sh
npx skills list
```

Com `--copy`, a lista pode mostrar `Agents: not linked`. Confira se `.agents/skills/documentar/` contém `SKILL.md` e a pasta `references/` com os oito guias.

### Preparar o Git

Versione a pasta `.agents/skills/documentar/` completa e o `skills-lock.json`. Assim, a equipe recebe a mesma versão da skill ao clonar o projeto.

Para a estrutura padrão, inclua esta regra no `.gitignore` do projeto e compartilhe a alteração com a equipe.

```gitignore
/docs/**/.local/
```

A skill verifica se o Git ignora os arquivos de trabalho antes de gravá-los. Se a pasta já contiver arquivos rastreados, a regra sozinha não resolve o problema. Confira os caminhos com `git ls-files -- docs/frete/.local/` e revise o que deve permanecer versionado.

## Atualizar a skill

Em cada projeto, use `check` para consultar a versão disponível e `update` para aplicá-la. O filtro `--source` seleciona a instalação de `documentar` que veio de [rafaellkf/skills](https://github.com/rafaellkf/skills).

```sh
npx skills check documentar -p --source rafaellkf/skills
npx skills update documentar -p --source rafaellkf/skills
```

Revise as mudanças com `git diff -- .agents/skills/documentar skills-lock.json` e versione os arquivos atualizados. Atualizar a skill preserva os documentos existentes. Para mudar o formato de um documento, peça uma [migração](#migrar-documentos).

## Usar no Codex

Abra o projeto de destino no Codex. Envie os exemplos com `$documentar` no chat. Os exemplos usam uma loja que hoje cobra R$ 10 de frete em todas as compras.

### Fluxo completo

```text
$documentar Documente o frete grátis em docs/frete. Hoje cobramos R$ 10 por
compra. O frete deve ser gratuito quando o subtotal após descontos atingir
R$ 100 ou mais. Abaixo disso, mantenha a taxa de R$ 10. Cubra os casos de
R$ 99, R$ 100 e R$ 101 nos critérios de aceite.
```

O [fluxo completo](documentar/references/criarDoc.md) esclarece dúvidas, produz o PRD e a TechSpec, revisa os dois documentos, gera as tarefas e revisa o conjunto. Se uma correção estiver definida nas fontes, a skill aplica a correção e repete as revisões afetadas. Se faltar uma decisão, ela pede esclarecimento antes de avançar.

### Uma etapa por vez

Os pedidos abaixo são alternativas ao fluxo completo. Use a etapa que corresponde ao trabalho atual. Os pré-requisitos de revisão continuam valendo, inclusive ao retomar em outro chat.

#### 1. Esclarecer o problema

Use a [entrevista de esclarecimento](documentar/references/esclarecerProblema.md) quando ainda houver decisões de produto em aberto.

```text
$documentar Ajude-me a definir a regra de frete grátis. O limite é R$ 100,
mas ainda precisamos decidir se os cupons entram no cálculo. Por enquanto,
quero apenas esclarecer os requisitos.
```

#### 2. Criar o PRD

O [PRD](documentar/references/criarPrd.md) descreve o comportamento esperado e os critérios de aceite em `prd.md`.

```text
$documentar Crie apenas o PRD em docs/frete. Considere o subtotal após
descontos. A partir de R$ 100 o frete é grátis. Abaixo disso custa R$ 10.
Inclua critérios para valores abaixo, iguais e acima do limite.
```

#### 3. Criar a TechSpec

A [especificação técnica](documentar/references/criarTechspec.md) relaciona os requisitos à solução e aos testes em `techspec.md`.

```text
$documentar Crie a TechSpec com base em docs/frete/prd.md. Localize o
cálculo atual no código e descreva como ajustar a regra e testar o limite.
```

#### 4. Revisar os documentos

A [revisão documental](documentar/references/revisarDoc.md) reúne duas avaliações independentes. Uma verifica se os documentos são compreensíveis. A outra confronta a solução com o código e os testes.

```text
$documentar Revise o PRD e a TechSpec de docs/frete. Confira se ambos usam
o subtotal após descontos e se a solução cobre o valor exato de R$ 100.
```

Em uma revisão avulsa, a skill registra o parecer sem reescrever o conteúdo avaliado. Se a delegação automática estiver indisponível, execute cada pedido de revisão fornecido pela skill em um chat novo do mesmo projeto. Traga os pareceres completos ao chat de origem para consolidar o resultado.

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

Peça a [implementação](documentar/references/implementarTarefas.md) quando quiser alterar o código. A skill executa as tarefas pendentes na ordem das dependências, registra as verificações e marca as entregas comprovadas no índice.

```text
$documentar Implemente as tarefas pendentes de docs/frete/.local/tarefas/tarefas.md.
```

Se a execução for interrompida, repita o pedido com o mesmo índice. A skill confere o progresso antes de continuar. Um commit exige uma solicitação própria.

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
