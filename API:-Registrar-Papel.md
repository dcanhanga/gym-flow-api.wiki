# API: Registrar Papel

## Visão Geral
A API **Registrar Papel** é responsável por adicionar novos papéis de usuário ao sistema. Os papéis podem incluir "SUPER_ADMIN", "ADMIN" e "REGULAR_USER". Este processo envolve a validação do papel, a verificação de duplicatas e a garantia de que apenas um **SUPER_ADMIN** pode criar novos papéis. Os papéis válidos são então persistidos no banco de dados.

## Endpoints

### `POST /roles`

**Descrição**: Cria um novo papel com o nome especificado.

#### Corpo da Requisição
```json
{
  "name": "ADMIN"
}
```

#### Respostas

- **201 Created**: Papel criado com sucesso.
  ```json
  {
    "message": "ROLE_CREATED_SUCCESSFULLY"
  }
  ```

- **400 Bad Request**: Parâmetros de entrada inválidos.
  ```json
  {
    "message": "INVALID_INPUT_PARAMETERS",
    "errors": {
      "name": "ROLE_MUST_BE_'SUPER_ADMIN'_'ADMIN'_OR_'REGULAR_USER'"
    }
  }
  ```

- **409 Conflict**: O papel já existe.
  ```json
  {
    "message": "THE_ROLE_ALREADY_EXISTS"
  }
  ```

- **403 Forbidden:**: Acesso negado. Apenas usuários SUPER_ADMIN podem criar papéis.
  ```json
  {
    "message": "ACCESS_DENIED_ONLY_'SUPER_ADMIN'_USERS_CAN_CREATE_ROLES"
  }
  ```

- **500 Internal Server Error**: O servidor falhou ao processar a requisição.
  ```json
  {
    "message": "INTERNAL_SERVER_ERROR"
  }
  ```