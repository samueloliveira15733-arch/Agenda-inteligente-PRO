# Instrções Copilot - Agenda Inteligente Pro

## Visão Geral
Sistema web profissional para gerenciamento de manutenção e serviços recorrentes para empresas.

## Stack Tecnológico
- **Frontend**: Next.js 14+ com React, Tailwind CSS, Recharts
- **Backend**: Node.js + Express.js
- **Banco de Dados**: PostgreSQL
- **Autenticação**: JWT
- **Mapas**: Leaflet.js
- **Testes**: Jest, React Testing Library

## Estrutura do Projeto
```
.
├── backend/           # API Node.js/Express
├── frontend/          # Aplicação Next.js
├── docs/             # Documentação
└── README.md
```

## Convenções
- Nomes de arquivos em kebab-case
- Componentes React em PascalCase
- Variáveis e funções em camelCase
- Banco de dados: snake_case para colunas
- APIs REST com status HTTP apropriados
- Tratamento de erros consistente

## Dependências Principais

### Backend
- express, cors, dotenv, sequelize, pg, bcrypt, jsonwebtoken

### Frontend
- next, react, tailwind-css, recharts, leaflet, axios

## Variáveis de Ambiente
- `DATABASE_URL`: Conexão PostgreSQL
- `JWT_SECRET`: Chave JWT
- `NODE_ENV`: development/production
- `API_URL`: URL da API

## Próximos Passos
1. Configurar backend com Express
2. Configurar frontend com Next.js
3. Criar schema do banco de dados
4. Implementar autenticação
