# ALFRED

Assistente pessoal de IA, inspirado no mordomo Alfred Pennyworth e no JARVIS.
Funciona offline, acessa dados pessoais, integra com Google Workspace e conversa por texto e voz.

> Alfred é uma **plataforma**: cada assistente (Alfred, e outros no futuro) é um *perfil*
> com persona, tom, voz, ferramentas e permissões próprias. O LLM por baixo é trocável.

## Status
Fase 0 - Fundação (documentação e system prompt).

## Estrutura
- `docs/` visão, arquitetura e decisões
- `profiles/` um YAML por assistente
- `prompts/` system prompts versionados
- `config/` configurações do usuário (nome, tratamento)
- `core/` backend (FastAPI) - Fase 1
- `voice/` STT/TTS - Fase 3
- `integrations/` Google Workspace, dados pessoais, busca web - Fase 2
- `apps/` desktop e mobile - Fase 4

## Roadmap
0. Fundação  1. Cérebro em texto  2. Ferramentas  3. Voz  4. Apps  5. Identidade visual e novos perfis
