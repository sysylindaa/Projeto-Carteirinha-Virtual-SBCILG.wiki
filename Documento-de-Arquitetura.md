# 1. Introdução #
## 1.1 Finalidade
Este documento possui como finalidade a resolução das questões relacionadas à implementação arquitetural do projeto carteirinha virtual, de desenvolvido na disciplina de Análise e Projeto de Sistemas que possui como cliente principal a diretoria do Instituto Federal(Campus Angical).

## 1.2 Escopo ##
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2. Visão dos Casos de Uso #
![Diagrama camily drawio](https://user-images.githubusercontent.com/112480445/194881592-f8a78481-e738-4ae8-b6a1-30ec52f76a7a.png)


## 2.1 Atores de Casos de Uso ##

|     Ator     |                                            Descrição                                                  |
| ------------ | ----------------------------------------------------------------------------------------------------- |
| Coordenação    | Coordenador irá manter os dados do corpo docente dos alunos, assim como também consultar os mesmos, irão também  fazer registros de advertências e de suspensões. |
| Aluno        | O aluno irá registrar sua entrada/saída e poderá consultar seus dados                                 |
| Professor    | O professor pode consultar as presenças e faltas dos alunos em suas respectivas matérias, além de fazer "anotações gerais" sobre os mesmos.             |

## 2.2 Descrições de Casos de Uso ##

|            Caso de Uso            |                          Descrição                             |
| --------------------------------  | -------------------------------------------------------------- |
| UC01 - Manter alunos              | Criar, alterar ou excluir um aluno.                            | 
| UC02 - Registrador de advertência | Registrar/editar uma advertência para um aluno.                  |
| UC03 - Registrador de Suspensão   | Registrar uma nova suspensão para um aluno.                    |
| UC04 - Notificação de advertência | Notificação do registrador sobre advertência para aluno.       |
| UC05 - Exibir número de faltas    | Acesse o número de faltas de um determinado aluno.             |
| UC06 - Mostrar advertências       | Acesse o número de um advertências/suspensões, e as suas informações.  |
| UC07 - Registrador entrada/saída  | Registrar a hora de entrada/saída do aluno.                    |
| UC08 - Fazer login                | Acesse as funcionalidades do sistema.                          |

# 3. Visão Lógica #
## 3.1 Classe ##
https://mail.google.com/mail/u/0?ui=2&ik=a86882efa4&attid=0.1&permmsgid=msg-f:1748923985349242709&th=18456d1935e6ef55&view=att&disp=safe&realattid=18456cd85e5aa9afa851
