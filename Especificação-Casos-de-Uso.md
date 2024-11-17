# UC - 01 Logar Conta

| Identificação                                      | UC - 01 Logar conta                                                                                                              |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Realizar login e criar conta |
|**Atores** <br>| Administrador e usuário interno |
|**Pré-condição** <br>| Não há |
|**Pós-condição** <br>| Usuário logado na conta |                                                   |
| **Fluxo Principal** |1. Usuário preenche e-mail e senha.<br>2. Sistema verifica se os dados digitados pelo usuário são verídicos e se estão no banco de dados.<br>3. Dados são autenticados.<br>4. Usuário adentra a plataforma.<br>5. Sistema envia logs analíticos (data, horário e evento) para banco de dados. |
| **Fluxo Alternativo**<br> |3a1.1. Dados não existem .<br>3a1.2 Sistema requere informações do usuário para criar conta.<br>3a1.3 Sistema valida dados inseridos pelo usuário.<br>3a1.4 Sistema registra dados no banco de dados.<br>3a1.5 Retorna para o passo 1.<br>3a2.1 Dados digitados são invalidados.<br>3a2.2 Usuário insere novamente os dados.<br>3a.2.3 Retorna para o passo 2. |

# UC - 02 Gerenciar Acesso Usuário Interno
| Identificação                                      | UC - 02 Gerenciar acesso usuário interno                                                                                                             |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Gerenciar o acesso de usuários internos |
|**Atores** <br>| Administrador e usuário interno |
|**Pré-condição** <br>| Estar logado no sistema como administrador |
|**Pós-condição** <br>| Usuários têm acesso apenas à unidade que é permitido |                                                   |
| **Fluxo Principal** |1. Administrador vai para seção 'permissão de usuários'.<br>2. Administrador escolhe qual unidade da rede ele irá conceder controle.<br>3. Administrador escolhe os usuários internos que terão permissão para acessar o sistema de elevadores de tal unidade a partir do controle definido.<br>4. Usuário interno acessa apenas a unidade que lhe foi concedida. |
| **Fluxo Alternativo**<br> |3.a1.2 Sistema retorna mensagem de conflito de regras (regra já existente no sistema - usuário, unidade ou rede).<br>3a.1.2 Administrador apaga regra existente<br>3a2.3 Retorna para o passo 3. |

# UC - 03 Gerenciar Acesso Usuário Externo

| Identificação                                      | UC - 03 Gerenciar Acesso Usuário Externo                                                                                                              |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Gerenciar o acesso de usuários externos |
|**Atores** <br>| Administrador e usuário externo |
|**Pré-condição** <br>| Estar logado no sistema como administrador |
|**Pós-condição** <br>| Usuários têm acesso controlado pelo administrador |                                                   |
| **Fluxo Principal** |1. Administrador vai para seção 'permissão de usuários'.<br>2. Administrador escolhe qual unidade da rede ele irá conceder controle.<br>3. Sistema verifica se a unidade escolhida possui área VIP.<br>4. Sistema valida a unidade escolhida.<br>5. Administrador escolhe os usuários externos que terão permissão para acessar as áreas VIP's. |
| **Fluxo Alternativo**<br> |3.a1.2 Sistema retorna mensagem de conflito de regras (regra já existente no sistema - usuário, unidade ou rede).<br>3a.1.2 Administrador apaga regra existente<br>3a2.3 Retorna para o passo 3.<br>4a1.1 Unidade selecionada não possui áreas VIP's.<br>4a1.2 Retorna para o passo 2. |

# UC - 04 Escolher Andar

| Identificação                                      | UC - 04 Escolher andar                                                                                                              |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Ir para o andar escolhido |
|**Atores** <br>| Usuário externo |
|**Pré-condição** <br>| Usuário deve escolher um andar |
|**Pós-condição** <br>| Usuário é levado para o andar selecionado |                                                   |
| **Fluxo Principal** |1. Sistema identifica qual o andar em que foi feito a requisição.<br>2. Sistema manda o elevador mais acessível para o andar em que foi requisitado.<br>3. Sistema envia o elevador para o andar pedido.<br>4. Sistema registra log de requisição. |
| **Fluxo Alternativo**<br> |1a1.1 O sistema está com alerta de emergência ativado.<br> 1a1.2 O sistema envia elevador para local mais seguro. |

# UC - 05 Gerenciar Elevador

| Identificação                                      | UC - 05 Gerenciar elevador                                                                                                              |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Determinar especificações de cada unidade da rede de hotéis |
|**Atores** <br>| Administrador |
|**Pré-condição** <br>| Estar logado no sistema como administrador |
|**Pós-condição** <br>| Ter especificações de cada unidade registrada no sistema |                                                   |
| **Fluxo Principal** |1. Administrador seleciona unidade da rede.<br>2. Sistema valida unidade escolhida.<br>3. Administrador insere a quantidade de andares da unidade selecionada.<br>4. Sistema valida que a unidade possui mais de 20 andares.<br>5. Administrador cria regra de divisão dos elevadores em relação aos andares. |
| **Fluxo Alternativo**<br> |2a1.1 O sistema informa que a unidade escolhida possui menos de 20 andares (não se aplica à regra).<br> 1a1.2 Retorna para o passo 1. |

# UC - 06 Indicador do Elevador
| Identificação                                      | UC - 06 Indicador do elevador                                                                                                              |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Mostrar os andares que foram escolhidos e o sentido do elevador |
|**Atores** <br>| Usuário externo |
|**Pré-condição** <br>| Ter um andar requisitado  |
|**Pós-condição** <br>| Exibir qual/quais andares foram selecionados |                                                   |
| **Fluxo Principal** |1. Sistema exibe no display externo o andar.<br>2. Usuário escolhe o andar que deseja ir.<br>3. Sistema registra no display interno os andares que foram requisitados no display interno.<br>4. Sistema exibe em cada andar o sentido do elevador (subindo ou descendo). |
| **Fluxo Alternativo**<br> |Não possui |

# UC - 07 Alertar emergência
| Identificação                                      | UC - 07 Alertar emergência                                                                                                              |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Evacuar o elevador em caso de emergência |
|**Atores** <br>| Administrador, usuário interno e usuário externo |
|**Pré-condição** <br>| Ocorrer uma das emergências já definidas pelo administrador |
|**Pós-condição** <br>| Ter todos os elevadores evacuados |                                                   |
| **Fluxo Principal** |1. Sistema identifica alerta de incêndio<br>2. Sistema envia todos os elevadores para o térreo.<br>3. Sistema abre todas as portas dos elevadores e as mantém abertas. |
| **Fluxo Alternativo**<br> |1a1.1 Usuário aperta o botão de alerta do elevador.<br>1a1.2 Usuário entra em contato com as pessoas que estão dentro do elevador que foi acionado o alerta por interfone.<br>1a1.3 O usuário confirma a emergência.<br>1a1.4 Usuário aciona o modo emergência do elevador.<br>1a1.5 Sistema envia o elevador para o andar mais próximo e abre as portas.<br>1a1.6 Sistema aguarda o identificador de capacidade de carga do elevador ficar zerado.<br>1a1.7 Sistema fecha as portas do elevador.<br>1a2.1 Identificador de capacidade de carga passa seu limite máximo.<br>1a2.2 Sistema liga o sinalizador interno do elevador indicando que a capacidade máxima de carga foi atingida.<br>1a2.3 Sistema envia alerta para sala de controle.<br>1a2.4 Usuário informa por interfone que a carga foi excedida e que o elevador só irá funcionar quando a capacidade de carga voltar para a capacidade permitida. |