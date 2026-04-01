# 🧪 API Test - ServeRest

Projeto em andanmento de automação de testes de API utilizando **Postman** e **Newman**, com foco em validação de endpoints REST, fluxo completo de usuário e boas práticas de QA.

---

## 🚀 Tecnologias utilizadas

* 📮 Postman
* ⚡ Newman (CLI)
* 🟢 Node.js
* 🔗 ServeRest API (https://serverest.dev)

---

## 📂 Estrutura do projeto

```
postman-tests/
│
├── collections/
│   └── ServeRest_collection.postman_collection.json
│
├── environments/
│   └── Env_ServeRest.postman_environment.json
│
└── README.md
```

---

## Cenários testados

### Usuários (CRUD)

* ✅ Criar usuário
* ✅ Buscar usuário por ID
* ✅ Atualizar usuário
* ✅ Validar alteração
* ✅ Deletar usuário

### Autenticação

* ✅ Criação de usuário para login
* ✅ Login com credenciais válidas
* ✅ Captura de token (`auth_token`)

### Produtos

* ✅ Criação de produtos autenticados
* ✅ Busca por produto
* ✅ Atualização
* ✅ Exclusão

### Carrinho

* ✅ Adicionar produtos ao carrinho
* ✅ Consultar carrinho
* ✅ Finalizar compra
* ✅ Cancelar compra

---

## Uso de variáveis

O projeto utiliza variáveis de ambiente para tornar os testes dinâmicos:

| Variável      | Descrição                |
| ------------- | ------------------------ |
| `BaseUrl`     | URL base da API          |
| `user_id`     | ID do usuário criado     |
| `login_teste` | Email utilizado no login |
| `senha_teste` | Senha do usuário         |
| `auth_token`  | Token de autenticação    |

---

## Como executar os testes

### 1. Instalar o Newman

```bash
npm install -g newman
```

### 2. Executar os testes

```bash
newman run collections/New_Collection.postman_collection.json \
-e environments/environment.json
```

## Boas práticas aplicadas

* ✔️ Uso de variáveis de ambiente
* ✔️ Validação de status code
* ✔️ Validação de payload (response body)
* ✔️ Testes independentes e reutilizáveis
* ✔️ Separação de collection e environment

---

## 📈 Próximos passos

* [ ] Melhoria de endpoints
* [ ] Integração com CI/CD (GitHub Actions)
* [ ] Geração de relatórios HTML com Newman
* [ ] Melhorias na geração de dados dinâmicos
* [ ] Testes negativos e de segurança
