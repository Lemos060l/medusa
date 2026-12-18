# Análise de eventos fictícios

Os registros em `eventos-autenticacao.csv` foram criados manualmente para estudo. Não foram produzidos pelo Medusa nem pelas VMs.

O usuário fictício `aluno01` apresenta três falhas em dez segundos, seguidas de um evento de bloqueio. A hipótese didática é que uma regra de bloqueio tenha sido acionada. O CSV não prova qual regra existe nem sua duração. O sucesso de `aluno02` é independente e não prova comprometimento.

Para análise defensiva, correlacione eventos por conta, origem e período, verifique o motivo do bloqueio e alerte a equipe responsável. Avalie limitação de tentativas, MFA quando disponível, senhas únicas e fortes, acesso restrito ao SMB e monitoramento. Ajuste o bloqueio e a recuperação para evitar indisponibilidade de contas legítimas.
