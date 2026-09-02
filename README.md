
# 🥇 Pistão de Ouro

Sistema de **controle de estoque desenvolvido em Java**, utilizando `Map<String, Integer>` para armazenar e gerenciar a quantidade de produtos.

O projeto foi desenvolvido com o objetivo de praticar conceitos de **Programação Orientada a Objetos, estruturas de dados, manipulação de coleções e regras de negócio**.

## 📌 Sobre o Projeto

O **Pistão de Ouro** simula um sistema simples de gerenciamento de estoque.

A aplicação permite cadastrar produtos por meio de um **SKU (Stock Keeping Unit)** e controlar suas respectivas quantidades.

Entre as principais operações disponíveis estão:

* ➕ Adicionar produtos ao estoque;
* 🔄 Atualizar a quantidade de produtos;
* 📤 Realizar baixas no estoque;
* 🔒 Impedir baixas quando não houver quantidade suficiente;
* 🔎 Consultar produtos utilizando seu SKU;
* 📊 Retornar `0` quando um produto consultado não existir.

## 🎯 Objetivos

O projeto tem como principais objetivos:

* Praticar programação em **Java**;
* Trabalhar com a estrutura `Map`;
* Utilizar pares **chave-valor** para organização dos dados;
* Implementar regras de negócio para controle de estoque;
* Trabalhar com métodos e estruturas de controle;
* Desenvolver código organizado e de fácil manutenção.

## 🛠️ Tecnologias Utilizadas

* ☕ **Java**
* 🗺️ **Map**
* 🔑 `String` como chave (SKU)
* 🔢 `Integer` como valor (quantidade)
* 🐙 **Git e GitHub**

## 📦 Estrutura de Dados

O estoque utiliza a seguinte estrutura:

```java
Map<String, Integer>
```

Onde:

| Elemento  | Função                             |
| --------- | ---------------------------------- |
| `String`  | Representa o SKU do produto        |
| `Integer` | Representa a quantidade disponível |

Exemplo:

```text
SKU001 → 50
SKU002 → 25
SKU003 → 10
```

Dessa forma, cada produto pode ser localizado rapidamente através de seu SKU.

## ⚙️ Funcionalidades

### ➕ Adicionar Produto

Permite adicionar um produto ao estoque ou aumentar a quantidade de um produto já existente.

### 🔄 Atualizar Estoque

Possibilita modificar a quantidade associada a determinado SKU.

### 📤 Dar Baixa

A operação de baixa reduz a quantidade disponível de um produto.

A baixa somente pode ser realizada quando o estoque possui **saldo suficiente**, evitando que a quantidade fique negativa.

### 🔎 Consultar Produto

Permite consultar a quantidade disponível de determinado SKU.

Caso o SKU não exista no estoque, o sistema retorna:

```text
0
```

## 🚀 Como Executar

### 1. Clone o repositório

```bash
git clone https://github.com/gihmartinsdev/Pistao-de-Ouro.git
```

### 2. Acesse a pasta

```bash
cd Pistao-de-Ouro
```

### 3. Abra o projeto

Abra o projeto em uma IDE compatível com Java, como:

* IntelliJ IDEA
* Eclipse
* Visual Studio Code

### 4. Execute o programa

Localize a classe principal (`main`) do projeto e execute a aplicação.

## 🧠 Conceitos Praticados

Este projeto permite praticar conceitos importantes da programação:

* **Collections**
* **Map**
* **Chave e valor**
* **Métodos**
* **Estruturas condicionais**
* **Encapsulamento**
* **Regras de negócio**
* **Manipulação de dados**
* **Programação Orientada a Objetos**

## 📚 Contexto Acadêmico

O projeto foi desenvolvido como uma atividade prática para aplicação dos conhecimentos adquiridos em programação e desenvolvimento de sistemas.

A proposta do **Pistão de Ouro** é transformar conceitos teóricos em uma aplicação funcional, simulando uma situação comum no desenvolvimento de sistemas: o gerenciamento de produtos e seus respectivos estoques.


## 🔗 Repositório

[Pistão de Ouro — GitHub](https://github.com/gihmartinsdev/Pistao-de-Ouro?utm_source=chatgpt.com)

---

⭐ Projeto desenvolvido para fins acadêmicos e de aprendizado em Java.
