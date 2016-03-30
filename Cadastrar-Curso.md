#### 1. Cadastrar Curso

##### 1.1 Breve Descrição
Este caso de uso permite ao funcionário cadastrar um novo curso para manter os dados dos cursos existentes da escola no sistema.

##### 1.2 Escopo
Sistema SiMCTA
##### 1.3 Nível
Objetivo do usuário
##### 1.4 Ator Principal
Funcionário
#### 2. Pré-Condições
Funcionário estar autenticado.
#### 3. Pós-Condições
Novo curso registrado.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
1. Seleciona opção que permite o cadastro de um novo curso. |
 | 2. Exibe os dados para preenchimento para o registro do curso. [\[RN01\]](Regras-de-negócio#cursos)
3. Preenche os dados e solicita o registro do curso. |
 | 4. Verifica os dados informados. [FE01]
 | 5. Registra os dados do curso. [\[RN02\]](Regras-de-negócio#cursos)
 | 6. Informa que o curso foi registrado.

##### 4.2 Fluxos Alternativos

Não há fluxos alternativos.

##### 4.3 Fluxo de Exceção

**FE01** - No passo 4 do fluxo principal, o sistema verifica a validade dos dados informados, caso algum campo não esteja de acordo com o padrão estabelecido na [RN01](Regras-de-negócio#cursos), o sistema exibe uma mensagem informando o erro ocorrido e volta ao passo 2 do fluxo principal.


