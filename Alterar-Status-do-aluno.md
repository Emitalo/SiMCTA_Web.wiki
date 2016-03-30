#### 1. Alterar Status do Aluno

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário desativar ou ativar um aluno para indicar se o aluno está fazendo um curso no momento ou não.

#### 2. Pós-Condições
Aluno ativado ou desativado.

#### 3. Fluxo de Eventos
##### 3.1 Fluxo Básico
Ator | Sistema
-----|----
 | 1. Executa o comportamento de [Consultar Aluno](Consultar-aluno) [FA01]
2. Seleciona a opção que permite desativar o aluno. |
 | 4. Pede uma confirmação da desativação do aluno.
6. Confirma desativação do aluno. |
 | 7. Informa a desativação do aluno. 

##### 4.2 Fluxos Alternativos
**FA01 - Aluno está desativado**

1a. Ator seleciona opção que permite ativar o aluno.

1b. Sistema Pede uma confirmação da ativação do aluno.

1c. Confirma ativação do aluno. 

1d. Informa a ativação do aluno. 
