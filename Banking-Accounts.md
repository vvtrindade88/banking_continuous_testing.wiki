# Índice

* [Objetivo](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#objetivo)
* [Keyword APIs](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#keyword-apis)
  - [GET](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#get)
      - [buscar account balance](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#buscar-account-balance)
      - [buscar account por holder](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#buscar-account-por-holder)
  - [POST](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#post)
      - [gerar saldo para account](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#gerar-saldo-para-account)
* [Keywords Asserts](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#keywords-asserts)
   - [validar debito na account](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#validar-debito-na-account)
   - [validar credito na account](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#validar-credito-na-account)

___

# Objetivo
Nessa sessão estarão contida todas as keywords relacionadas a execução das requisições e os asserts implementados para a aplicação Banking Accounts.

___

# Keyword APIs
 Abaixo, estarão descritas todas as keywords referentes as requisições da aplicação Banking Accounts, assim como todos as variáveis de entrada (Arguments) e todas as variáveis de saídas (Global Variables).

As keywords estarão separadas por verbos http, para facilitar a busca de cada uma delas.

___

* ## GET
- ### buscar account balance

Keyword responsável buscar o saldo (balance) de uma conta, através da **account_external_key**. 

Esse request pode ser utilizado cono pré-requisito para validações de débito e crédito.


* **Resource**: 
  - account_get_balance.robot

* **Arguments**:
  - account_external_key

* **Global Variables**:
  - account_balance

___

- ### buscar account por holder

Keyword responsável por buscar os dados da conta de um holder, informando o **holder_external_key**. 


* **Resource**: 
  - accounts_get_accounts_by_holder.robot

* **Arguments**:
  - holder_external_key

* **Global Variables**
  - account_external_key
  - account_number
  - account_rounting_number


___

* ## POST
   - ### gerar saldo para account

Keyword responsável pela geração de saldo nas contas dos holders de Banking. Deverá receber a **account_external_key** (obrigatório) para que o saldo seja gerado.


* **Resource**: 
  - account_generate_balance.robot

* **Arguments**:
  - marketplace_external_key
  - account_external_key

* **Global Variables**
  - account_balance


___

# Keywords Asserts

Abaixo, estarão descritas todas as keywords referentes aos asserts realizados na aplicação Banking Accounts, assim como todos as variáveis de entrada (Arguments).

   - ### validar debito na account

Keyword responsável por validar se após uma operação de debito (PIX, TED, P2P, etc), se a conta do holder utilizado no teste foi sensibilizada.


* **Resource**: 
  - accounts/asserts.robot

* **Arguments**:
  - account_balance_initial
  - account_balance_final
  - amount

* **Observação**:

Para que os Arguments account_balance_initial e account_balance_final sejam informados, se faz necessário a execução da Keyword [buscar account balance](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#buscar-account-balance) antes e depois da execução de um débito, conforme exemplo abaixo. 

   - Antes do Débito
```Robot
  criar chave pix ativa    holder_type=individual
  ...                      pix_type=email

  buscar account balance     marketplace_external_key=${marketplace_external_key}
  ...                        account_external_key=${account_external_key}

  ${account_balance_initial}  Set Variable    ${account_balance}
```

   - Depois do Débito
```Robot
  buscar account balance     marketplace_external_key=${marketplace_external_key}
  ...                        account_external_key=${account_external_key}

  ${account_balance_final}  Set Variable    ${account_balance}

  validar debito na account    account_balance_initial=${account_balance_initial}
  ...                          account_balance_final=${account_balance_final}
  ...                          amount=${amount}
```
___

   - ### validar credito na account

Keyword responsável por validar se após uma operação de crédito (PIX, TED, P2P, etc), se a conta do holder utilizado no teste foi sensibilizada.


* **Resource**: 
  - accounts/asserts.robot

* **Arguments**:
  - account_balance_initial
  - account_balance_final
  - amount

* **Observação**:

Para que os Arguments account_balance_initial e account_balance_final sejam informados, se faz necessário a execução da Keyword [buscar account balance](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#buscar-account-balance) antes e depois da execução de um débito, conforme exemplo abaixo. 

   - Antes do Crédito
```Robot
  criar chave pix ativa    holder_type=individual
  ...                      pix_type=email

  buscar account balance     marketplace_external_key=${marketplace_external_key}
  ...                        account_external_key=${account_external_key}

  ${account_balance_initial}  Set Variable    ${account_balance}
```

   - Depois do Crédito
```Robot
  buscar account balance     marketplace_external_key=${marketplace_external_key}
  ...                        account_external_key=${account_external_key}

  ${account_balance_final}  Set Variable    ${account_balance}

  validar credito na account    account_balance_initial=${account_balance_initial}
  ...                          account_balance_final=${account_balance_final}
  ...                          amount=${amount}
```