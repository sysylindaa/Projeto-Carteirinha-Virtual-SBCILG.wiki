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
| Coordenação    | Coordenador irá manter os dados do corpo docente dos alunos, assim como também consultar os mesmos. |
| Aluno        | O aluno irá registrar sua entrada/saída e poderá consultar seus dados                                 |
| Professor    | O professor pode consultar as presenças e faltas dos alunos em suas respectivas matérias.             |

## 2.2 Descrições de Casos de Uso ##

|            Caso de Uso            |                          Descrição                             |
| --------------------------------  | -------------------------------------------------------------- |
| UC01 - Manter alunos              | Criar, alterar ou excluir um aluno.                            | 
| UC02 - Registrador de advertência | Registrar uma nova advertência para um aluno.                  |
| UC03 - Registrador de Suspensão   | Registrar uma nova suspensão para um aluno.                    |
| UC04 - Notificação de advertência | Notificação do registrador sobre advertência para aluno.       |
| UC05 - Aluno Consultor            | Fazer a busca pelo histórico de um aluno.                      |
| UC06 - Exibir número de faltas    | Acesse o número de faltas de um determinado aluno.             |
| UC07 - Mostrar advertências       | Acesse o número de um advertências/suspensões, e as suas informações.  |
| UC08 - Registrador entrada/saída  | Registrar a hora de entrada/saída do aluno.                    |
| UC09 - Manter corpo docente       | Criar, alterar ou excluir um membro do corpo docente.          |
| UC10 - Fazer login                | Acesse as funcionalidades do sistema.                          |

# 3. Visão Lógica #
## 3.1 Classe ##
![diagrams lara drawio](https://user-images.githubusercontent.com/112479896/195075756-7c56555e-8464-4a65-a5c1-fc8d855fb84f.png)
