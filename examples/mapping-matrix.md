# Use case -> risk -> approved tool (example rows)

| Use case | Data | Lane | Approved path |
|---|---|---|---|
| Draft internal email | Internal | Green | Approved assistant, standard tenant |
| Summarize customer calls | Confidential/personal | Yellow | Approved assistant, no-training tier, retention set |
| Agent with production database write | Regulated/secrets | Red | Named approval, sandbox first, kill switch, full tool-call logging |
