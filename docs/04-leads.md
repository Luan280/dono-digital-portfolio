# Leads & Notifications

> Parte do estudo de caso da [Dono Digital](../README.md).

---

# Quote Requests

O formulário de orçamento cria um **lead** com origem, serviço de interesse, status comercial e responsável, gerenciado no Admin. Cada mudança de status ou responsável gera um registro de auditoria imutável.

> Em produção, o formulário público está desligado até a aprovação final da política de privacidade. O contato é feito pelo e-mail publicado no site.

# Anti-Abuse

| Controle | Como funciona |
|----------|---------------|
| Honeypot | Campo invisível que bots preenchem |
| Rate limit por IP | Contador em tabela própria do PostgreSQL, com incremento atômico (`INSERT ... ON CONFLICT DO UPDATE ... RETURNING`) |
| Validação no servidor | Nenhuma regra depende do navegador |

# Notification Outbox

```mermaid
flowchart LR
    F[Formulário] -->|mesma transação| L[Lead]
    F -->|mesma transação| N[LeadNotification]
    N -->|após o commit| S[Envio imediato - melhor esforço]
    N -->|comando agendado| R[Retries com espera crescente]
    S --> E[Resend]
    R --> E
```

- A notificação é gravada **na mesma transação** do lead: se o e-mail falhar, o lead não se perde.
- O worker reserva cada linha com `SELECT ... FOR UPDATE SKIP LOCKED` e um prazo.
- Interrupção no meio de um envio vira estado **incerto**, reenviado só por ação humana, para não duplicar e-mails.
- Logs e notificações não carregam dados pessoais além do mínimo necessário.
