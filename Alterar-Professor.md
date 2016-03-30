#### 1. Alterar Professor

##### 1.1 Breve Descrição

Este caso de uso permite ao Funcionário alterar as informações de um professor para manter atualizada as informações do professor no sistema.

#### 2. Pós-Condições
As informações desejadas do professor devem ter sido alteradas com sucesso.

#### 3. Fluxo de Eventos
##### 3.1 Fluxo Básico
Ator | Sistema
-----|----
 | 1. Executa o comportamento do caso de uso [UC16 - Consultar Professor](UC16---Consultar-Professor)
2. Seleciona opção que permite a alteração dos dados do professor. |
3. Preenche os novos dados e solicita a alteração dos dados do professor. [ \[RN14\] ](Regras-de-negócio#professores) |
 | 4. Verifica os dados informados. [ \[RN13\] ](Regras-de-negócio#professores)[FE01]
 | 5. Altera os dados do professor.
 | 6. Informa que o professor foi alterado com sucesso.

##### 3.3 Fluxo Alternativo
Não há.
##### 3.4 Fluxo de Exceção

**FE01** - No passo 4 do fluxo principal o sistema verifica os dados informados. Caso algum campo não atenda à Regra de Negócio [\[RN13\]](Regras-de-negócio#professores), o sistema exibe uma mensagem informando o erro ocorrido e volta ao passo 2 do fluxo principal.
