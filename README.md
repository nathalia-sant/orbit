<div align="center">

# ORBIT

**Plataforma de gestão de suporte de TI**

API REST para gestão de chamados, técnicos, equipamentos e histórico de manutenção.

![Status](https://img.shields.io/badge/status-em%20planejamento-lightgrey)
![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-green)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

</div>

---

## Sumário

1. [Visão geral](#visão-geral)
2. [Escopo](#escopo)
3. [Regras de negócio](#regras-de-negócio)
4. [Arquitetura](#arquitetura)
5. [Modelo de dados](#modelo-de-dados)
6. [Stack tecnológica](#stack-tecnológica)
7. [Execução local](#execução-local)
8. [API](#api)
9. [Testes](#testes)
10. [Roadmap](#roadmap)
11. [Segurança](#segurança)
12. [Licença](#licença)

---

## Visão geral

O ORBIT centraliza o fluxo de trabalho de equipes de suporte técnico. A aplicação registra solicitações de usuários, faz a atribuição a técnicos responsáveis, controla o ciclo de vida de cada atendimento por meio de estados bem definidos e mantém um histórico auditável das ações realizadas sobre chamados e equipamentos.

### Contexto

Em equipes de TI de pequeno e médio porte, as solicitações costumam chegar por canais informais, como mensagens, e-mails e pedidos verbais. Isso resulta em:

- solicitações sem responsável definido ou esquecidas;
- falta de visibilidade sobre o andamento dos atendimentos;
- ausência de histórico de manutenção por equipamento;
- impossibilidade de medir volume de demanda e tempo de atendimento.

### Objetivo

Oferecer uma API que formalize o processo de suporte, da abertura ao encerramento, com regras de negócio explícitas, controle de acesso por perfil e rastreabilidade de todas as alterações relevantes.

> [!NOTE]
> O projeto está em fase de planejamento. Este documento descreve o escopo, as regras de negócio e as decisões de arquitetura definidas até o momento. As seções de execução e API serão atualizadas conforme a implementação avançar.

---

## Escopo

| Módulo | Responsabilidade | Situação |
|---|---|---|
| Usuários e perfis | Cadastro de usuários e definição de papéis de acesso | Planejado |
| Equipamentos | Registro de computadores e demais ativos de TI | Planejado |
| Chamados | Abertura, atribuição, atualização e encerramento de solicitações | Planejado |
| Técnicos | Associação de chamados a responsáveis | Planejado |
| Histórico | Registro de alterações em chamados e equipamentos | Planejado |
| Relatórios | Consultas de volume, estado e tempo de atendimento | Planejado |

### Fora do escopo inicial

- Interface web (frontend). O projeto expõe apenas a API.
- Notificações por e-mail ou mensageria.
- Integração com sistemas externos de diretório (LDAP, Active Directory).

---

## Regras de negócio

| Código | Regra |
|---|---|
| RN01 | Todo chamado possui solicitante, título, descrição, prioridade, estado e data de abertura. |
| RN02 | Um chamado pode ter no máximo um técnico responsável, que pode ser substituído. |
| RN03 | O estado de um chamado só pode ser alterado conforme as transições permitidas. |
| RN04 | Toda mudança de estado ou de responsável gera um registro no histórico. |
| RN05 | Um equipamento pode estar associado a um usuário ou a um setor. |
| RN06 | Operações administrativas são restritas a perfis autorizados. |
| RN07 | Campos internos, como datas de criação e registros de histórico, não podem ser alterados pelo cliente da API. |

### Ciclo de vida do chamado

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Aberto
    Aberto --> EmAnalise : atribuição de técnico
    EmAnalise --> EmAtendimento : início do atendimento
    EmAtendimento --> EmAnalise : informação pendente
    EmAtendimento --> Resolvido : solução aplicada
    Resolvido --> EmAtendimento : reabertura
    Resolvido --> Fechado : confirmação do solicitante
    Fechado --> [*]

    EmAnalise : Em análise
    EmAtendimento : Em atendimento
```

Qualquer transição não representada no diagrama é rejeitada pela aplicação com o status `422 Unprocessable Entity`.

### Perfis de acesso

| Perfil | Permissões |
|---|---|
| `REQUESTER` | Abrir chamados e consultar as próprias solicitações |
| `TECHNICIAN` | Assumir chamados, alterar estados e registrar ações |
| `ADMIN` | Gerenciar usuários, técnicos, equipamentos e consultar relatórios |

---

## Arquitetura

A aplicação adota uma arquitetura em camadas, com separação clara entre a exposição HTTP, as regras de negócio e o acesso a dados.

```mermaid
flowchart LR
    Client[Cliente HTTP] -->|JSON| Controller
    Controller -->|DTO| Service
    Service --> Repository
    Repository --> Database[(PostgreSQL)]
```

| Camada | Responsabilidade |
|---|---|
| Controller | Recebe requisições HTTP, valida a entrada e monta a resposta |
| Service | Concentra as regras de negócio e coordena as operações |
| Repository | Abstrai o acesso ao banco de dados via Spring Data JPA |
| Entity | Representa o modelo persistido |
| DTO | Define os contratos de entrada e saída da API |
| Mapper | Converte entre Entity e DTO |

As regras de negócio residem exclusivamente na camada de serviço. Essa decisão permite testá-las de forma isolada, sem dependência do servidor HTTP ou do banco de dados.

### Estrutura do projeto

```
orbit/
├── src/
│   ├── main/
│   │   ├── java/.../orbit/
│   │   │   ├── OrbitApplication.java
│   │   │   ├── controller/
│   │   │   ├── service/
│   │   │   ├── repository/
│   │   │   ├── entity/
│   │   │   ├── dto/
│   │   │   ├── mapper/
│   │   │   ├── exception/
│   │   │   └── config/
│   │   └── resources/
│   │       ├── application.yml
│   │       └── db/migration/
│   └── test/java/
├── compose.yaml
├── pom.xml
└── README.md
```

---

## Modelo de dados

Modelo conceitual inicial, sujeito a revisão durante a etapa de modelagem.

```mermaid
erDiagram
    USUARIO ||--o{ CHAMADO : abre
    TECNICO ||--o{ CHAMADO : atende
    EQUIPAMENTO |o--o{ CHAMADO : referencia
    USUARIO |o--o{ EQUIPAMENTO : utiliza
    CHAMADO ||--o{ HISTORICO : registra

    USUARIO {
        bigint id PK
        varchar nome
        varchar email
        varchar perfil
        varchar setor
    }
    TECNICO {
        bigint id PK
        bigint usuario_id FK
        varchar especialidade
    }
    EQUIPAMENTO {
        bigint id PK
        varchar patrimonio
        varchar tipo
        varchar modelo
        bigint usuario_id FK
    }
    CHAMADO {
        bigint id PK
        varchar titulo
        text descricao
        varchar prioridade
        varchar estado
        bigint solicitante_id FK
        bigint tecnico_id FK
        bigint equipamento_id FK
        timestamp criado_em
        timestamp encerrado_em
    }
    HISTORICO {
        bigint id PK
        bigint chamado_id FK
        varchar acao
        varchar estado_anterior
        varchar estado_novo
        bigint autor_id FK
        timestamp registrado_em
    }
```

---

## Stack tecnológica

| Categoria | Tecnologia |
|---|---|
| Linguagem | Java 21 |
| Framework | Spring Boot (Web, Validation, Data JPA, Security) |
| Banco de dados | PostgreSQL |
| Migrações | Flyway |
| Build | Maven |
| Testes | JUnit 5, Mockito |
| Documentação da API | OpenAPI / Swagger |
| Ambiente | Docker Compose |
| Integração contínua | GitHub Actions |

---

## Execução local

> [!IMPORTANT]
> Instruções previstas para a versão inicial. Serão validadas ao final do marco M1.

### Pré-requisitos

- Java 21
- Docker e Docker Compose
- Git

### Instalação

```bash
git clone https://github.com/nathalia-sant/orbit.git
cd orbit
docker compose up -d
./mvnw spring-boot:run
```

A aplicação será disponibilizada em `http://localhost:8080`.

### Variáveis de ambiente

| Variável | Descrição | Exemplo |
|---|---|---|
| `DB_URL` | URL de conexão JDBC | `jdbc:postgresql://localhost:5432/orbit` |
| `DB_USER` | Usuário do banco | `orbit` |
| `DB_PASSWORD` | Senha do banco | — |
| `SPRING_PROFILES_ACTIVE` | Perfil de execução | `dev` |

---

## API

Visão preliminar dos recursos expostos. A especificação completa será publicada via OpenAPI em `/swagger-ui.html`.

### Chamados

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/api/chamados` | Abre um chamado |
| `GET` | `/api/chamados` | Lista chamados com filtros e paginação |
| `GET` | `/api/chamados/{id}` | Retorna os detalhes de um chamado |
| `PATCH` | `/api/chamados/{id}/tecnico` | Atribui ou substitui o técnico responsável |
| `PATCH` | `/api/chamados/{id}/estado` | Altera o estado do chamado |
| `GET` | `/api/chamados/{id}/historico` | Retorna o histórico do chamado |

### Cadastros

| Método | Rota | Descrição |
|---|---|---|
| `GET` `POST` | `/api/usuarios` | Lista e cadastra usuários |
| `GET` `PUT` `DELETE` | `/api/usuarios/{id}` | Consulta, atualiza e remove um usuário |
| `GET` `POST` | `/api/equipamentos` | Lista e cadastra equipamentos |
| `GET` `PUT` `DELETE` | `/api/equipamentos/{id}` | Consulta, atualiza e remove um equipamento |

### Monitoramento

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/actuator/health` | Verificação de disponibilidade da aplicação |

### Padrão de respostas de erro

| Status | Situação |
|---|---|
| `400 Bad Request` | Dados de entrada inválidos |
| `401 Unauthorized` | Requisição sem autenticação |
| `403 Forbidden` | Perfil sem permissão para a operação |
| `404 Not Found` | Recurso inexistente |
| `422 Unprocessable Entity` | Violação de regra de negócio, como transição de estado inválida |

---

## Testes

```bash
./mvnw test
```

| Tipo | Ferramentas | Cobertura prevista |
|---|---|---|
| Unitários | JUnit 5, Mockito | Regras de negócio da camada de serviço e transições de estado |
| Controller | Spring MockMvc | Validação de entrada, status HTTP e autorização por perfil |
| Integração | Spring Boot Test, PostgreSQL | Persistência, constraints e consultas |

Os testes são executados automaticamente a cada push por meio do GitHub Actions.

---

## Roadmap

| Marco | Entregas | Situação |
|---|---|---|
| M1 | Modelagem (DER), regras de negócio, projeto Spring Boot e conexão com PostgreSQL | Planejado |
| M2 | CRUD de usuários e equipamentos com validação e paginação | Planejado |
| M3 | Ciclo de vida dos chamados, atribuição de técnicos e histórico | Planejado |
| M4 | Autenticação e autorização, testes, documentação da API e pipeline de CI | Planejado |

### Evoluções futuras

- Integração com o [CoreTrace](https://github.com/nathalia-sant/Coretrace) para anexar relatórios de diagnóstico de sistema a chamados.
- Indicadores de tempo médio de atendimento por técnico e por prioridade.

---

## Segurança

- Senhas armazenadas exclusivamente como hash (BCrypt).
- Credenciais e segredos mantidos fora do repositório, por meio de variáveis de ambiente.
- Autorização aplicada por perfil em cada endpoint.
- Respostas de erro padronizadas, sem exposição de detalhes internos da aplicação.

---

## Licença

Distribuído sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE) para mais informações.

---

**Nathalia Santos** — Análise e Desenvolvimento de Sistemas, PUC Goiás
[github.com/nathalia-sant](https://github.com/nathalia-sant)
