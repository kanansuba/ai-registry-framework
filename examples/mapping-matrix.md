# Use case -> risk -> approved tool (example rows)

| Use case | Surface | Data | Lane | Approved path |
|---|---|---|---|---|
| Draft internal email | S1 Browser & SaaS AI | Internal | Green | Approved assistant, standard tenant |
| Summarize customer calls | S1 Browser & SaaS AI | Ordinary customer data | Yellow | Approved assistant, no-training tier, retention set |
| Agent with production database write | S5 Internal & customer-facing apps | Regulated/secrets | Red | Named approval, sandbox first, kill switch, full tool-call logging |
