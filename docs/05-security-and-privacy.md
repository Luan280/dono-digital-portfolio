# Security & Privacy

> Parte do estudo de caso da [Dono Digital](../README.md).

---

> Este documento descreve controles. Configurações, endereços e credenciais não são publicados.

# Threats and Mitigations

| Ameaça | Mitigação |
|--------|-----------|
| XSS | Autoescape, nenhum `safe` em conteúdo de usuário, CSP estrita |
| SQL Injection | ORM e consultas parametrizadas |
| CSRF | Middleware CSRF e cookies `SameSite` |
| Upload malicioso | Allowlist, verificação de conteúdo, reprocessamento e storage separado |
| Força bruta no Admin | Limite de tentativas e sessão curta |
| Spam | Honeypot e limite por IP |
| Acesso direto à origem | Origem aceita apenas tráfego da Cloudflare |
| Vazamento de segredos | Variáveis de ambiente e varredura de segredos no pipeline de validação |
| Clickjacking | `frame-ancestors 'none'` e `X-Frame-Options: DENY` |

# Content Security Policy

- `default-src 'self'`, `object-src 'none'`, `frame-ancestors 'none'`, `form-action 'self'`.
- **Sem exceções:** nenhum `unsafe-inline`, `unsafe-eval`, nonce, hash ou origem externa.
- Templates não podem ter `<script>` inline, atributo `style` nem handlers `on*`. Um teste automatizado garante isso.
- Os testes de interface falham com qualquer violação de CSP, no site e no Admin.
- `Permissions-Policy` desliga câmera, microfone, geolocalização, pagamento e USB.

# Privacy (LGPD)

- Política de privacidade publicada no site.
- Cookies mínimos: só os técnicos (CSRF, sessão do Admin e preferência de tema). Sem rastreamento e sem banner.
- Dados de leads usados apenas para responder ao pedido.
- Portfólio só exibe projetos com autorização de divulgação registrada.
