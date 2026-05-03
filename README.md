# 📚 Sistema de Biblioteca — Java OOP

> Projeto acadêmico em Java que simula um sistema de gerenciamento de biblioteca, aplicando os principais pilares da Programação Orientada a Objetos.

---

## 🗂️ Estrutura do Projeto

```
biblioteca/
├── app/
│   └── Main.java               # Ponto de entrada da aplicação
├── model/
│   ├── IEmprestavel.java       # Interface de contrato para empréstimo
│   ├── Livro.java              # Classe base abstrata para livros
│   ├── LivroFisico.java        # Livro físico com número de páginas
│   ├── LivroDigital.java       # Livro digital com tamanho em MB
│   ├── Pessoa.java             # Classe abstrata base para pessoas
│   └── Usuario.java            # Usuário que pode pegar livros emprestados
└── service/
    └── Biblioteca.java         # Serviço central de gerenciamento
```

---

## 🧠 Conceitos de OOP Aplicados

| Conceito | Onde é aplicado |
|---|---|
| **Abstração** | `Pessoa` (classe abstrata) e `IEmprestavel` (interface) |
| **Herança** | `LivroFisico` e `LivroDigital` herdam de `Livro` |
| **Polimorfismo** | `exibirDetalhes()` com comportamento diferente por tipo |
| **Encapsulamento** | Atributos `private` com acesso via getters/setters |

---

## ⚙️ Funcionalidades

- ✅ Cadastro de livros físicos e digitais
- ✅ Cadastro de usuários
- ✅ Empréstimo e devolução de livros com controle de disponibilidade
- ✅ Listagem de livros e usuários
- ✅ Busca de livro por título (sem distinção de maiúsculas/minúsculas)

---

## 🚀 Como Executar

### Pré-requisitos
- Java 11 ou superior
- JDK instalado e configurado no PATH

### Compilar

```bash
javac -d out app/*.java model/*.java service/*.java
```

### Executar

```bash
java -cp out app.Main
```

---

## 🖥️ Exemplo de Saída

```
=== LIVROS DISPONÍVEIS ===
Livro Físico
Título: Dom Casmurro
Autor: Machado de Assis
Disponível: true
Páginas: 300
------------------
Livro Digital
Título: Clean Code
Autor: Robert Martin
Disponível: true
Tamanho: 5.5 MB
------------------

=== USUÁRIOS ===
João
Maria

João está com o livro:
Livro Físico
Título: Dom Casmurro
Autor: Machado de Assis
Disponível: true
Páginas: 300
```

---

## 🏗️ Diagrama de Classes (simplificado)

```
         «interface»
        IEmprestavel
      ┌──────────────┐
      │ emprestar()  │
      │ devolver()   │
      │ estaDisp...()│
      └──────┬───────┘
             │ implements
        ┌────┴────┐
        │  Livro  │
        └────┬────┘
       ┌─────┴──────┐
       │            │
  LivroFisico  LivroDigital
  (paginas)    (tamanhoMB)


  «abstract»
    Pessoa
      │ extends
   Usuario


  Biblioteca ──── gerencia ──▶ Livro, Usuario
```

---

## 👨‍💻 Tecnologias

- **Linguagem:** Java
- **Paradigma:** Orientação a Objetos (OOP)
- **Versão:** Java 11+

---

## 📝 Licença

Projeto acadêmico — uso livre para fins educacionais.
