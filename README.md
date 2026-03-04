# Fluindo

Aplicação web para registro e acompanhamento do estado emocional diário.

O **Fluindo** permite que usuários registrem como estão se sentindo ao longo do dia, adicionando observações opcionais e acompanhando seu histórico emocional ao longo do tempo. A aplicação utiliza autenticação de usuários e armazenamento persistente em banco de dados.

---

# Demonstração

https://fluindo.vercel.app

---

# Funcionalidades

* Cadastro de usuário (Signup)
* Login com autenticação segura
* Registro de estado emocional
* Emojis representando sentimentos
* Campo opcional para observação
* Histórico de sentimentos registrados
* Persistência de dados no banco
* Proteção de rotas autenticadas
* Aplicação instalável como **PWA (Progressive Web App)**

---

# Tecnologias utilizadas

## Frontend

* React
* TypeScript
* Vite
* TailwindCSS

## Backend (BaaS)

* Supabase
* Supabase Auth
* PostgreSQL

## Infraestrutura

* Vercel (deploy)
* Supabase Cloud (backend)

---

# Arquitetura da aplicação

Frontend (React + Vite)
↓
Supabase Client
↓
Supabase Auth (autenticação)
↓
Supabase API
↓
PostgreSQL (tabela mood_entries)

---

# Estrutura do projeto

```
src
 ├── components
 │   ├── MoodHistory.tsx
 │   ├── MoodSelector.tsx
 │   └── ProtectedRoute.tsx
 │
 ├── hooks
 │   └── usePWAInstall.ts
 │
 ├── pages
 │   ├── Dashboard.tsx
 │   ├── Login.tsx
 │   └── Signup.tsx
 │
 ├── services
 │   ├── moodService.ts
 │   └── supabaseClient.ts
 │
 ├── types
 │   └── mood.ts
 │
 ├── App.tsx
 ├── main.tsx
 └── index.css
```

---

# Banco de dados

Tabela principal:

mood_entries

Campos principais:

| Campo      | Tipo      | Descrição                 |
| ---------- | --------- | ------------------------- |
| id         | uuid      | identificador do registro |
| mood       | text      | sentimento selecionado    |
| note       | text      | observação opcional       |
| created_at | timestamp | data do registro          |
| user_id    | uuid      | usuário autenticado       |

---

# Variáveis de ambiente

Criar arquivo `.env`

```
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
```

---

# Como executar o projeto

Instalar dependências

```
npm install
```

Executar ambiente de desenvolvimento

```
npm run dev
```

Gerar build de produção

```
npm run build
```

---

# Deploy

O deploy da aplicação é realizado utilizando:

* **Vercel** para hospedagem do frontend
* **Supabase** para autenticação e banco de dados

---

# Progressive Web App (PWA)

A aplicação pode ser instalada no dispositivo do usuário.

Recursos:

* instalação no celular ou desktop
* funcionamento semelhante a aplicativo
* suporte a service worker

Arquivos relevantes:

```
manifest.webmanifest
sw.js
registerSW.js
```

---

# Aprendizados do projeto

Este projeto demonstra na prática:

* integração entre **React e Supabase**
* autenticação de usuários
* persistência de dados com **PostgreSQL**
* proteção de rotas no frontend
* arquitetura **Frontend + BaaS**
* deploy em ambiente cloud
* construção de **Progressive Web Apps**

---

# Autor

Jair Sousa
