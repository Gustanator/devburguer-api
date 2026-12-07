# 🍔 DevBurguer API

API desenvolvida como parte do projeto de conclusão do curso **DevClub**, focada em simular o backend de um sistema de pedidos para uma hamburgueria.

**DISCLAIMER: Essa API foi escrita pelo [Luan Rebuli](https://github.com/LuanRebuli), eu apenas estou utilzando para fazer o meu front-end (quero ser dev front-end, não back-end)**
---

## 🧾 Descrição

Esta API RESTful foi criada utilizando **Node.js** com **Express**, seguindo boas práticas de estrutura, organização de rotas e validações. Permite o controle de pedidos em uma hamburgueria, desde a criação até a finalização.

---

## 🚀 Funcionalidades

- ✅ Criar novo pedido
- 🔍 Listar todos os pedidos
- 🔄 Atualizar status (em preparo, pronto)
- ❌ Deletar pedidos

---

## 🛠️ Tecnologias utilizadas

- **Node.js**
- **Express**
- **UUID**
- **Cors**
- **Nodemon** (para desenvolvimento)

---

## 📁 Estrutura de pastas

```bash
src/
  ├── middleware/     # Middlewares personalizados (ex: validação de ID)
  ├── routes/         # Rotas da API
  ├── data/           # Armazenamento em memória (mock)
  └── server.js       # Ponto de entrada da aplicação
```

---

## 📦 Como rodar o projeto localmente

1. Clone o repositório:

```bash
git clone https://github.com/LuanRebuli/devburguer-api.git
cd devburguer-api
```

2. Instale as dependências:

```bash
npm install
```

3. Inicie o servidor em modo dev:

```bash
npm run dev
```

A API estará disponível em: `http://localhost:3001`

---

## 🧪 Exemplos de requisições

### Criar pedido (POST `/order`)
```json
{
  "order": "X-Bacon",
  "clientName": "João"
}
```

### Atualizar status (PUT `/order/:id`)
Atualiza o status de "Em preparo" para "Pronto".

---

## 📚 Conclusão do Curso

Este projeto foi desenvolvido como parte prática da formação em backend do **DevClub**, com o objetivo de consolidar conhecimentos sobre:

- Estruturação de APIs REST
- Manipulação de dados em memória
- Organização de código com middlewares e rotas
- Métodos HTTP e boas práticas REST
