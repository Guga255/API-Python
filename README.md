# 📚 Livros API

REST API para gerenciamento de uma base de livros, com CRUD completo.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-2.x-000000?style=flat&logo=flask)
![REST API](https://img.shields.io/badge/REST-API-brightgreen)

---

## Sumário

- [Sobre](#sobre)
- [Stack](#stack)
- [Instalação](#instalação-e-execução)
- [Endpoints](#endpoints)
- [Exemplos de uso](#exemplos-de-uso)
- [Estrutura do recurso](#estrutura-do-recurso)

---

## Sobre

API RESTful construída com Flask para gerenciar uma coleção de livros. Suporta listagem, busca por ID, criação, edição e remoção de registros. Os dados são mantidos em memória durante a execução — sem banco de dados externo necessário.

---

## Stack

| Camada     | Tecnologia |
|------------|------------|
| Linguagem  | Python 3.x |
| Framework  | Flask      |
| Formato    | JSON       |
| Porta      | 5000       |

---

## Instalação e execução

**Pré-requisitos:** Python 3.8+ e pip.

```bash
# 1. Clone o repositório
git clone https://github.com/seu-usuario/api-python.git
cd livros-api

# 2. Instale as dependências
pip install flask

# 3. Execute
python app.py
```

A API ficará disponível em `http://localhost:5000`

---

## Endpoints

URL base: `http://localhost:5000`

| Método   | Rota           | Descrição                    |
|----------|----------------|------------------------------|
| `GET`    | `/livros`      | Lista todos os livros        |
| `GET`    | `/livros/:id`  | Retorna um livro pelo ID     |
| `POST`   | `/livros`      | Cria um novo livro           |
| `PUT`    | `/livros/:id`  | Atualiza um livro existente  |
| `DELETE` | `/livros/:id`  | Remove um livro              |

---

## Exemplos de uso

### GET `/livros` — listar todos

```bash
curl http://localhost:5000/livros
```

**Resposta `200 OK`**
```json
[
  { "id": 1, "título": "O Senhor dos Anéis - A Sociedade do Anel", "autor": "J.R.R Tolkien" },
  { "id": 2, "título": "Harry Potter e a Pedra Filosofal", "autor": "J.K. Rowling" },
  { "id": 3, "título": "Hábitos Atômicos", "autor": "James Clear" }
]
```

---

### GET `/livros/:id` — buscar por ID

```bash
curl http://localhost:5000/livros/1
```

**Resposta `200 OK`**
```json
{ "id": 1, "título": "O Senhor dos Anéis - A Sociedade do Anel", "autor": "J.R.R Tolkien" }
```

---

### POST `/livros` — criar livro

```bash
curl -X POST http://localhost:5000/livros \
  -H "Content-Type: application/json" \
  -d '{"id": 4, "título": "Clean Code", "autor": "Robert C. Martin"}'
```

**Resposta `200 OK`** — retorna a lista completa atualizada.

---

### PUT `/livros/:id` — atualizar livro

```bash
curl -X PUT http://localhost:5000/livros/2 \
  -H "Content-Type: application/json" \
  -d '{"autor": "J.K. Rowling"}'
```

**Resposta `200 OK`**
```json
{ "id": 2, "título": "Harry Potter e a Pedra Filosofal", "autor": "J.K. Rowling" }
```

---

### DELETE `/livros/:id` — remover livro

```bash
curl -X DELETE http://localhost:5000/livros/3
```

**Resposta `200 OK`** — retorna a lista sem o item removido.

---

## Estrutura do recurso

Modelo de dados de um livro:

| Campo   | Tipo    | Descrição                    |
|---------|---------|------------------------------|
| id      | integer | Identificador único do livro |
| título  | string  | Título completo da obra      |
| autor   | string  | Nome do autor                |

---

Feito com Flask · Gustavo Costa
