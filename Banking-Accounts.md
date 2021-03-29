# Sumário

* [Objetivo](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#objetivo)
* [Keyword APIs](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#keyword-apis)
  - [GET](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#get)
      - [buscar account balance](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#buscar-account-balance)
      - [buscar account por holder]()
  - [POST](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#post)
      - [gerar saldo para account](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#gerar-saldo-para-account)
* [Keywords Asserts](https://github.com/vvtrindade88/banking_continuous_testing/wiki/Banking-Accounts#keywords-asserts)


# Objetivo
Nessa sessão estarão contida todas as keywords relacionadas a execução das requisições e os asserts implementados para a aplicação Banking Accounts.


# Keyword APIs
 Abaixo, estarão descritas todas as keywords referentes as requisições da aplicação Banking Accounts, assim como todos as variáveis de entrada ([Arguments]) e todas as variáveis de saídas.

As keywords estarão separadas por verbos http, para facilitar a busca de cada uma delas.


* ## GET
- ### buscar account balance

Keyword responsável buscar o saldo (balance) de uma conta, através da **account_external_key**. 

Esse request pode ser utilizado cono pré-requisito para validações de débito e crédito.


* **Resource**: 
  - account_get_balance.robot

* **Arguments**:
  - account_external_key


- ### buscar account por holder

Keyword responsável por buscar os dados da conta de um holder, informando o **holder_external_key**. 


* **Resource**: 
  - accounts_get_accounts_by_holder.robot

* **Arguments**:
  - holder_external_key

* ***Global Variables***
  - account_external_key
  - account_number
  - account_rounting_number

---

* ## POST
   - ### gerar saldo para account

Keyword responsável pela geração de saldo nas contas dos holders de Banking. Deverá receber a **account_external_key** (obrigatório) para que o saldo seja gerado.


* **Resource**: 
  - account_generate_balance.robot

* **Arguments**:
  - marketplace_external_key
  - account_external_key


   - ### buscar account por holder

Keyword responsável buscar os dados de uma account de um holder. Passando somente o **holder_external_key**. 

* **Resource**: 
  - accounts_get_accounts_by_holder.robot

* **Arguments**:
  - marketplace_external_key
  - holder_external_key


___

# Keywords Asserts
