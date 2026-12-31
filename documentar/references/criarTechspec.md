# Criar ou atualizar uma TechSpec

A TechSpec define a solução técnica que atende ao PRD. Referencie os IDs do PRD e registre suas consequências técnicas. Use este guia para módulos novos e [mudanças materiais](criarDoc.md#escolher-o-fluxo).

## Preparar uma atualização

Quando uma alteração material confirmada no PRD exigir atualizar a TechSpec existente, passe a TechSpec para **rascunho** antes de alterar sua solução. Na autoria orquestrada, faça essa preparação antes da alteração no PRD. Retome a solução técnica a partir do PRD atualizado em **em validação**.

## Entrada e autoria

1. Siga as [regras comuns](../SKILL.md#regras-comuns) e leia integralmente o PRD. Quando houver autoria nova ou alteração material no PRD, receba-o **em validação**. Confirme requisitos, critérios de aceite, restrições e dependências. Uma decisão de produto em aberto volta ao PRD antes de avançar a solução afetada.
2. Inspecione código, testes, dependências e configuração. Diferencie o que existe do que será criado. Confirme os nomes e caminhos citados. Consulte a documentação oficial ao adotar, alterar ou esclarecer o uso de APIs, componentes, dependências ou configurações. Cite as fontes que sustentam decisões relevantes e use somente inspeções não destrutivas.
3. Aplique os critérios de [simplicidade e cenários reais](../SKILL.md#simplicidade-e-cenários-reais). Identifique o que pode ser reutilizado e justifique a complexidade adicional na decisão correspondente. Descreva responsabilidades, contratos, fluxos, falhas, recuperação e evidências conforme o risco. Registre DT apenas para escolhas relevantes, arriscadas ou difíceis de reverter. Dê às dependências necessárias um responsável e uma forma de verificação.
4. Siga o [roteiro de esclarecimento](esclarecerProblema.md). Registre as confirmações explícitas do usuário junto às decisões técnicas correspondentes, sem estendê-las a mudanças de escopo ou impacto.
5. Cubra todos os RF, RN, RNF e CA na rastreabilidade. Agrupe os que compartilham solução e evidência, sem copiar os critérios do PRD. Na estratégia de testes, descreva o ambiente e os cenários técnicos dos caminhos críticos e riscos afetados. Para integrações, use fakes, doubles ou ambiente isolado. Preserve credenciais, dados pessoais e recursos de produção.

## Modelo e saída

Grave o conteúdo da TechSpec somente em `techspec.md`, na pasta da funcionalidade, no idioma adotado pelo projeto. Siga o [ciclo de status](criarDoc.md#ciclo-de-status) e as condições de nova revisão do guia comum. Na autoria nova, mantenha **rascunho** enquanto incompleta. Ao concluir autoria nova ou atualização material, siga a [preparação do par](criarDoc.md#preparar-o-par-para-revisão) e indique a revisão conjunta como próximo passo. Execute-a somente quando fizer parte do pedido. Além da TechSpec, atualize somente os metadados do associado previstos no fluxo. Retorne pelo encerramento comum.

Em edições comuns, mantenha a estrutura atual. Em criação ou [migração solicitada](../SKILL.md#migração-sob-demanda), use todas as seções do modelo, com as exceções marcadas como condicionais. Em **Contratos e/ou fluxos**, inclua cada subseção aplicável e retire a seção se nenhuma se aplicar. Remova instruções, comentários e placeholders. Mantenha decisões, contratos e comandos de verificação na TechSpec. Reserve o passo a passo da implementação para as tarefas.

Defina cada contrato uma única vez. Nas seções de integrações, segurança, dados e demais áreas, referencie essa definição e acrescente apenas as consequências específicas.

~~~~markdown
# TechSpec — <Nome da funcionalidade>

Status: <rascunho | em validação | aprovado | em implementação | implementado | obsoleto>
Base: [PRD — <Nome da funcionalidade>](prd.md)
Última atualização: <DD/MM/AAAA>

## Resumo técnico

<Resuma a abordagem, os subsistemas afetados e as decisões centrais sem repetir o PRD.>

## Estado atual e solução proposta

### Estado atual

<Descreva o comportamento existente, o que será reutilizado e a lacuna confirmada no repositório.>

### Solução proposta

<Explique a divisão de responsabilidades entre os componentes e as fronteiras de dados, estado e integração.>

<!-- Condicional: use somente para decisões significativas. -->
## Decisões técnicas

### DT01 — <Título da decisão>

- **Contexto:** <forças e restrições relevantes>.
- **Decisão:** <solução escolhida>.
- **Confirmação do usuário:** <indique o escopo autorizado ou omita a linha se não houver confirmação explícita>.
- **Justificativa:** <por que é adequada ao projeto e aos requisitos>.
- **Consequências:** <benefícios, custos e condição de revisão>.
- **Alternativas consideradas:** <opcional; alternativas reais e motivo da rejeição>.

## Componentes e impacto

| Componente ou área | Situação | Responsabilidade e impacto |
| --- | --- | --- |
| <Componente, área ou caminho> | <criar, modificar ou reutilizar> | <responsabilidade, limite e impacto em composição ou plataforma> |

<!-- Condicional: remova esta seção inteira quando não houver contrato nem fluxo relevante. -->
## Contratos e/ou fluxos

<!-- Condicional: remova esta subseção quando não houver contrato relevante. -->
### <Contrato central>

<Defina nomes, tipos, entradas, saídas, validação, autorização, erros e garantias aplicáveis.>

<!-- Condicional: remova esta subseção quando não houver fluxo relevante. -->
### <Fluxo principal>

1. <Gatilho e pré-condições>.
2. <Responsáveis, ações e transições de estado>.
3. <Dependências acionadas e resultado observável>.

- **Falha e recuperação:** <comportamento de erro, repetição, cancelamento ou efeito parcial relevante>.
- **Ciclo de vida:** <inicialização, descarte, escuta em tempo real ou efeito assíncrono relevante>.

<!-- As próximas seções até Testes e rastreabilidade são condicionais. Inclua apenas as afetadas. -->
## Armazenamento local e dados

| Estrutura | Alteração | Restrições e compatibilidade |
| --- | --- | --- |
| <Chave, entidade ou valor> | <mudança> | <origem, duração, dados sensíveis, invalidação e legado> |

## Interface e estado

- **Componentes de interface:** <responsabilidades, entradas e limites>.
- **Estado:** <dados, ações e transições de carregamento, vazio, sucesso, validação e erro>.
- **Navegação e composição:** <rotas e dependências afetadas>.
- **Acessibilidade e responsividade:** <foco, semântica, teclado, tamanhos e plataformas>.

## Integrações externas e plataforma

| Sistema ou plugin | Contrato e proprietário | Segurança, falha e plataforma |
| --- | --- | --- |
| <API, serviço ou componente de plataforma> | <referência ao contrato e responsável> | <controles de segurança, falhas e restrições de plataforma adicionais ao contrato> |

## Concorrência e consistência

- <Cenário de ações concorrentes, atualizações em tempo real, cancelamento, chave, garantia e limite>.

## Autorização e segurança

- <Superfície ou dado, risco, controle obrigatório e evidência>.

## Desempenho

- <Requisito relacionado, estratégia, medição e limite>.

## Observabilidade

- <Erro, métrica ou procedimento; uso e dados proibidos em logs>.

## Configuração, ativação e reversão

- **Compatibilidade:** <versões, clientes, dados de cache, APIs ou plataformas anteriores>.
- **Ordem obrigatória:** <atualização de dependência, configuração, recurso ou consumidor>.
- **Validação:** <evidência de ativação ou teste manual controlado>.
- **Reversão:** <gatilho, procedimento seguro e efeitos irreversíveis>.

## Testes e rastreabilidade

### Estratégia

<Inclua apenas as verificações que cobrem os comportamentos e riscos afetados.>

| Tipo de verificação | Cenários e contratos | Ambiente e resultado esperado |
| --- | --- | --- |
| <Unitária, de fluxo, de integração ou outra aplicável> | <comportamentos, contratos e falhas> | <dados, simulações e evidência observável> |

### Comandos de verificação

<Indique as verificações aplicáveis ao escopo da mudança, com comandos confirmados no projeto.>

### Rastreabilidade

| Requisitos do PRD | Critérios de aceite | Solução e responsáveis | Evidência mínima |
| --- | --- | --- | --- |
| RF01, RN01 | CA01 | <decisão, componente, fluxo ou contrato> | <referência ao teste ou à verificação> |

<!-- Condicional: use quando houver condição externa ou interna para implementar ou ativar. -->
## Dependências

| Dependência | Responsável por garanti-la | Forma de verificação |
| --- | --- | --- |
| <Pacote, API, configuração, recurso, conta ou serviço necessário> | <papel, equipe ou sistema> | <evidência objetiva de que a condição foi atendida> |

<!-- Condicional: inclua apenas riscos residuais ou dívida deliberadamente aceita. -->
## Riscos técnicos

- <Gatilho, impacto, mitigação e risco residual>.

<!-- Condicional e permitido apenas em rascunho ou em validação. -->
## Pendências

- [PENDENTE — decisão técnica necessária: <decisão>; impacto: <requisitos ou contratos afetados>]

<!-- Condicional: inclua apenas fontes que sustentem a solução. -->
## Referências

- [<Fonte>](<caminho relativo ou URL>) — <decisão ou contrato sustentado>.
~~~~
