# 🇬🇧 🔧 Setup and Installation

# 🔧 Setup and Installation
**(English)**

Follow the steps below to set up and run the **Gupyfy** project in a local environment.

### ✅ Prerequisites
* **Java JDK 17** or higher.
* **Apache Maven 3.8** or higher.
* **Node.js 18** or higher (with npm).
* **Git**.
* A **Supabase Account** with a created PostgreSQL project.
* A running **n8n** instance.
* An API key for the **AI** service.

### 🚶 Steps

1️⃣ **Clone the Repository:**
    ```bash
    git clone [https://github.com/your-username/gupyfy.git](https://github.com/your-username/gupyfy.git)
    cd gupyfy
    ```

2️⃣ **Configure the Back-end:**
    * Navigate to the `/backend/src/main/resources/` folder.
    * Rename `config.properties.example` to `config.properties`.
    * Open `application.properties` and `config.properties` and fill in your Supabase connection details, AI API key, and n8n webhook URL.

3️⃣ **Configure the Front-end:**

  * Navigate to the front-end folder (e.g., `frontend/`).
  * Install dependencies:
    ```bash
    npm install
    ```

4️⃣ **Run the Application:**

  * **Start the Back-end:**
    ```bash
    java -jar target/gupyfy-0.0.1-SNAPSHOT.jar
    ```
    ▶️ Back-end will be running at `http://localhost:8080`.
  * **Start the Front-end:**
    ```bash
    npm run dev
    ```
    ▶️ Front-end will be accessible at `http://localhost:5173`.

-----

# 🇧🇷 🔧 Configuração e Instalação

Siga os passos abaixo para configurar e executar o projeto **Gupyfy** em um ambiente local.

### ✅ Pré-requisitos

  * **Java JDK 17** ou superior.
  * **Apache Maven 3.8** ou superior.
  * **Node.js 18** ou superior (com npm).
  * **Git**.
  * Uma conta no **Supabase** com um projeto PostgreSQL
  * Uma instância do **n8n** rodando.
  * Chave de API para o serviço de **IA**.

### 🚶 Passos

1️⃣ **Clonar o Repositório:**

```bash
git clone [https://github.com/matheuskaiky/gupyfy.git](https://github.com/matheuskaiky/gupyfy.git)
cd gupyfy
```

2️⃣ **Configurar o Back-end:**

  * Navegue até a pasta `src/main/resources/`.
  * Renomeie o arquivo `config.properties.example` para `config.properties`.
  * Abra o `config.properties` e preencha os detalhes da sua conexão Supabase, a chave da API da IA e o URL do webhook n8n.
  * Compile com o Maven:
    ```bash
    mvn clean install
    ```

3️⃣ **Configurar o Front-end:**

  * Navegue até a pasta do front-end (ex: `frontend/`).
  * Instale as dependências:
    ```bash
    npm install
    ```

4️⃣ **Executar a Aplicação:**

  * **Inicie o Back-end:**
    ```bash
    java -jar target/gupyfy-0.0.1-SNAPSHOT.jar
    ```
    ▶️ O back-end estará rodando em `http://localhost:8080`.
  * **Inicie o Front-end:**
    ```bash
    npm run dev
    ```
    ▶️ O front-end estará acessível em `http://localhost:5173`.

<!-- end list -->