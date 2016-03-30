#### 1. Consultar Curso

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário consultar um curso já cadastrado para visualizar os cursos existentes.

##### 1.2 Escopo
Sistema SiMCTA
##### 1.3 Nível
Objetivo do usuário
##### 1.4 Ator Principal
Funcionário

#### 2. Pré-Condições
Não há.

#### 3. Pós-Condições
Não há.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
1. Seleciona opção que permite a consulta de um curso. | 
 | 2. Exibe lista de cursos cadastrados e ativos. [FA01]
3. Escolhe o curso a ser consultado através da lista. |
 | 4. Exibe os dados do curso escolhido.

##### 4.2 Fluxos Alternativos

**FA01-** Acessa o curso pela lista

1a. Ator digita o nome do curso a ser consultado. [FE01]

1b. Sistema apresenta lista filtrada de acordo com o nome digitado

1c. Volta para o passo 3 do fluxo básico.

**FA02-** Acessa um curso desativado pela lista de desativados

2a. Sistema apresenta lista de cursos desativados

2b. Ator escolhe o curso a ser consultado através da lista. 

2c. Sistema exibe os dados do curso escolhido.
##### 4.3 Fluxo de Exceção

**FE01**- Curso não encontrado

O sistema exibe uma mensagem informando que o curso não foi encontrado e volta para o passo 2 do fluxo principal.  