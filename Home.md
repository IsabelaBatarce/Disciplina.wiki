## ENTREGA 2

**1-Realizar Matrícula:** Este menu é responsável por vincular a grade de um semestre a um aluno.Tela de Realizar Matrícula (Modelo):Para sair, digite XX000
Digite o semestre: 2
Digite a disciplina: SI200
Digite a disciplina: AA100
Digite a disciplina: XX000
ransação efetuada com sucesso

Entretanto, por ser um dos principais pontos do sistema, esta parte deve conter diversas verificações, conforme as identificadas abaixo. A nota e as faltas começarão vazios. Numa próxima etapa, as notas e faltas serão inseridas.
*1 O cadastro das disciplinas só pode ser feito para o aluno logado.
*2 Não é permitido mais do que 32 créditos. Caso ultrapasse, o sistema deve informar o erro e não computar nenhuma das disciplinas inseridas.
*3 Somente será possível cadastrar uma disciplina se, e somente se, o aluno já tiver cursado os pré-requisitos e tiver obtido, no mínimo, conceito igual a 5 e faltas menor que 25%.
*4 Caso não exista a disciplina no momento do cadastro, o sistema deve informar de imediato que a disciplina não existe, mas não apagar as outras que já foram digitadas.*5 Não é permitido inserir um semestre que seja anterior ao semestre mais atual do aluno, caso isso ocorra, o sistema deverá informar de imediato o erro e pedir um novo semestre

**Atualizar Nota e Falta:** O sistema deve permitir que o aluno insira as notas e faltas obtidas nas disciplinas que já foram cursadas. A atualização é realizada por disciplina, ou seja, para atualizar três disciplinas, este menu deve ser executado três vezes. É recomendável que o sistema, após o aluno informar o semestre, exiba as disciplinas que o aluno está cursando naquele semestre, para facilitar que o aluno modifique as informações.
Menu de Realizar Matrícula (Modelo):
Digite o semestre: 2
Disciplinas: SI200 –Algoritmos –Nota: , Falta (%):
AA100 –Estrutura –Nota: 5, Falta: 10.0

Digite o código da disciplina que deseja fazer a alteração: SI200
Nota: 8.5
Falta (%): 17.5
Atualização realizada com sucesso
*1 O aluno pode alterar qualquer disciplina, mesmo as que já possuem nota.
*2 Só é permitido a inserção de valores entre 0-10 para nota, e porcentagem para faltas no intervalo (0-100). 
*3 Caso o aluno digite XX000 na disciplina, o sistema deve encerrar o menu.
*4 Deve ser apresentado um erro caso o aluno tente alterar uma disciplina inexistente.
*5 As Tabelas AlunosDisciplinas e Disciplinas são as únicas tabelas a serem lidas.
*6 O grupo escolhe entre ler as informações dos arquivos e gravar em tempo de execução ou sempre realizar a leitura dos arquivos. Pode manter uma cópia na memória ou não.

##Novas Tabelas do Sistema
AlunosDisciplinas.txt
RA,CódigodaDisciplina,Semestre,Nota,Faltas