# SEQUENCE DIAGRAMS

## Diagrama 1: Fluxo de Entrada de Veículo

```mermaid
sequenceDiagram
    participant Frontend
    participant VehicleController
    participant ParkingFacade
    participant VehicleStateContext
    participant VehicleRepository
    participant SlotRepository
    participant VehicleFactory
    participant AuditLogRepository
    participant User

    Frontend->>VehicleController: POST /api/vehicles<br/>(CreateVehicleRequest)
    VehicleController->>User: Obter usuário autenticado
    User-->>VehicleController: User object
    
    VehicleController->>ParkingFacade: registerEntry(plate, model, color, type, driverName, user)
    
    ParkingFacade->>VehicleRepository: findByPlateAndExitTimeIsNull(plate)
    VehicleRepository-->>ParkingFacade: Optional<Vehicle>
    
    alt Veículo já estacionado
        ParkingFacade-->>VehicleController: throw IllegalStateException
        VehicleController-->>Frontend: 400 Bad Request
    else Veículo não encontrado
        ParkingFacade->>ParkingFacade: getConfig()
        ParkingFacade->>SlotRepository: findAvailableByType(slotType)
        SlotRepository-->>ParkingFacade: List<ParkingSlot>
        
        alt Nenhuma vaga disponível
            ParkingFacade-->>VehicleController: throw IllegalStateException
            VehicleController-->>Frontend: 400 Bad Request
        else Vaga disponível encontrada
            ParkingFacade->>VehicleFactory: createVehicle(plate, model, color, type, driverName)
            VehicleFactory-->>ParkingFacade: Vehicle (com entryTime)
            
            ParkingFacade->>ParkingFacade: vehicle.setSlot(slot)
            ParkingFacade->>VehicleRepository: save(vehicle)
            VehicleRepository-->>ParkingFacade: Vehicle (salvo)
            
            ParkingFacade->>AuditLogRepository: save(new AuditLog(user, "ENTRADA", details))
            AuditLogRepository-->>ParkingFacade: AuditLog
            
            ParkingFacade-->>VehicleController: Vehicle (criado)
            VehicleController-->>Frontend: 200 OK (Vehicle)
        end
    end
```

---

## Diagrama 2: Fluxo de Saída + Cálculo + Registro Financeiro

```mermaid
sequenceDiagram
    participant Frontend
    participant VehicleController
    participant ParkingFacade
    participant VehicleStateContext
    participant VehicleRepository
    participant SlotRepository
    participant PricingStrategyFactory
    participant PricingStrategy
    participant PricingContext
    participant FinancialTransactionRepository
    participant AuditLogRepository
    participant User

    Frontend->>VehicleController: POST /api/vehicles/{id}/exit
    VehicleController->>User: Obter usuário autenticado
    User-->>VehicleController: User object
    
    VehicleController->>ParkingFacade: registerExit(vehicleId, user)
    
    ParkingFacade->>VehicleRepository: findById(vehicleId)
    VehicleRepository-->>ParkingFacade: Optional<Vehicle>
    
    alt Veículo não encontrado
        ParkingFacade-->>VehicleController: throw IllegalArgumentException
        VehicleController-->>Frontend: 404 Not Found
    else Veículo encontrado
        ParkingFacade->>VehicleStateContext: new VehicleStateContext(vehicle)
        VehicleStateContext->>VehicleStateContext: Determinar estado atual
        VehicleStateContext-->>ParkingFacade: VehicleStateContext
        
        ParkingFacade->>VehicleStateContext: canExit()
        VehicleStateContext->>VehicleStateContext: currentState.canExit()
        VehicleStateContext-->>ParkingFacade: boolean
        
        alt Não pode sair
            ParkingFacade-->>VehicleController: throw IllegalStateException
            VehicleController-->>Frontend: 400 Bad Request
        else Pode sair
            ParkingFacade->>ParkingFacade: exitTime = LocalDateTime.now()
            ParkingFacade->>ParkingFacade: vehicle.setExitTime(exitTime)
            
            ParkingFacade->>ParkingFacade: getConfig()
            ParkingFacade->>PricingContext: new PricingContext(config.getPricing())
            PricingContext-->>ParkingFacade: PricingContext
            
            ParkingFacade->>PricingStrategyFactory: getStrategy(entryTime, exitTime, pricingContext)
            
            PricingStrategyFactory->>DailyPricingStrategy: applies(entryTime, exitTime, context)
            DailyPricingStrategy-->>PricingStrategyFactory: boolean
            
            alt Aplica estratégia diária
                PricingStrategyFactory-->>ParkingFacade: DailyPricingStrategy
            else
                PricingStrategyFactory->>OvernightPricingStrategy: applies(entryTime, exitTime, context)
                OvernightPricingStrategy-->>PricingStrategyFactory: boolean
                
                alt Aplica estratégia noturna
                    PricingStrategyFactory-->>ParkingFacade: OvernightPricingStrategy
                else
                    PricingStrategyFactory-->>ParkingFacade: RegularPricingStrategy
                end
            end
            
            ParkingFacade->>PricingStrategy: calculate(entryTime, exitTime, pricingContext)
            PricingStrategy->>PricingStrategy: Calcular valor baseado na estratégia
            PricingStrategy-->>ParkingFacade: BigDecimal (amount)
            
            ParkingFacade->>ParkingFacade: vehicle.setTotalAmount(amount)
            
            ParkingFacade->>VehicleRepository: save(vehicle)
            VehicleRepository-->>ParkingFacade: Vehicle (atualizado)
            
            ParkingFacade->>FinancialTransactionRepository: save(new FinancialTransaction(...))
            Note over FinancialTransactionRepository: type = EXIT_PAYMENT<br/>amount = calculated amount<br/>vehicle = vehicle<br/>user = user
            FinancialTransactionRepository-->>ParkingFacade: FinancialTransaction
            
            ParkingFacade->>AuditLogRepository: save(new AuditLog(user, "SAÍDA", details))
            AuditLogRepository-->>ParkingFacade: AuditLog
            
            ParkingFacade->>VehicleStateContext: setState(new ExitedState())
            VehicleStateContext-->>ParkingFacade: void
            
            ParkingFacade-->>VehicleController: Vehicle (com exitTime e totalAmount)
            VehicleController-->>Frontend: 200 OK (Vehicle)
        end
    end
```

---

## Observações dos Diagramas

### Diagrama 1 - Entrada de Veículo
1. **Validação**: Verifica se veículo já está estacionado
2. **Factory Pattern**: Usa `VehicleFactory` para criar veículo com timestamp automático
3. **State Pattern**: Cria `VehicleStateContext` com estado `ParkedState`
4. **Auditoria**: Registra log de entrada automaticamente

### Diagrama 2 - Saída de Veículo
1. **State Pattern**: Verifica estado atual do veículo antes de permitir saída
2. **Strategy Pattern**: Seleciona estratégia de cálculo dinamicamente
3. **Cálculo de Preço**: Usa estratégia selecionada para calcular valor
4. **Transação Financeira**: Registra pagamento automaticamente
5. **Liberação de Vaga**: Libera vaga ocupada pelo veículo
6. **Auditoria**: Registra log de saída com valor calculado

### Padrões Evidenciados
- **State**: Controle de estados do veículo
- **Strategy**: Seleção dinâmica de estratégia de cálculo
- **Factory**: Criação de objetos (veículo, transação, log)
- **Facade**: Simplificação da operação complexa de saída


