# Criar ou atualizar um PRD

O PRD define o problema e o comportamento esperado. Registre obrigações e resultados observáveis. Deixe as decisões de implementação para a TechSpec. Use este guia para módulos novos e [mudanças materiais](criarDoc.md#escolher-o-fluxo).

## Entrada e autoria

1. Siga as [regras comuns](../SKILL.md#regras-comuns) e leia as fontes. Investigue o comportamento atual na documentação, no código, nos testes e nas integrações afetadas. Consulte fontes oficiais quando houver legislação, domínio especializado, integração externa ou informação instável.
2. Siga o [roteiro de esclarecimento](esclarecerProblema.md) para as decisões de produto.
3. Escreva requisitos atômicos e verificáveis. Use **deve** para obrigações e atribua IDs únicos e sequenciais a RF, RN, RNF e CA. Após a aprovação, mantenha os IDs dos itens preservados, reserve os removidos e atribua novo ID a cada item que mude materialmente.
4. Cubra cada RF, RN e RNF com pelo menos um CA observável. Use Dado/Quando/Então quando esclarecer o cenário. Se uma regra já estiver integralmente descrita em um RF, não a duplique em uma seção condicional. Se houver regras independentes, use IDs RN e vincule os critérios de aceite. Reserve métricas para medir o resultado após a entrega.

Em atualizações, preserve as referências das tarefas concluídas conforme a [avaliação do histórico](revisarTarefas.md#avaliar-o-histórico).

## Modelo e saída

Grave o conteúdo do PRD somente em `prd.md`, na pasta da funcionalidade, no idioma adotado pelo projeto. Em atualizações, siga o [ciclo de status](criarDoc.md#ciclo-de-status) e as condições de nova revisão do guia comum. Quando a mudança afetar a TechSpec, encaminhe a [preparação do documento dependente](criarTechspec.md#preparar-uma-atualização).

Na autoria nova, mantenha **rascunho** enquanto incompleto. Ao concluir autoria nova ou atualização material, deixe **em validação**. Se o pedido for apenas de PRD, encerre e indique o próximo passo. No fluxo completo, encaminhe à TechSpec e siga a [preparação do par](criarDoc.md#preparar-o-par-para-revisão) antes da revisão conjunta. Além do PRD, atualize somente os metadados do associado previstos no fluxo. Retorne pelo encerramento comum.

Em edições comuns, mantenha a estrutura atual. Em criação ou [migração solicitada](../SKILL.md#migração-sob-demanda), use todas as seções do modelo, com as exceções marcadas como condicionais. Remova instruções, comentários e placeholders da versão final. Não deduza exclusões a partir do silêncio das fontes. Sem exclusões explícitas, indique que nenhuma foi definida. Confira os links e registre as decisões no próprio PRD.

~~~markdown
# PRD — <Nome da funcionalidade>

Status: <rascunho | em validação | aprovado | em implementação | implementado | obsoleto>
Última atualização: <DD/MM/AAAA>

<!-- Condicional: use quando uma visão geral facilitar a leitura de vários fluxos. -->
## Resumo

<Explique brevemente a funcionalidade, quem será beneficiado e o valor esperado.>

## Contexto e objetivo

<Explique o problema atual, quem é afetado e o resultado esperado.>

<!-- Condicional: use quando termos do domínio puderem ser ambíguos. -->
## Terminologia

| Termo | Definição |
| --- | --- |
| <Termo> | <Significado neste contexto> |

<!-- Condicional: use quando atores ou responsabilidades alterarem o comportamento. -->
## Atores e cenários

- **<Ator>:** <necessidade, responsabilidade e cenário relevante>.

## Escopo

- **Incluído** — <limites da entrega>.
- **Fora de escopo** — <exclusões explícitas ou nenhuma definida>.

## Requisitos

| ID | Requisito funcional |
| --- | --- |
| RF01 | O produto deve <comportamento observável>. |

<!-- Condicional: use para condições, permissões, cálculos ou invariantes do domínio. -->
### Regras de negócio

| ID | Regra |
| --- | --- |
| RN01 | <Regra verificável>. |

<!-- Condicional: use quando houver comportamento de interface relevante. -->
## Experiência

- <Feedback, estados alternativos, acessibilidade ou responsividade esperada.>

<!-- Condicional: use quando conceitos ou ciclos de vida precisarem ser definidos. -->
## Dados de negócio

- <Conceitos, dados mantidos em cache ou ciclo de vida relevantes>.

<!-- Condicional: use quando uma API, serviço de plataforma ou plugin alterar o comportamento. -->
## Integrações

- <Responsabilidade externa e comportamento esperado em falha>.

<!-- Condicional: inclua apenas limites específicos e mensuráveis. -->
## Requisitos não funcionais

| ID | Categoria | Requisito |
| --- | --- | --- |
| RNF01 | <Categoria> | O produto deve <resultado mensurável>. |

## Critérios de aceite

<!-- Declare as condições comuns uma vez. Em cada linha, destaque a entrada e o resultado que distinguem o cenário. -->
| ID | Requisitos relacionados | Critério |
| --- | --- | --- |
| CA01 | RF01 | <Resultado observável que comprova o requisito>. |

<!-- Condicional: não invente indicador, meta ou prazo. -->
## Métricas

- <Indicador, meta e janela de avaliação>.

<!-- Condicional: use quando uma condição influenciar escopo ou entrega. -->
## Dependências e premissas

- **Dependência:** <condição interna ou externa necessária>; **responsável por garanti-la:** <papel, equipe ou sistema>; **impacto:** <consequência para o escopo ou a entrega>.
- **Premissa:** <hipótese assumida e impacto caso não seja verdadeira>.

<!-- Condicional: inclua somente riscos de produto ou negócio. -->
## Riscos de produto

- <Risco, impacto e tratamento>.

<!-- Condicional e permitido apenas em rascunho ou em validação. -->
## Pendências

- [PENDENTE — decisão necessária: <decisão>; impacto: <IDs ou comportamentos afetados>]

<!-- Condicional: inclua somente fontes que sustentem decisões ou requisitos. -->
## Referências

- [<Fonte>](<caminho relativo ou URL>) — <relação com o PRD>.
~~~
