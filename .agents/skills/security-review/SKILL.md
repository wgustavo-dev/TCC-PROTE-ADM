---
name: security-review
description: Use para revisar autenticação, autorização, uploads, exposição de dados, isolamento futuro e LGPD no PROTE.
compatibility: OpenCode and Codex
---

Leia `AGENTS.md`, `ai/context/04-security-and-lgpd.md`, `ai/context/02-architecture.md` e `ai/context/09-saas-blueprint.md`.

Faça revisão estática com evidência e severidade. Separe achados verificados de riscos a confirmar. Não execute SQL, scans ativos ou acesse produção. Nunca imprima valor de segredo, token, cookie ou dado pessoal. Para cada achado, informe condição, impacto, recomendação e teste negativo necessário.
