#  Portal de Gestão de Eventos Esportivos

> Documentação do Trabalho Final da disciplina de Processo de Desenvolvimento de Software (PDS) - Sistemas de Informação (UFU).

---

## 1. Introdução (Home)
O Portal de Gestão de Eventos Esportivos é uma plataforma web desenvolvida para centralizar a divulgação e a gestão de passeios de ciclismo e corridas de rua, possuindo flexibilidade para diversos tipos de eventos. O sistema atua como uma ponte otimizada, conectando Organizadores (que publicam as provas) a Atletas (que buscam o calendário e gerenciam suas inscrições).

**Motivação:** A escolha deste tema surgiu da dificuldade encontrada por atletas em localizar informações centralizadas sobre competições locais, somada à carência de ferramentas acessíveis para que pequenos organizadores gerenciem seus inscritos. O objetivo é facilitar o acesso aos eventos e aumentar a adesão do público, não se limitando apenas a corridas, mas permitindo qualquer modalidade à escolha do organizador.


**Telas do Sistema:**
<img width="1913" height="931" alt="image" src="https://github.com/user-attachments/assets/9084588c-a4a8-4b15-bdbf-366b0b9f7863" />

<img width="1905" height="932" alt="image" src="https://github.com/user-attachments/assets/646da4ac-ba8b-4443-8e38-3c17d645450c" />

<img width="1906" height="926" alt="image" src="https://github.com/user-attachments/assets/595bc954-69e2-4e0c-b259-06236cb8848e" />

<img width="1896" height="908" alt="image" src="https://github.com/user-attachments/assets/cf3d792d-373d-42e7-9d6f-392a2eda882a" />


---

## 2. Requisitos

### Requisitos Não-Funcionais
* **Arquitetura:** O sistema deve possuir interface gráfica (frontend) e backend orientado a objetos.
* **Desempenho:** A busca de eventos na agenda deve ocorrer em tempo real no frontend.
* **Segurança:** O sistema deve garantir que apenas usuários logados possam realizar inscrições.

### Histórias de Usuário (User Stories) 
Abaixo, as histórias planejadas inicialmente e as entregues ao final do projeto:

<img width="332" height="324" alt="image" src="https://github.com/user-attachments/assets/62ca1881-403f-4834-aa79-a4e83089e60d" />

<img width="370" height="400" alt="image" src="https://github.com/user-attachments/assets/112e8960-5cec-41e2-85cc-34df7977c848" />

---

## 3. Gestão do Projeto

**Metodologia e Papéis:**
O projeto foi conduzido utilizando a metodologia ágil Scrum adaptada para o contexto da disciplina.
* **Product Owner (PO):** Bruno Giamatei Bertoco.
* **Scrum Master / Dev Team:** Bruno Giamatei Bertoco.

**Números do Projeto:** 
***Total de Sprints:** 4.
* **Kick-off:** 19/12/2025.
* **Histórias Cadastradas:** 10.

A seguir, apresento uma visão geral de cada sprint e os desafios enfrentados.

**Sprint 1**
<img width="1636" height="163" alt="image" src="https://github.com/user-attachments/assets/454e1e72-59c4-4f46-8644-062eff9d4c3c" />
<img width="1034" height="248" alt="image" src="https://github.com/user-attachments/assets/170cf0c0-608b-44a9-a880-0001f9c2ba7b" />

Fase inicial focada na definição da stack tecnológica e nos ajustes estruturais para o início do trabalho.

**Sprint 2**
<img width="1645" height="221" alt="image" src="https://github.com/user-attachments/assets/0940f21d-a843-44bb-8412-988a14c8b720" />

Início da implementação do código, incluindo a criação da tela de login e a integração inicial com a API.

Login no Site 

<img width="1047" height="247" alt="image" src="https://github.com/user-attachments/assets/dced3856-472e-43ce-a2eb-35986352eb25" />

Cadastro de Eventos

<img width="1022" height="247" alt="image" src="https://github.com/user-attachments/assets/3e7691bd-e62d-4f79-adec-4c4b81167cc5" />

**Sprint 3**
<img width="1649" height="261" alt="image" src="https://github.com/user-attachments/assets/6dee69e0-f367-4fcf-8746-71feaf248397" />

Nesta etapa, a complexidade aumentou com a criação de requisições e métodos para o painel do organizador, o fluxo de inscrição e a visualização da agenda. Além disso, foram realizados ajustes de responsividade na interface.

Painel do Organizador

<img width="749" height="256" alt="image" src="https://github.com/user-attachments/assets/7e9bad3f-6c43-40ae-be7b-12f21eb1d613" />

Incrição em eventos

<img width="762" height="191" alt="image" src="https://github.com/user-attachments/assets/6563d8c4-e7ef-4426-b434-8ac73594cf57" />

Visualizar Agenda de Eventos

<img width="736" height="217" alt="image" src="https://github.com/user-attachments/assets/4db4b596-c0a4-4548-8c0b-5fa5a53eadb3" />

**Sprint 4**
Grafico do burndown
<img width="1634" height="458" alt="image" src="https://github.com/user-attachments/assets/57965407-24b8-46c7-8743-199c41527c2a" />

Nesta última sprint, foi necessário mudar funcionalidades da Sprint 3 que apresentaram falhas, especialmente em requisições de cadastro em eventos. A ideia inicial de uma "galeria" foi substituída por uma barra de pesquisa funcional. Além disso, houve alterações na persistência de dados para eventos e feedbacks.

Durante o ciclo de desenvolvimento,percebi por meio de testes, que o perfil de Atleta possuía permissões excessivas. Assim, foi implementada uma divisão de acessos entre Organizador e Atleta para aumentar a segurança.

<img width="1630" height="230" alt="image" src="https://github.com/user-attachments/assets/0550a799-a306-4a26-aa4f-f8fd39dff443" />

Cancelar Inscrição

<img width="733" height="172" alt="image" src="https://github.com/user-attachments/assets/45b85511-ca4f-466e-a264-1792b981886a" />

Barra de pesquisa

<img width="745" height="167" alt="image" src="https://github.com/user-attachments/assets/daad1f0a-3358-4c68-b99d-b761c0d83b63" />

Historico de Eventos

<img width="749" height="173" alt="image" src="https://github.com/user-attachments/assets/03ce069d-bf48-4328-a158-3a4119a5988a" />

Pagina de suporte

<img width="728" height="213" alt="image" src="https://github.com/user-attachments/assets/916a1093-b0fd-46f1-ac53-7a66224c31a5" />


---

## 4. Análise e Projeto do Software

### Projeto Arquitetural

O sistema foi projetado sob o modelo de **Arquitetura em Três Camadas**. Essa decisão arquitetural foi tomada para garantir a separação de responsabilidades, facilitando a manutenção, a escalabilidade. A estrutura está dividida da seguinte forma:

1. **Camada de Apresentação (Frontend):** Desenvolvida em React.js, atua como uma Single Page Application (SPA). Sua única responsabilidade é gerenciar a interface do usuário e capturar as interações, enviando requisições assíncronas (via Axios) para o servidor, sem reter regras de negócio complexas.
2. **Camada de Aplicação (Backend):** Construída com Java e Spring Boot, atua como o "cérebro" do sistema (API RESTful). Ela recebe as requisições HTTP do Frontend, aplica as regras de negócio, valida as permissões de usuário e coordena a leitura e escrita de dados.
3. **Camada de Dados (Database):** Utiliza o PostgreSQL para garantir a persistência, integridade e o relacionamento seguro das informações (ACID). Esta camada é completamente blindada do mundo externo, sendo acessada de forma exclusiva e segura apenas pelo Backend através do Spring Data JPA.

<img width="1096" height="142" alt="image" src="https://github.com/user-attachments/assets/efb97b58-b87c-47d2-9228-450b06e08002" />


### Projeto de Componentes

A divisão dos componentes ocorreu da seguinte forma:

**1. Componentes de Front-end (React.js)**
A interface do usuário foi dividida em componentes de páginas (`Home.jsx`, `Agenda.jsx`, `CadastroEvento.jsx`, `Feedback.jsx`) e componentes de roteamento. A comunicação com o servidor é isolada através da biblioteca Axios, que atua como um componente de serviço para chamadas HTTP.

**2. Componentes de Back-end (Spring Boot)**
O servidor Java foi estruturado em três camadas principais de componentes:
* **Controllers (`@RestController`):** Componentes de interface de comunicação (ex: `EventoController`, `AuthController`). São responsáveis por interceptar as requisições HTTP do Front-end, validar as entradas e retornar as respostas em formato JSON.
* **Models / Entities (`@Entity`):** Componentes de domínio (ex: `Evento`, `Usuario`, `Suporte`). Representam as regras de negócio puras e o mapeamento objeto-relacional (ORM) direto com as tabelas do banco de dados.
* **Repositories (`@Repository`):** Componentes de acesso a dados (Data Access Objects). Utilizando o `Spring Data JPA`, essas interfaces abstraem a complexidade do SQL, fornecendo métodos prontos para realizar as operações de CRUD no PostgreSQL.

Diagrama de Pacotes demonstrando a Arquitetura em Camadas no Back-end (Spring Boot)
<img width="447" height="714" alt="image" src="https://github.com/user-attachments/assets/f48c5140-6f02-4987-94f4-d8e9aa7c7f93" />


### Princípios de Projeto e Código 
Aplicamos o princípio de **Responsabilidade Única (SRP)** e o isolamento de componentes no React. Um exemplo disso é a filtragem inteligente no Frontend:

*Exemplo de trecho de código justificando a arquitetura*:

```javascript
// A responsabilidade de filtrar os dados fica isolada, evitando requisições desnecessárias ao backend.
const eventosFiltrados = eventos.filter((evento) => {
    const termoBusca = busca.toLowerCase();
    return (
        evento.titulo.toLowerCase().includes(termoBusca) || 
        evento.tipo.toLowerCase().includes(termoBusca)
    );
});
````

Além do Front-end, o Back-end em Spring Boot foi construído utilizando o princípio de Inversão de Controle (IoC) e Injeção de Dependência (DI). Em vez de a classe instanciar suas próprias dependências manualmente, o próprio framework (Spring Container) se encarrega de injetar os repositórios nos controladores.

Exemplo de trecho de código justificando o baixo acoplamento no Back-end:

@RestController
@RequestMapping("/api/eventos")
public class EventoController {

    // A dependência é injetada automaticamente, garantindo baixo acoplamento
    @Autowired
    private EventoRepository eventoRepository;
    @GetMapping
    public List<Evento> listarTodos() {
        // O controller delega a responsabilidade de busca para o Repository
        return eventoRepository.findAll();
    }
}


## 5. Conclusão

Ao longo do desenvolvimento o projeto sofreu diversas alterações de ideias, tanto na estrutura, código e visual. A cada sprint era um desafio novo para tentar juntar todas as partes, ver quais davam erros e tentar arrumar sem perder o desenvolvimento feito em outros sprints.

Mas isso mostrou que nem sempre dá pra manter o que foi feito. Ao final das sprints 3 e 4, eu tive que realizar grandes alterações em entregas passadas para manter o código funcional, principalmente após mudar a interação que seria realizada no projeto.

Isso mostrou que um planejamento bem feito faz a diferença na hora do aperto e também faz com que a organização fique acima de tudo.