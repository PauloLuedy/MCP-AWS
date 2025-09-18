# NestJS AWS MCP Project

Projeto NestJS que integra com AWS MCP para interpretação de texto e geração de consultas SQL no banco de dados.

## 🏗️ Arquitetura

![Arquitetura](architecture-diagram.md) | ![Fluxo AWS](aws-integration-flow.md)

### Componentes Principais
- **AWS Bedrock**: Claude 3.5 Sonnet para processamento de linguagem natural
- **Fallback System**: Geração SQL local quando AWS não disponível
- **TypeORM**: ORM para MySQL
- **Modular Architecture**: Separação clara de responsabilidades

## Funcionalidades

- ✅ Criar registros no banco de dados
- ✅ Listar registros do banco de dados
- ✅ Interpretar texto em linguagem natural
- ✅ Gerar consultas SQL automaticamente
- ✅ Executar consultas personalizadas

## Tecnologias

- **NestJS** - Framework Node.js
- **TypeORM** - ORM para banco de dados
- **MySQL** - Banco de dados
- **AWS Bedrock** - IA para interpretação de texto
- **AWS MCP** - Model Context Protocol

## Instalação

```bash
# Clonar o projeto
cd nestjs-aws-mcp

# Instalar dependências
npm install

# Configurar variáveis de ambiente
cp .env.example .env
# Editar .env com suas configurações
```

## Configuração

### Banco de Dados
Configure o MySQL e atualize as variáveis no `.env`:
```env
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=root
DB_PASSWORD=password
DB_NAME=nestjs_mcp
```

### AWS
Configure suas credenciais AWS no `.env`:
```env
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
```

## Executar

```bash
# Desenvolvimento
npm run start:dev

# Produção
npm run build
npm run start:prod

# Testes
npm test
npm run test:watch
```

## API Endpoints

### Criar Registro
```http
POST /data
Content-Type: application/json

{
  "name": "Produto A",
  "description": "Descrição do produto",
  "category": "eletrônicos"
}
```

### Listar Registros
```http
GET /data
```

### Consulta por Texto Natural
```http
POST /data/query
Content-Type: application/json

{
  "text": "mostre todos os produtos da categoria eletrônicos"
}
```

## Exemplos de Consultas

- "listar todos os registros"
- "buscar produtos com nome 'Produto A'"
- "mostrar itens da categoria 'eletrônicos'"
- "encontrar registros criados hoje"

## Estrutura do Projeto

```
src/
├── aws/              # Serviços AWS + testes
├── config/           # Configurações
├── common/           # Interfaces compartilhadas
├── data/             # Módulo de dados + DTOs + testes
│   ├── dto/          # Data Transfer Objects
│   ├── entities/     # Entidades TypeORM
│   └── *.spec.ts     # Testes unitários
├── text-processor/   # Processamento de texto + testes
├── app.module.ts     # Módulo principal
└── main.ts
```

## Como Funciona

1. **Criação**: Endpoint POST `/data` salva registros no MySQL
2. **Listagem**: Endpoint GET `/data` retorna todos os registros
3. **Interpretação**: Serviço processa texto natural via AWS Bedrock
4. **SQL**: Gera consultas SQL baseadas no texto interpretado
5. **Execução**: Executa SQL no banco e retorna resultados

## Fallback

Se AWS Bedrock não estiver disponível, o sistema usa geração de SQL local baseada em padrões de texto.

## Documentação

- [Arquitetura Detalhada](ARCHITECTURE.md)
- [Diagrama de Fluxo](architecture-diagram.md)
- [Integração AWS](aws-integration-flow.md)


