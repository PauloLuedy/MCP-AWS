# Arquitetura do Sistema

## Visão Geral

Sistema NestJS com arquitetura em camadas que integra AWS Bedrock para processamento de linguagem natural e geração de consultas SQL.

## Estrutura de Camadas

```
src/
├── config/           # Configurações
├── common/           # Interfaces compartilhadas
├── aws/              # Serviços AWS
├── data/             # Módulo de dados
│   ├── dto/          # Data Transfer Objects
│   ├── entities/     # Entidades TypeORM
│   └── *.spec.ts     # Testes unitários
├── text-processor/   # Processamento de texto
└── app.module.ts     # Módulo principal
```

## Componentes Principais

### 1. AWS Module
- **AwsBedrockService**: Abstração para AWS Bedrock
- Configuração centralizada
- Tratamento de erros

### 2. Data Module
- **DataController**: Endpoints REST
- **DataService**: Lógica de negócio
- **DataEntity**: Modelo de dados
- **DTOs**: Validação de entrada

### 3. Text Processor Module
- **TextProcessorService**: Geração de SQL
- Integração com AWS Bedrock
- Sistema de fallback local

## Fluxo de Dados

1. **Request** → Controller (validação DTO)
2. **Controller** → TextProcessor (geração SQL)
3. **TextProcessor** → AWS Bedrock (ou fallback)
4. **Controller** → DataService (execução SQL)
5. **DataService** → Database
6. **Response** ← Controller

## Padrões Implementados

- **Dependency Injection**: Inversão de controle
- **Repository Pattern**: Abstração de dados
- **DTO Pattern**: Validação e transferência
- **Module Pattern**: Organização modular
- **Fallback Pattern**: Resiliência

## Testes

- **Unit Tests**: Cada serviço isoladamente
- **Integration Tests**: Fluxo completo
- **Mocks**: AWS SDK e dependências externas
