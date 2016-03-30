#### 1. Caso de Uso: UC06 - Consultar turma

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário consultar uma turma já cadastrada.

##### 1.2 Escopo
Sistema SiMCTA
##### 1.3 Nível
Objetivo do usuário
##### 1.4 Ator Principal
Funcionário. 

#### 2. Pré-Condições
Funcionário estar autenticado.

#### 3. Pós-Condições
Não há.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
 1. Seleciona opção que permite visualizar as turmas.| [FA01][FA02]
 | 2. Sistema exibe as turmas ativas.
 3. Seleciona a turma.|
 | 4. Sistema exibe os dados da turma selecionada. 

##### 4.2 Fluxo Alternativo
**FA01- Pesquisar turma**

1a. Ator digita o código da turma a ser consultado. [FE01]

1b. Sistema apresenta lista filtrada de acordo com o código digitado

1c. Volta para o passo 3 do fluxo básico

**FA02- Acessa uma turma desativada pela lista de desativadas**

2a. Ator seleciona a opção de listar as turmas desativadas

2b. Sistema apresenta lista de turmas desativados

2c. Volta para o passo 3 do fluxo básico.

##### 4.3 Fluxo de Exceção

**FE01**- Turma não encontrada.

O sistema exibe uma mensagem informando que nenhuma turma foi encontrada.