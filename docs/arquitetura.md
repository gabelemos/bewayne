# Arquitetura

```
Clientes: Desktop (Tauri) | Mobile | Web/PWA
        |  WebSocket / HTTP
ALFRED CORE (FastAPI)
  Orquestrador · Memória · Permissões · Perfis
  Voz: STT (faster-whisper) / TTS (Piper ou XTTS)
  Ferramentas: Google Workspace · Dados pessoais · Busca web
  Roteador de LLM: local (Ollama) <-> nuvem (se online)
```

## Componentes
- **Orquestrador**: monta o prompt (perfil + contexto + memória), chama o LLM, executa tools.
- **Roteador de LLM**: offline -> modelo local; online -> pode escalar para modelo maior.
- **Perfis**: `profiles/*.yaml` definem persona, voz, tools permitidas e permissões.
- **Memória**: SQLite local (preferências, fatos sobre o usuário, histórico resumido).
- **Dados pessoais**: SQLite/DuckDB com planilhas importadas, leitura por padrão.
- **Permissões**: níveis `leitura`, `escrita_com_confirmacao`, `bloqueado`.

## Variáveis do usuário
Armazenadas em `config/usuario.yaml`. O prompt usa `{{nome}}` e `{{tratamento}}`.
Tool `atualizar_tratamento(tratamento?, nome?)` altera o arquivo após pedido do usuário.

## Decisões a registrar (ADRs)
- ADR-001: Python + FastAPI no backend
- ADR-002: Ollama como runtime local
- ADR-003: Tauri para desktop; PWA ou React Native para mobile
- ADR-004: Voz sintética própria, sem clonagem de pessoa real
