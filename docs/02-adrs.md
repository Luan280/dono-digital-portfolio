# Architecture Decision Records

> Parte do estudo de caso da [Dono Digital](../README.md).

---

As decisões relevantes do projeto foram registradas como ADRs (contexto, decisão, alternativas e consequências). Resumo:

| ADR | Decisão | Por quê |
|-----|---------|---------|
| 0001 | Repositório independente | Isolar ciclo de vida, banco e deploy dos outros produtos |
| 0002 | Monólito modular Django | Entrega rápida e operação simples para um time pequeno |
| 0003 | Django Admin como painel | Painel seguro e completo sem construir CRUD do zero |
| 0004 | Frontend renderizado no servidor | SEO, simplicidade e CSP estrita |
| 0005 | Estratégia de subdomínio | `digital.donoon.com.br` dentro do ecossistema Donoon |
| 0006 | Design tokens como fonte do CSS | Um Design System consistente, compilado com Tailwind CSS |
| 0007 | Integridade do portfólio em camadas | Banco, serviços de domínio e Admin com responsabilidades explícitas |
| 0008 | Entrega pública de mídia controlada | Nenhuma pasta de upload pública; elegibilidade conferida a cada requisição |
| 0009 | Outbox e rate limit no PostgreSQL | Sem Redis ou fila externa: confiabilidade com a infraestrutura que já existe |
| 0010 | Revalidação de mídia com ETag | Revogar a divulgação de um projeto tem efeito imediato, mesmo com cache |
| 0011 | Runtime de produção | Stack Compose com proxy próprio, imagens identificadas por commit |
| 0012 | Módulo de billing com Asaas | Cobranças recorrentes delegadas ao gateway, com outbox e idempotência |
