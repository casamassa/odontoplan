# API Specification - OdontoPlan

**Base URL:** `/api/v1`

## 1. Endpoints de Autenticação
* `POST /auth/register`: Cadastro de usuários.
* `POST /auth/login`: Login e emissão de token JWT.

## 2. Endpoints de Agendamento
* `GET /appointments`: Lista agendamentos (filtra por data/status). Admin vê tudo, Client vê apenas os próprios.
* `POST /appointments`: Cria agendamento. Valida RN01 e RN02.
* `PATCH /appointments/:id/status`: (Admin Only) Atualiza status e comentários.
* `DELETE /appointments/:id`: Cancela consulta. Valida RN03 para Clientes.

## 3. Formato de Resposta (Sucesso)
```json
{
  "status": "success",
  "data": { ... }
}