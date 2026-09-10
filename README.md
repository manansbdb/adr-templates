<p align="center">
  <img src="docs/banner.svg" alt="ADR Templates banner" width="100%" />
</p>

<h1 align="center">adr-templates</h1>

<p align="center">
  <strong>EN</strong> Architecture Decision Record templates + index + example<br/>
  <strong>PT</strong> Templates de Architecture Decision Record + índice + exemplo
</p>

<p align="center">
  <a href="https://github.com/manansbdb/adr-templates/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge" alt="MIT" /></a>
  <img src="https://img.shields.io/badge/lang-EN%20%7C%20PT-3b82f6?style=for-the-badge" alt="EN PT" />
  <img src="https://img.shields.io/badge/ADR-0ea5e9?style=for-the-badge" alt="ADR" />
  <a href="#support--apoio"><img src="https://img.shields.io/badge/donate-BTC-f59e0b?style=for-the-badge" alt="Donate BTC" /></a>
</p>

---

## What it does / Para que serve

| English | Português |
|---------|-----------|
| **ADR templates**, an index page, and a filled example for architecture decisions. | **Templates ADR**, página de índice e um exemplo preenchido. |
| Copy into `docs/adr/` and number decisions sequentially. | Copia para `docs/adr/` e numera as decisões em sequência. |

```mermaid
flowchart LR
  A["❓ Decision needed"] --> B["📄 ADR-template.md"]
  B --> C["📚 ADR-index.md"]
  C --> D["✅ Recorded decision"]
  style A fill:#f59e0b,stroke:#b45309,color:#fff
  style B fill:#0ea5e9,stroke:#0369a1,color:#fff
  style C fill:#6366f1,stroke:#4338ca,color:#fff
  style D fill:#22c55e,stroke:#15803d,color:#fff
```

---

## Install / Instalação

### 1) Clone / Clona

```bash
git clone https://github.com/manansbdb/adr-templates.git
cd adr-templates
```

### 2) Apply / Aplica

```bash
mkdir -p /path/to/your-project/docs/adr
cp templates/ADR-template.md /path/to/your-project/docs/adr/
cp templates/ADR-index.md /path/to/your-project/docs/adr/
cp examples/ADR-0001-example.md /path/to/your-project/docs/adr/
```

### Requirements / Requisitos

- `git`
- No runtime dependencies

---

## Quick start / Início rápido

```bash
git clone https://github.com/manansbdb/adr-templates.git
cp adr-templates/templates/ADR-template.md ./docs/adr/ADR-0002.md
```

---

## Contents / Conteúdos

| Path | Purpose / Função |
|------|------------------|
| `templates/ADR-template.md` | Blank ADR |
| `templates/ADR-index.md` | Index of ADRs |
| `examples/ADR-0001-example.md` | Filled example |
| `SUPPORT.md` | Donations / Doações |

---

## Project layout / Estrutura

```text
adr-templates/
├── docs/banner.svg
├── templates/ADR-template.md
├── templates/ADR-index.md
├── examples/ADR-0001-example.md
├── SUPPORT.md
└── README.md
```

---

## Support / Apoio

Bitcoin donations welcome / Doações em Bitcoin bem-vindas:

```
bc1q0qfnlnxyum9u45stzxe0a7jnhtj4j0usfkqdjw
```

See [SUPPORT.md](./SUPPORT.md).

---

## License / Licença

[MIT](./LICENSE) © 2026 manansbdb
