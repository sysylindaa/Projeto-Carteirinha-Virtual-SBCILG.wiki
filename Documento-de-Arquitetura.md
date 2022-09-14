# 1. Introdução #
## 1.1 Finalidade
Este documento possui como finalidade a resolução das questões relacionadas à implementação arquitetural do projeto carteirinha virtual, de desenvolvido na disciplina de Análise e Projeto de Sistemas que possui como cliente principal a diretoria do Instituto Federal(Campus Angical).

## 1.2 Escopo ##
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2. Visão dos Casos de Uso #

## 2.1 Atores de Casos de Uso ##

|     Ator     |                                            Descrição                                              |
| ------------ | ------------------------------------------------------------------------------------------------- |
| Diretor      | O Diretor irá manter os dados do corpo docente dos alunos, assim como também consultar os mesmos. |
| Aluno        | O aluno irá registrar sua entrada/saída e poderá consultar seus dados                             |
| Professor    | O professor pode consultar as presenças e faltas dos alunos em suas respequitivas materias        |

## 2.2 Descrições de Casos de Uso ##

|            Caso de Uso            |                          Descrição                             |
| --------------------------------  | -------------------------------------------------------------- |
| UC01 - Manter alunos              | Criar, alterar ou excluir um aluno.                            | 
| UC02 - Registrador                | Registrar uma nova para um aluno.                              |
| UC03 - Suspensões do Registrador  | Registrar uma nova suspensão para um aluno.                    |
| UC04 - Notificação do registrador | Notificação do registrador para aluno.                         |
| UC05 - Manter Responsáveis        | Criar, alterar ou deletar um responsável de um aluno           |
| UC06 - Aluno Consultor            | Fazer a busca pelo histórico de um aluno.                      |
| UC07 - Exibir número de faltas    | Acesse o número de faltas de um determinado aluno.             |
| UC08 - Visualizar Boletim         | Acesse o boletim de um aluno determinado.                      | 
| UC09 - Mostrar opções/suspensões  | Acesse o número de um determinados/suspensões.                 |
| UC10 - Dar nota                   | Adicionar notas dos alunos.                                    |
| UC11 - Registrador entrada/saída  | Registrar a hora de entrada ou saída do aluno.                 |
| UC12 - Notificar os Responsáveis  | Mandar SMS para os responsáveis ​​após a entrada/saída do aluno. |
| UC13 - Manter corpo docente       | Criar, alterar ou excluir um membro do corpo docente.          |
| UC14 - Fazer login                | Acesse as funcionalidades do sistema.                          |

<!--EndFragment-->
</body>
</html>


# 3. Visão Lógica #
## 3.1 Classe ##

