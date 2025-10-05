## MioDottore - Sistema de Gestão Hospitalar

## Visão Geral

Arquitetura e portas:

- **API Gateway** (Node.js/Express) - Porta 4000
- **MS Autenticação** (Spring Boot) - Porta 8081  
- **MS Paciente** (Spring Boot) - Porta 8082
- **MS Consulta/Agendamento** (Spring Boot) - Porta 8083

## Como Subir o Ambiente (Tanto Backend quanto Frontend)

### Comando (Esteja na pasta raiz)
```bash
docker-compose up --build
```

## Serviços e Portas

- **API Gateway**: http://localhost:4000
- **MS Autenticação**: http://localhost:8081  
- **MS Paciente**: http://localhost:8082
- **MS Consulta/Agendamento**: http://localhost:8083

### Bancos de Dados
- **db-auth**: localhost:5431 (PostgreSQL - Autenticação)
- **db-paciente**: localhost:5432 (PostgreSQL - Pacientes)
- **db-consulta**: localhost:5433 (PostgreSQL - Consultas)

---

## ⚠️ **REGRAS IMPORTANTES**

1. **CPF**: Sempre apenas números (sem pontos/hífens)
2. **CEP**: 8 dígitos sem hífen
3. **Tokens JWT**: Válidos por 24 horas
4. **Pontos**: 1 ponto = R$ 5,00
5. **Check-in**: Permitido até 48h antes da consulta
6. **Cancelamento de consulta**: Funcionário só pode cancelar se menos de 50% das vagas estiverem ocupadas

---

## 🔄 **FLUXO TÍPICO DE USO**

### Para Pacientes:
1. Autocadastro → 2. Login → 3. Ver consultas disponíveis → 4. Comprar pontos (opcional) → 5. Agendar consulta → 6. Check-in → 7. Aguardar confirmação do funcionário

### Para Funcionários:
1. Login → 2. Cadastrar consultas → 3. Ver agendamentos → 4. Confirmar comparecimentos → 5. Cancelar consultas se necessário

### Considerações de Segurança (Rotas Internas)

As rotas com prefixo `/interno` no API Gateway (ex: `/pacientes/interno/**`, `/consultas/interno/**`) não são protegidas por JWT no gateway. Isso ocorre porque elas são destinadas a comunicação **entre microsserviços** (por exemplo, o `ms-autenticacao` chamando o `ms-paciente` para autocadastro, ou o `ms-autenticacao` chamando o `ms-consulta-agendamento` para cadastro de funcionários). O frontend **NÃO** acessa essas rotas diretamente.

---

## Especialidades Disponíveis

O sistema possui as seguintes especialidades pré-cadastradas:

- **CARDIO** - Cardiologia
- **DERMA** - Dermatologia  
- **NEURO** - Neurologia
- **ORTHO** - Ortopedia
- **PEDIA** - Pediatria
- **GERAL** - Clínica Geral

---

## Endpoints de Saúde

### API Gateway
**URL**: `http://localhost:4000/gateway-health`

### MS Autenticação  
**URL**: `http://localhost:8081/health`

### MS Paciente
**URL**: `http://localhost:8082/health`

### MS Consulta/Agendamento
**URL**: `http://localhost:8083/health`

---

## Status e Enums

### Status de Agendamento
- `CRIADO` - Agendamento criado
- `CHECK_IN` - Check-in realizado  
- `COMPARECEU` - Paciente compareceu
- `FALTOU` - Paciente faltou
- `CANCELADO_PACIENTE` - Cancelado pelo paciente
- `CANCELADO_SISTEMA` - Cancelado pelo sistema

### Status de Consulta
- `DISPONIVEL` - Consulta disponível
- `CANCELADA` - Consulta cancelada
- `REALIZADA` - Consulta realizada

### Tipo de Usuário
- `PACIENTE` - Paciente
- `FUNCIONARIO` - Funcionário/médico

### Tipo de Transação de Pontos
- `ENTRADA` - Pontos adicionados
- `SAIDA` - Pontos utilizados

---


