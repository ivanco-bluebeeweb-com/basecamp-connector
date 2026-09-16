# Test & Verification Ledger — Basecamp Connector

**App ID:** `basecamp-connector`  
**Last Updated:** 2026-09-16  
**Registration Target:** https://launchpad.37signals.com  
**Auth Mechanism:** OAuth Bearer Token + Account ID  
**Core Domain Scope:** Projects: projects, todos, message boards  

---

## 1. Test History & Stage Breakdown

| Date | Verification Stage | Method | Result | Evidence / Details |
|---|---|---|---|---|
| 2026-08-31 | Platform Contract Audit | Static Parser | ✅ Passed | Fixed ActionResult/Entity signatures, secrets declared |
| 2026-09-15 | PST D-Layer Verification | D1-D4 Standard | ✅ Passed | Zero secret leak, strict typing, schema alignment |
| Pending | Live Screen/GUI Registration | OS Mouse/Keyboard (cliclick/Chrome) | ⏳ Ready | Awaiting account signup & API token issuance |
| Pending | Live Provider CRUD E2E | Vendor API + ctx.store | ⏳ Ready | Awaiting Live Token |

---

## 2. Capability Matrix & Tools Audited (15 tools)

- `connect_basecamp`: contract validated (PST ready)
- `list_connections`: contract validated (PST ready)
- `disconnect_basecamp`: contract validated (PST ready)
- `list_projects`: contract validated (PST ready)
- `get_project`: contract validated (PST ready)
- `create_project`: contract validated (PST ready)
- `list_todos`: contract validated (PST ready)
- `create_todo`: contract validated (PST ready)
- `complete_todo`: contract validated (PST ready)
- `uncomplete_todo`: contract validated (PST ready)
- `list_messages`: contract validated (PST ready)
- `post_message`: contract validated (PST ready)
- `list_webhooks`: contract validated (PST ready)
- `create_webhook`: contract validated (PST ready)
- `audit_basecamp_health`: contract validated (PST ready)

---

## 3. Screen / Browser Test Execution Protocol (For Next Session)
1. Launch Chrome directly to `https://launchpad.37signals.com`.
2. Complete signup / OAuth via `vlad@bluebeeweb.com`.
3. Extract `OAuth Bearer Token + Account ID` via GUI navigation.
4. Call `connect_basecamp_connector` in Imperal OS panel.
5. Run live create/read/delete verification cycle with Zero Residue.
