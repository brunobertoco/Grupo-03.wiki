# ⚙️ Arquitetura e Tecnologias

O projeto adota uma arquitetura em 3 camadas, isolando completamente a interface do usuário das regras de negócio e do armazenamento de dados.

* **1. Camada de Apresentação (Front-end):** * Construída com **React.js**.
  * Utiliza `Axios` para consumo assíncrono e `React Router DOM` para navegação fluida sem recarregamento (SPA).
  * Design responsivo blindado com `Flexbox` puro (sem dependência de frameworks externos como Bootstrap).
* **2. Camada de Negócio (Back-end):** * API RESTful robusta desenvolvida em **Java 17+** com **Spring Boot**.
  * Gerenciamento de entidades e persistência com `Spring Data JPA`.
* **3. Camada de Dados:** * **PostgreSQL** relacional.