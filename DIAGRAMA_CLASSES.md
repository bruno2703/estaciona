# DIAGRAMA DE CLASSES

## Diagrama Completo em Mermaid

```mermaid
classDiagram
    %% Entidades
    class User {
        -UUID id
        -String username
        -String password
        -String name
        -UserRole role
        -Boolean active
    }
    
    class Vehicle {
        -UUID id
        -String plate
        -String model
        -String color
        -VehicleType type
        -String driverName
        -LocalDateTime entryTime
        -LocalDateTime exitTime
        -BigDecimal totalAmount
        -ParkingSlot slot
        +getSlotId() UUID
    }
    
    class ParkingSlot {
        -UUID id
        -Integer number
        -SlotType type
        -Boolean active
        -List~Vehicle~ vehicles
        +isOccupied() boolean
        +getVehicleId() UUID
    }
    
    class ParkingConfig {
        -Long id
        -Integer totalSlots
        -Integer motoSlots
        -Integer largeSlots
        -PricingConfig pricing
    }
    
    class PricingConfig {
        -BigDecimal hourlyRate
        -BigDecimal fractionRate
        -Integer fractionMinutes
        -BigDecimal dailyRate
        -BigDecimal overnightRate
        -Integer overnightStartHour
        -Integer overnightEndHour
    }
    
    class AuditLog {
        -UUID id
        -LocalDateTime timestamp
        -User user
        -String action
        -String details
    }
    
    class FinancialTransaction {
        -UUID id
        -LocalDateTime timestamp
        -TransactionType type
        -BigDecimal amount
        -String description
        -Vehicle vehicle
        -User user
    }
    
    %% Padrão State
    class VehicleState {
        <<interface>>
        +handleEntry(Vehicle)
        +handleExit(Vehicle)
        +canExit() boolean
        +getStateName() String
    }
    
    class ParkedState {
        +handleEntry(Vehicle)
        +handleExit(Vehicle)
        +canExit() boolean
        +getStateName() String
    }
    
    class ExitedState {
        +handleEntry(Vehicle)
        +handleExit(Vehicle)
        +canExit() boolean
        +getStateName() String
    }
    
    class VehicleStateContext {
        -VehicleState currentState
        +setState(VehicleState)
        +getCurrentState() VehicleState
        +handleEntry(Vehicle)
        +handleExit(Vehicle)
        +canExit() boolean
    }
    
    %% Padrão Strategy
    class PricingStrategy {
        <<interface>>
        +calculate(LocalDateTime, LocalDateTime, PricingContext) BigDecimal
        +applies(LocalDateTime, LocalDateTime, PricingContext) boolean
    }
    
    class DailyPricingStrategy {
        +calculate(...) BigDecimal
        +applies(...) boolean
    }
    
    class OvernightPricingStrategy {
        +calculate(...) BigDecimal
        +applies(...) boolean
    }
    
    class RegularPricingStrategy {
        +calculate(...) BigDecimal
        +applies(...) boolean
    }
    
    class PricingContext {
        -BigDecimal hourlyRate
        -BigDecimal fractionRate
        -Integer fractionMinutes
        -BigDecimal dailyRate
        -BigDecimal overnightRate
        -Integer overnightStartHour
        -Integer overnightEndHour
    }
    
    class PricingStrategyFactory {
        <<static>>
        +getStrategy(...) PricingStrategy
    }
    
    %% Padrão Factory
    class VehicleFactory {
        <<static>>
        +createVehicle(...) Vehicle
    }
    
    class SlotFactory {
        <<static>>
        +createSlots(int, int, int) List~ParkingSlot~
        +createSlot(int, SlotType) ParkingSlot
    }
    
    %% Padrão Facade
    class ParkingFacade {
        -VehicleRepository vehicleRepository
        -ParkingSlotRepository slotRepository
        -ParkingConfigRepository configRepository
        -AuditLogRepository auditLogRepository
        -FinancialTransactionRepository transactionRepository
        +registerEntry(...) Vehicle
        +registerExit(UUID, User) Vehicle
    }
    
    %% Padrão Template Method
    class ReportTemplate {
        <<abstract>>
        #fetchVehicles(...) List~Vehicle~
        #processData(List~Vehicle~) ReportData
        #formatReport(ReportData) ReportData
        +generateReport(...) ReportData
    }
    
    class DailyReportTemplate {
        -VehicleRepository vehicleRepository
        #fetchVehicles(...) List~Vehicle~
        #processData(...) ReportData
    }
    
    %% Repositórios
    class UserRepository {
        <<interface>>
        +findByUsername(String) Optional~User~
        +existsByUsername(String) boolean
    }
    
    class VehicleRepository {
        <<interface>>
        +findByPlateAndExitTimeIsNull(String) Optional~Vehicle~
        +findActiveVehicles() List~Vehicle~
        +findByDateRange(...) List~Vehicle~
    }
    
    class ParkingSlotRepository {
        <<interface>>
        +findByNumber(Integer) Optional~ParkingSlot~
        +findAvailableSlots() List~ParkingSlot~
        +findOccupiedSlots() List~ParkingSlot~
        +findByType(SlotType) List~ParkingSlot~
        +findAvailableByType(SlotType) List~ParkingSlot~
    }
    
    class ParkingConfigRepository {
        <<interface>>
    }
    
    class AuditLogRepository {
        <<interface>>
        +findAllByOrderByTimestampDesc(Pageable) Page~AuditLog~
    }
    
    class FinancialTransactionRepository {
        <<interface>>
        +sumRevenueByDateRange(...) Double
        +findByTimestampBetween(...) List~FinancialTransaction~
    }
    
    %% Serviços
    class AuthService {
        -UserRepository userRepository
        -PasswordEncoder passwordEncoder
        -JwtTokenProvider jwtTokenProvider
        +login(LoginRequest) LoginResponse
        +getCurrentUser(String) User
        +register(...) User
    }
    
    %% Controllers
    class AuthController {
        -AuthService authService
        +login(LoginRequest) ResponseEntity~LoginResponse~
        +getCurrentUser(Authentication) ResponseEntity~User~
        +register(RegisterRequest) ResponseEntity~User~
    }
    
    class VehicleController {
        -VehicleRepository vehicleRepository
        -ParkingFacade parkingFacade
        -UserRepository userRepository
        +getAllVehicles() ResponseEntity~List~Vehicle~~
        +getActiveVehicles() ResponseEntity~List~Vehicle~~
        +createVehicle(...) ResponseEntity~Vehicle~
        +exitVehicle(UUID, Authentication) ResponseEntity~Vehicle~
    }
    
    class ParkingSlotController {
        -ParkingSlotRepository slotRepository
        +getAllSlots() ResponseEntity~List~ParkingSlot~~
        +getAvailableSlots() ResponseEntity~List~ParkingSlot~~
        +getOccupiedSlots() ResponseEntity~List~ParkingSlot~~
    }
    
    class ConfigController {
        -ParkingConfigRepository configRepository
        -ParkingSlotRepository slotRepository
        +getConfig() ResponseEntity~ParkingConfig~
        +updateConfig(UpdateConfigRequest) ResponseEntity~ParkingConfig~
    }
    
    class PricingController {
        -ParkingConfigRepository configRepository
        +calculateAmount(CalculateAmountRequest) ResponseEntity~Map~
    }
    
    class StatsController {
        -VehicleRepository vehicleRepository
        -ParkingSlotRepository slotRepository
        -ParkingConfigRepository configRepository
        -FinancialTransactionRepository transactionRepository
        +getTodayStats() ResponseEntity~StatsResponse~
    }
    
    class ReportController {
        -DailyReportTemplate dailyReportTemplate
        +getDailyReport(LocalDate) ResponseEntity~Map~
    }
    
    %% Relacionamentos
    User "1" --> "*" AuditLog : cria
    User "1" --> "*" FinancialTransaction : realiza
    Vehicle "1" --> "0..1" ParkingSlot : ocupa
    Vehicle "1" --> "*" FinancialTransaction : gera
    ParkingConfig "1" --> "1" PricingConfig : contém
    
    VehicleStateContext --> VehicleState : usa
    ParkedState ..|> VehicleState : implementa
    ExitedState ..|> VehicleState : implementa
    
    PricingStrategyFactory --> PricingStrategy : cria
    DailyPricingStrategy ..|> PricingStrategy : implementa
    OvernightPricingStrategy ..|> PricingStrategy : implementa
    RegularPricingStrategy ..|> PricingStrategy : implementa
    PricingStrategy --> PricingContext : usa
    
    VehicleFactory --> Vehicle : cria
    SlotFactory --> ParkingSlot : cria
    
    ParkingFacade --> VehicleRepository : usa
    ParkingFacade --> ParkingSlotRepository : usa
    ParkingFacade --> ParkingConfigRepository : usa
    ParkingFacade --> AuditLogRepository : usa
    ParkingFacade --> FinancialTransactionRepository : usa
    ParkingFacade --> VehicleStateContext : usa
    ParkingFacade --> PricingStrategyFactory : usa
    ParkingFacade --> VehicleFactory : usa
    
    DailyReportTemplate --|> ReportTemplate : estende
    DailyReportTemplate --> VehicleRepository : usa
    
    AuthService --> UserRepository : usa
    AuthService --> JwtTokenProvider : usa
    
    AuthController --> AuthService : usa
    VehicleController --> ParkingFacade : usa
    VehicleController --> VehicleRepository : usa
    PricingController --> PricingStrategyFactory : usa
    ReportController --> DailyReportTemplate : usa
    StatsController --> VehicleRepository : usa
    StatsController --> FinancialTransactionRepository : usa
```

## Legenda de Padrões

### 🔵 State Pattern
- `VehicleState` (interface)
- `ParkedState` (concrete state)
- `ExitedState` (concrete state)
- `VehicleStateContext` (context)

### 🟢 Strategy Pattern
- `PricingStrategy` (interface)
- `DailyPricingStrategy`, `OvernightPricingStrategy`, `RegularPricingStrategy` (concrete strategies)
- `PricingStrategyFactory` (factory para estratégias)
- `PricingContext` (context)

### 🟡 Factory Pattern
- `VehicleFactory` (factory para veículos)
- `SlotFactory` (factory para vagas)
- `PricingStrategyFactory` (factory para estratégias)

### 🟠 Facade Pattern
- `ParkingFacade` (facade para operações complexas de estacionamento)

### 🔴 Template Method Pattern
- `ReportTemplate` (abstract class)
- `DailyReportTemplate` (concrete implementation)

## Observações

1. **State Pattern**: Gerencia estados do veículo (estacionado/saído) através de `VehicleStateContext`
2. **Strategy Pattern**: Seleciona estratégia de cálculo de preço dinamicamente baseado em condições
3. **Factory Pattern**: Centraliza criação de objetos complexos (veículos, vagas, estratégias)
4. **Facade Pattern**: Simplifica interface para operações complexas de entrada/saída
5. **Template Method**: Define esqueleto de algoritmo para geração de relatórios


