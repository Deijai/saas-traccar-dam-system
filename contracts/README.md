# Contratos executáveis

## Regra

Specs explicam intenção, regras e aceite. Arquivos deste diretório são contratos técnicos normativos por etapa. Mudança de contrato começa na spec/ADR e atualiza estes arquivos antes da implementação.

## Etapa 1

- `openapi/phase-1.openapi.json`: OpenAPI 3.1 de autenticação, núcleo de tenants/RBAC e auditoria.
- `database/phase-1.schema.prisma`: modelo Prisma 7 de identidade, tenancy, RBAC, sessões, auditoria e outbox.
- `database/phase-1-migration-requirements.md`: constraints SQL, seeds, RLS PoC e validações que complementam Prisma.

## Validações obrigatórias

```powershell
npx.cmd --yes prisma@7 format --schema contracts\database\phase-1.schema.prisma
npx.cmd --yes prisma@7 validate --schema contracts\database\phase-1.schema.prisma
npx.cmd --yes @redocly/cli lint contracts\openapi\phase-1.openapi.json
```

Fixar versões exatas das ferramentas no repositório da API quando a implementação começar. Os comandos acima usam major explícito apenas para validar o contrato documental atual.

