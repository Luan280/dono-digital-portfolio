# Client Project: Sanbert Soluções

> Parte do estudo de caso da [Dono Digital](../README.md). Projeto para cliente real, citado com autorização. Código, dados e acessos do cliente são privados; este documento usa apenas informações públicas do site e a documentação do projeto.

![Site público da Sanbert Soluções](images/landing-sanbert.jpg)

| | |
|---|---|
| **Cliente** | Sanbert Soluções — construção e reformas, São Paulo |
| **Site** | [sanbert.com.br](https://sanbert.com.br) |
| **Entrega** | Site institucional, portfólio de obras, captação de orçamentos e painel administrativo |
| **Desenvolvido por** | Dono Digital (Luan Ferreira Lima) |

## Contexto e problema
A construtora precisava apresentar seus serviços e obras realizadas e receber pedidos de orçamento, mantendo o conteúdo atualizado **sem depender de um desenvolvedor**.

## Levantamento de requisitos
Mapeamento das páginas a partir de um protótipo, definição de rotas, modelo de dados, regras de publicação, decisões registradas (ADRs) e um plano de entrega em PRs numerados, cada um com escopo e critérios de pronto.

## Solução
- Site institucional responsivo: serviços, sobre, missão/visão/valores, contato.
- **Portfólio de obras** com galeria, ordenação por arrastar e mapa pelo endereço.
- Pedidos de orçamento com encaminhamento ao WhatsApp e depoimentos de clientes.
- **Painel administrativo** (Django Admin com tema da marca em `/painel/`): visão geral, obras, conteúdo institucional, depoimentos e leads, com grupos e permissões.

## Tecnologias
Python 3.12 · Django 5.2 LTS · PostgreSQL 17 · Django Templates · CSS por tokens · JavaScript nativo · Docker / Compose · Nginx · Cloudflare · pytest · Ruff

## Segurança e qualidade
CSP, rate limiting, upload seguro, permissões por grupo, LGPD; SEO técnico (sitemap e metadados, incluindo Open Graph), acessibilidade, testes E2E e Lighthouse.

## Testes
pytest em PostgreSQL com 48 arquivos de teste (incluindo E2E), organizados por camada.

## Deploy e manutenção
Imagem de produção versionada, Compose por cliente atrás de um Nginx compartilhado, **deploy e rollback** documentados, **backup e restauração ensaiados** e monitoramento.

## Resultados comprováveis
- Site no ar em [sanbert.com.br](https://sanbert.com.br), com miniatura de compartilhamento (Open Graph) funcionando.
- Painel com guia de uso para o administrador do cliente (primeiro acesso, grupos, cadastro da primeira obra).

## Aprendizados
- Traduzir a rotina de uma construtora em um painel simples (formulários por tarefa, não por tabela).
- Ensaiar backup e restauração **antes** de precisar deles.
