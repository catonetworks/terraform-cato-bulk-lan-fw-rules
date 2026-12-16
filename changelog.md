# Changelog

## 0.2.0 (2026-12-16)

### Features
- Added brownfield adoption: new `import_from_ids` input (bool, default `false`). When `true`, this module's sections, sub-sections, sub-policies, network rules, and firewall rules are IMPORTED from their existing Cato ids (read from the export) instead of created. Requires Terraform >= 1.16.0.

## 0.1.1 (2026-12-15)

### Fixes
- Fixed move-rule section resolution: main-policy/sectionless rules (`section_name ""`)
  now resolve to a synthesized default section instead of erroring "section not found".

## 0.1.0 (2026-12-15)

### Features
- Added optional input `section_id_to_start_after` (reserved; not yet honored
  for this family — provider move-rule has no section_to_start_after_id attribute).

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
