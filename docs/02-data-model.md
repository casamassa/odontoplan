# Data Design Document - OdontoPlan

**Stack:** MySQL 8.0+

## 1. Tabelas

### users
| Coluna | Tipo | Restrição |
| :--- | :--- | :--- |
| id | INT | PRIMARY KEY, AUTO_INCREMENT |
| name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(100) | UNIQUE, NOT NULL |
| phone | VARCHAR(20) | NOT NULL |
| password_hash | VARCHAR(255) | NOT NULL |
| role | ENUM('client', 'admin') | DEFAULT 'client' |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

### appointments
| Coluna | Tipo | Restrição |
| :--- | :--- | :--- |
| id | INT | PRIMARY KEY, AUTO_INCREMENT |
| client_id | INT | FK -> users(id) |
| admin_id | INT | FK (NULLABLE) |
| appointment_date | DATETIME | NOT NULL |
| status | ENUM('scheduled', 'completed', 'cancelled') | DEFAULT 'scheduled' |
| comments | TEXT | NULLABLE |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

## 2. Integridade e Concorrência
* **RN02:** Deve-se garantir que não existam dois agendamentos ativos (`status != 'cancelled'`) para a mesma `appointment_date`.
* **Indexação:** Criar índice em `appointment_date` para performance de busca no calendário.