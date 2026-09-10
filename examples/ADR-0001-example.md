# ADR-0001: Use PostgreSQL as primary datastore / Usar PostgreSQL como datastore principal

| Field / Campo | Value / Valor |
|---------------|---------------|
| Status | Accepted |
| Date / Data | 2026-01-15 |
| Deciders / Decisores | @team |

## Context / Contexto

**EN:** We need a relational store with strong consistency and good tooling.

**PT:** Precisamos de um store relacional com consistência forte e bom tooling.

## Decision / Decisão

**EN:** Adopt PostgreSQL 16 as the primary database.

**PT:** Adotar PostgreSQL 16 como base de dados principal.

## Consequences / Consequências

### Positive / Positivas
- Mature ecosystem / Ecossistema maduro
- JSONB when needed / JSONB quando necessário

### Negative / Negativas
- Operational ownership / Responsabilidade operacional

## Alternatives / Alternativas

1. MySQL
2. Managed document store only
