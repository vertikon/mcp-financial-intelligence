# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-financial-intelligence.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-financial-intelligence.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-financial-intelligence.state.mcp.create` - Criação de novo MCP
- `mcp-financial-intelligence.state.mcp.update` - Atualização de MCP existente
- `mcp-financial-intelligence.state.mcp.delete` - Exclusão de MCP
- `mcp-financial-intelligence.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-financial-intelligence.state.events.>` - Todos os eventos de estado
- `mcp-financial-intelligence.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-financial-intelligence.state.events.template` - Eventos relacionados a templates
- `mcp-financial-intelligence.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-financial-intelligence.state.cache.invalidate` - Invalidação de cache
- `mcp-financial-intelligence.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-financial-intelligence.mcp.generate` - Geração de projeto MCP
- `mcp-financial-intelligence.mcp.validate` - Validação de projeto MCP
- `mcp-financial-intelligence.mcp.deploy` - Deploy de projeto MCP
- `mcp-financial-intelligence.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-financial-intelligence.mcp.handlers.>` - Todos os handlers MCP
- `mcp-financial-intelligence.mcp.handlers.tools` - Handlers de tools
- `mcp-financial-intelligence.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-financial-intelligence.ai.chat` - Requisições de chat
- `mcp-financial-intelligence.ai.rag` - Operações de RAG
- `mcp-financial-intelligence.ai.memory` - Operações de memória
- `mcp-financial-intelligence.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-financial-intelligence.ai.models.>` - Operações com modelos
- `mcp-financial-intelligence.ai.models.load` - Carregamento de modelo
- `mcp-financial-intelligence.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-financial-intelligence.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-financial-intelligence.infrastructure.storage.>` - Operações de storage
- `mcp-financial-intelligence.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-financial-intelligence.services.orchestration.>` - Operações de orquestração
- `mcp-financial-intelligence.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-financial-intelligence.monitoring.metrics.>` - Publicação de métricas
- `mcp-financial-intelligence.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-financial-intelligence.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-financial-intelligence.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-financial-intelligence.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-financial-intelligence.<componente>.<evento>` ou `mcp-financial-intelligence.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-financial-intelligence-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-financial-intelligence.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-financial-intelligence.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-financial-intelligence.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-financial-intelligence.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

