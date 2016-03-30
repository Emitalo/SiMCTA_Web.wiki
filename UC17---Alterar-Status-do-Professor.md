#### 1. Alterar Status do Professor

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário desativar ou ativar um professor para indicar se o professor está ativo na empresa ou não.

#### 2. Pós-Condições
Professor ativado ou desativado no sistema.

#### 3. Fluxo de Eventos
##### 3.1 Fluxo Básico
Ator | Sistema
-----|----
 | 1. Executa o comportamento de [Consultar Professor](Consultar-Professor) [FA01]
2. Seleciona a opção que permite desativar o professor. |
 | 3. Solicita uma confirmação da desativação do professor.
4. Confirma desativação do professor. |
 | 5. Informa a desativação do professor. 

##### 3.2 Fluxos Alternativos
**FA01 - Ativar professor**

1a. Ator seleciona opção que permite ativar o professor. 

1b. Sistema solicita uma confirmação da ativação do professor.

1c. Confirma ativação do professor. 

1d. Informa a ativação do professor. 

##### 3.2 Fluxo de Exceção
Não há.
