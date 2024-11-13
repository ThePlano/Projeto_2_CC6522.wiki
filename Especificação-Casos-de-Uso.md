# UC - 01 Logar Conta

| Identificação                                      | UC - 01 Logar conta                                                                                                              |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
|**Função** <br>| Realizar login e criar conta|
|**Atores** <br>| Administrador e usuário interno|
|**Pré-condição** <br>| Não há|
|**Pós-condição** <br>| Usuário logado na conta|                                                   |
| **Fluxo Principal** |1. Usuário preenche e-mail e senha.<br>2. Sistema verifica se os dados digitados pelo usuário são verídicos e se estão no banco de dados.<br>3. Dados são autenticados.<br>4. Usuário adentra a plataforma. |
| **Fluxo Alternativo**<br> |3a1.1. Dados não existem no banco de dados.<br>2a1.2 Retorna ao passo 2 do Fluxo Principal.<br>7a1.1 Permite a modificação de algum dado apresentado anteriormente no cadastro (Email, senha)<br>7a1.2 Retorna ao passo 7 do Fluxo Principal |
| **Fluxo de Exceção**<br> |2e1.1. O usuário digita um CPF inválido<br>2e1.2. O Sistema informa que o CPF não existe<br>2e1.3. O usuário corrige o CPF<br>2e1.4. Retorna ao passo 2 do Fluxo Principal<br>2e2.1. O usuário não finaliza o preenchimento das caixas de texto de acordo com o requisitado<br>2e2.2. O Sistema informa que os dados não foram completamente preenchidos<br>2e2.3. Retorna ao passo 2 do Fluxo Principal<br>2e1.1. O usuário preenche dados incorretos (e-mail inexistente e/ou senha muito fraca)<br>2e1.2. O Sistema informa que os dados do cliente não condizem com o requerido<br>2e1.3. O usuário corrige os dados<br>2e1.4. Retorna ao passo 2 do Fluxo Principal |
