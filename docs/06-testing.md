# Testing & CI

> Parte do estudo de caso da [Dono Digital](../README.md).

---

# Stack

| Ferramenta | Uso |
|------------|-----|
| pytest + pytest-django | Testes de domínio, views, Admin, segurança e operação |
| coverage.py | Cobertura das funções de domínio |
| Playwright (Python) | Testes de interface em Chromium, com execuções em Firefox e WebKit |
| axe-core | Acessibilidade automatizada dentro dos testes de interface |
| Ruff | Lint e formatação |
| GitHub Actions | Workflow de documentação, segurança, Python e build do CSS versionado; **execução suspensa** desde nov/2026 por bloqueio de cobrança da conta — a validação passou a ser feita localmente com os mesmos comandos |

# What Is Covered

- **Portfólio:** regras de publicação, constraints do banco, slugs com redirecionamento 301, imagens e revogação.
- **Leads:** antispam, rate limit, idempotência do envio e outbox de notificações.
- **Segurança:** cabeçalhos, CSP e proibição de scripts e estilos inline nos templates.
- **Interface:** fluxos principais em larguras de 320 a 1440 px, temas claro e escuro, sem violações de CSP nem de acessibilidade *serious* ou *critical*.
- **Deploy:** arquivos de produção validados por testes (`test_deploy_files`).

# Practices

- Desenvolvimento por **pull requests pequenos e numerados** (PR-01 Foundation → PR-10 Conteúdo institucional), cada um com escopo, critérios de aceite e evidências.
- Requisitos, regras de negócio e critérios de aceite documentados antes da implementação.
- Dependências fixadas com hashes.
