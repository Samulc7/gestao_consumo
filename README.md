# Registro de Consumo de Energia

## 📖 Descrição

Desenvolvido para atender a uma demanda institucional do SESI, este projeto consiste em uma API back-end em Node.js, integrada ao banco de dados relacional MariaDB/MySQL.

O sistema tem como objetivo registrar e acompanhar o consumo energético de diferentes equipamentos e locais, como salas de aula e laboratórios, permitindo identificar possíveis desperdícios por meio de métricas de consumo em kWh.

A aplicação também permite gerenciar usuários, realizar autenticação por login e consultar a média de consumo de energia.

O projeto foi desenvolvido em aula visando ao estudo e ao desenvolvimento de habilidades no curso de **Desenvolvimento de Sistemas SENAI**.

---

## 📊 Diagramas

### Diagrama de Classes

Representa as classes do sistema, seus atributos, operações e relacionamentos.

![Diagrama de Classes](mer_der_conceitual.png)

### Diagrama MER / DER

Representa as entidades `usuario` e `consumo`, seus atributos e o relacionamento entre elas no banco de dados.

![Diagrama MER DER](mer_der_logico.png)

---

## 🛠️ Tecnologias Utilizadas

- **Node.js** — Ambiente de execução JavaScript.
- **Express** — Framework web para Node.js.
- **MariaDB / MySQL** — Banco de dados relacional.
- **MySQL2** — Conexão entre Node.js e o banco de dados.
- **CORS** — Middleware para controle de acesso HTTP.
- **JavaScript** — Linguagem de programação.
- **Insomnia / Postman** — Ferramentas para testes da API.
- **Draw.io** — Criação dos diagramas.

---

## ⚙️ Funcionalidades

- **RF001:** CRUD de usuários.
- **RF002:** Login de usuários.
- **RF003:** CRUD de registros de consumo energético.
- **RF004:** Resumo contendo a média de consumo de energia em kWh.

---

## 🚀 Passo a Passo para Testar

1. **Pré-requisitos:**
   - Ter o Node.js instalado.
   - Ter o XAMPP instalado.
   - Iniciar o serviço MySQL pelo painel de controle do XAMPP.

2. **Configurar o Banco de Dados:**
   - Abrir o phpMyAdmin ou MySQL Workbench.
   - Executar o script localizado em `./db/script.sql`.

3. **Instalar as Dependências:**

   Abrir o terminal na pasta principal do projeto e executar:

   ```bash
   npm install
   ```

4. **Executar a Aplicação:**

   Iniciar o servidor em modo de desenvolvimento:

   ```bash
   npm run dev
   ```

5. **Acessar a API:**

   ```text
   http://localhost:3000
   ```

---

## 🧪 Prints dos Testes (Insomnia / Postman)

### 1. Teste da Rota Inicial

Verifica se o servidor está funcionando corretamente.

![Teste da Rota Inicial](rota_inicial.png)

### 2. Cadastrar Usuário

Verifica se é possível cadastrar um novo usuário no sistema.

![Cadastrar Usuário](cadastrar.png)

### 3. Listar Usuários

Verifica se os usuários cadastrados são retornados corretamente.

![Listar Usuários](listagem.png)

### 4. Consumo Médio

Verifica se a API retorna corretamente a média de consumo energético em kWh.

![Consumo Médio](consumomedio.png)

### 5. Testar Login

Verifica se o usuário consegue realizar login utilizando suas credenciais.

![Testar Login](testelogin.png)

---
