# Entrevista de esclarecimento

Use este roteiro para decisões relevantes ainda abertas no PRD, na TechSpec, nas tarefas ou na implementação. Reaproveite instruções explícitas e decisões já confirmadas. Com fontes suficientes, prossiga diretamente. Nas revisões independentes, decisões ausentes viram achados.

## Investigar e confirmar

1. Leia a solicitação e as fontes. Separe fatos, comportamento atual, resultado desejado, decisões e hipóteses. Investigue no projeto tudo o que puder ser confirmado sem perguntar ao usuário.
2. Organize as decisões pelas dependências. Em cada rodada, apresente as perguntas independentes já pertinentes, com recomendação justificada quando útil. Aguarde as respostas antes de abrir questões dependentes.
3. Aprofunde respostas vagas com cenários, limites e consequências observáveis. Faça todas as perguntas necessárias, sem limite de quantidade, rodadas ou duração. Reabra somente decisões afetadas por novas informações. Premissas relevantes e exclusões de escopo propostas pelo agente exigem aceitação explícita; registre seu impacto.
4. Quando todas as dúvidas relevantes estiverem resolvidas, apresente uma síntese concisa do problema, objetivo, escopo, decisões e critérios de aceite e prossiga com a etapa, sem exigir nova aprovação da síntese. Se o usuário corrigir o entendimento, retome os pontos afetados.

Cubra conforme o impacto real da mudança:

- Problema, causas conhecidas, atores, valor esperado e evidência de sucesso.
- Regras, fluxo principal, alternativas, carregamento, vazio, erro, cancelamento, repetição e recuperação.
- Dados, ciclo de vida, permissões, segurança, integrações e responsáveis pelas dependências.
- Limites, compatibilidade, acessibilidade, desempenho, riscos e critérios de aceite.

## Registrar e retomar

Registre as conclusões nas fontes que a etapa pode editar, seguindo as [regras comuns](../SKILL.md#regras-comuns), a classificação da mudança e o ciclo de status.

Se o usuário pedir para encerrar antes, apresente o entendimento parcial, as pendências, seus impactos e o que falta para retomar. Registre no documento em elaboração se a etapa puder editá-lo; nos demais casos, na conversa. Retome somente as decisões abertas e mantenha bloqueadas as decisões e entregas que dependam de informação ainda necessária.
