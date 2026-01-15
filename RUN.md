# RUN

## Pré-requisitos

### Software Necessário
- **Java 17** ou superior
- **Maven 3.6+** ou superior
- **PostgreSQL 12+** instalado localmente
- **Node.js 18+** e npm/yarn
- **Git** (opcional)

### Verificar Instalações
```bash
java -version
mvn -version
psql --version
node --version
npm --version
```

---

## Instalação do PostgreSQL Local

### Windows
1. Baixar PostgreSQL do site oficial: https://www.postgresql.org/download/windows/
2. Executar o instalador
3. Durante a instalação:
   - Definir senha do usuário `postgres` (anotar para uso posterior)
   - Porta padrão: `5432`
   - Localização padrão: `C:\Program Files\PostgreSQL\<versão>`
4. Verificar instalação:
   ```bash
   psql -U postgres
   ```

### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

### macOS
```bash
brew install postgresql
brew services start postgresql
```

---

## Criação do Banco de Dados

### Opção 1: Via psql (Recomendado)
```bash
psql -U postgres
```

Dentro do psql:
```sql
CREATE DATABASE parking_system;
\q
```

### Opção 2: Via linha de comando
```bash
createdb -U postgres parking_system
```

### Verificar criação
```bash
psql -U postgres -l | grep parking_system
```

---

## Configuração do Backend

### 1. Configurar application.yml

O arquivo `backend/src/main/resources/application.yml` já está configurado com:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/parking_system
    username: postgres
    password: postgres  # ALTERAR CONFORME SUA SENHA
```

**⚠️ IMPORTANTE**: Alterar a senha no arquivo `application.yml` se necessário.

### 2. Compilar o projeto
```bash
cd backend
mvn clean install
```

### 3. Executar o backend
```bash
mvn spring-boot:run
```

Ou executar o JAR:
```bash
mvn package
java -jar target/parking-system-1.0.0.jar
```

### 4. Verificar se está rodando
Acessar: http://localhost:8081/api/auth/login

**Resposta esperada**: Erro 405 (Method Not Allowed) ou JSON de erro - significa que o servidor está rodando.

---

## Configuração do Frontend Electron

### 1. Instalar dependências
```bash
cd frontend
npm install
```

### 2. Configurar variável de ambiente (opcional)
Criar arquivo `.env` na raiz de `frontend/`:
```
VITE_API_URL=http://localhost:8081
```

### 3. Executar em modo desenvolvimento

#### Opção A: Apenas React (sem Electron)
```bash
npm run dev
```
Acessar: http://localhost:5173

#### Opção B: Com Electron
```bash
npm run electron:dev
```

### 4. Build para produção

#### Build do React
```bash
npm run build
```

#### Build do Electron
```bash
npm run electron:build
```

---

## Ordem de Execução

### 1. Iniciar PostgreSQL
```bash
# Windows (se não estiver como serviço)
pg_ctl -D "C:\Program Files\PostgreSQL\<versão>\data" start

# Linux
sudo systemctl start postgresql

# macOS
brew services start postgresql
```

### 2. Verificar PostgreSQL
```bash
psql -U postgres -c "SELECT version();"
```

### 3. Iniciar Backend
```bash
cd backend
mvn spring-boot:run
```

Aguardar mensagem: `Started ParkingSystemApplication`

### 4. Iniciar Frontend
```bash
cd frontend
npm run electron:dev
```

---

## Troubleshooting

### Erro: "Connection refused" no backend
- Verificar se PostgreSQL está rodando
- Verificar credenciais no `application.yml`
- Verificar se o banco `parking_system` existe

### Erro: "Port 8081 already in use"
- Alterar porta no `application.yml`:
  ```yaml
  server:
    port: 8082
  ```
- Atualizar `VITE_API_URL` no frontend

### Erro: "Cannot connect to API" no frontend
- Verificar se backend está rodando
- Verificar URL em `src/services/api.ts`
- Verificar CORS no `SecurityConfig.java`

### Erro: "Module not found" no Electron
- Executar `npm install` novamente
- Verificar se `electron` está instalado:
  ```bash
  npm list electron
  ```

### Erro: "JWT token invalid"
- Verificar se o token está sendo enviado no header
- Verificar configuração JWT no `application.yml`
- Limpar localStorage e fazer login novamente

---

## Dados de Teste

### Usuários Padrão
Após primeira execução, os seguintes usuários são criados automaticamente:

| Usuário | Senha | Role |
|---------|-------|------|
| admin | admin123 | ADMIN |
| operador | operador123 | OPERATOR |

### Configuração Padrão
- Total de vagas: 50
- Vagas para motos: 10
- Vagas grandes: 5
- Taxa por hora: R$ 10,00
- Taxa por fração (15min): R$ 3,00
- Taxa diária: R$ 50,00
- Taxa noturna: R$ 30,00

---

## Comandos Úteis

### Backend
```bash
# Limpar e recompilar
mvn clean install

# Executar testes
mvn test

# Ver logs detalhados
mvn spring-boot:run -Dspring-boot.run.arguments="--logging.level.com.parkingsystem=DEBUG"
```

### Frontend
```bash
# Limpar node_modules e reinstalar
rm -rf node_modules package-lock.json
npm install

# Verificar versões
npm list electron react

# Limpar cache do Vite
rm -rf dist .vite
```

### PostgreSQL
```bash
# Conectar ao banco
psql -U postgres -d parking_system

# Listar tabelas
\dt

# Ver estrutura de uma tabela
\d users

# Sair
\q
```

---

## Estrutura de Pastas

```
zer0/
├── backend/                    # Backend Spring Boot
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   └── resources/
│   │   └── test/
│   └── pom.xml
│
├── frontend/                   # Frontend Electron + React
│   ├── src/
│   ├── electron/
│   ├── public/
│   └── package.json
│
├── COMMITS.md
├── DATABASE_SCHEMA.md
├── DESENVOLVIMENTO.md
├── DIAGRAMA_CLASSES.md
├── PADROES_DE_PROJETO.md
├── RUN.md
└── SEQUENCE_DIAGRAMS.md
```

---

## Próximos Passos

1. ✅ Instalar PostgreSQL
2. ✅ Criar banco de dados
3. ✅ Configurar `application.yml`
4. ✅ Executar backend
5. ✅ Executar frontend
6. ✅ Fazer login com usuário padrão
7. ✅ Testar funcionalidades

