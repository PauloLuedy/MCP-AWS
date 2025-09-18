# Fluxo de Integração AWS

## 1. Configuração AWS

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   .env File     │    │   AWS Config     │    │  AWS Bedrock    │
│                 │    │                  │    │                 │
│ AWS_REGION      │───▶│ region: us-east-1│───▶│ BedrockRuntime  │
│ AWS_ACCESS_KEY  │    │ modelId: claude  │    │                 │
│ AWS_SECRET_KEY  │    │                  │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## 2. Fluxo de Processamento de Texto

```
Cliente
  │
  ▼
┌─────────────────────────────────────────────────────────────────┐
│                    DataController                               │
│  POST /data/query { text: "mostrar produtos eletrônicos" }     │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                TextProcessorService                            │
│  generateSQL(text) → Processa linguagem natural               │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
                    ┌─────────┐
                    │ AWS OK? │
                    └────┬────┘
                         │
            ┌────────────┴────────────┐
            ▼                         ▼
    ┌──────────────┐         ┌─────────────────┐
    │ AWS Bedrock  │         │ Fallback Local  │
    │              │         │                 │
    │ Claude 3.5   │         │ Pattern Match   │
    │ Sonnet       │         │ Regex Rules     │
    └──────┬───────┘         └─────────┬───────┘
           │                           │
           └─────────┬─────────────────┘
                     ▼
            ┌─────────────────┐
            │ SQL Generated   │
            │ SELECT * FROM   │
            │ data_records    │
            │ WHERE category  │
            │ = 'eletrônicos' │
            └─────────┬───────┘
                      │
                      ▼
            ┌─────────────────┐
            │ DataService     │
            │ executeQuery()  │
            └─────────┬───────┘
                      │
                      ▼
            ┌─────────────────┐
            │ MySQL Database  │
            │ Executa SQL     │
            └─────────┬───────┘
                      │
                      ▼
            ┌─────────────────┐
            │ Response JSON   │
            │ { sql, results }│
            └─────────────────┘
```

## 3. Componentes AWS Detalhados

```
┌─────────────────────────────────────────────────────────────────┐
│                      AwsBedrockService                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  constructor()                                                  │
│  ├─ new AWS.BedrockRuntime({ region })                         │
│                                                                 │
│  invokeModel(prompt: string)                                    │
│  ├─ modelId: 'anthropic.claude-3-sonnet-20240229-v1:0'        │
│  ├─ contentType: 'application/json'                            │
│  ├─ body: { anthropic_version, max_tokens, messages }          │
│  ├─ bedrock.invokeModel(params).promise()                      │
│  └─ return responseBody.content[0].text.trim()                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 4. Exemplo de Prompt para AWS Bedrock

```
Input Prompt:
┌─────────────────────────────────────────────────────────────────┐
│ Convert the following natural language query to SQL for a      │
│ table called 'data_records' with columns:                      │
│ id, name, description, category, createdAt.                    │
│                                                                 │
│ Query: mostrar todos os produtos da categoria eletrônicos      │
│                                                                 │
│ Return only the SQL query without explanation:                 │
└─────────────────────────────────────────────────────────────────┘

AWS Bedrock Response:
┌─────────────────────────────────────────────────────────────────┐
│ SELECT * FROM data_records WHERE category = 'eletrônicos';     │
└─────────────────────────────────────────────────────────────────┘
```

## 5. Sistema de Fallback

```
AWS Bedrock Falha
        │
        ▼
┌─────────────────┐
│ Fallback Rules  │
├─────────────────┤
│ "all" → SELECT *│
│ "name" → LIKE   │
│ "category" → =  │
│ default → LIMIT │
└─────────────────┘
```
