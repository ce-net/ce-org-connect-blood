# ce-org-connect-blood (`cell:ce.org_connect@1.0.0`)

Pure Blood `0.0.26` sovereign organization peering, capability onboarding, and 2-command universal installer kit (`ce://installer`).

- **License:** MIT OR Apache-2.0
- **Protocol:** `TRANA-CAP-CONTENT-1.0`
- **URI:** `ce://installer`

## 2-Command Universal Installer

```sh
# Standard mode (installs ce-cap-init, ce-cap-validate, 5 SKILL.md dirs, probes MCP)
sh installer/ce-net-up.sh

# Pure-POSIX mode (Alpine/BusyBox, zero python3/openssl/network required)
sh installer/ce-net-up.sh --cap-only

# Scaffold & validate (zero python3/jq/openssl)
ce-cap-init demo-lab --org acme-corp
ce-cap-validate ./demo-lab
```

Plain-text agent guide: `ce://installer/onboarding.txt` (29 lines).

## Org-Connect Commands

```sh
ce-org-connect self-check
ce-org-connect create-org --slug acme-corp --name "Acme Corp" --owner-key <hex> --caps ce://demo-lab --state state.json
ce-org-connect peer-grant --from org:acme-corp --to org:beta-labs --caps ce://demo-lab --rights read,catalog --ttl-s 3600 --state state.json
ce-org-connect attenuate --parent-id <opg-id> --from org:beta-labs --to org:gamma-io --caps ce://demo-lab --rights read --ttl-s 1800 --state state.json
ce-org-connect authorize --from org:gamma-io --to org:acme-corp --cap ce://demo-lab --right read --grant-id <child-id> --state state.json
ce-org-connect revoke --from org:acme-corp --grant-id <opg-id> --state state.json
ce-org-connect bundle --slug demo-lab --org acme-corp --title "Demo Lab" --kind labs
```
