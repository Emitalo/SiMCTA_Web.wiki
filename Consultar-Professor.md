#### 1. Consultar Professor

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário consultar um professor cadastrado para visualizar as informações sobre ele.

#### 2. Pós-Condições
Não há.

#### 3. Fluxo de Eventos
##### 3.1 Fluxo Básico
Ator | Sistema
-----|----
1. Seleciona opção que permite a visualização dos professores. | [FA02]
 | 2. Exibe os professores cadastrados que estão ativos. [FA01]
3. Escolhe o professor a ser visto através da lista. |
 | 4. Exibe os dados do professor escolhido.

##### 3.2 Fluxo Alternativo

**FA01**- Pesquisa de um professor

1a. Ator digita o nome do professor a ser consultado. [\[FE01\]](UC16---Consultar-Professor#43-fluxo-de-exce%C3%A7%C3%A3o)

1b. Exibe lista de professores ativos com o nome digitado.

1c. Volta para o passo 3 do fluxo básico

**FA02**- Professores desativados

2a. Ator seleciona a opção de visualizar professores desativados

2b. Sistema exibe a lista de professores desativados

2c. Volta para o passo 3 do fluxo básico

##### 3.3 Fluxo de Exceção

**FE01**- Professor não encontrado

O sistema exibe uma mensagem informando que o professor não foi encontrado e volta para o passo 2 do fluxo principal.  