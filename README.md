# Sistema Bancário Orientado a Objetos em Python

Este repositório contém uma implementação robusta de um **Sistema Bancário** desenvolvido em Python, utilizando os pilares da **Programação Orientada a Objetos (POO)**: Herança, Polimorfismo, Encapsulamento e Abstração.

O projeto simula as operações fundamentais de uma instituição financeira de forma modular, limpa e estruturada, servindo como base para estudos de arquitetura de software e design de código limpo.

---

## 🛠️ Tecnologias e Conceitos Utilizados

* **Linguagem:** Python 3.x
* **Paradigmas:** Orientação a Objetos (POO)
* **Módulos Nativos:**
* `abc` (Abstract Base Classes) para criação de classes e métodos abstratos.
* `datetime` para controle de carimbo de data e hora nas transações.



---

## 🏗️ Arquitetura e Modelagem do Sistema

O sistema foi estruturado separando responsabilidades entre clientes, contas, históricos e transações:

1. **`Cliente` e `PessoaFisica`:**
* Gerenciam os dados cadastrais do cliente e mantêm o relacionamento com suas respectivas contas bancárias. Utiliza herança para especializar a pessoa física.


2. **`Conta` e `ContaCorrente`:**
* Controlam o saldo, número da agência, número da conta e o vínculo com o titular.
* A `ContaCorrente` herda de `Conta` aplicando regras de negócio específicas, como limite máximo por saque e controle de quantidade diária de operações.


3. **`Historico`:**
* Mantém um registro detalhado (extrato) de todas as transações realizadas na conta, armazenando o tipo de operação, o valor e a data/hora exata.


4. **`Transacao`, `Saque` e `Deposito`:**
* Utilizam classes abstratas (`ABC`) para implementar o polimorfismo. Toda transação (seja saque ou depósito) obrigatoriamente implementa a interface de registro, atualizando o saldo e alimentando o histórico da conta de forma isolada e segura.



---

## 🚀 Como Executar o Projeto

1. Certifique-se de ter o **Python 3.x** instalado em sua máquina.
2. Copie o código principal para um arquivo em seu ambiente, por exemplo: `sistema_bancario.py`.
3. Execute o script através do terminal:
```bash
python sistema_bancario.py

```
