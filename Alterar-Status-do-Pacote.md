#### 1. Alterar Status do Pacote

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário desativar ou ativar um pacote para indicar a sua disponibilidade.
##### 1.2 Escopo
Sistema SiMCTA
##### 1.3 Nível
Objetivo do usuário
##### 1.4 Ator Principal
Funcionário.
#### 2. Pré-Condições
Funcionário deve estar autenticado.
#### 3. Pós-Condições
Pacote ativado ou desativado.

#### 4. Fluxo de Eventos
##### 4.1 Fluxo Básico
Ator | Sistema
-----|----
1. Consulta o pacote que deseja alterar a disponibilidade. |
 | 2. Exibe os dados do pacote escolhido. [FA01]
3. Seleciona a opção que permite desativar o pacote. |
 | 4. Pede uma confirmação da desativação do pacote.
6. Confirma desativação do pacote. |
 | 7. Informa a desativação do pacote. 

##### 4.2 Fluxos Alternativos
**FA01 - Pacote está desativo**

1a. Ator seleciona opção que permite ativar o pacote. 

1b. Pede uma confirmação da ativação do pacote.

1c. Confirma ativação do pacote. 

1d. Informa a ativação do pacote. 
