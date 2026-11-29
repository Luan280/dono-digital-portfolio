# Architecture

> Parte do estudo de caso da [Dono Digital](../README.md).

---

# Modular Monolith

A aplicação é um **monólito modular em Django** com renderização server-side. Cada domínio é uma app com fronteira clara:

| App | Responsabilidade |
|-----|------------------|
| `core` | Site público, conteúdo institucional, health check, rate limit e cabeçalhos de segurança |
| `portfolio` | Projetos, categorias, imagens, publicação e histórico de slugs |
| `leads` | Pedidos de orçamento, gestão comercial e notificações |
| `billing` | Clientes, contratos e cobranças via Asaas (em desenvolvimento) |

**Regra de dependência:** apps de domínio não importam de `billing`; `billing` pode importar de `core`, `portfolio` e `leads`. Isso permite desligar o módulo financeiro sem efeito colateral.

# Why Server-Side Rendering

Para um site institucional com portfólio e painel administrativo, templates Django entregam:

- HTML pronto para SEO, sem depender de JavaScript;
- menos superfície de ataque (sem API pública);
- uma única base de código para manter.

JavaScript é usado só onde agrega (tema claro/escuro, pequenos comportamentos) e fica em arquivos estáticos, o que permite uma CSP estrita.

# Main Flows

```mermaid
flowchart LR
    subgraph Admin
      A1[Cadastra projeto] --> A2[Envia imagens]
      A2 --> A3[Registra autorização de divulgação]
      A3 --> A4[Prévia]
      A4 --> A5[Publica]
    end
    subgraph Visitante
      V1[Acessa portfólio] --> V2[Vê projetos publicados]
      V2 --> V3[Solicita orçamento]
    end
    A5 --> V2
    V3 --> L[Lead + notificação por outbox]
```

# Data

- **PostgreSQL 17** em todos os ambientes, inclusive testes.
- Restrições de integridade no banco (`CheckConstraint`, `UniqueConstraint`), não apenas validação de formulário.
- Migrations versionadas e verificadas na CI.

# Isolation from Other Products

A Dono Digital não compartilha código nem banco com a Dono Agenda. Cada produto tem repositório, banco e deploy próprios, e roda em seu próprio subdomínio.
