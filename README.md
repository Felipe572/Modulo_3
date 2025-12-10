# 📝 API de Tarefas – Flask + Pytest

Uma API simples de gerenciamento de tarefas (**CRUD**) desenvolvida em **Flask**, com testes automatizados usando **Pytest**.  
O projeto permite criar, listar, atualizar e excluir tarefas, mantendo os dados em memória.

---

## 🚀 Tecnologias Utilizadas
- Python 3
- Flask
- Pytest
- Requests (para testes da API)

---

## 📂 Estrutura do Projeto
```
/project
│── app.py            # API principal (Flask)
│── models/
│     └── task.py     # Modelo da entidade Tarefa
│── tests.py          # Testes automatizados (Pytest)
│── README.md
```

---

## ⚙️ Funcionalidades (CRUD)

### ✔️ Criar Tarefa
`POST /tasks`  
Cria uma nova tarefa.

**Body:**
```json
{
  "title": "Minha tarefa",
  "description": "Descrição opcional"
}
```

---

### 📄 Listar Todas as Tarefas
`GET /tasks`

---

### 🔍 Obter Tarefa pelo ID
`GET /tasks/<id>`

---

### ✏️ Atualizar Tarefa
`PUT /tasks/<id>`

**Body:**
```json
{
  "title": "Título atualizado",
  "description": "Descrição atualizada",
  "completed": true
}
```

---

### 🗑️ Deletar Tarefa
`DELETE /tasks/<id>`

---

## ▶️ Como Executar o Projeto

### 1️⃣ Criar e ativar o ambiente virtual
```bash
python -m venv venv
venv\Scripts\activate   # Windows
```

### 2️⃣ Instalar dependências
```bash
pip install flask pytest requests
```

### 3️⃣ Iniciar o servidor Flask
```bash
python app.py
```

Servidor rodando em:  
➡️ http://127.0.0.1:5000

---

## 🧪 Executando os Testes (Pytest)

Rodar os testes:
```bash
pytest -v
```

---

## 📜 Exemplo de Resposta (GET /tasks)

```json
{
  "tasks": [
    {
      "id": 1,
      "title": "Nova tarefa",
      "description": "Exemplo",
      "completed": false
    }
  ],
  "total_tasks": 1
}
```

---

## 🤝 Contribuição
Sinta-se à vontade para abrir PRs, issues ou sugerir melhorias.

---

## 📄 Licença
Este projeto está sob a licença MIT.
