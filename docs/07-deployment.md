# Deployment

> Parte do estudo de caso da [Dono Digital](../README.md).

---

> Nomes de servidores, endereços e credenciais não são publicados.

# Production Stack

```mermaid
flowchart LR
    CF[Cloudflare] --> PX[dd-proxy<br/>Nginx]
    PX --> WEB[dd-web<br/>Django + Gunicorn]
    WEB --> DB[(PostgreSQL 17)]
    WK[dd-worker<br/>notificações] --> DB
    BK[backup] --> DB
```

| Serviço | Papel |
|---------|-------|
| Proxy (Nginx) | Serve estáticos com cache imutável, limita o tamanho das requisições, normaliza cabeçalhos e **nunca serve `/media/`**. É o único serviço com porta publicada |
| Web | Django com Gunicorn, em imagem sem usuário root |
| Worker | Processa o outbox de notificações |
| Banco | PostgreSQL 17 com papéis separados |
| Backup / restore | Rotinas de cópia e restauração do banco |

# Release Process

- Imagens identificadas pelo commit da versão.
- Simulação completa da stack antes do staging.
- **Staging privado** validado antes da produção.
- Decisão **GO/NO-GO** documentada para a release V1, com checklist de prontidão.
- Smoke tests após o deploy.
