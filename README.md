# CarIn.pt public API

Read-only API of [CarIn.pt](https://carin.pt/), a used-vehicle marketplace in Portugal (cars, motorcycles, motorhomes, vans). No key, no sign-up.

- **Spec:** [`openapi.yaml`](openapi.yaml) (OpenAPI 3.1) — live copy at https://carin.pt/openapi.yaml
- **Docs:** https://carin.pt/en/data-and-api/ (PT: https://carin.pt/dados-e-api/)
- **API catalog (RFC 9727):** https://carin.pt/.well-known/api-catalog
- **MCP server for AI assistants:** https://carin.pt/mcp — see [carin-pt/mcp](https://gitlab.com/carin-pt/mcp)

## Examples

Search listings (filters as on the site: `marca`, `modelo`, `distrito`, `combustivel`, `caixa`, `preco_min/max`, `ano_min/max`, `km_min/max`, `tipo=car|motorcycle|camper|commercial|all`):

```bash
curl 'https://carin.pt/api/catalog/listings?marca=bmw&distrito=porto'
```

Keep a copy in sync, sold and removed listings included, following `next_cursor`:

```bash
curl 'https://carin.pt/api/catalog/listings?tipo=all&updated_since=2026-12-01T00:00:00Z'
```

One listing:

```bash
curl 'https://carin.pt/api/catalog/listings/<slug>'
```

## Terms

- Data under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): credit "CarIn.pt" with a link to https://carin.pt/.
- Tax figures (IUC, ISV) are estimates from the law's tables, not the tax authority's.
- Limit: 60 requests a minute per address on the listings API and MCP; above it, 429 with `Retry-After`. GET answers carry open CORS.
- Contact: suporte@carin.pt
