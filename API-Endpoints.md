# 🔌 API Endpoints
**(English)**

The **Gupyfy** back-end's REST API is the communication channel with the front-end.

**Base URL:** `http://localhost:8080`

### Jobs

* **`GET /api/jobs`**
    * **Description:** Returns a list of all processed jobs stored in the database.
    * **Response (🟢 Success - 200 OK):**
        ```json
        [
          {
            "id": "12345",
            "title": "Senior Java Developer",
            "url": "[https://company.gupy.io/jobs/12345](https://company.gupy.io/jobs/12345)",
            "compatibility": 92,
            "aiSummary": "This is a position for an experienced Java developer..."
          }
        ]
        ```

***

# 🔌 Endpoints da API
**(Português)**

A API REST do back-end do **Gupyfy** é o canal de comunicação com o front-end.

**URL Base:** `http://localhost:8080`

### Vagas

* **`GET /api/vagas`**
    * **Descrição:** Retorna uma lista de todas as vagas processadas e armazenadas no banco de dados.
    * **Resposta (🟢 Sucesso - 200 OK):**
        ```json
        [
          {
            "id": "12345",
            "titulo": "Desenvolvedor Java Sênior",
            "url": "[https://empresa.gupy.io/jobs/12345](https://empresa.gupy.io/jobs/12345)",
            "compatibilidade": 92,
            "resumoIa": "Esta é uma vaga para desenvolvedor Java experiente..."
          }
        ]
        ```