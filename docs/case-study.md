# Case Study — Dono Digital

> Estudo de caso técnico em uma página. Sem código-fonte, credenciais ou dados de clientes. Validado contra o repositório privado em nov/2026.

![Página pública da Dono Digital](images/landing-dono-digital.jpg)

## Contexto
A Dono Digital ([digital.donoon.com.br](https://digital.donoon.com.br)) é a frente da Donoon que desenvolve sites, sistemas web e soluções digitais sob medida para empresas. Desenvolvo a aplicação desde outubro de 2026; a V1 entrou em produção em novembro de 2026.

## Problema
Precisávamos de um site comercial que apresentasse os serviços, mostrasse projetos reais **somente com autorização do cliente**, captasse pedidos de orçamento e pudesse ser atualizado sem deploy — com segurança e LGPD desde o início.

## Solução
Aplicação Django com site público, portfólio dinâmico, conteúdo institucional editável com rascunho e prévia, gestão de leads e painel administrativo. Em seguida, um módulo de cobranças com Asaas para os serviços recorrentes (hospedagem e manutenção).

## Levantamento de requisitos
Antes do código: visão do produto, escopo do MVP, requisitos funcionais e não funcionais, regras de negócio, modelo de dados, critérios de aceite, backlog e decisões em aberto — e **12 ADRs** registrando as decisões de arquitetura ([02](02-adrs.md)).

## Tecnologias
Python 3.13 · Django 5.2 LTS · PostgreSQL 17 · Django Templates + Tailwind CSS 4 · Docker / Compose · Nginx · Gunicorn · Cloudflare · Resend · pytest · Playwright + axe-core · Asaas (em desenvolvimento)

## Arquitetura
Monólito modular server-side ([01](01-architecture.md)): `core` (site e conteúdo), `portfolio` (projetos e mídia), `leads` (orçamentos), `billing` (cobranças, isolado e desligável). Repositório, banco e deploy independentes da Dono Agenda.

## Decisões técnicas
| Decisão | Motivo |
|---|---|
| Regras de publicação garantidas por constraints no banco | Um projeto sem autorização de divulgação não pode ser publicado nem por erro de formulário |
| Nenhuma pasta de mídia pública; elegibilidade conferida a cada requisição | Revogar a autorização de um cliente tira a imagem do ar imediatamente, mesmo com cache ([03](03-portfolio-and-media.md)) |
| Outbox e rate limit no próprio PostgreSQL | Confiabilidade sem adicionar Redis ou fila externa ([04](04-leads.md)) |
| CSP estrita sem exceções | Templates sem script/estilo inline, verificado por teste ([05](05-security-and-privacy.md)) |
| Cobrança recorrente delegada às assinaturas do Asaas | Sem motor de cobrança concorrente no Django ([08](08-billing-asaas.md)) |

## Desafios encontrados
- Conciliar cache de CDN com revogação imediata de imagens (resolvido com revalidação obrigatória por `ETag`).
- Evitar e-mail duplicado quando o envio é interrompido (estado "incerto", reenviado só por ação humana).
- Operar sem formulário público enquanto a política de privacidade definitiva não era aprovada (contato por e-mail na V1).

## Estratégias de segurança
CSP sem `unsafe-inline`, CSRF, cabeçalhos restritivos, uploads com allowlist e reprocessamento, limite de tentativas no Admin, honeypot e rate limit no formulário, origem restrita ao tráfego da Cloudflare, segredos fora do repositório e LGPD com cookies mínimos.

## Estratégias de testes
pytest + pytest-django em PostgreSQL; testes de domínio, Admin, segurança e operação; Playwright com axe-core em 320–1440 px, temas claro e escuro, falhando com qualquer violação de CSP ou acessibilidade *serious/critical* ([06](06-testing.md)).

## Resultados comprováveis
| Resultado | Evidência |
|---|---|
| V1 em produção (nov/2026) | [digital.donoon.com.br](https://digital.donoon.com.br) |
| 56 arquivos de teste automatizado, incluindo testes E2E | Branch `development`, nov/2026 |
| 12 decisões de arquitetura registradas | ADRs 0001–0012 |
| Módulo de cobranças: domínio financeiro e integração com o gateway implementados | PR-B01 e PR-B02 integrados; **ainda não ativo em produção** |
| Primeiro projeto para cliente entregue | [Sanbert Soluções](09-case-sanbert.md) |

## Aprendizados
- Documentar requisitos e decisões antes do código encurta discussões e retrabalho.
- Privacidade e autorização do cliente são regras de domínio, não detalhes de interface.
- "Implementado" e "ativo em produção" são estados diferentes, e devem ser comunicados assim.
