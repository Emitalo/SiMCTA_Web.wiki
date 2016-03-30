#### 1.  Alterar Curso

##### 1.1 Breve Descrição
Este caso de uso permite ao funcionário alterar um curso já cadastrado para atualizar suas informações.

#### 2. Pós-Condições
Informações do curso alteradas.

#### 3. Fluxo de Eventos
##### 3.1 Fluxo Básico
Ator | Sistema
-----|----
1. Seleciona opção que permite a alteração dos dados do curso. |
 | 2. Exibe os dados atuais do curso escolhido.
3. Preenche os novos dados e solicita a alteração dos dados do curso. [ [RN03] ](Regras-de-negócio#cursos) |
 | 4. Verifica os dados informados. [ [RN01] ](Regras-de-negócio#cursos)[FE01]
 | 5. Altera os dados do curso.
 | 6. Informa que o curso foi alterado.

##### 3.2 Fluxos alternativos

Não há fluxos alternativos.

##### 3.3 Fluxos de exceção

**FE01** - No passo 4 do fluxo principal o sistema verifica os dados informados. Caso algum campo não atenda à Regra de Negócio [RN01](Regras-de-negócio#cursos), o sistema exibe uma mensagem informando o erro ocorrido e volta ao passo 2 do fluxo principal.