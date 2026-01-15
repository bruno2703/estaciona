# COMMITS

## Commits do LEVI (DEV 1)

### Infraestrutura Base
```
feat(backend): criar estrutura base do projeto Spring Boot
feat(backend): configurar PostgreSQL e JPA
feat(backend): criar entidades Vehicle e ParkingSlot
feat(backend): criar repositórios JPA para Vehicle e ParkingSlot
```

### Padrões de Projeto - LEVI
```
feat(backend): implementar padrão State para estados do veículo
feat(backend): criar VehicleState, ParkedState e ExitedState
feat(backend): implementar VehicleStateContext
feat(backend): implementar padrão Strategy para cálculo de preços
feat(backend): criar PricingStrategy e estratégias (Daily, Overnight, Regular)
feat(backend): implementar PricingStrategyFactory
feat(backend): implementar padrão Factory para criação de objetos
feat(backend): criar VehicleFactory e SlotFactory
feat(backend): implementar padrão Facade para operações de estacionamento
feat(backend): criar ParkingFacade com métodos registerEntry e registerExit
```

### Controllers e Serviços - LEVI
```
feat(backend): criar VehicleController com endpoints REST
feat(backend): criar ParkingSlotController com endpoints REST
feat(backend): criar PricingController para cálculo de valores
feat(backend): integrar ParkingFacade nos controllers
```

### Frontend Electron - LEVI
```
feat(frontend): configurar estrutura Electron.js
feat(frontend): criar electron/main.ts e electron/preload.ts
feat(frontend): atualizar package.json com dependências Electron
feat(frontend): criar camada de serviços API (parkingService.ts)
feat(frontend): adaptar ParkingContext para usar API client
feat(frontend): atualizar EntradaSaida.tsx para usar serviços API
```

---

## Commits do BRUNO (DEV 2)

### Infraestrutura Base
```
feat(backend): criar entidades User, AuditLog e FinancialTransaction
feat(backend): criar entidade ParkingConfig com PricingConfig
feat(backend): criar repositórios para User, AuditLog, FinancialTransaction e ParkingConfig
```

### Segurança
```
feat(backend): configurar Spring Security com JWT
feat(backend): criar JwtTokenProvider para geração e validação de tokens
feat(backend): criar JwtAuthenticationFilter
feat(backend): criar CustomUserDetailsService
feat(backend): implementar SecurityConfig com CORS
```

### Padrões de Projeto - BRUNO
```
feat(backend): implementar padrão Template Method para relatórios
feat(backend): criar ReportTemplate e DailyReportTemplate
feat(backend): aplicar Factory pattern na criação de usuários
```

### Controllers e Serviços - BRUNO
```
feat(backend): criar AuthController com endpoints de login e registro
feat(backend): criar AuthService com lógica de autenticação
feat(backend): criar UserController com CRUD de usuários
feat(backend): criar ConfigController para gerenciar configurações
feat(backend): criar AuditLogController para logs de auditoria
feat(backend): criar StatsController para estatísticas do dashboard
feat(backend): criar ReportController usando Template Method
feat(backend): criar DataInitializer para dados iniciais
```

### Frontend Electron - BRUNO
```
feat(frontend): criar authService.ts para autenticação
feat(frontend): criar userService.ts para gerenciamento de usuários
feat(frontend): adaptar AuthContext para usar API client
feat(frontend): atualizar Login.tsx para usar authService
feat(frontend): atualizar Dashboard.tsx para usar API
feat(frontend): atualizar Relatorios.tsx para usar API
feat(frontend): atualizar Logs.tsx para usar API
feat(frontend): atualizar Configuracoes.tsx para usar API
```

### DTOs e Validações
```
feat(backend): criar DTOs para requests e responses
feat(backend): adicionar validações com Bean Validation
feat(backend): criar LoginRequest, LoginResponse, CreateVehicleRequest
feat(backend): criar UpdateConfigRequest, StatsResponse
```

### Integração e Ajustes
```
fix(backend): corrigir mapeamento de relacionamentos JPA
fix(backend): ajustar VehicleController para usar UserRepository
fix(frontend): corrigir tipos TypeScript nos serviços
fix(frontend): ajustar Dashboard para lidar com Promises
refactor(backend): melhorar tratamento de exceções
refactor(backend): padronizar respostas de erro
```

### Documentação
```
docs: criar DESENVOLVIMENTO.md
docs: criar COMMITS.md
docs: criar DATABASE_SCHEMA.md
docs: criar RUN.md
docs: criar DIAGRAMA_CLASSES.md
docs: criar SEQUENCE_DIAGRAMS.md
docs: criar PADROES_DE_PROJETO.md
```

---

## Convenção de Commits

Seguindo Conventional Commits:

- **feat**: Nova funcionalidade
- **fix**: Correção de bug
- **refactor**: Refatoração de código
- **docs**: Documentação
- **style**: Formatação, ponto e vírgula faltando, etc
- **test**: Adicionar testes
- **chore**: Manutenção

Formato: `tipo(escopo): descrição`

Exemplos:
- `feat(backend): implementar padrão State`
- `fix(frontend): corrigir autenticação no AuthContext`
- `refactor(backend): melhorar ParkingFacade`


