# 🌊 Flowaise | Project Documentation
> Sistema de gestão de hábitos e clareza mental guiado por IA.

Este documento consolida os padrões de desenvolvimento, diretrizes de contribuição e fluxos de trabalho para garantir a consistência e a escalabilidade do ecossistema **Flowaise**.

---

## 🏗️ 1. Project Architecture
O projeto utiliza um modelo **monorepo** para manter a coesão entre as frentes de tecnologia.



### Estrutura de Pastas:
- **frontend/**: Aplicação Next.js (Interface do Usuário)
- **backend/**: API NestJS (Lógica de Negócio e IA)
- **docker/**: Arquivos de infraestrutura (PostgreSQL, Redis)
- **docs/**: Documentação detalhada e diagramas
- **CONTRIBUTING.md**: Guia para novos desenvolvedores
- **README.md**: Visão geral do repositório

### Objetivos:
* **Isolamento:** Separação clara de responsabilidades entre Client e Server.
* **Agilidade:** Facilita a manutenção de tipos (TypeScript) entre as pontas.
* **Organização:** Estrutura de diretórios previsível para o time.

---

## 🛠️ 2. Tech Stack
| Camada | Tecnologia |
| :--- | :--- |
| **Backend** | NestJS, PostgreSQL, Prisma ORM, Docker |
| **Frontend** | Next.js, React, TypeScript, Tailwind CSS |
| **Infra** | Docker, GitHub Actions, PostgreSQL |

---

## 🧪 3. Development Standards

### Backend (NestJS Modular)
Organizado por domínios de negócio em `backend/src/modules/`:
* **Controller:** Gerencia as rotas e validações de entrada (DTOs).
* **Service:** Onde reside a inteligência e as regras de negócio.
* **Prisma:** Interface com o banco de dados e definições de Schema.

### Frontend (Next.js App Router)
Estrutura modular em `frontend/src/`:
* **components**: UI components (shadcn/ui, tailwind).
* **services**: Camada de integração com a API via Axios/Fetch.
* **hooks**: Lógica de estado e efeitos reutilizáveis.
* **lib**: Configurações de bibliotecas externas.

---

## 🏷️ 4. Naming Conventions

* **Pastas:** `kebab-case` (ex: `habit-tracking`, `user-auth`)
* **Arquivos:** `resource.type.ts` (ex: `habits.service.ts`, `button.tsx`)
* **Classes:** `PascalCase` (ex: `CreateHabitDto`, `AppModule`)
* **Variáveis/Funções:** `camelCase` (ex: `calculateConsistencyIndex`)

---

## 🌿 5. Git & Branch Strategy
Utilizamos o fluxo **GitFlow Simplificado**.

* **main**: Código estável pronto para produção.
* **develop**: Branch principal de desenvolvimento e integração.
* **feature/**: Funcionalidades isoladas (ex: `feature/vaulty-dashboard`).

### Workflow de Trabalho:
1. Sincronize: `git checkout develop && git pull`
2. Nova Branch: `git checkout -b feature/nome-da-tarefa`
3. Commit seguindo o padrão abaixo.
4. Pull Request para a branch `develop`.

---

## 📝 6. Commit Standard (Conventional Commits)
Formato: `tipo: descrição curta`

* **feat**: Nova funcionalidade (ex: `feat: add voice recording`)
* **fix**: Correção de bug (ex: `fix: habit checkbox alignment`)
* **docs**: Alterações em documentação (ex: `docs: update setup guide`)
* **refactor**: Melhoria de código sem mudar função (ex: `refactor: optimize prisma query`)
* **chore**: Tarefas de manutenção (ex: `chore: update dependencies`)

---

## 🐳 7. Infrastructure (Docker)
O ambiente de desenvolvimento deve ser consistente para todos.
* **Comando:** `docker compose up -d` na pasta docker.
* **Serviços:** PostgreSQL (Porta 5432) configurado via variáveis de ambiente.

---

## 🤝 8. Guia de Contribuição (Quick Start)
1. Instale as dependências: `npm install` (na raiz, frontend e backend).
2. Configure o arquivo `.env` baseado no `.env.example`.
3. Rode as migrações do banco: `npx prisma migrate dev`.
4. **Importante:** Nunca commite arquivos `.env` ou chaves de API.

---

## 📋 9. Pull Request Template
Ao abrir um PR, certifique-se de preencher:
* **Description:** O que este código resolve?
* **Type of Change:** (Feat, Fix, Refactor, etc)
* **How to Test:** Passos para reproduzir o comportamento.
* **Checklist:** Build passou? Lint ok? Segue os padrões?

---
*Ultima atualização: Março de 2026 por Equipe Flowaise.*
