# Diagrama de Arquitetura - NestJS AWS MCP

## Fluxo Principal

```mermaid
graph TD
    A[Cliente HTTP] --> B[DataController]
    B --> C{Tipo de Request}
    
    C -->|POST /data| D[DataService.create]
    C -->|GET /data| E[DataService.findAll]
    C -->|POST /data/query| F[TextProcessorService]
    
    F --> G{AWS Bedrock Disponível?}
    G -->|Sim| H[AwsBedrockService]
    G -->|Não| I[Fallback SQL Generator]
    
    H --> J[AWS Bedrock Claude 3.5]
    J --> K[SQL Gerado]
    I --> K
    
    K --> L[DataService.executeCustomQuery]
    D --> M[MySQL Database]
    E --> M
    L --> M
    
    M --> N[Resposta JSON]
    N --> A
```

## Componentes AWS

```mermaid
graph LR
    A[NestJS App] --> B[AwsBedrockService]
    B --> C[AWS SDK]
    C --> D[AWS Bedrock Runtime]
    D --> E[Claude 3.5 Sonnet]
    
    F[Configuração] --> G[AWS Region: us-east-1]
    F --> H[Model ID: anthropic.claude-3-sonnet]
    F --> I[Credenciais AWS]
    
    G --> B
    H --> B
    I --> B
```

## Arquitetura de Módulos

```mermaid
graph TB
    subgraph "App Module"
        A[AppModule]
    end
    
    subgraph "AWS Integration"
        B[AwsModule]
        C[AwsBedrockService]
        D[AWS Config]
    end
    
    subgraph "Data Layer"
        E[DataModule]
        F[DataController]
        G[DataService]
        H[DataEntity]
        I[DTOs]
    end
    
    subgraph "Text Processing"
        J[TextProcessorModule]
        K[TextProcessorService]
    end
    
    subgraph "Database"
        L[TypeORM]
        M[MySQL]
    end
    
    A --> B
    A --> E
    A --> J
    
    B --> C
    C --> D
    
    E --> F
    F --> G
    F --> I
    G --> H
    G --> L
    L --> M
    
    J --> K
    K --> C
    F --> K
```

## Fluxo de Dados Detalhado

```mermaid
sequenceDiagram
    participant C as Cliente
    participant DC as DataController
    participant TP as TextProcessorService
    participant AWS as AwsBedrockService
    participant BR as AWS Bedrock
    participant DS as DataService
    participant DB as MySQL
    
    C->>DC: POST /data/query {text: "listar produtos"}
    DC->>TP: generateSQL(text)
    
    alt AWS Bedrock Disponível
        TP->>AWS: invokeModel(prompt)
        AWS->>BR: Invoke Claude 3.5
        BR-->>AWS: SQL Response
        AWS-->>TP: "SELECT * FROM data_records"
    else Fallback
        TP->>TP: generateFallbackSQL(text)
    end
    
    TP-->>DC: SQL Query
    DC->>DS: executeCustomQuery(sql)
    DS->>DB: Execute SQL
    DB-->>DS: Results
    DS-->>DC: Query Results
    DC-->>C: {sql, results}
```

## Tratamento de Erros

```mermaid
graph TD
    A[Request] --> B[TextProcessorService]
    B --> C{AWS Bedrock Call}
    
    C -->|Success| D[SQL Gerado]
    C -->|Error| E[Fallback Local]
    
    E --> F{Padrão Reconhecido?}
    F -->|Sim| G[SQL Específico]
    F -->|Não| H[SQL Padrão LIMIT 10]
    
    D --> I[Execução no DB]
    G --> I
    H --> I
    
    I --> J{DB Error?}
    J -->|Sim| K[Error Response]
    J -->|Não| L[Success Response]
```
