# Controle de Estoque (POO em Java)

Sistema de console desenvolvido em **Java** para praticar os fundamentos de **Programação Orientada a Objetos (POO)**, permitindo o cadastro de um produto e o controle de movimentações de entrada e saída em estoque.

# Funcionalidades

* **Cadastro inicial:** Leitura do nome, preço unitário e quantidade inicial em estoque via terminal (`Scanner`).
* **Cálculo de valor total:** Cálculo automático do valor total armazenado (`price * quantity`) através do método `totalValueInStock()`.
* **Entrada de estoque:** Adição de unidades ao saldo atual com o método `addProduct(int quantity)`.
* **Saída de estoque:** Baixa de unidades retiradas do estoque com o método `removeProduct(int quantity)`.
* **Exibição formatada:** Apresentação dos dados atualizados do produto no console com formatação monetária via `toString()`.

# Conceitos de POO e Java Aplicados

* **Classes e Objetos:** Separação entre a entidade de domínio (`Product`) e a classe de execução (`Program`).
* **Atributos e Métodos:** Modelagem de dados (`name`, `price`, `quantity`) e regras de atualização de estado da instância utilizando a palavra-chave `this`.
* **Sobrescrita de `toString()`:** Personalização da saída textual do objeto `Product` com `String.format("%.2f", ...)` para exibição limpa no console.
* **Organização em Pacotes:** Estrutura modular dividida em `application` e `entities`.
