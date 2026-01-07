# Schedule API

API REST simples para agendamento de tarefas/compromissos. Permite criar, listar, buscar, atualizar, cancelar, concluir e excluir agendamentos.

## Stack
- Java 21
- Spring Boot 4 (Web, Validation, Data JPA)
- PostgreSQL + Flyway
- Maven

## Como executar
1. Pré‑requisitos:
   - Java 21
   - PostgreSQL em execução
2. Crie um banco de dados (ex.: `schedule`).
3. Ajuste as credenciais em `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/schedule
   spring.datasource.username=postgres
   spring.datasource.password=admin
   ```
   As migrações são aplicadas automaticamente pelo Flyway a partir de `src/main/resources/db/migration`.
4. Rode a aplicação:
   ```bash
   ./mvnw spring-boot:run
   ```
5. A API ficará disponível em: `http://localhost:8080`.

Você também pode usar o arquivo `request.http` (na raiz do projeto) com o HTTP Client do IntelliJ para testar rapidamente os endpoints.

## Modelo de dados (resumo)
- Status possíveis: `SCHEDULED`, `CANCELED`, `COMPLETED`.
- Datas em formato ISO‑8601, ex.: `2026-01-06T20:00:00`.

## Endpoints
Base path: `/api/schedule`

- Listar todos
  - `GET /api/schedule`
- Buscar por ID
  - `GET /api/schedule/{id}`
- Criar
  - `POST /api/schedule`
  - Body (JSON):
    ```json
    {
      "title": "Nova tarefa",
      "description": "Descrição opcional",
      "startDate": "2026-01-06T20:00:00",
      "endDate": "2026-01-06T21:00:00",
      "username": "usuario"
    }
    ```
- Atualizar (parcial: qualquer campo é opcional)
  - `PUT /api/schedule/{id}`
  - Body (JSON):
    ```json
    {
      "title": "Novo título",
      "description": "Nova descrição",
      "startDate": "2026-01-07T20:10:00",
      "endDate": "2026-01-07T22:10:00"
    }
    ```
- Cancelar
  - `POST /api/schedule/{id}/cancel`
- Concluir
  - `POST /api/schedule/{id}/completed`
- Excluir
  - `DELETE /api/schedule/{id}`

### Exemplo de resposta (201 Created ao criar)
```json
{
  "id": 1,
  "title": "Nova tarefa",
  "description": "Descrição opcional",
  "startDate": "2026-01-06T20:00:00",
  "endDate": "2026-01-06T21:00:00",
  "status": "SCHEDULED",
  "username": "usuario",
  "createdAt": "2026-01-06T19:59:30",
  "updateAt": "2026-01-06T19:59:30"
}
```

## Tratamento de erros
- 404 Not Found quando o recurso não existe.
- Validações de payload com Bean Validation (ex.: `@NotBlank`, `@NotNull`, `@Size`).

## Desenvolvimento
- Build: `./mvnw clean package`
- Testes: `./mvnw test`
