# Portal de Gestão de Eventos Esportivos

> Trabalho Final da disciplina de Processo de Desenvolvimento de Software (PDS) - Sistemas de Informação (UFU).

---

## Visão Geral
A motivação principal deste sistema é juntar as informações em competições de rua, tanto para corridas quanto para eventos de ciclismoo, mas não se limitando apenas a essas categorias. O Portal atua como uma ponte otimizada, conectando **Organizadores** (que publicam provas) a **Atletas** (que buscam o calendário e gerenciam inscrições).

---

## Arquitetura e Tecnologias
O projeto adota uma arquitetura limpa em 3 camadas, isolando a interface do usuário das regras de negócio.

* **Front-end:** Desenvolvido em **React.js**. Utiliza `Axios` para consumo da API e `React Router DOM` para navegação fluida (SPA). O design é 100% responsivo, construído com CSS puro (Flexbox).
* **Back-end:** API RESTful desenvolvida em **Java 17+** com **Spring Boot**. O gerenciamento de entidades e rotas é feito via `Spring Web` e `Spring Data JPA`.
* **Banco de Dados:** **PostgreSQL** relacional.

---

## Funcionalidades Principais

### Visão do Atleta (Participante)
* **Agenda Interativa:** Filtros em tempo real no Front-end para buscar provas por modalidade ou título.
* **Inscrição Simples:** Sistema de validação de sessão que garante a reserva da vaga apenas para usuários logados.
* **Minhas Provas:** Dashboard de histórico. O cancelamento de inscrição inclui alertas de segurança para evitar exclusões acidentais e libera a vaga no banco instantaneamente.

### Visão do Organizador
* **Criação de Eventos:** Formulário que vincula automaticamente a nova prova ao e-mail do organizador autenticado.
* **Gestão Restrita:** Através da filtragem de dados, o organizador visualiza e gerencia apenas as provas que ele mesmo criou.
* **Lista de Inscritos:** Acompanhamento dinâmico da quantidade e dos contatos dos atletas confirmados.

### Suporte e Integração
* **Feedback Inteligente:** Formulário de contato com preenchimento automático do e-mail logado, persistindo todas as mensagens em banco de dados (`tb_suporte`).

---

## Como Executar o Projeto

1. **Banco de Dados:** Inicie o PostgreSQL localmente (porta padrão `5432`) e crie um banco de dados vazio chamado `eventodb`.
2. **Back-end (Java):** Abra o projeto em sua IDE (IntelliJ), verifique as credenciais no `application.properties` e rode a classe `EventosApplication`. O servidor iniciará na porta `8080`.
3. **Front-end (React):** Pelo terminal, acesse a pasta do Front-end e execute `npm install` para baixar as dependências. Em seguida, rode `npm run dev` (ou `npm start`) para iniciar a interface no navegador.


## Equipe
* **Desenvolvedor:** Bruno Giamatei Bertoco (Matrícula: 11911BSI236)
* **Status:** Concluído (Sprints 1 a 4 finalizadas).