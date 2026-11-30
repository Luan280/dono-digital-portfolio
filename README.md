<div align="center">

# Dono Digital — Portfolio

### Sites, sistemas web e soluções digitais sob medida, construídos com Django

> **Estudo de caso técnico da Dono Digital: arquitetura, decisões de engenharia e projetos entregues.**

[![Site](https://img.shields.io/badge/Site-digital.donoon.com.br-F97316?style=for-the-badge)](https://digital.donoon.com.br)
![Python](https://img.shields.io/badge/Python-3.13-blue?style=for-the-badge&logo=python)
![Django](https://img.shields.io/badge/Django-5.2_LTS-092E20?style=for-the-badge&logo=django)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker)

</div>

---

> 📄 **Estudo de caso em uma página (para recrutadores):** [docs/case-study.md](docs/case-study.md)

# About

A **Dono Digital** ([digital.donoon.com.br](https://digital.donoon.com.br)) é a frente de soluções digitais da Donoon: criação de sites e landing pages, sistemas web sob medida, hospedagem e manutenção para pequenas e médias empresas.

Este repositório documenta **como a aplicação da Dono Digital foi construída** e os projetos desenvolvidos para clientes.

> **Este repositório NÃO contém o código-fonte.** O código da aplicação e dos projetos de clientes é privado. Aqui ficam a arquitetura, as decisões técnicas e os resultados, sem dados de clientes, credenciais ou detalhes de infraestrutura.

---

# What Was Built

A aplicação da Dono Digital está **em produção desde a V1** e reúne:

| Área | O que faz |
|------|-----------|
| Site público | Home, serviços, processo de trabalho, sobre, FAQ, contato e política de privacidade |
| Portfólio dinâmico | Projetos publicados sem deploy, com autorização de divulgação e revogação imediata |
| Conteúdo institucional | Textos editados no painel com rascunho, prévia, publicação e auditoria |
| Gestão de leads | Formulário de orçamento com antispam, limites por IP e notificações por outbox. Implementado; o formulário público fica desligado em produção até a aprovação da política de privacidade |
| Painel administrativo | Django Admin customizado, com grupos de permissão, sessão curta e limite de login |
| Billing (em desenvolvimento) | Módulo de cobranças com Asaas: domínio financeiro e integração com o gateway implementados; ainda não ativado |

---

# Technology Stack

| Camada | Tecnologia |
|--------|------------|
| Backend | Python 3.13, Django 5.2 LTS |
| Frontend | Django Templates (server-side), Tailwind CSS 4, Design System próprio, JavaScript mínimo |
| Banco de dados | PostgreSQL 17 |
| Administração | Django Admin customizado |
| Infraestrutura | Docker, Docker Compose, Nginx, Gunicorn, Cloudflare |
| E-mail | Resend (API) |
| Qualidade | pytest, pytest-django, coverage, Ruff, Playwright + axe-core; CI no GitHub Actions (execução suspensa; validação local) |

---

# Architecture at a Glance

```mermaid
flowchart TD
    V[Visitante] --> CF[Cloudflare]
    CF --> NG[Nginx<br/>estáticos e cabeçalhos]
    NG --> GU[Gunicorn]
    GU --> DJ[Django]
    DJ --> CORE[core<br/>site e conteúdo]
    DJ --> PF[portfolio<br/>projetos e mídia]
    DJ --> LD[leads<br/>orçamentos]
    DJ --> BL[billing<br/>Asaas - em desenvolvimento]
    DJ --> DB[(PostgreSQL 17)]
    WK[Worker] --> DB
    WK --> RS[Resend]
```

**Monólito modular** com renderização server-side. Sem API REST, SPA ou microsserviços no MVP, por decisão registrada em ADR.

---

# Documentation

| # | Document | Description |
|---|----------|-------------|
| 01 | [Architecture](docs/01-architecture.md) | Monólito modular, apps e fluxos |
| 02 | [Architecture Decisions](docs/02-adrs.md) | Resumo dos 12 ADRs do projeto |
| 03 | [Portfolio & Media](docs/03-portfolio-and-media.md) | Integridade do portfólio e entrega segura de imagens |
| 04 | [Leads & Notifications](docs/04-leads.md) | Orçamentos, antispam, outbox e rate limit |
| 05 | [Security & Privacy](docs/05-security-and-privacy.md) | CSP estrita, cabeçalhos, LGPD |
| 06 | [Testing & CI](docs/06-testing.md) | pytest, E2E com Playwright e acessibilidade com axe-core |
| 07 | [Deployment](docs/07-deployment.md) | Stack de produção em containers |
| 08 | [Billing with Asaas](docs/08-billing-asaas.md) | Módulo de cobranças em desenvolvimento |
| 09 | [Client Project: Sanbert Soluções](docs/09-case-sanbert.md) | Site institucional com portfólio de obras |

---

# Engineering Highlights

- **Integridade no banco:** regras de publicação garantidas por `CheckConstraint` e `UniqueConstraint`, não só por formulário.
- **Mídia privada por padrão:** nenhuma pasta de upload é pública; cada imagem é servida só depois de o servidor conferir se o projeto pode ser exibido.
- **Transactional outbox:** notificações e chamadas ao gateway de pagamento são gravadas na mesma transação e processadas por worker com `SELECT ... FOR UPDATE SKIP LOCKED`.
- **CSP sem exceções:** nenhum `unsafe-inline`, `unsafe-eval` ou origem externa; testes de interface falham com qualquer violação.
- **Acessibilidade testada:** telas validadas com axe-core em larguras de 320 a 1440 px, nos temas claro e escuro.
- **Decisões documentadas:** 12 Architecture Decision Records.

---

# Part of the Donoon Ecosystem

| Produto | Papel |
|---------|-------|
| Donoon | Empresa e marca-mãe |
| [Dono Agenda](https://github.com/Luan280/dono-agenda-portfolio) | SaaS de agendamentos |
| **Dono Digital** | Sites, sistemas e soluções digitais (este repositório) |

A Dono Digital é independente: repositório, banco de dados e deploy próprios, sem depender do código ou do banco da Dono Agenda.

---

# About the Developer

**Luan Ferreira Lima** — Desenvolvedor Back-end Python · Estudante de Engenharia de Software (UNINTER)

[GitHub](https://github.com/Luan280) · [LinkedIn](https://www.linkedin.com/in/luan-lima280/) · [luanferreiralima280@gmail.com](mailto:luanferreiralima280@gmail.com)
