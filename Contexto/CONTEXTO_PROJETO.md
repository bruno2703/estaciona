# CONTEXTO DO PROJETO: SISTEMA DE GERENCIAMENTO DE ESTACIONAMENTO

## 1. VISÃO GERAL
Este é um sistema de gerenciamento de estacionamento que inclui controle de acesso (login), configuração de vagas/preços, entrada e saída de veículos, e relatórios financeiros. O sistema possui um Backend e um Frontend.

## 2. ESTRUTURA DO BANCO DE DADOS (PostgreSQL)
Abaixo está o esquema atual do banco de dados (DDL) e ajustes recentes. Utilize esta estrutura para validar queries e entender os relacionamentos.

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
    overnight_start_hour INTEGER NOT NULL,
    overnight_rate DECIMAL(10,2) NOT NULL,
    overnight_end_hour INTEGER NOT NULL
);

CREATE TABLE parking_slots (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    number INTEGER UNIQUE NOT NULL,
    type VARCHAR(50) NOT NULL CHECK (type IN ('REGULAR', 'MOTO', 'LARGE')),
    active BOOLEAN NOT NULL DEFAULT true -- Coluna adicionada recentemente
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