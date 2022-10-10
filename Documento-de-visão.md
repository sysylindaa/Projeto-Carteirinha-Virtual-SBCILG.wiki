# PROJETO CARTEIRINHA VIRTUAL #
# 1. Introdução #
## 1.1 Propósito
Este documento tem como objetivo a falta de identificação e controle de presença
dos alunos do Instituto Campus Angical.
## 1.2 Escopo
Este projeto tem como finalidade suprir a necessidade de controlar e identificar a presença referente a vida acadêmica dos alunos do Instituto Campus Angical.
O controle acadêmico buscar uma solução de controlar a presença dos alunos ,
sendo que, deve possuir as características principais das funcionalidades do
projeto.
Deve monitorar a presença e a falta de identificação dos alunos e mantendo os
responsáveis informados.
## 1.3 Visão geral
Este documento descreve detalhadamente todas as características do sistema
acadêmico do Instituto Campus Angical a ser desenvolvido,especificando os
problemas da criação dessa solução. O documento está dividido da seguinte
maneira: primeiro especificando o problema o que motivou a chegar na solução ,
em segundo descrevendo as partes importantes para solucionar o problema,e por
fim todos os recursos do produto apresentados.
# 2. Posição #
## 2.1 Oportunidade de negócio
A forma como se dá o controle e a falta de identificação dos alunos, principalmente nas escolas públicas e federais devido ao número enorme de alunos, não se adequa às necessidades das coordenações. Isso ocorre devido a um controle rudimentar e, em alguns casos, ineficiente em manter os dados relacionados que deveriam ser de formalidade dos professores e equipe acadêmica.
Nosso projeto visa gerenciar de forma simples e intuitiva o controle de acesso de alunos na instituição, garantindo o acesso e entrada dos alunos e permitindo um relatório mensalmente tanto para os pais quanto para a escola, bem como evita danos ao processo de aprendizado, que pode ser prejudicado quando há muitas faltas.
## Instrução do problema 
| O problema seria            |  Falta de identificação dos alunos e o controle de presença       |
| ---------------------| --------------------------------------------------------|
| **Que afeta**               |  Professores, alunos, controle acadêmico(instituição) e responsáveis|
| **Cujo impacto é**          | evasão escolar, desistência da instituição, dano ao processo de aprendizagem, falta de desinformação e controle aos responsáveis|
| **E uma boa solução seria** |  um controle de frequência eficaz que detalha a vida acadêmica dos alunos com maior integração dos responsáveis.|

## 2.3 Instrução de posição do produto
| Para    | o corpo docente e responsáveis  |
| ------- | ------------------- |
| que     | necessitam ter uma ferramenta de controle da frequência do aluno|
| o(a)    | Database é uma aplicação web|
| que     | O software forneça uma visão geral dos padrões de frequência da população estudantil, ao mesmo tempo em que permite detalhar o nível individual para ver o que está acontecendo com um aluno específico e aumentando o controle a direção. || 
| diferente do| método tradicional feito manualmente e do site Q-Acadêmico   |
| nosso  produto| é uma alternativa gratuita e vantajosa para o problema existente.    |

# 3. Resumo da parte interessada e do usuário #
## 3.1 Resumo da parte interessada ##
| Nome | Descrição | Responsabilidade |
| ------- | ----------- | ----------|
| Equipe de Desenvolvimento | Estudantes do Instituto Federal do Piauí (Campus Angical do Piauí ) da disciplina de APS. | Desenvolver e Implementar o software. |
| Equipe de Gestão de Projetos | Estudantes do Instituto Federal do Piauí (Campus Angical do Piauí ) da disciplina de APS. | Gerir o produto identificando o problema e orientando caminhos e soluções. |
| Clientes | Instituto Federal do Piauí ( Campus Angical do Piauí ). | Disponibilizar informações sobre os alunos . |

## 3.2. Resumo do usuário ##
| Nome | Descrição |
| ------- | ---------- |
| Aluno | Utilização de software para validação de entrada e saída, assim como confirmação de presença nas aulas. |
| Corpo Docente | Terão a confirmação de presença dos alunos em suas aulas. |
| Cordenação | Receber informações sobre a entrada/saídas dos alunos, presença nas aulas e seus dados. |

## 3.3. Ambiente de usuário ##
O software será usado em todos os dispositivos Android, tendo sua disponibilidade no aplicativo Google chrome devido a sua performance e por esta disponível em todos os dispositivos desse sistema.

## 3.4. Perfis dos usuários ##
### 3.4.1 Corpo docente ###

|     Representantes     |                                     Instituto Federal IFPI de Angical                                               |
| -------------------    | ------------------------------------------------------------------------------------------------------------------- |
| Descrição              | Representante do IFPI de Angical que busca uma forma eficiente de gerir a vida acadêmica dos alunos da instituição. |
| Tipo                   | Funcionarios do IFPI de Angical.                                                                                    |
| Responsabilidades      | Fornecer as informações dos alunos matriculados na instituição.                                                     |
| Critérios de sucesso   | Diminuir a evasão escolar, gerir e informar aos Diretor e Funcionarios a entrada/saida dos aluno.                   |
| Envolvimento           | Alto                                                                                                                |
| Comentário/Problemas   |                                                                                                                     |

### 3.4.2 Alunos ###

|    Representantes    |                                                    alunos                                           |
| -------------------- | --------------------------------------------------------------------------------------------------- |
| Descrição            | Estudante matriculado regularmente no Instituto Federal IFPI de Angical .                            |
| Tipo                 | Alunos do IFPI de Angical.                                                                          |
| Responsabilidades    | Utilizar a carteirinha da escola para validar sua entrada/saída e presença em sala de aula.         |
| Critérios de sucesso | Manter o sistema de frequência funcionando sem maiores dificuldades.                                |
| Envolvimento         | Baixo                                                                                               |
| Comentário/Problemas |                                                                                                     |

## 3.5. Principais da parte interessada ou do Usuário ##

| Necessidade | Prioridade | Interesses | Solução Atual | Solução Proposta |
| -------- | ------------ | ----------- | ----------- | ----------- |
| Gerir a vida acadêmica dos alunos. | Alta | Manter o controle diário de entrada/saída dos alunos e controlar as atividades acadêmicas. | Nenhuma solução atual para este problema. | Exercer uma gestão mais eficiente da vida acadêmica dos alunos com o auxílio de um sistema de software prático. |
| Confirmação de presença do aluno em sala de aula. | Alta | Praticidade na confirmação de presença e controle de faltas. | A chamada é feita da maneira tradicional, aluno por aluno, tomando muito tempo da aula.| Cada professor terá seu QR Code, dessa forma os alunos poderão confirmar presença por meio do celular, utilizando o scanner.|
| Identificação dos alunos. | Alta | Um identificador virtual e individual, contendo dados essenciais sobre cada aluno do Campus. | O site Q-académico. | Aplicativo de carteirinha virtual para cada aluno. |

# 4. Visão geral do produto #

## 4.1 Perspectiva do produto
O sistema irá oferecer uma maneira informatizada e eficiente de controlar a entrada e saída dos alunos utilizando um leitor de código de barra, existente na instituição. O leitor vai fazer a identificação de cada aluno através da carteirinha, a partir dessa leitura, todos os dados do aluno serão direcionados de forma segura para um banco de dados. E a partir daí a instituição terá o controle de frequência dos alunos que estarão participando das aulas.   

## 4.2 Resumo das capacidades  


| Benefícios para o cliente                                       | Recursos de suporte                                                                  |
| ----------------------------------------------------------------| ------------------------------------------------------------------------------------ |
| Possuir o controle de frequência e de entrada/saída dos alunos. | A entrada/saída serão verificadas pelo leitor de Qr code, onde cada aluno possuirá um Qr code. |
| Manter a direção sempre informada sobre quais alunos estarão em sala de aula | A direção ira receber um relatório mensal, com as faltas e horários que os mesmos entraram e saíram da instituição. |
|Obter acesso rápido aos dados do aluno. | A carteirinha pode conter todos os dados do aluno, isso poderá levar o aluno verificar seus dados pessoais. | 

# 5. Recursos do projeto #
## 5.1 Manter aluno, responsável, professor e controle acadêmico
A carteirinha virtual manterá informações dos alunos, responsáveis, professores e informações sobre controle acadêmico.
## 5.2 Controle de entrada e saída dos alunos
O sistema terá controle também sobre a entrada e saída dos alunos da instituição, esse controle será feito por meio de um Qr code, que será EXCLUSIVO de cada aluno.
## 5.3 Notificar o responsável
Outra funcionalidade ofertada pela Carteirinha Virtual será notificação da situação acadêmica do aluno, o sistema notificará os pais ou responsáveis de: suspensões, observações, faltas e notificações em geral.
## 5.4 Calendário de aulas/provas
O sistema reserva horário das aulas, nomes dos professores de cada disciplina, data e hora das provas, além de quem realizará sua aplicação.
## 5.5 Aluno consultor
As informações de acesso ao escolar dos alunos, que terá as seguintes informações: número de faltas, históricos de presença e suspensões.

