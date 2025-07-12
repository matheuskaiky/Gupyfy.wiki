# 🇬🇧 📂 Directory Structure

The **Gupyfy** project is organized as a **monorepo**, containing both the back-end and front-end applications within a single Git repository. This approach simplifies dependency management and streamlines the development process.

The main directory is structured as follows:

```

gupyfy/
├── 📁 backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── br/com/matheuskaiky/gupyfy/  \# Main Java packages
│   │   │   └── resources/                     \# config.properties, etc.
│   │   └── test/
│   └── pom.xml                                \# Maven project configuration
│
├── 📁 frontend/
│   ├── public/                                \# Static assets
│   ├── src/
│   │   ├── components/                        \# React components
│   │   ├── pages/                             \# Page components
│   │   └── App.jsx                            \# Main React component
│   └── package.json                           \# NPM project configuration
│
├── .gitignore                                 \# Files and folders to be ignored by Git
└── README.md                                  \# The project's main presentation file

```

### Component Breakdown

* **`/backend`**: Contains the entire Java/Spring Boot application. All back-end logic, API controllers, services, and database configurations reside here.
* **`/frontend`**: Contains the entire React application. All UI components, pages, and front-end related logic reside here.
* **`README.md`**: The initial file that provides a general overview of the project. It's the first thing a visitor sees.

***

# 🇧🇷 📂 Estrutura de Diretórios

O projeto **Gupyfy** é organizado como um **monorepo**, contendo tanto a aplicação back-end quanto a front-end dentro de um único repositório Git. Essa abordagem simplifica o gerenciamento e agiliza o processo de desenvolvimento.

A estrutura principal de diretórios é a seguinte:

```

gupyfy/
├── 📁 backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── br/com/matheuskaiky/gupyfy/  \# Pacotes principais do Java
│   │   │   └── resources/                     \# config.properties, etc.
│   │   └── test/
│   └── pom.xml                                \# Configuração do projeto Maven
│
├── 📁 frontend/
│   ├── public/                                \# Arquivos estáticos
│   ├── src/
│   │   ├── components/                        \# Componentes React
│   │   ├── pages/                             \# Componentes de página
│   │   └── App.jsx                            \# Componente principal do React
│   └── package.json                           \# Configuração do projeto NPM
│
├── .gitignore                                 \# Arquivos e pastas a serem ignorados pelo Git
└── README.md                                  \# O principal arquivo de apresentação do projeto

```

### Detalhamento dos Componentes

* **`/backend`**: Contém toda a aplicação Java/Spring Boot. Toda a lógica de back-end, controladores da API, serviços e configurações de banco de dados residem aqui.
* **`/frontend`**: Contém toda a aplicação React. Todos os componentes de UI, páginas e lógicas relacionadas ao front-end residem aqui.
* **`README.md`**: O arquivo inicial que fornece uma visão geral sobre o projeto. É a primeira coisa que um visitante vê.