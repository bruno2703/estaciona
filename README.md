# Parking System - Sistema de Gestão de Estacionamento

Sistema desktop completo para gestão de estacionamento desenvolvido com Electron.js (frontend) e Spring Boot (backend), utilizando PostgreSQL como banco de dados.

## 🚀 Tecnologias

### Frontend
- **Electron.js** - Framework para aplicações desktop
- **React** - Biblioteca para construção de interfaces
- **TypeScript** - Tipagem estática
- **TailwindCSS** - Framework CSS utilitário
- **Axios** - Cliente HTTP para comunicação com API

### Backend
- **Java 17** - Linguagem de programação
- **Spring Boot 3.3.5** - Framework Java
- **Spring Security** - Segurança e autenticação
- **JWT** - Autenticação baseada em tokens
- **JPA/Hibernate** - Persistência de dados
- **PostgreSQL** - Banco de dados relacional

## 📁 Estrutura do Projeto

```
zer0/
├── backend/                    # Backend Spring Boot
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/parkingsystem/
│   │   │   │   ├── application/    # Controllers, DTOs, Services
│   │   │   │   ├── domain/          # Entidades, Repositórios, Padrões
│   │   │   │   └── infrastructure/  # Configurações, Security
│   │   │   └── resources/
│   │   └── test/
│   └── pom.xml
│
├── frontend/                   # Frontend Electron + React
│   ├── src/
│   │   ├── components/       # Componentes React
│   │   ├── contexts/        # Context API
│   │   ├── pages/           # Páginas da aplicação
│   │   ├── services/        # Serviços API
│   │   └── types/           # Tipos TypeScript
│   ├── electron/            # Código Electron
│   └── package.json
│
├── COMMITS.md                   # Histórico de commits
├── DATABASE_SCHEMA.md           # Esquema do banco de dados
├── DESENVOLVIMENTO.md           # Estrutura e divisão de responsabilidades
├── DIAGRAMA_CLASSES.md          # Diagrama de classes
├── PADROES_DE_PROJETO.md        # Documentação dos padrões
├── RUN.md                       # Instruções de instalação e execução
└── SEQUENCE_DIAGRAMS.md         # Diagramas de sequência
```

## 🎯 Funcionalidades

### Módulos Principais
- ✅ **Dashboard** - Visão geral do estacionamento
- ✅ **Entrada/Saída** - Registro de veículos
- ✅ **Visualização de Vagas** - Status das vagas em tempo real
- ✅ **Relatórios** - Relatórios diários e históricos
- ✅ **Logs** - Auditoria de ações do sistema
- ✅ **Configurações** - Configuração de preços e vagas
- ✅ **Usuários** - Gerenciamento de usuários (Admin/Operador)
- ✅ **Login** - Autenticação com JWT

## 🏗️ Arquitetura

### Padrões de Projeto Implementados
1. **State Pattern** - Gerenciamento de estados do veículo
2. **Strategy Pattern** - Estratégias de cálculo de preço
3. **Factory Pattern** - Criação de objetos complexos
4. **Facade Pattern** - Simplificação de operações complexas
5. **Template Method Pattern** - Processo padronizado de relatórios

### Clean Architecture
- **Domain Layer**: Entidades, repositórios, padrões de projeto
- **Application Layer**: Controllers, DTOs, serviços
- **Infrastructure Layer**: Configurações, segurança, persistência

## 📋 Pré-requisitos

- Java 17+
- Maven 3.6+
- PostgreSQL 12+
- Node.js 18+
- npm ou yarn

## 🚀 Como Executar

### 1. Configurar PostgreSQL
```bash
# Criar banco de dados
psql -U postgres
CREATE DATABASE parking_system;
\q
```

### 2. Configurar Backend
```bash
cd backend
# Editar application.yml com suas credenciais PostgreSQL
mvn clean install
mvn spring-boot:run
```

### 3. Configurar Frontend
```bash
cd frontend
npm install
npm run electron:dev
```

Para instruções detalhadas, consulte [RUN.md](RUN.md)

## 📚 Documentação

- [DESENVOLVIMENTO.md](DESENVOLVIMENTO.md) - Estrutura e divisão de responsabilidades
- [COMMITS.md](COMMITS.md) - Histórico de commits
- [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) - Esquema do banco de dados
- [RUN.md](RUN.md) - Instruções de instalação e execução
- [DIAGRAMA_CLASSES.md](DIAGRAMA_CLASSES.md) - Diagrama de classes
- [SEQUENCE_DIAGRAMS.md](SEQUENCE_DIAGRAMS.md) - Diagramas de sequência
- [PADROES_DE_PROJETO.md](PADROES_DE_PROJETO.md) - Documentação dos padrões

## 👥 Desenvolvedores

### DEV 1 - LEVI (Fluxo Operacional)
- Entrada e Saída de Veículos
- Visualização de Vagas
- Cálculo de Cobrança
- Emissão de Comprovantes

### DEV 2 - BRUNO (Administração)
- Usuários e Login
- Configurações
- Logs
- Relatórios
- Dashboard
- Caixa e fluxo financeiro

## 🔐 Credenciais Padrão

| Usuário | Senha | Role |
|---------|-------|------|
| admin | admin123 | ADMIN |
| operador | operador123 | OPERATOR |

## 📝 Licença

Este projeto foi desenvolvido para fins educacionais.


