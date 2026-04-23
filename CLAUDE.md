# CLAUDE.md — api.sh

Deep API exploitation scanner — GraphQL introspection, REST abuse, WebSocket, SOAP/XXE, rate bypass, schema harvest.

## What It Does

8-phase API security scanner focusing on API-specific vulnerabilities:
1. GraphQL introspection & schema extraction
2. GraphQL exploitation (field brute, batching, nested query DoS)
3. GraphQL operation enumeration
4. REST abuse (method switching, version downgrades)
5. WebSocket exploitation
6. SOAP/XXE in XML APIs
7. Rate limit bypass techniques
8. API schema/documentation harvesting

Works on both domain lists (finds /api endpoints) and direct API URL lists.

## When to Use

- When hunt.sh finds API endpoints (phase 3)
- For deep-dive on REST/GraphQL/SOAP endpoints
- Before access.sh for auth bypass on APIs
- To extract API schemas for documentation

## Common Commands

```bash
# From domain list (finds /api endpoints)
api --target "Target" --domains scope.txt --platform bugcrowd

# From API endpoint list
api --target "Target" -u api_endpoints.txt --platform hackerone

# Resume
api --resume ./hunts/Target_API_20260423_120000
```

## Integration

Reads from hunt.sh phase 3 output, feeds to access.sh for auth testing.

---

MIT License. Sharon-Needles OSINT toolkit.
