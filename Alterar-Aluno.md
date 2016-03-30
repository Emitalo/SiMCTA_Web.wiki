#### 1. Alterar Aluno

##### 1.1 Breve Descrição

Este caso de uso permite ao Funcionário alterar as informações de um aluno para manter atualizada as informações do aluno no sistema.

#### 2. Pós-Condições
As informações desejadas do aluno devem ter sido alteradas com sucesso.
#### 3. Fluxo de Eventos
##### 3.1 Fluxo Básico
Ator | Sistema
-----|----
1. Seleciona opção que permite a alteração dos dados do aluno. |
 | 2. Exibe os dados atuais do aluno escolhido.
3. Preenche os novos dados e solicita a alteração dos dados do aluno. [ [RN13] ](Regras-de-negócio#alunos) |
 | 4. Verifica os dados informados. [ [RN09] [RN13] ](Regras-de-negócio#alunos)[FE01]
 | 5. Altera os dados do aluno.
 | 6. Informa que o aluno foi alterado.

##### 3.2 Fluxos Alternativos

Não há fluxos alternativos.

##### 3.3 Fluxo de Exceção

**FE01** - No passo 4 do fluxo principal o sistema verifica os dados informados. Caso algum campo não atenda à Regra de Negócio [RN09 e RN13](Regras-de-negócio#alunos), o sistema exibe uma mensagem informando o erro ocorrido e volta ao passo 2 do fluxo principal.
