---
title: "Passing Pester Is Not Enough: Eight Silent Bugs Caught by Offline AD and AD CS Verification"
deck: "Upstream Pester tests passed 11/11, yet testing against real .NET ACL objects, primary Microsoft protocol constants, PowerShell operator precedence, and adversarial CSRs exposed silent zero-finding bugs, swapped GUIDs and bitmasks, dropped computer accounts, and an unblocked ESC1 UPN SAN."
date: 2026-12-09
domain: Security
author: Koality-Assured
reading_time: 8 min read
canonical_url: "https://ketron.dev/blog/ad-adcs-offline-audit-verification"
related_whitepaper: "https://github.com/Koality-Assured/koality-whitepapers/blob/main/papers/Security/ad-adcs-offline-audit-verification/PAPER.md"
related_whitepaper_route: "https://ketron.dev/wp/ad-adcs-offline-audit-verification"
---

# Passing Pester Is Not Enough: Eight Silent Bugs Caught by Offline AD and AD CS Verification

Green unit tests on mock Active Directory dictionaries prove very little about what happens when an audit script hits a live `AD:\` provider drive. When we verified four PowerShell AD and AD CS auditors (`Koality-Assured/powershell-scripts@ced42808`), a PKCS #10 CSR validator (`Koality-Assured/PowerShell-PKI-Tools@bea944f9`), and a Python GPO snapshot evaluator (`evaluate_ad_gpo_snapshot.py`) offline against synthetic `corp.example.com` fixtures, the existing PKI Pester suite passed `11/11` assertions (`1.19 s`). Yet running those exact scripts against genuine `.NET` ACL types, primary Microsoft specification constants, single-object `StrictMode` outputs, and adversarial CSRs uncovered eight script-level defect sites across seven bug classes, three AD CS template blind spots, two CSR enforcement gaps, and one JSON schema collision.

> **Read the companion white paper:** [open the full white paper on ketron.dev](https://ketron.dev/wp/ad-adcs-offline-audit-verification) for the complete `[MS-CRTD]` / `[MS-WCCE]` / KB5014754 protocol tables, the 15-CSR and 20-scenario verification matrices, the before/after remediation delta, and the reproducible offline harness. You can also inspect the [source paper on GitHub](https://github.com/Koality-Assured/koality-whitepapers/blob/main/papers/Security/ad-adcs-offline-audit-verification/PAPER.md).

## Mocked ACL dictionaries hide `.SecurityIdentifier` failures on `AD:\` drives

Two of the four AD/AD CS auditors, `PKI/Test-ADCSCertificateTemplates.ps1` (line `262`) and `ActiveDirectory/Test-ADAdminSDHolderDrift.ps1` (line `171`), read `$ace.SecurityIdentifier` on access rules returned by `Get-Acl`. That works when a Pester mock returns a `PSCustomObject` with a `.SecurityIdentifier` property attached.

On a real Windows `AD:\` drive, `Get-Acl` returns `System.DirectoryServices.ActiveDirectoryAccessRule` objects. Those `.NET` objects expose `.IdentityReference`, not `.SecurityIdentifier`. Under `Set-StrictMode -Version Latest`, referencing `$ace.SecurityIdentifier` throws a property-not-found exception inside a `try/catch` block. Both scripts catch the exception, emit at most a warning, and return **`0` findings** on an ESC1 certificate template (`B1a`) or an `AdminSDHolder` `WriteDacl` backdoor (`B15a`).

```powershell
# Fails silently inside try/catch on real .NET ActiveDirectoryAccessRule objects
$sid = $ace.SecurityIdentifier.Value

# Safe translation on real .NET ActiveDirectoryAccessRule objects
$sid = $ace.IdentityReference.Translate([System.Security.Principal.SecurityIdentifier]).Value
```

Because `Translate()` can still raise `IdentityNotMappedException` on orphaned SIDs that already hold a raw SID string or an unresolvable principal, production code should handle `IdentityReference.Value` directly when it is already a `SecurityIdentifier` and catch translation errors explicitly rather than swallowing `MissingPropertyException` across an entire template loop.

## PowerShell's comma operator drops every computer account from delegation sweeps

In `ActiveDirectory/Test-ADKerberosDelegation.ps1` (lines `191-194`), the domain-wide sweep constructed `$queryFilters` using an unparenthesized comma between two `-f` format expressions:

```powershell
# Broken at baseline: binary comma binds tighter than -f, dropping the computer filter
$queryFilters = "(&(objectClass=user)...{0})" -f $UAC_ACCOUNTDISABLE, "(&(objectClass=computer)...{0})" -f $UAC_ACCOUNTDISABLE

# Fixed in PR #4: explicit array wrapping evaluates both -f expressions
$queryFilters = @(
    ("(&(objectClass=user)...{0})" -f $UAC_ACCOUNTDISABLE),
    ("(&(objectClass=computer)...{0})" -f $UAC_ACCOUNTDISABLE)
)
```

In PowerShell, the binary comma operator (`,`) has higher precedence than `-f`. PowerShell evaluates the right-hand array before applying `-f`, passing the computer LDAP filter string as an unused second format argument to the first string. That reduces `$queryFilters` to a single user-only LDAP query.

During our offline domain sweep (`B11a-B14`), the baseline script flagged `svc-web-s4u` (`AD-DELEG-002`) and `adm-unprotected` (`AD-DELEG-003`), while silently missing both `SRV-APP01$` (unconstrained delegation, `0x00080000`) and `SRV-RBCD01$` (RBCD via `msDS-AllowedToActOnBehalfOfOtherIdentity`). Targeted `-Identity` lookups (`B11b-B13b`) caught both servers and spared `DC01$`, confirming the detection logic worked once the computer object actually reached it. Grouping each `-f` expression inside `@( ("..." -f $UAC_ACCOUNTDISABLE), ("..." -f $UAC_ACCOUNTDISABLE) )` restores the computer sweep.

## Swapped protocol constants, explicit `Deny` ACEs, scalar `.Count` crashes, and AD CS blind spots

Once we shimmed `.SecurityIdentifier` in Compat Mode and checked every script against primary `[MS-CRTD]`, `[MS-WCCE]`, and Active Directory Schema definitions, seven more issues surfaced on `@ced42808`:

- **Wrong ESC1 subject flag (`0x00010000` vs. `0x00000001`) (`B2`, `B2b`, `B2c`):** `Test-ADCSCertificateTemplates.ps1` (line `90`) keyed ESC1 on `0x00010000` (`CT_FLAG_ENROLLEE_SUPPLIES_SUBJECT_ALT_NAME`) rather than `0x00000001` (`CT_FLAG_ENROLLEE_SUPPLIES_SUBJECT`). Because `[MS-WCCE]` 3.2.2.6.2.1.4.5.9 requires the CA to ignore `0x00010000` on the server side, baseline `ced42808` missed genuine `0x00000001` templates (`ESC1-Classic` and `ESC1-AutoEnroll`) while falsely flagging `ESC1-ClientSanFlagOnly` (`0x00010000` alone) as `PKI-ESC-001` Critical.
- **Wrong AD Schema enrollment and autoenrollment GUIDs (`Test-ADCSCertificateTemplates.ps1:101-102`):** Baseline `@ced42808` defined `...befb` instead of `0e10c968-78fb-11d2-90d4-00c04f79dc55` for `Certificate-Enrollment` and `a05b8cc2-17bc-402b-a706-e1904e5230f7` instead of `a05b8cc2-17bc-4802-a710-e7c15ab866a2` for `Certificate-AutoEnrollment`, failing to match real AD Schema extended-right ACEs.
- **Swapped DCSync GUIDs and explicit `Deny` ACE false positive (`B17-B20`):** `ActiveDirectory/Test-DCSyncReplicationRights.ps1` swapped `DS-Replication-Get-Changes` (`1131f6aa-9c07-11d1-f79f-00c04fc2dcd2`) and `DS-Replication-Get-Changes-In-Filtered-Set` (`89e95b76-444d-4c62-991a-0facbeda640c`) on lines `97-98`, misclassifying `1131f6aa` grants as `Medium` (`In-Filtered-Set`) and `89e95b76` grants as `High` (`Get-Changes`). Lines `210-306` also omitted `AccessControlType -eq 'Allow'`, causing an explicit `Deny` ACE for synthetic SID `...-1399` to report as a `Critical` DCSync false positive.
- **Single-template `StrictMode` crash (`B1b`):** When `Get-ADObject` returned a single certificate template instead of an array, `Test-ADCSCertificateTemplates.ps1` (line `225`) threw `The property 'Count' cannot be found on this object` under `Set-StrictMode -Version Latest`. Wrapping results in `@($templates).Count` eliminates the scalar failure.
- **ESC9 `CT_FLAG_NO_SECURITY_EXTENSION` (`0x00080000`) uninspected (`B4`):** Templates carrying `0x00080000` in `msPKI-Enrollment-Flag` suppress the `szOID_NTDS_CA_SECURITY_EXT` (`1.3.6.1.4.1.311.25.2`) SID extension even under KB5014754 Full Enforcement. Baseline `Test-ADCSCertificateTemplates.ps1` returned `0` findings.
- **`msPKI-Certificate-Application-Policy` divergence (`B5`):** Schema v2+ templates can carry authentication OIDs in `msPKI-Certificate-Application-Policy` while `pKIExtendedKeyUsage` is `$null`. Baseline logic ignored the second attribute, and `@($null).Count -eq 1` defeated the empty-EKU fallback, returning `0` findings.
- **Missing `BUILTIN\Account Operators` (`S-1-5-32-548`) in ESC4 (`B8b`):** Granting `GenericAll` to `Account Operators` on a published template produced `0` findings because `S-1-5-32-548` was absent from `$LOW_PRIV_SIDS`.

## CSR UPN spoofing and reserved-key collisions in Python evaluators

Testing outside the PowerShell AD suite caught two more silent gaps across PKCS #10 validation and JSON snapshot evaluation:

1. **UPN SAN spoofing in `Validation/Test-CsrRequest.ps1` (`PowerShell-PKI-Tools@bea944f9`):** Using OpenSSL `3.3.1`, we generated `synth_upn_san_spoof.req` with `CN=lowpriv-user.corp.example.com` and a Subject Alternative Name carrying both `DNS: lowpriv-user.corp.example.com` and `otherName` (`1.3.6.1.4.1.311.20.2.3`) set to `administrator@corp.example.com`. Baseline `Test-CsrRequest.ps1` extracted `Other(11): administrator@corp.example.com` and still returned `IsValid: true` with `0` UPN warnings under both Default and `-Strict` policies. We also verified that `$AllowedSignatureAlgorithms` (declared at lines `69-74`) was never enforced at lines `366-371`, and that the repo's `corrupted_signature.req` fails ASN.1 decoding before ever reaching `CheckSignature(0x1)` (requiring a valid-ASN.1 bitflipped fixture, `synth_tampered_sig_valid_asn1.req`, to test cryptographic rejection).
2. **Unreachable `group_policy.password.*` path in `evaluate_ad_gpo_snapshot.py`:** `_common.py` enforces `reject_credential_keys()`, exiting with code `2` whenever any JSON key matches `_FORBIDDEN_KEYS` (including `"password"`). Because the baseline evaluator looked up `group_policy.password.min_length` and `group_policy.password.history_count`, any snapshot matching that candidate path failed before evaluation (`credential field fixture.group_policy.password is not accepted`).

## Remediation state: verified offline, awaiting upstream merge

We built fixes across all three codebases and re-ran the offline suite in Fidelity Mode (`AUDIT_EXPECT_PATCHED=1`, zero ACL shims, 100% real `.NET ActiveDirectorySecurity` objects):

- **`Koality-Assured/powershell-scripts` PR #4 (`52d51f83`, open awaiting merge/CI):** Fidelity Mode passed `10/10` verification blocks (`1.72 s`, exit `0`, vs. `1.75 s` baseline), catching `B1a`, `B1b`, `B2` (`0x00000001` + `0e10c968-78fb-11d2-90d4-00c04f79dc55`), `B2b` (`a05b8cc2-17bc-4802-a710-e7c15ab866a2`), `B4` (`PKI-ESC-009`), `B5`, `B8b`, `SRV-APP01$` / `SRV-RBCD01$` in `B11a-B14`, and `B15a`, while sparing `B2c` (`0x00010000` alone) and suppressing the explicit `Deny` ACE in `B17-B20` (`0` false positives, with `1131f6aa` classified as `High` and `89e95b76` as `Medium`). Locally, the upstream Pester suite passed `72/72` (`4.55 s`) with `0` `adversarial_review.py` violations (`31.59 s` across 33 files); GitHub Actions passed Stages 1-4 and Python checks, while Stage 5 hit a pre-existing Pester 5 `Should Be` syntax incompatibility on `windows-latest`.
- **`Koality-Assured/PowerShell-PKI-Tools` PR #1 (`be99efc1`, open awaiting merge/CI):** `synth_upn_san_spoof.req` now emits an ESC1 warning under Default (`OID 1.3.6.1.4.1.311.20.2.3`) and fails (`IsValid: false`) under `-DisallowUpnSan` and `-Strict`, and `-AllowedSignatureAlgorithms @('sha384RSA','sha384ECDSA')` rejects `sha256RSA` and `sha256ECDSA`. Locally, Pester passed `47/47` (`2.6 s`), Python passed `5/5` (`6.763 s`), and `adversarial_review.py` reported `0` violations (`17.20 s`); GitHub Actions hit a pre-existing `setup-python@v5` `cache: 'pip'` failure caused by missing `requirements.txt` / `pyproject.toml`.
- **`evaluate_ad_gpo_snapshot.py` (local working branch):** Renamed the candidate schema path to `group_policy.password_policy.*`, passing `corp-ad-gpo-password-policy.json` (`exit 0`, `12/0/0`) and `10/10` unit tests (`0.008 s`) while keeping `"password"` rejected at exit `2`.

Because PR #1 and PR #4 are still open as of `2026-12-09`, `main` on those upstream repositories still reflects the audited baseline commits (`bea944f9` and `ced42808`).

## Three verification rules for defensive AD tooling (and what remains unmeasured)

1. **Test PowerShell ACL auditors with real `.NET ActiveDirectorySecurity` objects.** Construct `ActiveDirectoryAccessRule` instances in Pester rather than `PSCustomObject` mocks so `.IdentityReference` and `AccessControlType` bugs fail fast in CI.
2. **Test PowerShell arrays and operators on single-item and multi-type fixtures.** Parenthesize `-f` expressions inside array literals, wrap `Get-ADObject` outputs with `@(...)` under `Set-StrictMode -Version Latest`, and query both `pKIExtendedKeyUsage` and `msPKI-Certificate-Application-Policy`.
3. **Include negative protocol payloads in CSR and JSON suites.** Test CSR validators with mixed `CN` plus `otherName` UPN SANs and valid-ASN.1 bitflipped signatures, and verify that schema paths never collide with credential-key denylists.

**Explicit unmeasured scope:** Every run in this verification suite executed offline on Windows PowerShell `5.1` against synthetic `corp.example.com` fixtures. `PKI/Test-ADCSAuthorityPosture.ps1`, ESC5-ESC7 abuse chains, live HTTP/EPA probing for ESC8, live RSAT `ActiveDirectory` cmdlets, live Domain Controller / CA / KDC behavior, and PowerShell `7+` execution were not measured.

---

### Resources & Links

- **White paper on ketron.dev:** [Deterministic Offline Verification of Active Directory and AD CS Escalation Auditors](https://ketron.dev/wp/ad-adcs-offline-audit-verification)
- **Canonical source paper:** [Read PAPER.md on GitHub](https://github.com/Koality-Assured/koality-whitepapers/blob/main/papers/Security/ad-adcs-offline-audit-verification/PAPER.md)
- **Web route:** [ketron.dev/blog/ad-adcs-offline-audit-verification](https://ketron.dev/blog/ad-adcs-offline-audit-verification)
- **Audited public repositories & open remediation PRs:** [`Koality-Assured/powershell-scripts`](https://github.com/Koality-Assured/powershell-scripts) ([PR #4](https://github.com/Koality-Assured/powershell-scripts/pull/4)), [`Koality-Assured/PowerShell-PKI-Tools`](https://github.com/Koality-Assured/PowerShell-PKI-Tools) ([PR #1](https://github.com/Koality-Assured/PowerShell-PKI-Tools/pull/1))
