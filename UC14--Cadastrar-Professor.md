#### 1. Cadastrar Professor

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário cadastrar um professor para que possa associá-lo a uma turma.

#### 2. Pós-Condições
O professor deve estar cadastrado.

#### 3. Fluxo de Eventos
##### 3.1 Fluxo Básico
Ator | Sistema
-----|----
 1. Seleciona a opção que permite cadastrar um professor| 
 | 2. Apresenta os campos necessários para matricular um novo professor. [\[RN13\]](Regras-de-negócio#professores)
 3. Informa os dados requeridos. [\[RN13\]](Regras-de-negócio#professores)|
  | 4. Valida os dados informados. [\[RN13\]](Regras-de-negócio#regras-para-os-campos-do-aluno-e-professor)[\[FE01\]](UC14---Cadastrar-Professor#42-fluxo-de-exce%C3%A7%C3%A3o)
 | 5. Registra o cadastro do novo professor. 
 | 6. Informa que o professor foi cadastrado com sucesso.
 
##### 3.2 Fluxo de Exceção

**FE01**: No passo 6 do fluxo principal o sistema verifica os dados informados. Caso algum campo não atenda às Regras de Negócio [\[RN13\]](Regras-de-negócio#professores), o sistema exibe uma mensagem informando o erro ocorrido e volta ao passo 2 do fluxo principal.