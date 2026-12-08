# 🌾 AgroTech Connect

[![Node.js](https://img.shields.io/badge/Node.js-20+-green)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19-blue)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Docker-blue)](https://www.postgresql.org/)

Plataforma full-stack que conecta produtores rurais a startups de tecnologia agrícola (drones, sensores IoT, análise de dados e agricultura de precisão), com CRUD completo, PostgreSQL em Docker e interface React.

## 🎯 Objetivos

- Conectar produtores rurais com soluções tecnológicas inovadoras
- Facilitar o acesso a startups do setor agropecuário
- Promover a adoção de tecnologia no campo

## ✨ Funcionalidades

- CRUD completo de startups (cadastrar, listar, editar e excluir)
- Categorização por especialidade (Drones, Sensores, IoT etc.)
- Banco PostgreSQL em Docker com dados persistentes, migrations e seeds (Knex)
- Interface React responsiva, com formulário, grade de cards e modal de edição
- API REST em Express com tratamento de erros e CORS

## 🚀 Tecnologias

| Camada | Tecnologias |
|---|---|
| Backend | Node.js, Express, CORS, Knex |
| Banco de dados | PostgreSQL (Docker) |
| Frontend | React, Vite, CSS3 |
| Ferramentas | Nodemon, Concurrently, ESLint |

## ⚡ Como executar

Pré-requisitos: Docker, Node.js 20+ e npm.

```bash
# 1. Clonar o repositório
git clone https://github.com/ProfMiguelleme/projeto_agro_v3.git
cd projeto_agro_v3

# 2. Subir o banco de dados
docker-compose up -d

# 3. Instalar dependências
npm install
cd frontend && npm install && cd ..

# 4. Rodar migrations e seeds
npx knex migrate:latest
npx knex seed:run

# 5. Iniciar backend e frontend juntos
npm run dev-all
```

- Frontend: http://localhost:5173
- Backend: http://localhost:3000

## 📁 Estrutura do projeto

```
projeto_agro_v3/
├── frontend/               # Aplicação React (Vite)
│   └── src/
│       ├── components/     # StartupForm, StartupGrid, EditModal
│       ├── services/api.js # Serviço de API
│       └── App.jsx
├── src/server.js           # Backend Express
├── migrations/             # Migrations do Knex
├── seeds/                  # Dados iniciais
├── docker-compose.yml      # Configuração do PostgreSQL
├── knexfile.js
└── package.json
```

## 📊 API

| Método | Rota | Descrição |
|---|---|---|
| GET | /startups | Lista todas as startups |
| POST | /startups | Cadastra uma nova startup |
| PUT | /startups/:id | Atualiza uma startup |
| DELETE | /startups/:id | Remove uma startup |

Exemplo:

```js
fetch('http://localhost:3000/startups', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    nome: 'AgroTech Solutions',
    especialidade: 'Drones Agrícolas',
    anoAbertura: 2023
  })
}).then(res => res.json()).then(console.log);
```

## 📈 Roadmap

- [ ] Autenticação de usuários
- [ ] Avaliações de startups
- [ ] Busca e filtros avançados
- [ ] Dashboard administrativo
- [ ] Testes automatizados (Jest, Cypress)
- [ ] CI/CD com GitHub Actions
- [ ] Documentação da API com Swagger

## 🤝 Como contribuir

1. Faça um fork do projeto
2. Crie uma branch: git checkout -b feature/nova-funcionalidade
3. Commit: git commit -m 'Adiciona nova funcionalidade'
4. Push: git push origin feature/nova-funcionalidade
5. Abra um Pull Request

## 👤 Autor

Prof. Miguelleme - [GitHub](https://github.com/ProfMiguelleme)
