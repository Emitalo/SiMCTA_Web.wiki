#### 1. Cadastrar Pacote

##### 1.1 Breve Descrição
Este caso de uso permite ao Funcionário cadastrar um pacote de cursos para oferecer um conjunto de cursos com desconto.

#### 2. Pós-Condições
Novo Pacote registrado.

#### 3. Fluxo de Eventos
##### 3.1 Fluxo Básico
Ator | Sistema
-----|----
 1. Seleciona a opção que permite cadastrar um pacote.|
 | 2. Exibe os campos para cadastro do novo pacote.
 3. Insere os dados requeridos e confirma o cadastro. [\[RN04\]](Regras-de-negócio#pacotes) [\[RN05\]](Regras-de-negócio#pacotes) [\[RN06\]](Regras-de-negócio#pacotes)|
 |4. Valida os dados inseridos. [\[FE01\]](UC05---Cadastrar-Pacote#43-fluxo-de-exce%C3%A7%C3%A3o)
 |5. Registra o novo pacote. [\[RN07\]](Regras-de-negócio#pacotes)
 |6. Informa o registro do novo pacote.

##### 3.2 Fluxos Alternativos

Não há fluxos alternativos.

##### 3.3 Fluxo de Exceção

**FE01**: Dados incorretos
   Caso os dados sejam inválidos de acordo com a [RN04](Regras-de-negócio#pacotes) o sistema informa ao usuário sobre o dado incorreto e volta para o passo 3 do fluxo básico.