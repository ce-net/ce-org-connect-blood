---
name: ce-browser-and-cap-hosting
description: Install CE-Net Browser and ce-scale, package and host any app, lab, graph, map, digital twin, or service as an independent ce://<slug> .cell/ capability (TRANA-CAP-CONTENT-1.0), register it dynamically in ce://trana and ce://market, and enforce default-deny capability auth with zero loopback leaks.
license: MIT OR Apache-2.0
metadata:
  version: 1.0.0
  origin: ce-net-installer
---

# CE-Net Browser & Separate `ce://` Capability Hosting

Portable onboarding skill installed by `ce-net-up.sh` (Command 1 of the CE-Net 2-command installer).

## 2-Command Quickstart

```sh
# Command 1: Install ce-cap-init + this AI agent skill + check https://ce-net.com/mcp
sh ce-net-up.sh

# Command 2: Scaffold an independent TRANA-CAP-CONTENT-1.0 capability
ce-cap-init <slug> --org <org-slug>
```

## Core Rules

1. **Zero Monolith Hardcoding:** Host every app, lab, graph, map, digital twin, or tool as its own `ce://<slug>` capability (`TRANA-CAP-CONTENT-1.0`) exposing `/.well-known/ce-capability.json`, `.cell/dna.json`, and `/api/trana/catalog`.
2. **Pure `ce://` URIs Only:** Emit and open pure `ce://<slug>` URIs only. Never hardcode or leak loopback router URLs, `http://` internal addresses, `javascript:`, `file:`, `data:`, or `..` traversal paths.
3. **Default-Deny Capability Auth:** Bind local servers to loopback only, keep Ed25519 `--trusted-issuer` verification enabled on `ce-scale`, and verify anonymous requests fail closed (`capability_denied`).
4. **Cross-Org Peering & Attenuation:** Scope every cross-org grant (`OrgPeerGrant`) to explicit `ce://<slug>` URIs, explicit rights, and bounded TTL. Attenuation can only narrow rights, caps, and TTL; revoking a parent cascades to all children.
5. **Hardware Passkey Locks:** `Pay`, `SignLegal`, `PermanentDelete`, and `ExternalSend` always require hardware approval via `ce://approve`.

## Hosting & Dynamic Registration

```sh
# Bring up private post-quantum mesh
ce-scale up
ce-scale status

# Validate & deploy a scaffolded capability
ce-dot compliance ./<slug>
ce-scale-deploy <slug> ./<slug>
ce-scale-deploy verify <slug>
ce-open ce://<slug>

# Optional: inspect catalog and bundle
ce-open ce://installer
ce-open ce://market
ce-open ce://trana
```

Register into `ce://trana` dynamically via capability-gated `POST /api/capabilities/register` (`Right.MediaPublish`) with JSON body:
`{"ce_uri":"ce://<slug>","title":"<Title>","kind":"<domain>","owner":"org:<org-slug>","catalog_path":"/api/trana/catalog","item_count":1}`.

## Org-Connect Core (`cell:ce.org_connect@1.0.0`)

```sh
ce-org-connect self-check
ce-org-connect create-org --slug <org> --name "<Name>" --owner-key <hex> --caps ce://<slug> --state state.json
ce-org-connect peer-grant --from org:<a-org> --to org:<b-org> --caps ce://<slug> --rights read,catalog --ttl-s 3600 --state state.json
ce-org-connect authorize --from org:<b-org> --to org:<a-org> --cap ce://<slug> --right read --grant-id <id> --state state.json
ce-org-connect revoke --from org:<a-org> --grant-id <id> --state state.json
```
