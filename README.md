# Belo AI Agent Skills

**Data analysis you can verify.** Public [Agent Skills](https://agentskills.io/specification) maintained by [Belo AI](https://belo.ai).

## Skills

- `skills/belo/SKILL.md` — Analyze official public statistics in **Belo Lake** (FRED, Eurostat, OECD, ECB, BIS, World Bank, Google Data Commons, IBGE, and Banco Central do Brasil) or your own files and databases with SQL, R, or Python, and deliver phone-sized chart, table, and app cards plus pocket A5 methodology PDFs in Telegram and WhatsApp.

## Install

### Hermes Agent

```bash
# Direct from belo.ai well-known endpoint
hermes skills install https://belo.ai/.well-known/skills/belo/SKILL.md

# Or add this repository as a tap
hermes skills tap add belo-ai-app/belo-skills
hermes skills install belo-ai-app/belo-skills/belo
```

### OpenClaw / ClawHub

```bash
clawhub install @belo-ai/belo
```

### `skills.sh`

```bash
npx skills add belo-ai-app/belo-skills --skill belo
```

## Links

- Setup & connectors guide: https://belo.ai/connectors
- Support: https://belo.ai/support
- Privacy Policy: https://belo.ai/page/legal-privacy
- Terms of Service: https://belo.ai/page/legal-terms
