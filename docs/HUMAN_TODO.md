# Human TODO

These are the things Claude can't do for you. Do them roughly in order. ⭐ = blocks phase 1.

> 🔐 **Never paste API keys into the chat or commit them.** Put them in the Claude Code environment's secrets (step 6) or your host's secret store.

## Coralogix

- [ ] ⭐ **1. Create the Coralogix org/team** for this project.
  - Tell Claude: the **region / domain** (for example `eu2.coralogix.com`, `coralogix.us`, `cx498.coralogix.com`). That determines the OTLP endpoint (`ingress.<domain>`) and API endpoint.
  - Tell Claude: the **team name**. It isn't secret.
- [ ] ⭐ **2. Create a "Send-Your-Data" API key** (ingestion only). This is what the collector uses.
- [ ] **3. Create a separate API key for management** (alerts, dashboards, parsing rules, TCO) for Terraform in phase 3. Give it least privilege if roles let you.
- [ ] ⭐ **4. Connect the Coralogix MCP server to Claude.** It already appears in this session as `Coralogix_Custom` but needs **authorization in your claude.ai connector settings**. After that, Claude can query logs and metrics directly.
- [ ] **5. Answer:** can Coralogix share dashboards publicly or anonymously on your plan? (See DASHBOARDS_AND_ALERTS → Public sharing.) Are there internal-only features you'd like this to showcase?

## Claude Code cloud environment

- [ ] ⭐ **6. Allow network hosts** for this environment: `api-v3.mbta.com`, `cdn.mbta.com`, `ingress.<your-cx-domain>`, and `api.<your-cx-domain>` (for Terraform). Claude can propose this change and you approve it, or you can set it in the environment settings.
- [ ] ⭐ **7. Add secrets** to the environment (Claude can show a secure form, or you can add them in settings):
  - MBTA API key → header `x-api-key` for host `api-v3.mbta.com`
  - Coralogix Send-Your-Data key → `Authorization: Bearer …` for host `ingress.<domain>`

## MBTA

- [ ] ⭐ **8. Register for a free MBTA V3 API key** at https://api-v3.mbta.com (portal sign-up). It raises the limit from 20 to 1,000 requests/min.

## Decisions for you

- [ ] **9. Hosting for 24/7 (phase 4):** Raspberry Pi at home, Fly.io (or similar ~$5/mo VM), or AWS Lambda? (See ARCHITECTURE → Hosting.) Not needed until phase 4.
- [ ] **10. Stations to watch** for the "next train" table. The default is Datadog's downtown set: Park St, Downtown Crossing, State, South Station, North Station, Government Center. Swap in your commute if you like.
- [ ] **11. Alert notifications:** email address or Slack webhook to send alerts to (phase 3).
- [ ] **12. Repo visibility:** keep it private until it's polished, then make it public for the portfolio?

## Ongoing

- [ ] Review and merge each phase's PR from your phone. Ask Claude to explain anything that's unclear; that's the learning part.
- [ ] Keep an eye on Coralogix data usage in the first few days after each phase ships.
