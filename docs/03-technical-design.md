# Technical Design Doc (TDD) - OdontoPlan

## 1. Stack Tecnológica
* **Frontend:** Next.js 14 (App Router), TypeScript, Tailwind CSS, Shadcn/UI, TanStack Query.
* **Backend:** Node.js, Express, TypeScript.
* **Banco de Dados:** MySQL.

## 2. Arquitetura de Software (Backend)
Seguir o padrão de **Arquitetura em Camadas**:
1. **Controllers:** Manipulação de entrada/saída HTTP.
2. **Services:** Implementação das Regras de Negócio (RN01, RN02, RN03).
3. **Repositories:** Abstração do acesso ao banco de dados.

## 3. Segurança
* **Autenticação:** JWT (JSON Web Token).
* **Armazenamento:** Cookies HTTP-only para o token.
* **Senha:** Hash com BCrypt antes de salvar no banco.

## 4. Estrutura de Pastas
```text
/backend
  /src
    /controllers
    /services
    /repositories
    /middlewares
    /database
/frontend
  /src
    /app
    /components
    /hooks
    /lib