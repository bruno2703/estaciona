# PADRÕES DE PROJETO

## 1. STATE PATTERN

### Problema Existente
O sistema precisa gerenciar diferentes estados de um veículo (estacionado, saído) e garantir que operações sejam executadas apenas quando o estado permitir. Sem um padrão adequado, a lógica de validação de estados ficaria espalhada pelo código, dificultando manutenção e extensão.

### Onde Foi Aplicado
- **Package**: `com.parkingsystem.domain.pattern.state`
- **Classes**:
  - `VehicleState` (interface)
  - `ParkedState` (estado estacionado)
  - `ExitedState` (estado saído)
  - `VehicleStateContext` (contexto que gerencia o estado)

### Por Que Foi Escolhido
O padrão State permite encapsular comportamentos específicos de cada estado em classes separadas, facilitando a adição de novos estados no futuro (ex: "reservado", "em manutenção"). Além disso, centraliza a lógica de transição de estados e validações.

### Como Resolve o Problema
1. **Encapsulamento**: Cada estado tem sua própria classe com comportamentos específicos
2. **Validação Centralizada**: O contexto verifica se operações são permitidas antes de executá-las
3. **Extensibilidade**: Novos estados podem ser adicionados sem modificar código existente
4. **Uso no Facade**: O `ParkingFacade` usa `VehicleStateContext` para validar operações de entrada/saída

### Consequências Arquiteturais
- ✅ **Vantagens**:
  - Código mais organizado e fácil de entender
  - Facilita testes unitários por estado
  - Reduz acoplamento entre componentes
- ⚠️ **Desvantagens**:
  - Pode aumentar número de classes no sistema
  - Requer conhecimento do padrão para novos desenvolvedores

---

## 2. STRATEGY PATTERN

### Problema Existente
O cálculo de preços de estacionamento possui múltiplas regras de negócio (diária, noturna, regular por fração), e essas regras podem mudar ou novas podem ser adicionadas. Sem um padrão adequado, a lógica de cálculo ficaria em um único método gigante com múltiplos `if/else`, dificultando manutenção.

### Onde Foi Aplicado
- **Package**: `com.parkingsystem.domain.pattern.strategy`
- **Classes**:
  - `PricingStrategy` (interface)
  - `DailyPricingStrategy` (cálculo diário)
  - `OvernightPricingStrategy` (cálculo noturno)
  - `RegularPricingStrategy` (cálculo regular)
  - `PricingStrategyFactory` (factory para seleção de estratégia)
  - `PricingContext` (contexto com configurações de preço)

### Por Que Foi Escolhido
O Strategy Pattern permite encapsular cada algoritmo de cálculo em uma classe separada, facilitando a adição de novas estratégias (ex: "desconto para clientes frequentes", "taxa especial para eventos") sem modificar código existente. A factory seleciona automaticamente a estratégia mais adequada.

### Como Resolve o Problema
1. **Separação de Responsabilidades**: Cada estratégia implementa apenas seu algoritmo específico
2. **Seleção Automática**: A factory testa cada estratégia e seleciona a primeira que se aplica
3. **Extensibilidade**: Novas estratégias podem ser adicionadas sem modificar código existente
4. **Testabilidade**: Cada estratégia pode ser testada independentemente

### Consequências Arquiteturais
- ✅ **Vantagens**:
  - Facilita adição de novas regras de cálculo
  - Código mais limpo e organizado
  - Permite testes unitários por estratégia
- ⚠️ **Desvantagens**:
  - Aumenta número de classes
  - Clientes precisam conhecer as estratégias disponíveis

---

## 3. FACTORY PATTERN

### Problema Existente
A criação de objetos complexos (veículos, vagas) requer lógica específica e configurações iniciais. Sem um padrão adequado, essa lógica ficaria espalhada pelo código, causando duplicação e dificultando manutenção.

### Onde Foi Aplicado
- **Package**: `com.parkingsystem.domain.pattern.factory`
- **Classes**:
  - `VehicleFactory` (factory para criação de veículos)
  - `SlotFactory` (factory para criação de vagas)
  - `PricingStrategyFactory` (factory para seleção de estratégias - também Strategy)

### Por Que Foi Escolhido
O Factory Pattern centraliza a lógica de criação de objetos, garantindo que sejam criados corretamente com todas as configurações necessárias. Facilita manutenção e permite mudanças na criação sem afetar código cliente.

### Como Resolve o Problema
1. **Centralização**: Toda lógica de criação fica em um único lugar
2. **Consistência**: Garante que objetos sejam criados sempre da mesma forma
3. **Flexibilidade**: Permite mudar a criação sem afetar código cliente
4. **Exemplos**:
   - `VehicleFactory`: Cria veículo com `entryTime` automático e placa em maiúsculas
   - `SlotFactory`: Cria lista de vagas com numeração sequencial e tipos corretos

### Consequências Arquiteturais
- ✅ **Vantagens**:
  - Reduz duplicação de código
  - Facilita manutenção
  - Centraliza lógica de criação
- ⚠️ **Desvantagens**:
  - Pode adicionar complexidade desnecessária para objetos simples
  - Requer criação de classes factory adicionais

---

## 4. FACADE PATTERN

### Problema Existente
Operações de entrada e saída de veículos envolvem múltiplos passos (validar veículo, encontrar vaga, criar registro, atualizar vaga, criar log, criar transação financeira). Sem um padrão adequado, os controllers precisariam orquestrar todas essas operações, resultando em código complexo e difícil de manter.

### Onde Foi Aplicado
- **Package**: `com.parkingsystem.domain.pattern.facade`
- **Classe**: `ParkingFacade`
- **Métodos principais**:
  - `registerEntry()`: Orquestra entrada completa de veículo
  - `registerExit()`: Orquestra saída completa com cálculo e registro financeiro

### Por Que Foi Escolhido
O Facade Pattern fornece uma interface simplificada para um subsistema complexo, escondendo a complexidade interna dos controllers. Facilita manutenção e permite mudanças internas sem afetar código cliente.

### Como Resolve o Problema
1. **Simplificação**: Controllers chamam apenas um método do facade
2. **Orquestração**: O facade coordena múltiplos repositórios e serviços
3. **Integração de Padrões**: Usa State, Strategy e Factory internamente
4. **Transações**: Garante que operações sejam atômicas usando `@Transactional`

### Consequências Arquiteturais
- ✅ **Vantagens**:
  - Simplifica interface para código cliente
  - Centraliza lógica complexa
  - Facilita testes de integração
  - Reduz acoplamento entre controllers e domínio
- ⚠️ **Desvantagens**:
  - Pode se tornar uma classe "God Class" se não for bem projetada
  - Pode ocultar complexidade demais, dificultando debug

---

## 5. TEMPLATE METHOD PATTERN

### Problema Existente
A geração de relatórios segue um processo padronizado (buscar dados, processar, formatar), mas cada tipo de relatório pode ter variações na forma de buscar ou processar dados. Sem um padrão adequado, haveria duplicação de código entre diferentes tipos de relatórios.

### Onde Foi Aplicado
- **Package**: `com.parkingsystem.domain.pattern.template`
- **Classes**:
  - `ReportTemplate` (classe abstrata com template method)
  - `DailyReportTemplate` (implementação concreta para relatório diário)

### Por Que Foi Escolhido
O Template Method Pattern define o esqueleto de um algoritmo, permitindo que subclasses implementem partes específicas. Isso garante que o processo de geração de relatórios seja consistente, enquanto permite variações na implementação.

### Como Resolve o Problema
1. **Estrutura Fixa**: O método `generateReport()` define a ordem das operações
2. **Hooks Personalizáveis**: Subclasses implementam `fetchVehicles()` e `processData()`
3. **Reutilização**: Código comum fica na classe base
4. **Extensibilidade**: Novos tipos de relatórios podem ser criados facilmente

### Consequências Arquiteturais
- ✅ **Vantagens**:
  - Elimina duplicação de código
  - Garante consistência no processo
  - Facilita adição de novos tipos de relatórios
  - Controla pontos de extensão
- ⚠️ **Desvantagens**:
  - Pode limitar flexibilidade se muitas variações forem necessárias
  - Requer herança (pode ser problemático em alguns casos)

---

## Resumo dos Padrões

| Padrão | Problema Resolvido | Localização | Benefício Principal |
|--------|-------------------|-------------|---------------------|
| **State** | Gerenciamento de estados do veículo | `pattern.state` | Validação centralizada de operações |
| **Strategy** | Múltiplas regras de cálculo de preço | `pattern.strategy` | Extensibilidade de algoritmos |
| **Factory** | Criação complexa de objetos | `pattern.factory` | Centralização de lógica de criação |
| **Facade** | Operações complexas de entrada/saída | `pattern.facade` | Simplificação de interface |
| **Template Method** | Processo padronizado de relatórios | `pattern.template` | Reutilização de código comum |

---

## Integração entre Padrões

Os padrões trabalham em conjunto:

1. **Facade** usa **State** para validar operações
2. **Facade** usa **Strategy** para calcular preços
3. **Facade** usa **Factory** para criar objetos
4. **Strategy** usa **Factory** para selecionar estratégia
5. **Template Method** pode usar **Factory** para criar diferentes tipos de relatórios

Essa integração demonstra como padrões de projeto podem ser combinados para criar soluções robustas e manuteníveis.


