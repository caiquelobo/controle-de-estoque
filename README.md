# 📦 Controle de Estoque (POO em Java)

Sistema simples de linha de comando desenvolvido em **Java** para praticar os fundamentos de **Programação Orientada a Objetos (POO)** através do gerenciamento básico de estoque de produtos.

## 🚀 Funcionalidades

* **Cadastro de produto:** Registro de nome, preço unitário e quantidade inicial em estoque.
* **Cálculo automático:** Atualização dinâmica do valor total em estoque (`preço × quantidade`).
* **Movimentação de entrada:** Adição de novas unidades ao saldo atual do produto.
* **Movimentação de saída:** Baixa de unidades retiradas do estoque.
* **Formatação de saída:** Exibição organizada dos dados atualizados do produto no console utilizando `toString()`.

## 🧠 Conceitos de POO Aplicados

* **Classes e Objetos:** Separação de responsabilidades entre a entidade de negócio (`Product`) e a classe principal de execução (`Program`).
* **Atributos e Métodos:** Modelagem de estado (`name`, `price`, `quantity`) e comportamentos (`totalValueInStock()`, `addProducts()`, `removeProducts()`).
* **Sobrescrita (`@Override`):** Personalização do método `toString()` da classe `Object` para facilitar a impressão dos dados no terminal.
* **Organização em Pacotes:** Estruturação do código em `application` e `entities`.

## 📂 Estrutura do Projeto

```text
src/
├── application/
│   └── Program.java    # Classe principal responsável pela entrada de dados e interação com o usuário
└── entities/
    └── Product.java    # Entidade que representa o produto e suas regras de movimentação
