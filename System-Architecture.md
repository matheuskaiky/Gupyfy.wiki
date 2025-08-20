graph TD
    subgraph "🖥️ User's Browser"
        A[Front-end - React]
    end

    subgraph "⚙️ Back-end - Gupyfy (Java/Spring Boot)"
        B(API REST Controller)
        C{JobProcessorService}
        D[Job Repository]
        E[Gupy Client]
        F[AI Client]
    end

    subgraph "☁️ External Services"
        G[Gupy External API]
        H[AI API - Gemini/OpenAI]
        I[n8n - Notifications]
    end

    subgraph "☁️ Persistence (Cloud)"
        J[(Database - PostgreSQL on Supabase)]
    end

    A -- HTTP Request --> B
    B -- Queries jobs --> D
    D -- Accesses --> J
    C -- Fetches jobs --> E
    E -- Requests --> G
    C -- Enriches data --> F
    F -- Requests --> H
    C -- Saves enriched jobs --> D
    C -- Triggers webhook --> I