# 🏃‍♂️ Portal de Gestão de Eventos Esportivos

> Documentação do Trabalho Final da disciplina de Processo de Desenvolvimento de Software (PDS) - Sistemas de Informação (UFU).

---

## 1. Introdução (Home)
[cite_start]O **Portal de Gestão de Eventos Esportivos** é uma plataforma web para centralizar a divulgação e gestão de passeios de bike e corridas de rua[cite: 30]. O sistema atua como uma ponte otimizada, conectando Organizadores (que publicam provas) a Atletas (que buscam o calendário e gerenciam inscrições).

[cite_start]**Motivação:** A escolha deste tema se deu pela dificuldade logística real enfrentada por atletas amadores da região em encontrar informações centralizadas sobre competições locais, além da falta de ferramentas acessíveis para pequenos organizadores gerenciarem seus inscritos[cite: 31].

[cite_start]*(DICA DA PROFESSORA: Insira aqui a Logo do seu sistema para enriquecer a identidade visual)* [cite: 33, 34]

**Telas do Sistema:**
[cite_start]*(Insira prints do sistema funcionando aqui: Tela Home, Tela de Cadastro, Agenda, etc)* [cite: 32]

---

## 2. Requisitos

### [cite_start]Requisitos Não-Funcionais [cite: 37]
* [cite_start]**Arquitetura:** O sistema deve possuir interface gráfica (frontend) e backend orientado a objetos[cite: 14, 15].
* **Desempenho:** A busca de eventos na agenda deve ocorrer em tempo real no frontend.
* **Segurança:** O sistema deve garantir que apenas usuários logados possam realizar inscrições.

### [cite_start]Histórias de Usuário (User Stories) [cite: 36]
[cite_start]Abaixo estão as histórias cadastradas no backlog, com seus respectivos status de entrega[cite: 38]:
1. **[US01]** Como visitante, quero visualizar a agenda de provas para conhecer os eventos. [cite_start]*(Status: Entregue)* [cite: 38]
2. **[US02]** Como usuário, quero me cadastrar como Atleta ou Organizador para acessar recursos restritos. [cite_start]*(Status: Entregue)* [cite: 38]
3. **[US03]** Como atleta, quero me inscrever em uma prova para garantir minha vaga. [cite_start]*(Status: Entregue)* [cite: 38]
4. **[US04]** Como atleta, quero visualizar meu histórico e cancelar inscrições. [cite_start]*(Status: Entregue)* [cite: 38]
5. **[US05]** Como organizador, quero criar novos eventos com data, local e modalidade. [cite_start]*(Status: Entregue)* [cite: 38]
6. **[US06]** Como organizador, quero ver a lista de inscritos nas provas que criei. [cite_start]*(Status: Entregue)* [cite: 38]
7. **[US07]** Como organizador, quero poder excluir eventos cancelados. [cite_start]*(Status: Entregue)* [cite: 38]
8. **[US08]** Como usuário, quero enviar feedback pelo sistema para a administração. [cite_start]*(Status: Entregue)* [cite: 38]

---

## 3. Gestão do Projeto

**Metodologia e Papéis:**
[cite_start]O projeto foi conduzido utilizando a metodologia ágil **Scrum** adaptada para o contexto da disciplina[cite: 21].
* [cite_start]**Product Owner (PO):** Bruno Giamatei Bertoco[cite: 42].
* [cite_start]**Scrum Master / Dev Team:** Bruno Giamatei Bertoco[cite: 41].

[cite_start]**Números do Projeto:** [cite: 43]
* [cite_start]**Total de Sprints:** 4[cite: 83].
* [cite_start]**Kick-off:** 19/12/2025[cite: 24].
* [cite_start]**Histórias Cadastradas:** 8[cite: 81].

[cite_start]*(INSIRA AQUI: Prints do Jira mostrando gráficos burndown, Scrum Board e relatórios quantitativos)* [cite: 43, 46]

[cite_start]**Planejado vs. Executado & Transbordos:** [cite: 44, 45]
[cite_start]*(Escreva aqui um breve parágrafo discutindo se houve tarefas que não deram tempo de terminar em uma Sprint e precisaram pular para a próxima - os "transbordos". Compare o backlog que você imaginou no início com o que realmente foi entregue no final)*[cite: 44, 45].

[cite_start]*(INSIRA AQUI: Imagem do Backlog Inicial e do Backlog Final exportados do Jira)* [cite: 45, 46]

---

## 4. Análise e Projeto do Software

### [cite_start]Projeto Arquitetural [cite: 48]
O sistema adota uma arquitetura em 3 camadas (Frontend, Backend e Banco de Dados), isolando a interface do usuário das regras de negócio.
[cite_start]*(INSIRA AQUI: O diagrama de arquitetura do seu sistema)* [cite: 49]

### [cite_start]Projeto de Componentes [cite: 50]
O backend em Spring Boot foi estruturado utilizando o padrão MVC (Model, View/Controller, Repository).
[cite_start]*(INSIRA AQUI: Pelo menos um diagrama UML. Pode ser Diagrama de Classes, Componentes ou Pacotes)* [cite: 51]

### [cite_start]Princípios de Projeto e Código [cite: 53]
Aplicamos o princípio de **Responsabilidade Única (SRP)** e o isolamento de componentes no React. Um exemplo disso é a filtragem inteligente no Frontend:

[cite_start]*(Exemplo de trecho de código justificando a arquitetura)*[cite: 54]:
```javascript
// A responsabilidade de filtrar os dados fica isolada, evitando requisições desnecessárias ao backend.
const eventosFiltrados = eventos.filter((evento) => {
    const termoBusca = busca.toLowerCase();
    return (
        evento.titulo.toLowerCase().includes(termoBusca) || 
        evento.tipo.toLowerCase().includes(termoBusca)
    );
});