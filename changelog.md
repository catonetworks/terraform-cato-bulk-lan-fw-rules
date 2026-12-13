# Changelog

## 0.0.4 (2026-12-13)

### Fixes
- Support sectionless policies and sub-policy-root rules in the move resource. The provider treats
  `section_name ""` as the policy root; main-policy rows (no sub-policy) are now fed to the move
  target regardless of section, and sub-policy-ROOT rules (sub-policy set, section `""`) are included
  in the `""` bucket so the current/target membership check passes (no move is emitted for them — they
  were already created in-place). Fixes `section "" has N current but 0 target` on a fully sectionless
  LAN firewall policy. `sub_policy` rows no longer require a named section.

## 0.0.3 (2026-12-01)

### Changes
- Require the Cato provider `>= 2.0.1` (was `>= 2.0.0`).

## 0.0.2 (2026-11-24)

### Changes
- Require the Cato provider `>= 2.0.0` (now GA on the Terraform Registry).
- README: replaced the early-access/beta provider notice with a GA notice.

## 0.0.1 (2026-11-04)

### Features
- Initial release: bulk management of LAN Firewall (socketLan) rules &
  sections — including sub-policy-owned sections, sub-policies, network
  rules, and each network rule's nested child firewall rules, plus full
  ordering — from a catocli JSON export, with name-keyed state addressing.
- Added `allow_empty_policy` safety guard — planning fails when the policy
  JSON contains 0 rules unless explicitly allowed, protecting against
  truncated or wrong-tenant exports mass-destroying a live policy.
- README: brownfield import documentation covers two options — native
  Terraform `import` blocks (recommended, declarative/previewable) and the
  `catocli import lan_fw_rules_to_tf` imperative alternative.
