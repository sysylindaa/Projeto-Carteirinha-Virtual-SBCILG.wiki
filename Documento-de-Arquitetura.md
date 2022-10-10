# 1. Introdução #
## 1.1 Finalidade
Este documento possui como finalidade a resolução das questões relacionadas à implementação arquitetural do projeto carteirinha virtual, de desenvolvido na disciplina de Análise e Projeto de Sistemas que possui como cliente principal a diretoria do Instituto Federal(Campus Angical).

## 1.2 Escopo ##
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2. Visão dos Casos de Uso #

![Diagrama sem nome (2) (3) drawio](https://user-images.githubusercontent.com/112480230/191236675-5a661d20-4284-4676-98df-1bdc10da9bd9.png)


## 2.1 Atores de Casos de Uso ##

|     Ator     |                                            Descrição                                              |
| ------------ | ------------------------------------------------------------------------------------------------- |
| Diretoria    | O Diretor irá manter os dados do corpo docente dos alunos, assim como também consultar os mesmos. |
| Aluno        | O aluno irá registrar sua entrada/saída e poderá consultar seus dados                             |
| Professor    | O professor pode consultar as presenças e faltas dos alunos em suas respequitivas materias        |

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
![](https://viewer.diagrams.net/index.html?tags=%7B%7D&target=blank&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Carteirinha%20virtual%20#R7Z3%2Fb6M2FMD%2FmkjbpFQBApf8mKbX3qZWq9bb7rZfKhcc4qvBkTFNen%2F9bDBJwCZfboGQyaoUxQ9jzPPHz%2B89TNpzptHqjoLF%2FIEEEPfsQbDqOTc92x4Pbf4pBO%2B5wHXdXBBSFOQiayN4Qt%2BhFA6kNEUBTEoVGSGYoUVZ6JM4hj4ryQClZFmuNiO4fNUFCKEiePIBVqVfUMDmuXRkf9jIP0EUzosrW944PxKBorK8k2QOArLcEjkfe86UEsLyb9FqCrHQXaGX%2FLzbmqPrjlEYs0NOcHyMn%2BktGbxNhn3%2Fib3Cmd%2BXrbwBnMobvkEUMkIRkL1m74UqkiWKMIh56XpGYvYkj1i8DDAKY%2F7d532BlAveIGWIa3EiDzCy4FJ%2FjnBwD95JKnqcMOC%2FFqXrOb%2Fmd94swLJNfpgyCYTtlWo8iTO5eMClFCa8zmOhBqsiegCrUsV7kDAp8AnGYJGgl%2FVtRICGKL4mjJFIVpohjKcEE5rpwLGt6WDiZr2j5BVuHRkMPM8dSd1syd2p%2BBPXJ2kcwKC4u1fI%2FLksqENZjAtXI1xtieTQ3kESQUbfeRV51JWUyWnmyOJyw6w1krL5Fq8jT04VOU3CdcMbkvgXCdMRYLkKWApPGGUs5ZosJpdV0XlMskoFYBjOmAavCAUBzhpbAB%2FF4WeB203f2kjusxNvnI3kD6kFJxsbBhjIQRCjjsELxI8kQQwR0T7N614vCIpZpir3uufeZBLKRzvmNwFQNniQA7aEArKmGdk5ofeDI0mxvQNJaQgUTwMKv9kBhSESWg0IfQbB208%2F95wJFz8xysdOYYnfrKpxyc7xOOXWqkzOUCVHiAg%2Fd4Yzuz7nEMJYQ1OZmmuu3OngyhX82FNetjblvUh1CBxneBg4dlMm5sMB5CTpAsaGna6x4x24PDXGzkhh588kBRQR4%2FVcktfjDMtuj30gV5Y3bAiscY1Rinn7z6lkzFijJq3R6GCKjnSBGrNGRbCrpcbQ0i1aXPvctKhBe05LBDgkfoqBQaZbyHwYnRuZYQ0yPgiA0B41PnLXoLEG5w6wLLuGGhgBhA0vHePl0Jxfc7w4Gl5M0q%2F5pN%2FxrLhnzvpZatpvgtPYhN8XFX57djn8djUr1lhngaymTJBdF0kFfKo%2FxyDx82VLTNup3ZsMFODMyvWfs4HewRztCMC13DSGTV1IBWIyYSnAhpruUaMLxNulps4%2F9kG0SBPjIHcMGF0Y3i4wOgc5A2YxM7R0jBZt%2FN0uLnVZGxoaWrpGiy76bpcW3U4KE323sOXmeFh04bcOlqbCb7tu7wQKQACLXLDQrrEtHcDFO%2FtKpO6XyHn5liYMzfiQ0ucZwAyYxwjdo2d87pXJUZMyn1MamR3GF5XsU%2FbaHPq8odjsdXqu6rI2ZttE43ZoPacvZ5eNo0vXGAe5eQf5eFYO3WNzAv%2B4%2FxuauKvfmfXHd%2FxlPBr9OhlFfWeskAGDEBYLEtfvnIQkBvjjRlpR1KbOPclGXgi%2FQcbe5YoDUkbEmsOiYj2CK8S%2Bbn3%2FW4z8le3K4k2xzmSF96IQ8xv%2Bul3IT7PcYSHYnJiVSmc%2BQoq4zsSSKoXBRLw2xYsvmIg1UIhukdBfVuF4gErI%2BCl9W%2BuodlVKSEp9uAsp6RHzFTyEO9mTLYrh20kehRgw9AZL%2FTi9DVJTOo%2BUzGCScLUZd%2BiS3KHKC1fWgd5QY29cOXUxveIN5Y%2BwzIOshla74cEodcYz0oX3xjNqwTM6mpUWPSN9j%2BtecODWPn%2FtSp8JMtamKwS1%2Be6V1rm21XeDHwDrTZ3eZGzeO780N6iSFXLcFv0gPV51bxQLP4iDBgVjJjl0ImB2z%2FBOukD6Luu8Z%2BMCndS4nIiVcyeHah%2BGAZ%2FH8YBKG5M5QMbEdAabs%2Fs9jqtw0GJSsUgc5tnBA3OKVq%2BUU3R7%2BzKKF5E8XP%2BQ1L7koXW25KEeIM8A1A2Aup991gI0tC4HoD0g%2FChhrQO0M0bZD9D4XAD98xAtlp%2B%2B3E1frNvIven%2F9dJf9c%2FDz%2BmNQt1Ds730HM%2FC%2FkVmcOohlqc%2BkmwDXxGpV59YjCrbMnJo5UkbTpR2uHZ3tpPfsNIOH0LwvlVNepn13R1rL1PXK6W6W4E9v%2F4G%2FbVif3w2qHmsX%2Bo8%2FS2cj3X6a3Nb6xhyOUcMPnFnX1xzScGiNOsUbufAn6cU3ol6WVDwDYVh1l9bTplbECEsFDmhvmjbFwM14FOTO8lZV7I8XGHk5owt%2BHFX5FRcrnHxISokVyEhvGGwQMmVT6LsgJ9kVW9n%2BSX419JFXPu6epncLFjDXZPsiHyV5ZY4cdV3QhxNUOBUID%2BZRVWTVYahS2PI8dTsVasQqQkJA1HXIVr%2FwvGODQStQqQ%2B2DMQdR6iitdjD1WIvDYh0vw2lRozGIpORNHoNBS5VpUi98wU2cYWXZwtckdliqwP57ZF6tvWxhZ13RZZ46pvfW6K1B27hqKuU1R1rjVRfrsQqakiA1HXIaq6RSM1ym8XIpMr%2Bh94RYPG1jNe3Pw3oTzHvfmXTM7HfwE%3D)