# Laboratório de senhas — documentação e análise defensiva

Kali Linux e Metasploitable 2 no VirtualBox, na rede interna `laboratorio-dio`.

| Máquina | IP | Evidência |
|---|---|---|
| Kali | 192.168.77.100/24 | Propriedades informadas pelo sistema convidado |
| Metasploitable 2 | 192.168.77.101 | Concessão DHCP do VirtualBox |

## Conectividade verificada

Três pacotes ICMP enviados do Kali para o Metasploitable, três respostas e 0% de perda. Tempo médio de 1,194 ms. O resultado confirma comunicação ICMP de ida e volta naquele momento. A disponibilidade do SMB e a autenticação exigem verificações próprias.

- [Saída real do ping](evidencias/01-conectividade-kali-metasploitable.txt).
- [Configuração de rede](evidencias/02-configuracao-rede.txt).
- [Captura real do console do Kali](images/03-ping-kali.png), mostrando `192.168.77.100/24` e uma repetição do ping com três respostas e 0% de perda. O tempo médio nessa repetição foi 1,361 ms.

As duas VMs utilizavam o adaptador 1 na rede interna `laboratorio-dio`. Os adaptadores 2 a 8 estavam desativados.

## Serviço SMB no Metasploitable

A consulta local no console confirmou o IP `192.168.77.101`, as portas TCP 139 e 445 em `LISTEN` em `0.0.0.0` e processos `smbd` ativos. Isso confirma que o Samba está em execução e escutando localmente. A autenticação e o acesso SMB a partir do Kali ainda precisam de evidências próprias.

[Captura da verificação local do SMB](images/04-smb-local-metasploitable.png).

## Conectividade TCP às portas SMB

O Kali (`192.168.77.100`) abriu conexão TCP nas portas 139 e 445 do Metasploitable (`192.168.77.101`). O resultado foi `open` em ambas. O teste confirma a acessibilidade dessas portas a partir do Kali. A negociação do protocolo SMB, a autenticação e as permissões de compartilhamentos permanecem sem validação.

[Print real do teste no Kali](images/05-kali-conectividade-tcp-smb.png). O relógio do convidado aparece na imagem com fuso próprio e não foi sincronizado nesta etapa.

Rede e conectividade verificadas conforme as evidências apresentadas acima.

## Simulação didática de falhas de autenticação

Os [eventos fictícios](dados-simulados/eventos-autenticacao.csv) representam três falhas seguidas de um bloqueio e um sucesso independente. Foram criados manualmente para análise. A [análise](dados-simulados/analise.md) distingue a sequência observada no arquivo da hipótese sobre a política de bloqueio. A [matriz de cenários](dados-simulados/matriz-cenarios.md) registra o estado de cada atividade.

Em termos conceituais, força bruta envolve repetidas tentativas de credenciais. Password spraying distribui poucas senhas entre várias contas. Credential stuffing reutiliza combinações obtidas em vazamentos. Medidas defensivas incluem senhas únicas, MFA quando suportado, restrição de acesso ao SMB, limitação de tentativas e correlação de eventos. O bloqueio precisa ser ajustado para limitar abuso sem provocar indisponibilidade indevida. [Referência: OWASP Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html).

## Medusa: benefícios e limitações

O Medusa é uma ferramenta modular de auditoria de autenticação que utiliza a abordagem de tentativa e erro apresentada no curso. Seu suporte a diferentes serviços permite estudar controles em contextos distintos, e a execução paralela pode reduzir o tempo de uma auditoria planejada. A disponibilidade de módulos depende da versão instalada. [Documentação do Medusa](https://jmk-foofus.github.io/medusa/medusa.html).

Seus resultados dependem do protocolo, do módulo, dos dados fornecidos e das respostas do serviço. Uma indicação de sucesso precisa ser confirmada por evidência independente; erros, bloqueios e respostas inesperadas podem gerar resultados inconclusivos. Formulários web modernos com sessões, tokens dinâmicos, JavaScript ou MFA podem exigir recursos que a ferramenta ou o módulo utilizado não ofereçam. Testes paralelos podem sobrecarregar serviços ou bloquear contas, exigindo limites e coordenação prévios. Ausência de resultado positivo não prova que senhas sejam fortes ou que o serviço esteja seguro.

O curso apresenta FTP, formulários web e SMB como cenários de estudo. Neste projeto, foram feitas a preparação do ambiente, a verificação do Samba e a conectividade de rede. O arquivo de eventos é uma simulação manual. O uso de IA e automação pode apoiar análise e priorização, mas exige avaliação de evidências e revisão humana.

## Aprendizados e proteção

Uma porta acessível revela exposição em um ponto e momento, não confirma vulnerabilidade nem acesso autenticado. Mantenha o SMB acessível apenas a origens necessárias, use credenciais únicas e fortes e ative MFA quando suportado na solução de acesso. Combine limitação de tentativas com monitoramento de falhas por conta e origem. Ao planejar bloqueios, considere recuperação segura e o risco de indisponibilidade de usuários legítimos. Em caso de suspeita, correlacione registros e siga o processo de resposta a incidentes.

## Capturas para entrega

As capturas reais estão organizadas em [`images/`](images/): [ping](images/03-ping-kali.png), [serviço SMB local](images/04-smb-local-metasploitable.png) e [conectividade TCP](images/05-kali-conectividade-tcp-smb.png). Os registros em texto estão em `evidencias/`.

## Sobre a rede do laboratório

As VMs utilizam o modo Rede Interna do VirtualBox, identificado como laboratorio-dio.
