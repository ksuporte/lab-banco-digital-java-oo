# 🏦 Criando um Banco Digital com Java e Orientação a Objetos

Este projeto é uma implementação prática dos conceitos de **Programação Orientada a Objetos (POO)** em Java, desenvolvido como parte da **Mentoria #1 da Digital Innovation One (DIO)**.

---

## 📎 Sumário

- [🎯 Objetivo](#-objetivo)
- [📋 Descrição do Desafio](#-descrição-do-desafio)
- [🧱 Pilares da POO aplicados](#-pilares-da-poo-aplicados)
- [📁 Estrutura do Projeto](#-estrutura-do-projeto)
- [⚙️ Como executar](#️-como-executar)
- [🔍 Saída esperada](#-saída-esperada)
- [💻 Autor](#-autor)

---

## 🎯 Objetivo

Reforçar o conhecimento em POO com Java através da implementação de um banco digital simples, explorando os quatro pilares da orientação a objetos no contexto bancário.

---

## 📋 Descrição do Desafio

> *"Um banco oferece aos seus clientes dois tipos de contas (corrente e poupança), as quais possuem as funcionalidades de depósito, saque e transferência (entre contas da própria instituição)."*

---

## 🧱 Pilares da POO aplicados

### 🔹 Abstração
Concentrar-se nos aspectos essenciais do domínio bancário, ignorando detalhes desnecessários. As classes `Conta`, `ContaCorrente` e `ContaPoupanca` representam abstrações de entidades reais.

### 🔹 Encapsulamento
Os atributos das classes são `private` ou `protected`, expostos apenas por meio de métodos públicos (`getters` e `setters`), protegendo o estado interno dos objetos.

### 🔹 Herança
`ContaCorrente` e `ContaPoupanca` herdam da classe abstrata `Conta`, reutilizando as implementações de `sacar`, `depositar` e `transferir`, e sobrescrevendo apenas `imprimirExtrato`.

### 🔹 Polimorfismo
A interface `IConta` permite tratar `ContaCorrente` e `ContaPoupanca` de forma genérica. O método `transferir` recebe um `IConta` como destino, sem precisar saber o tipo concreto da conta.

---

## 📁 Estrutura do Projeto

```
banco-digital/
├── src/
│   ├── IConta.java          # Interface com contrato das operações
│   ├── Cliente.java         # Entidade cliente
│   ├── Conta.java           # Classe abstrata base das contas
│   ├── ContaCorrente.java   # Conta corrente (herda de Conta)
│   ├── ContaPoupanca.java   # Conta poupança (herda de Conta)
│   ├── Banco.java           # Entidade banco (agrega contas)
│   └── Main.java            # Classe principal com exemplos de uso
├── .gitignore
└── README.md
```

---

## ⚙️ Como executar

### Pré-requisitos
- Java JDK 8 ou superior instalado
- Terminal / linha de comando

### Passos

```bash
# 1. Clone o repositório
git clone https://github.com/seu-usuario/banco-digital.git

# 2. Acesse a pasta do projeto
cd banco-digital

# 3. Compile os arquivos Java
javac src/*.java -d bin/

# 4. Execute o programa
java -cp bin Main
```

---

## 🔍 Saída esperada

```
=== Extrato Conta Corrente ===
Titular: Venilton
Agencia: 1
Numero: 1
Saldo: 0,00

=== Extrato Conta Poupança ===
Titular: Venilton
Agencia: 1
Numero: 2
Saldo: 100,00
```

---

## 💻 Autor

Desenvolvido por **Rogério**

- GitHub: [https://github.com/ksuporte](https://github.com/ksuporte)

---

> Projeto desenvolvido com fins **educacionais** como parte da Trilha de Java da [Digital Innovation One](https://dio.me).
