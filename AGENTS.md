# AGENTS.md

[rafaellkf/skills](https://github.com/rafaellkf/skills) distribui skills para o Codex via `npx skills`. Cada skill deve funcionar sem o restante do repositório após a instalação com `--copy`.

## Antes de editar

- Confira `git status --short`, leia as instruções e os arquivos afetados e preserve alterações alheias ao pedido.
- Prefira soluções simples. Escreva instruções, documentação e exemplos em português do Brasil, preservando comandos, campos e identificadores das ferramentas.

## Criação e manutenção

Use a `$skill-creator` nativa do Codex para criar skills ou fazer **alterações relevantes** em seu comportamento, arquitetura ou critérios de ativação. Avalie o efeito da mudança, inclusive em Markdown. Correções de ortografia e links sem efeito no comportamento são editoriais.

Crie uma pasta por skill na raiz, como [documentar](documentar/SKILL.md). Use apenas letras minúsculas, números e hífens no nome.

Cada skill exige dois arquivos.

- `SKILL.md` define o fluxo e quando consultar cada recurso. No cabeçalho YAML, use o nome da pasta em `name` e explique em `description` o que a skill faz e quando ativá-la.
- `agents/openai.yaml` apresenta a skill no Codex. Mantenha o nome e a finalidade coerentes com o `SKILL.md`.

Crie pastas opcionais só quando necessário. Use `references/` para guias e exemplos sob demanda, `scripts/` para automações e `assets/` para modelos e recursos das entregas. Mantenha regras e recursos próprios dentro da skill, com caminhos relativos. Documente dependências externas.

## Validação

As verificações são cumulativas. Informe os resultados e eventuais limitações.

**Em toda alteração**, revise o diff, os arquivos não rastreados, os links, os caminhos e os exemplos afetados. Execute `git diff --check` e, se houver alterações preparadas para commit, `git diff --cached --check`.

### Criação ou alteração relevante de uma skill

1. Execute `scripts/quick_validate.py` da `$skill-creator` com a pasta da skill como argumento.
2. Valide separadamente o YAML de `agents/openai.yaml`. Confira `interface.display_name` e `interface.short_description`. Se presente, `interface.default_prompt` deve mencionar a skill pelo nome, como `$documentar`.
3. Teste um pedido realista em um projeto temporário. Confira o resultado e os arquivos alterados.

### Criação ou mudança na estrutura ou distribuição

Teste a instalação local na raiz de um projeto temporário, ajustando o caminho do repositório e o nome da skill.

```sh
npx skills add "/caminho/para/skills" --skill documentar -a codex -p --copy
```

Confira `skills-lock.json` e verifique os recursos e links da cópia em `.agents/skills/<nome>/`.

## Documentação

- Mantenha o guia de `documentar` no [README](README.md) enquanto for a única skill.
- Ao adicionar a segunda skill, mova o guia para `docs/documentar.md`, ajuste os links relativos e transforme o README em catálogo. Para cada skill, inclua objetivo, exemplo curto e link para `docs/<nome>.md`.
- Ao criar uma skill ou mudar seu uso, atualize o guia e o catálogo, se houver. Inclua no guia comandos de instalação e atualização pelo GitHub, exemplos e, quando aplicável, pré-requisitos, configurações e arquivos gerados.

## Git e publicação

- Só faça commit, push ou merge a pedido do usuário. Isso também vale para abrir ou atualizar pull requests (PRs), criar tags e publicar versões. Operações destrutivas exigem autorização explícita.
- Use commits pequenos e coesos no padrão Conventional Commits, com descrição em português do Brasil, no presente do indicativo e sem ponto final. Por exemplo, `fix(documentar): preserva o progresso ao reconstruir tarefas`.
- Use branch separada e PR para integrar à `main` novas skills, alterações relevantes ou mudanças nas regras de trabalho. Descreva o objetivo e as verificações no PR.
- O envio direto à `main` só é permitido para mudanças exclusivamente editoriais, a pedido do usuário e conforme as regras do repositório.
