# 🧩 HelpDesk — Sistema de Gerenciamento de Chamados

## Sumário

- [Visão Geral](#⚡-visão-geral-dos-microsserviços)
- [Usuário Service](#👤-usuário-service)
- [Chamado Service](#📝-chamado-service)
- [Notificação Service](#📧-notificação-service)
- [Tecnologias Principais](#🏗️-tecnologias-principais)
- [Kubernetes / Docker](#☸️-kubernetes--docker)
- [Fluxo Geral da Aplicação](#🔄-fluxo-geral-da-aplicação)
- [Licença](#📄-licença)
- [Autor](#✨-autor)

---

O **HelpDesk** é um sistema de gestão de chamados composto por três microsserviços independentes:

- 👤 **Usuário Service** — Gerencia usuários e realiza login, emitindo tokens JWT  
- 📝 **Chamado Service** — Gerencia chamados e comentários, endpoints protegidos por JWT  
- 📧 **Notificação Service** — Envia e-mails para o usuário responsável pelo chamado  

Todos os serviços são containerizados e podem ser executados em **Docker** ou **Kubernetes**.

---

# ⚡ Visão Geral dos Microsserviços

## 👤 Usuário Service

Responsável por:

- Autenticação e emissão de **JWT Token**  
- Cadastro e gerenciamento de usuários  
- Banco **PostgreSQL** via migrations  
- Documentação **Swagger**  
- Monitoramento via **Actuator** (`health`, `info`, `env`, `metrics`, `loggers`)  
- Validação de dados e tratamento global de erros  
- Testes unitários com **Mockito** e integração com **Testcontainers + Rest Assured**

**Usuário admin criado via migration:**  
- username: `adm123`  
- password: `password`  

**Roles disponíveis:** `USER` ou `TECNICO`  

**Fluxo para criar usuários:**

1. Admin faz login e recebe JWT Token  
2. Admin utiliza o token para criar novos usuários

---

## 📝 Chamado Service

Responsável por:

- CRUD de **chamados** e **comentários**  
- Alterações de status: assumir, comentar, concluir  
- Publicação de eventos no **RabbitMQ**  
- Banco **PostgreSQL** via migrations  
- Documentação **Swagger**  
- Monitoramento via **Actuator** (`health`, `info`, `env`, `metrics`, `loggers`)  
- Validação de dados e tratamento global de erros  
- Testes unitários com **Mockito** e integração com **RestAssuredMockMvc** (mock customizado de JWT)

**Fluxo para criar/manipular chamados:**

- Usuário com role `USER` faz login no Usuário Service e recebe token  
- Usuário `USER` cria chamados  
- Usuário `TECNICO` assume chamado, registra comentário e conclui chamado

---

## 📧 Notificação Service

Responsável por enviar e-mails para o usuário dono do chamado.  

Principais características:

- Listener que monitora a fila do **RabbitMQ**  
- Consulta ao Usuário Service via **OpenFeign** para obter e-mail do usuário  
- **Resilience4j** configurado com retry e fallback  
- Template de e-mail com **Thymeleaf**  
- Testes com **Testcontainers (RabbitMQ)** + **WireMock (Feign)**  

**Cenários de envio de e-mail:**

1. Técnico assume a tratativa do chamado  
2. Técnico registra um comentário no chamado  
3. Técnico conclui o chamado  

> Para envio de e-mails, é necessário uma conta **Gmail** e **token de app**

---

# 🏗️ Tecnologias Principais

| Serviço           | Tecnologias                                         |
|------------------|----------------------------------------------------|
| Usuário Service   | Java 21, Spring Boot 3, JWT, PostgreSQL, Swagger, Actuator, Mockito, Testcontainers |
| Chamado Service   | Java 21, Spring Boot 3, JWT, PostgreSQL, Swagger, Actuator, RabbitMQ, Mockito, RestAssuredMockMvc |
| Notificação Service | Java 21, Spring Boot 3, Spring Mail, RabbitMQ, OpenFeign, Thymeleaf, Resilience4j, Mockito, Testcontainers, WireMock |

---
# ☸️ Kubernetes / Docker

O repositório contém todos os manifests necessários para rodar o sistema completo.

## 📂 Repositório de Manifests

GitHub: [https://github.com/aoomath/HelpDesk-K8s](https://github.com/aoomath/HelpDesk-K8s)

> Contém todos os recursos necessários:
> - Deployments  
> - Services  
> - Secrets   
> - PostgreSQL  
> - RabbitMQ  
> - Microsserviços do HelpDesk

---

## 🔐 Secret obrigatório — `notificacao-secret.yaml`

Arquivo: `notificacao/notificacao-secret.yaml`  

É necessário preencher os valores em Base64:

- `email-username` → seu e-mail Gmail  
- `email-password` → App Password do Gmail

Exemplo para gerar Base64:

```bash
echo -n "seuemail@gmail.com" | base64
echo -n "seu-app-token" | base64
```

> Sem este secret, o Notificação Service não funcionará corretamente.

---

## 🐳 Docker Hub (Imagens)

- Usuário Service: [matheusferr/usuario-service](https://hub.docker.com/r/matheusferr/usuario-service)  
- Chamado Service: [matheusferr/chamado-service](https://hub.docker.com/r/matheusferr/chamado-service)  
- Notificação Service: [matheusferr/notificacao-service](https://hub.docker.com/r/matheusferr/notificacao-service)  

---

## 🚀 Executando com Port-Forward

### Usuário Service
```bash
kubectl port-forward service/usuario-service 8080:8080
```
Swagger: [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)

### Chamado Service
```bash
kubectl port-forward service/chamado-service 8081:8081
```
Swagger: [http://localhost:8081/swagger-ui.html](http://localhost:8081/swagger-ui.html)


# 🔄 Fluxo Geral da Aplicação

1. Usuário faz login no **Usuário Service** e recebe JWT  
2. Chamado Service utiliza o token para criar/manipular chamados  
3. Chamado Service publica eventos no **RabbitMQ**  
4. Notificação Service consome os eventos e envia e-mails

---

# 📄 Licença

Distribuído sob **MIT License**.

---

# ✨ Autor

Matheus A. Ferreira  
GitHub: [https://github.com/aoomath](https://github.com/aoomath)
