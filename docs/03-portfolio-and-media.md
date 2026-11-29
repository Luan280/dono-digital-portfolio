# Portfolio & Media

> Parte do estudo de caso da [Dono Digital](../README.md).

---

# Publishing Rules

Um projeto só pode ser publicado quando cumpre todas as regras, **garantidas no banco de dados**:

- divulgação autorizada pelo cliente (com data e referência) ou dispensada;
- categoria, tipo, autoria e conteúdo mínimo preenchidos;
- capa com texto alternativo;
- data de publicação;
- links externos apenas em `https`.

Slugs têm formato validado e histórico: se um projeto muda de endereço, o endereço antigo redireciona.

# Three Layers of Integrity

| Camada | Responsabilidade |
|--------|------------------|
| Banco de dados | `CheckConstraint` e `UniqueConstraint` para tudo o que cabe em uma linha |
| Serviços de domínio | Caminho único de escrita, com transação e regras entre registros |
| Admin | Interface, permissões, prévia e auditoria |

# Secure Media Delivery

```mermaid
sequenceDiagram
    participant B as Navegador/CDN
    participant N as Nginx
    participant D as Django
    participant DB as PostgreSQL
    B->>N: GET /midia/<uuid>.webp
    N->>D: encaminha
    D->>DB: O arquivo pertence a um projeto visível?
    alt sim
        D-->>B: 200 ou 304 (ETag)
    else não ou revogado
        D-->>B: 404
    end
```

- **Nenhum diretório de mídia é público.** O Nginx nunca serve `/media/`.
- Só nomes gerados pelo domínio (`<uuid>.webp`); nenhum caminho livre.
- **Variantes responsivas** (480, 960 e 1440 px) e imagem de Open Graph são geradas no upload, nunca em uma requisição pública.
- **Revalidação obrigatória:** `Cache-Control: public, no-cache` com `ETag`. Se o cliente revoga a autorização, a imagem passa a responder 404 imediatamente, mesmo para quem já tinha o arquivo em cache.
- Uploads passam por allowlist, verificação de conteúdo e reprocessamento.
