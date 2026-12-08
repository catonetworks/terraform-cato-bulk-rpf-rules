# Changelog

## 0.0.6 (2026-12-07)

### Fixes
- Always emit `description` (empty string when absent) and `forward_icmp` (false when
  absent) on each remote-port-forward rule. Provider `>= 2.0.1` marks both Required;
  conditionally omitting them made the rule object non-conforming
  ("attribute description is required") for rules exported with an empty value.
- Fix the `rule_ids` output to read the id nested under `rule`.

## 0.0.5 (2026-12-01)

### Fixes
Provider `>= 2.0.1` requires more of the `cato_remote_port_forward_rule` schema to be
always present than 0.0.4 handled:
- Always emit `remote_ips` with all keys (`global_ip_range`/`ip`/`ip_range`/`subnet`,
  each `[]` when absent); previously omitted entirely when a rule had no remote IPs.
- Emit `tracking`'s `mailing_list`/`subscription_group`/`webhook` as `[]` when absent
  (they are required, not just the parent `tracking` block that 0.0.4 added).
- Fix the `rule_ids` output to read `rule.id` (the id is nested under `rule`), not the
  non-existent top-level `.id`.

## 0.0.4 (2026-12-01)

### Fixes
- Always emit the `tracking` block on `cato_remote_port_forward_rule` (defaulting
  to disabled) instead of omitting it when tracking is off. Provider `>= 2.0.1`
  makes `tracking` required, which broke `plan`/`apply` for rules without tracking.

## 0.0.3 (2026-12-01)

### Fixes
- Align the bulk move resource with the published Cato provider: renamed
  `cato_bulk_rpf_move_rule` to `cato_bulk_remote_port_forward_move_rule` — the type
  registered by provider `>= 2.0.1`. The abbreviated name was never published,
  so `terraform plan` failed with "provider does not support resource type".
- Also renamed `cato_remote_port_fwd_rule` / `cato_remote_port_fwd_section` to
  `cato_remote_port_forward_rule` / `cato_remote_port_forward_section` to match
  the provider-registered types.
- Require the Cato provider `>= 2.0.1` (was `>= 2.0.0`; the renamed resources
  are not registered in 2.0.0).

## 0.0.2 (2026-11-24)

- Require the Cato provider `>= 2.0.0` (now GA on the Terraform Registry).
- README: replaced the early-access/beta provider notice with a GA notice.

## 0.0.1 (2026-11-04)

- Initial release: bulk management of Remote Port Forwarding rules & sections from a catocli JSON export, name-keyed state addressing.
- `allow_empty_policy` safety guard — planning fails on a 0-rule JSON unless explicitly allowed, protecting against truncated or wrong-tenant exports.
- README documents two brownfield-import options: native Terraform `import` blocks (recommended) and the `catocli import rpf_rules_to_tf` CLI alternative.
