#### 1. Matricular Aluno

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário cadastrar um aluno para que possa matriculá-lo em um curso.

#### 2. Pós-Condições
O aluno deve estar cadastrado, vinculado aos cursos e/ou pacotes solicitados e o pagamento informado deve estar registrado.

#### 3. Fluxo de Eventos
##### 3.1 Fluxo Básico
Ator | Sistema
-----|----
 1. Seleciona a opção que permite matricular um aluno| 
 | 2. Apresenta os campos necessários para matricular um novo aluno. [[RN09][RN10]](Regras-de-negócio#alunos)
 3. Informa os dados requeridos. [[RN09][RN10]](Regras-de-negócio#alunos)|
4. Confirma a matrícula do aluno|
 | 5. Valida os dados informados. [\[RN09\]](Regras-de-negócio#regras-para-os-campos-do-aluno)[\[FE01\]](UC09---Matricular-Aluno#42-fluxo-de-exce%C3%A7%C3%A3o)
 | 6. Registra a matrícula do novo aluno. [\[RN11\]](Regras-de-negócio#alunos)
 | 7. Informa que o aluno foi matriculado com sucesso.
 
##### 3.2 Fluxo Alternativo
Não há.
##### 3.3 Fluxo de Exceção

**FE01**: No passo 6 do fluxo principal o sistema verifica os dados informados. Caso algum campo não atenda às Regras de Negócio [RN09 e RN10](Regras-de-negócio#alunos), o sistema exibe uma mensagem informando o erro ocorrido e volta ao passo 2 do fluxo principal.