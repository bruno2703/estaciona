# DESENVOLVIMENTO

## Estrutura do Projeto

### Frontend (Electron + React)
- **Localização**: `frontend/`
- **Tecnologias**: Electron.js, React, TypeScript, TailwindCSS, Axios

### Backend (Spring Boot)
- **Localização**: `backend/`
- **Tecnologias**: Java 17, Spring Boot 3.3.5, PostgreSQL, JWT

---

## Divisão de Responsabilidades

### DEV 1 – LEVI (Fluxo Operacional)

#### Módulos Responsáveis:
1. **Entrada e Saída de Veículos**
2. **Visualização de Vagas**
3. **Cálculo de Cobrança**
4. **Emissão de Comprovantes**
5. **Integração Frontend Electron**

#### Arquivos do LEVI:

##### Frontend:
- `frontend/src/pages/EntradaSaida.tsx` - Interface de entrada/saída
- `frontend/src/services/parkingService.ts` - Serviços de estacionamento
- `frontend/src/contexts/ParkingContext.tsx` - Contexto de estacionamento (adaptado)

##### Backend:
- `backend/src/main/java/com/parkingsystem/domain/entity/Vehicle.java` - Entidade Veículo
- `backend/src/main/java/com/parkingsystem/domain/entity/ParkingSlot.java` - Entidade Vaga
- `backend/src/main/java/com/parkingsystem/domain/repository/VehicleRepository.java` - Repositório de Veículos
- `backend/src/main/java/com/parkingsystem/domain/repository/ParkingSlotRepository.java` - Repositório de Vagas
- `backend/src/main/java/com/parkingsystem/application/controller/VehicleController.java` - Controller REST de Veículos
- `backend/src/main/java/com/parkingsystem/application/controller/ParkingSlotController.java` - Controller REST de Vagas
- `backend/src/main/java/com/parkingsystem/application/controller/PricingController.java` - Controller de Cálculo de Preços
- `backend/src/main/java/com/parkingsystem/domain/pattern/facade/ParkingFacade.java` - Facade para operações de estacionamento
- `backend/src/main/java/com/parkingsystem/domain/pattern/state/VehicleState.java` - Interface State
- `backend/src/main/java/com/parkingsystem/domain/pattern/state/ParkedState.java` - Estado Estacionado
- `backend/src/main/java/com/parkingsystem/domain/pattern/state/ExitedState.java` - Estado Saído
- `backend/src/main/java/com/parkingsystem/domain/pattern/state/VehicleStateContext.java` - Contexto State
- `backend/src/main/java/com/parkingsystem/domain/pattern/strategy/PricingStrategy.java` - Interface Strategy
- `backend/src/main/java/com/parkingsystem/domain/pattern/strategy/DailyPricingStrategy.java` - Estratégia Diária
- `backend/src/main/java/com/parkingsystem/domain/pattern/strategy/OvernightPricingStrategy.java` - Estratégia Noturna
- `backend/src/main/java/com/parkingsystem/domain/pattern/strategy/RegularPricingStrategy.java` - Estratégia Regular
- `backend/src/main/java/com/parkingsystem/domain/pattern/strategy/PricingStrategyFactory.java` - Factory de Estratégias
- `backend/src/main/java/com/parkingsystem/domain/pattern/factory/VehicleFactory.java` - Factory de Veículos
- `backend/src/main/java/com/parkingsystem/domain/pattern/factory/SlotFactory.java` - Factory de Vagas

#### Padrões Aplicados:
- **State**: Gerenciamento de estados do veículo (estacionado/saído)
- **Strategy**: Estratégias de cálculo de preço (diária, noturna, regular)
- **Factory**: Criação de veículos e vagas
- **Facade**: Simplificação de operações complexas de entrada/saída
- **Template Method**: Processo padronizado de relatórios

---

### DEV 2 – BRUNO (Administração)

#### Módulos Responsáveis:
1. **Usuários e Login**
2. **Configurações**
3. **Logs**
4. **Relatórios**
5. **Dashboard (métricas e consolidação)**
6. **Caixa e fluxo financeiro**

#### Arquivos do BRUNO:

##### Frontend:
- `frontend/src/pages/Login.tsx` - Tela de login
- `frontend/src/pages/Dashboard.tsx` - Dashboard principal
- `frontend/src/pages/Relatorios.tsx` - Relatórios
- `frontend/src/pages/Logs.tsx` - Logs do sistema
- `frontend/src/pages/Configuracoes.tsx` - Configurações
- `frontend/src/services/authService.ts` - Serviços de autenticação
- `frontend/src/services/userService.ts` - Serviços de usuários
- `frontend/src/contexts/AuthContext.tsx` - Contexto de autenticação (adaptado)

##### Backend:
- `backend/src/main/java/com/parkingsystem/domain/entity/User.java` - Entidade Usuário
- `backend/src/main/java/com/parkingsystem/domain/entity/AuditLog.java` - Entidade Log de Auditoria
- `backend/src/main/java/com/parkingsystem/domain/entity/FinancialTransaction.java` - Entidade Transação Financeira
- `backend/src/main/java/com/parkingsystem/domain/entity/ParkingConfig.java` - Entidade Configuração
- `backend/src/main/java/com/parkingsystem/domain/repository/UserRepository.java` - Repositório de Usuários
- `backend/src/main/java/com/parkingsystem/domain/repository/AuditLogRepository.java` - Repositório de Logs
- `backend/src/main/java/com/parkingsystem/domain/repository/FinancialTransactionRepository.java` - Repositório de Transações
- `backend/src/main/java/com/parkingsystem/domain/repository/ParkingConfigRepository.java` - Repositório de Configurações
- `backend/src/main/java/com/parkingsystem/application/controller/AuthController.java` - Controller de Autenticação
- `backend/src/main/java/com/parkingsystem/application/controller/UserController.java` - Controller de Usuários
- `backend/src/main/java/com/parkingsystem/application/controller/ConfigController.java` - Controller de Configurações
- `backend/src/main/java/com/parkingsystem/application/controller/AuditLogController.java` - Controller de Logs
- `backend/src/main/java/com/parkingsystem/application/controller/StatsController.java` - Controller de Estatísticas
- `backend/src/main/java/com/parkingsystem/application/controller/ReportController.java` - Controller de Relatórios
- `backend/src/main/java/com/parkingsystem/application/service/AuthService.java` - Serviço de Autenticação
- `backend/src/main/java/com/parkingsystem/domain/pattern/template/ReportTemplate.java` - Template Method para Relatórios
- `backend/src/main/java/com/parkingsystem/domain/pattern/template/DailyReportTemplate.java` - Template de Relatório Diário
- `backend/src/main/java/com/parkingsystem/infrastructure/security/SecurityConfig.java` - Configuração de Segurança
- `backend/src/main/java/com/parkingsystem/infrastructure/security/JwtTokenProvider.java` - Provedor JWT
- `backend/src/main/java/com/parkingsystem/infrastructure/security/JwtAuthenticationFilter.java` - Filtro de Autenticação
- `backend/src/main/java/com/parkingsystem/infrastructure/security/CustomUserDetailsService.java` - Serviço de Detalhes do Usuário

#### Padrões Aplicados:
- **Strategy**: Estratégias de geração de relatórios
- **Factory**: Criação de usuários e configurações
- **Facade**: Simplificação de operações administrativas
- **Template Method**: Processo padronizado de geração de relatórios

---

## Ordem de Implementação

### Fase 1: Infraestrutura Base
1. Configuração do projeto Spring Boot
2. Configuração do PostgreSQL
3. Entidades JPA básicas
4. Repositórios JPA
5. Configuração de segurança básica

### Fase 2: Padrões de Projeto
1. Implementação do padrão State (estados do veículo)
2. Implementação do padrão Strategy (cálculo de preços)
3. Implementação do padrão Factory (criação de objetos)
4. Implementação do padrão Facade (operações complexas)
5. Implementação do padrão Template Method (relatórios)

### Fase 3: Serviços e Controllers
1. Serviços de autenticação
2. Controllers REST
3. Integração com padrões implementados

### Fase 4: Frontend Electron
1. Configuração do Electron
2. Adaptação dos contextos React
3. Criação da camada de serviços API
4. Integração com backend

### Fase 5: Testes e Ajustes
1. Testes de integração
2. Ajustes finais
3. Documentação

---

## O que cada arquivo implementa

### Entidades (Domain Layer)
- **Vehicle.java**: Representa um veículo estacionado
- **ParkingSlot.java**: Representa uma vaga de estacionamento
- **User.java**: Representa um usuário do sistema
- **ParkingConfig.java**: Configurações do estacionamento
- **AuditLog.java**: Logs de auditoria
- **FinancialTransaction.java**: Transações financeiras

### Padrões de Projeto
- **State**: Gerencia estados do veículo (estacionado/saído)
- **Strategy**: Calcula preços usando diferentes estratégias
- **Factory**: Cria objetos complexos (veículos, vagas)
- **Facade**: Simplifica operações de entrada/saída
- **Template Method**: Padroniza geração de relatórios

### Controllers (Application Layer)
- **VehicleController**: Endpoints para gerenciar veículos
- **ParkingSlotController**: Endpoints para gerenciar vagas
- **AuthController**: Autenticação e autorização
- **ConfigController**: Configurações do sistema
- **StatsController**: Estatísticas e métricas
- **ReportController**: Relatórios

### Serviços (Application Layer)
- **AuthService**: Lógica de autenticação
- **ParkingFacade**: Facade para operações de estacionamento

### Infraestrutura
- **SecurityConfig**: Configuração Spring Security
- **JwtTokenProvider**: Geração e validação de tokens JWT
- **DataInitializer**: Inicialização de dados padrão


