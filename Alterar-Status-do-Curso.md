#### 1. Alterar Status do Curso

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário desativar ou ativar um curso para indicar disponibilidade do curso.

##### 1.2 Escopo
Sistema SiMCTA
##### 1.3 Nível
Objetivo do usuário
##### 1.4 Ator Principal
Funcionário

#### 2. Pré-Condições
O Funcionário deve estar autenticado.
#### 3. Pós-Condições
Curso desativado ou ativado.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
1. Consulta o curso que deseja alterar a disponibilidade. |
 | 2. Exibe os dados do curso escolhido. [FA01]
3. Seleciona a opção que permite desativar o curso. |
 | 4. Pede uma confirmação da desativação do curso.
6. Confirma desativação do curso. |
 | 7. Informa a desativação do curso. 

##### 4.2 Fluxos Alternativos
FA01- Curso está desativado

1a. Ator seleciona opção que permite ativar o curso. 

1b. Sistema pede uma confirmação da ativação do curso.

1c. Confirma ativação do curso. 

1d. Informa a ativação do curso. 
