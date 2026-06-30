# Ricardo Alisson Dantas Macedo

Desenvolvedor baseado em Campina Grande - PB. Autodidata com formação em Direito e transição estruturada para tecnologia. Funcionário público estadual com atuação paralela em desenvolvimento de sistemas.

Não sou limitado a uma linguagem. A arquitetura, a lógica e as decisões técnicas são minhas — a linguagem é um detalhe de implementação.

---

## Projetos em produção

### [SAR — Sistema de Automação de Recolocação](https://github.com/ricardopolpas-max/SAR) · Público · Em produção
Sistema web com IA generativa integrada. Stack: Python, FastAPI, SQLite, Gemini 2.5 Flash, Groq API, HTML/CSS/JS Vanilla, HTTPS.
Três incidentes reais diagnosticados e corrigidos em produção: viés de modelo, alucinação de contexto e fallback incompleto. Repositório com diário de bordo auditável.
Ao vivo: https://sar.ukiceker.com.br/login

---

### Ukiceker Conecta — Protocolo WebSocket próprio · Privado · Registro de marca em andamento
Protocolo de comunicação de banco de dados desenvolvido do zero. V1.0 com suporte a 7 plataformas (MySQL, MariaDB, PostgreSQL, SQL Server, Oracle, Firebird, SQLite). Handshake obrigatório, envelope JSON padronizado, retry controlado. Camada única de acesso ao banco em todos os sistemas desenvolvidos.

---

### Ukiceker Gestor — Sistema de Gestão Comercial · Privado · Em desenvolvimento ativo
Arquitetura Central + Satélites com sincronização assíncrona. ACL granular com 8 ações, dois modos de transporte de sync (.ukisync / bridge WebSocket), UUID v4/v5 para deduplicação distribuída. Conformidade com LGPD, Marco Civil, CDC, CFM, ANS e Reforma Tributária.
Stack: Python, FastAPI, Vue 3, Vite, MySQL, JWT, bcrypt, HMAC-SHA256, SSL/TLS.

---

### Valida Provas Pro 2.0 — Prova Digital com Validade Jurídica · Privado · Em desenvolvimento ativo
Cadeia de custódia digital conforme CPP Art. 158-A a 158-F (Lei 13.964/19) e ISO 27037. Agente autônomo de captura forense, sincronização Google Drive, conformidade LGPD.
Stack: Python, FastAPI, MySQL, WebSocket, SSL/TLS, bcrypt.

---

## Stack principal

| Área | Tecnologias |
|------|-------------|
| Backend | Python, FastAPI, Uvicorn |
| Frontend | Vue 3, Vite, JavaScript Vanilla, HTML, CSS |
| Bancos | MySQL, SQLite, Firebird, MariaDB, PostgreSQL |
| IA / LLMs | Gemini API, Groq API, endpoints OpenAI-compatíveis, prompt engineering, diagnóstico de comportamento de modelo |
| Segurança | JWT, bcrypt, HMAC-SHA256, SSL/TLS, ACL granular, WebSocket próprio |
| Conformidade | LGPD, Marco Civil, CPP Art. 158-A-F, ISO 27037, CDC, CFM, ANS |

---

## Metodologia

Valido tudo fisicamente contra resultado esperado antes de aceitar qualquer entrega como pronta. Uso Claude Code como ferramenta de execução dentro de escopo fechado e documentado (CLAUDE.md). A decisão técnica precede a ferramenta.

---

## Atividade recente

155 contribuições no último ano. Commits consistentes em abril, maio e junho de 2026 em três repositórios ativos: ukiceker-conecta, ukiceker_gestor e SAR.
