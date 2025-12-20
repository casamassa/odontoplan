# PRD - Sistema de Agendamento Odontológico (OdontoPlan)

**Versão:** 1.0 (Sprint 1)
**Status:** Approved

## 1. Visão Geral
O OdontoPlan é uma solução web para simplificar o agendamento de consultas. O foco da Sprint 1 é validar o fluxo crítico de cadastro, reserva de horários e gestão administrativa.

## 2. Personas
* **Cliente:** Usuário que realiza agendamentos próprios.
* **Administrador:** Gestor da clínica com visão total e poder de edição.

## 3. Requisitos Funcionais (RF)
* **RF01:** Cadastro e Login (E-mail/Senha). Novos cadastros = 'client'.
* **RF02:** Agendamento pelo Cliente em slots fixos de 30 min.
* **RF03:** Cancelamento pelo Cliente (regra de 24h).
* **RF04:** Painel Admin com visualização em lista/calendário.
* **RF05:** Gestão Admin (Agendamento manual e alteração de status).
* **RF06:** Campo de observações clínicas em cada consulta.

## 4. Regras de Negócio (RN)
* **RN01 (Slots):** Consultas apenas de 30 em 30 min (ex: 08:00, 08:30).
* **RN02 (Concorrência):** Se dois usuários tentarem o mesmo slot simultaneamente, o sistema deve rejeitar o segundo pedido com erro de conflito.
* **RN03 (Trava de Cancelamento):** Clientes só cancelam com > 24h de antecedência.
* **RN04 (Soberania Admin):** Admins podem cancelar ou agendar a qualquer momento, ignorando travas de tempo.

## 5. Fora de Escopo
* Notificações (E-mail/SMS), Pagamentos, Prontuário detalhado.