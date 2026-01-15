# DATABASE_SCHEMA

## Modelo Relacional

### Diagrama de Relacionamentos

```
users
├── audit_logs (user_id)
├── financial_transactions (user_id)
└── vehicles (indiretamente via audit_logs)

vehicles
├── parking_slots (slot_id)
└── financial_transactions (vehicle_id)

parking_slots
└── vehicles (slot_id)

parking_config
└── (sem relacionamentos diretos)
```

---

## Tabelas

### users
Armazena os usuários do sistema (administradores e operadores).

| Campo | Tipo | Restrições | Descrição |
|-------|------|------------|-----------|
| id | UUID | PK, NOT NULL | Identificador único |
| username | VARCHAR | UNIQUE, NOT NULL | Nome de usuário |
| password | VARCHAR | NOT NULL | Senha criptografada |
| name | VARCHAR | NOT NULL | Nome completo |
| role | VARCHAR | NOT NULL | ROLE_ADMIN ou ROLE_OPERATOR |
| active | BOOLEAN | NOT NULL, DEFAULT true | Status do usuário |

**Índices:**
- `idx_users_username` em `username`

---

### vehicles
Armazena os veículos que entraram no estacionamento.

| Campo | Tipo | Restrições | Descrição |
|-------|------|------------|-----------|
| id | UUID | PK, NOT NULL | Identificador único |
| plate | VARCHAR(8) | NOT NULL | Placa do veículo |
| model | VARCHAR | NOT NULL | Modelo do veículo |
| color | VARCHAR | NOT NULL | Cor do veículo |
| type | VARCHAR | NOT NULL | MOTO, CARRO, SUV, CAMINHONETE, VAN |
| driver_name | VARCHAR | NULL | Nome do condutor |
| entry_time | TIMESTAMP | NOT NULL | Data/hora de entrada |
| exit_time | TIMESTAMP | NULL | Data/hora de saída |
| total_amount | DECIMAL(10,2) | NULL | Valor total pago |
| slot_id | UUID | FK -> parking_slots.id | Vaga ocupada |

**Índices:**
- `idx_vehicles_plate` em `plate`
- `idx_vehicles_entry_time` em `entry_time`
- `idx_vehicles_slot_id` em `slot_id`

---

### parking_slots
Armazena as vagas de estacionamento disponíveis.

| Campo | Tipo | Restrições | Descrição |
|-------|------|------------|-----------|
| id | UUID | PK, NOT NULL | Identificador único |
| number | INTEGER | UNIQUE, NOT NULL | Número da vaga |
| type | VARCHAR | NOT NULL | REGULAR, MOTO, LARGE |
| active | BOOLEAN | NOT NULL, DEFAULT true | Status da vaga (Soft Delete) |
| vehicle_id | UUID | NULL | Veículo ocupando (via relacionamento) |

**Índices:**
- `idx_slots_number` em `number`
- `idx_slots_type` em `type`

---

### parking_config
Armazena as configurações do estacionamento (única linha).

| Campo | Tipo | Restrições | Descrição |
|-------|------|------------|-----------|
| id | BIGINT | PK, NOT NULL | Identificador único |
| total_slots | INTEGER | NOT NULL | Total de vagas |
| moto_slots | INTEGER | NOT NULL | Vagas para motos |
| large_slots | INTEGER | NOT NULL | Vagas grandes |
| hourly_rate | DECIMAL(10,2) | NOT NULL | Taxa por hora |
| fraction_rate | DECIMAL(10,2) | NOT NULL | Taxa por fração |
| fraction_minutes | INTEGER | NOT NULL | Minutos por fração |
| daily_rate | DECIMAL(10,2) | NOT NULL | Taxa diária |
| overnight_rate | DECIMAL(10,2) | NOT NULL | Taxa noturna |
| overnight_start_hour | INTEGER | NOT NULL | Hora início noturno |
| overnight_end_hour | INTEGER | NOT NULL | Hora fim noturno |

---

### audit_logs
Armazena logs de auditoria de todas as ações do sistema.

| Campo | Tipo | Restrições | Descrição |
|-------|------|------------|-----------|
| id | UUID | PK, NOT NULL | Identificador único |
| timestamp | TIMESTAMP | NOT NULL | Data/hora da ação |
| user_id | UUID | FK -> users.id, NOT NULL | Usuário que executou |
| action | VARCHAR | NOT NULL | Tipo de ação |
| details | VARCHAR(1000) | NOT NULL | Detalhes da ação |

**Índices:**
- `idx_audit_logs_timestamp` em `timestamp`
- `idx_audit_logs_user_id` em `user_id`

---

### financial_transactions
Armazena todas as transações financeiras do sistema.

| Campo | Tipo | Restrições | Descrição |
|-------|------|------------|-----------|
| id | UUID | PK, NOT NULL | Identificador único |
| timestamp | TIMESTAMP | NOT NULL | Data/hora da transação |
| type | VARCHAR | NOT NULL | ENTRY_FEE, EXIT_PAYMENT, REFUND, OTHER |
| amount | DECIMAL(10,2) | NOT NULL | Valor da transação |
| description | VARCHAR(500) | NULL | Descrição |
| vehicle_id | UUID | FK -> vehicles.id | Veículo relacionado |
| user_id | UUID | FK -> users.id, NOT NULL | Usuário responsável |

**Índices:**
- `idx_transactions_timestamp` em `timestamp`
- `idx_transactions_type` em `type`
- `idx_transactions_vehicle_id` em `vehicle_id`
| `idx_transactions_user_id` em `user_id`

---

## Relacionamentos

### users → audit_logs
- **Tipo**: Um para Muitos (1:N)
- **Cardinalidade**: Um usuário pode ter muitos logs
- **Cascata**: Nenhuma

### users → financial_transactions
- **Tipo**: Um para Muitos (1:N)
- **Cardinalidade**: Um usuário pode ter muitas transações
- **Cascata**: Nenhuma

### vehicles → parking_slots
- **Tipo**: Muitos para Um (N:1)
- **Cardinalidade**: Um veículo ocupa uma vaga, uma vaga pode estar vazia ou ocupada por um veículo
- **Cascata**: Nenhuma

### vehicles → financial_transactions
- **Tipo**: Um para Muitos (1:N)
- **Cardinalidade**: Um veículo pode ter muitas transações (entrada, saída, reembolsos)
- **Cascata**: Nenhuma

---

## SQL de Criação PostgreSQL

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    name VARCHAR(255) NOT NULL,
    role VARCHAR(50) NOT NULL CHECK (role IN ('ROLE_ADMIN', 'ROLE_OPERATOR')),
    active BOOLEAN NOT NULL DEFAULT true,
    CONSTRAINT uk_users_username UNIQUE (username)
);

CREATE INDEX idx_users_username ON users(username);

CREATE TABLE parking_config (
    id BIGSERIAL PRIMARY KEY,
    total_slots INTEGER NOT NULL,
    moto_slots INTEGER NOT NULL,
    large_slots INTEGER NOT NULL,
    hourly_rate DECIMAL(10,2) NOT NULL,
    fraction_rate DECIMAL(10,2) NOT NULL,
    fraction_minutes INTEGER NOT NULL,
    daily_rate DECIMAL(10,2) NOT NULL,
    overnight_rate DECIMAL(10,2) NOT NULL,
    overnight_start_hour INTEGER NOT NULL,
    overnight_end_hour INTEGER NOT NULL
);

CREATE TABLE parking_slots (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    number INTEGER UNIQUE NOT NULL,
    type VARCHAR(50) NOT NULL CHECK (type IN ('REGULAR', 'MOTO', 'LARGE')),
    active BOOLEAN NOT NULL DEFAULT true
);

CREATE INDEX idx_slots_number ON parking_slots(number);
CREATE INDEX idx_slots_type ON parking_slots(type);

CREATE TABLE vehicles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    plate VARCHAR(8) NOT NULL,
    model VARCHAR(255) NOT NULL,
    color VARCHAR(255) NOT NULL,
    type VARCHAR(50) NOT NULL CHECK (type IN ('MOTO', 'CARRO', 'SUV', 'CAMINHONETE', 'VAN')),
    driver_name VARCHAR(255),
    entry_time TIMESTAMP NOT NULL,
    exit_time TIMESTAMP,
    total_amount DECIMAL(10,2),
    slot_id UUID REFERENCES parking_slots(id)
);

CREATE INDEX idx_vehicles_plate ON vehicles(plate);
CREATE INDEX idx_vehicles_entry_time ON vehicles(entry_time);
CREATE INDEX idx_vehicles_slot_id ON vehicles(slot_id);

CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    timestamp TIMESTAMP NOT NULL,
    user_id UUID NOT NULL REFERENCES users(id),
    action VARCHAR(255) NOT NULL,
    details VARCHAR(1000) NOT NULL
);

CREATE INDEX idx_audit_logs_timestamp ON audit_logs(timestamp DESC);
CREATE INDEX idx_audit_logs_user_id ON audit_logs(user_id);

CREATE TABLE financial_transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    timestamp TIMESTAMP NOT NULL,
    type VARCHAR(50) NOT NULL CHECK (type IN ('ENTRY_FEE', 'EXIT_PAYMENT', 'REFUND', 'OTHER')),
    amount DECIMAL(10,2) NOT NULL,
    description VARCHAR(500),
    vehicle_id UUID REFERENCES vehicles(id),
    user_id UUID NOT NULL REFERENCES users(id)
);

CREATE INDEX idx_transactions_timestamp ON financial_transactions(timestamp);
CREATE INDEX idx_transactions_type ON financial_transactions(type);
CREATE INDEX idx_transactions_vehicle_id ON financial_transactions(vehicle_id);
CREATE INDEX idx_transactions_user_id ON financial_transactions(user_id);
```

---

## Dados Iniciais

### Usuários Padrão
```sql
INSERT INTO users (username, password, name, role, active) VALUES
('admin', '$2a$10$...', 'Administrador', 'ROLE_ADMIN', true),
('operador', '$2a$10$...', 'Operador', 'ROLE_OPERATOR', true);
```

### Configuração Padrão
```sql
INSERT INTO parking_config (
    total_slots, moto_slots, large_slots,
    hourly_rate, fraction_rate, fraction_minutes,
    daily_rate, overnight_rate, overnight_start_hour, overnight_end_hour
) VALUES (
    50, 10, 5,
    10.00, 3.00, 15,
    50.00, 30.00, 22, 6
);
```

### Vagas Padrão
```sql
-- Geradas automaticamente pelo SlotFactory na inicialização
```


