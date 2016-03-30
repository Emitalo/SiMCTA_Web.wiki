#### 1. Consultar Aluno

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário consultar um aluno matriculado para visualizar as informações sobre o aluno.

#### 2. Pós-Condições
Não há.

#### 3. Fluxo de Eventos
##### 3.1 Fluxo Básico
Ator | Sistema
-----|----
1. Seleciona opção que permite a consulta de um aluno. | 
2. Digita o nome do aluno a ser consultado. [FE01]|
 | 3. Exibe lista de alunos com o nome digitado.
4. Escolhe o aluno a ser visto através da lista. |
 | 5. Exibe os dados do aluno escolhido.

##### 3.2 Fluxo Alternativo
Não há.
##### 3.3 Fluxo de Exceção

**FE01**- Aluno não encontrado

O sistema exibe uma mensagem informando que o aluno não foi encontrado e volta para o passo 2 do fluxo principal.  