# 🧪 Testes Automatizados E2E — FNR Controle de Vendas

Projeto de Qualidade de Software e Automação de Testes End-to-End (E2E) desenvolvido com **Cypress** e **TypeScript**, validando os fluxos críticos de negócio, autenticação e integridade de dados do sistema **FNR — Controle de Vendas**.

> 📂 **Documentação completa da arquitetura do sistema base:** disponível em [`/copia_vendas/README.md`](./copia_vendas/README.md).

---

## 🎯 Objetivo do Projeto
Automatizar a validação das regras de negócio e dos fluxos de usuário de uma aplicação comercial completa, garantindo a integridade das operações de cadastro, vendas, controle de estoque e persistência em banco de dados relacional.

---

## 🛠️ Stack Tecnológica
* **Automação de Testes:** Cypress + TypeScript (`front/cypress`)
* **Backend & Banco de Dados:** Node.js, Express, TypeScript, Prisma ORM e SQLite (`back/prisma`)
* **Frontend:** React 19, TypeScript, Vite e Material UI (`front/src`)
* **Segurança:** Autenticação via JWT e criptografia com bcryptjs

---

## 🔍 Fluxos e Módulos Validados
Os testes automatizados cobrem os cenários descritos nas User Stories do sistema (`US01` a `US35`), incluindo:
* **Autenticação e Segurança:** Cadastro de primeiro administrador, login, validação de credenciais e controle de sessão via JWT.
* **Cadastros Base:** Criação, edição, listagem e inativação lógica de Clientes, Fornecedores, Categorias, Produtos e Vendedores.
* **Fluxo Comercial (Pedidos):** Vinculação de itens ao pedido, cálculo de valores, condições de pagamento e atualização de status de entrega.
* **Dashboard e Agenda:** Verificação de indicadores gerenciais e agendamento de follow-ups comerciais.

---

## 🚀 Como Executar os Testes

### 1. Subir o Backend e o Banco de Dados (SQLite + Prisma)
```bash
cd copia_vendas/back
npm install
cp .env.example .env
npx prisma migrate dev
npm start
```
### 2. Subir o Frontend 
```
cd copia_vendas/front
npm install
npm start
````
### 3. Executar a Suíte de Testes (Cypress)
```
npx cypress open
npx cypress run
```
