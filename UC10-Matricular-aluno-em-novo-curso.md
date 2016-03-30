#### 1. Caso de Uso: UC10 - Matricular Aluno em novo curso

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário cadastrar um aluno já matriculado em um novo curso.

##### 1.2 Escopo
Sistema SiMCTA
##### 1.3 Nível
Objetivo do usuário
##### 1.4 Ator Principal
Funcionário. 

#### 2. Pré-Condições
Aluno deve ter sido encontrado e Funcionário deve estar autenticado.

#### 3. Pós-Condições
Não há.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
 1. Seleciona opção que permite matricular aluno em um novo curso.| 
 | 2. Sistema exibe os cursos disponíveis para matrícula.
 3. Escolhe o(s) curso(s) e confirma a matrícula.[FE01] |
 | 4. Exibe mensagem confirmando a matrícula.

##### 4.2 Fluxo de Exceção

**FE01**- Matrícula não realizada

O sistema exibe uma mensagem informando que a matrícula não pode ser efetuada em razão de algum erro. 