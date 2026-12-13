# Arquitetura Técnica — gestao_transportes

> **Versão:** `1.0.0` | **Stack Principal:** `Python`

## 1. Visão Topológica

```mermaid
flowchart TB
    USER["Usuário / Cliente / API"]
    subgraph CORE["gestao_transportes (Python)"]
        backend["backend (14 arq.)"]
        frontend["frontend (27 arq.)"]
    end
    USER --> backend
    backend --> frontend
    subgraph INFRA["Dados, Mensageria & IA"]
        PG["PostgreSQL / pgvector"]
    end
    frontend -.-> PG
```

## 2. Responsabilidade dos Módulos

### `backend/`
- **Arquivos mapeados:** 14
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `backend`

### `docs/`
- **Arquivos mapeados:** 2
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `docs`

### `frontend/`
- **Arquivos mapeados:** 27
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** React + Vite

## 3. Superfícies de Integração

- **Rotas HTTP mapeadas:** 0
- **Subcomandos CLI mapeados:** 0
- **Variáveis de ambiente detectadas:** 0

*Mantido pelo Agente CLIO (`Pantheon IO · penta-spec-cli`).*
