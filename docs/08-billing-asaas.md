# Billing with Asaas

> Parte do estudo de caso da [Dono Digital](../README.md).

---

> **Status: em desenvolvimento.** O domínio financeiro e a integração com o gateway estão implementados; cobranças, webhooks e recorrência estão nas próximas etapas. O módulo não está ativo em produção.

# Goal

Gerenciar clientes, contratos e cobranças dos serviços da Dono Digital (hospedagem, manutenção e projetos), usando o **Asaas** como gateway de pagamento.

# Design

| Decisão | Detalhe |
|---------|---------|
| App isolado | `apps.billing`, no mesmo repositório e banco; nenhum outro app depende dele |
| Gateway atrás de interface | Trocar de provedor não muda o domínio |
| Meios da V1 | Pix e boleto |
| Recorrência | Feita pelas assinaturas do Asaas; o Django não tem um motor de cobrança concorrente |
| Outbox | Operações no gateway gravadas no PostgreSQL e executadas por worker próprio |
| Idempotência | `externalReference` estável como chave; timeout é tratado como estado incerto e resolvido por consulta antes de repetir |
| Webhooks | Endpoint único autenticado por token; grava o evento e responde 200, processamento assíncrono |
| Desligável | Uma variável de ambiente remove rotas, Admin e worker do billing |

# Delivery Plan

| Etapa | Escopo | Estado |
|-------|--------|--------|
| PR-B01 | Domínio financeiro: clientes PF/PJ com CPF/CNPJ validado, contratos, permissões e auditoria imutável | ✅ Implementado |
| PR-B02 | Gateway Asaas, outbox e sincronização de clientes | ✅ Implementado |
| PR-B03 | Cobranças avulsas Pix e boleto | Planejado |
| PR-B04 | Webhooks e pagamentos | Planejado |
| PR-B05 | Recorrência | Planejado |
| PR-B06 | Reconciliação e inadimplência | Planejado |
| PR-B07 | Homologação e produção | Planejado |
