# SMB1001:2026 configuration settings

Settings extracted from Robert Crane's SMB1001 export scripts in the private `directorcia/patron` repository.

## Source

- Repository: https://github.com/directorcia/patron (private, read-only for this extract)
- Branch: `master` (this repository has no `main` branch)
- Commit: `5122c32c1c8d389a7c5c4797a0f72a93593d75ca` (2026-11-22, the latest commit that touches `smb1001/`)
- `smb1001/Export-SMB1001Controls.ps1` (5542 lines). Entra, Microsoft 365, and the official catalog.
- `smb1001/export-smb1001devicecontrols.ps1` (2888 lines). Intune and device checks. Merged into the same control ids. The same control is not written twice.

Catalog, intent, alignment, manual-control, domain, and remediation text was produced by parsing those functions and calling them under PowerShell 7. `Get-SMB1001RemediationTemplate` was called with `ControlName` `{ControlName}`, `ExporterCheckId` `{ExporterCheckId}`, and status `GAP`.

Status `GAP` is used because the function's compliant override is a regex match on `COMPLIANT`. `NON_COMPLIANT` and `PARTIALLY_COMPLIANT` match that pattern and would replace the fix text with "no immediate remediation required". The files keep the switch text. The override itself is copied on each service file as `remediationStatusOverride`.

Collection gates, name filters, and thresholds were read from the domain functions. They were not invented from the control title. Where a title implies a value the script never compares, the discrepancy is on that control and in the list below.

No tenant id, token, or customer-specific value is included. `{ControlName}`, `{ExporterCheckId}`, `{StatusReason}`, `{keyword}`, `{domain}`, `{accepted-domain}`, and `{id}` are placeholders.

## Files

| File | Controls | Official catalog rows | Automated gates |
| --- | ---: | ---: | ---: |
| `entra-id.json` | 11 | 10 | 4 |
| `exchange-online.json` | 3 | 2 | 0 |
| `sharepoint-onedrive.json` | 1 | 0 | 0 |
| `teams.json` | 1 | 0 | 0 |
| `intune-devices.json` | 13 | 9 | 9 |
| `defender.json` | 9 | 8 | 6 |
| `purview.json` | 7 | 6 | 0 |
| `governance-manual.json` | 16 | 16 | 0 |
| `controls-catalog.json` | 51 official + 10 exporter-only | 51 | |

Official catalog total: **51**. Official controls in the service files: **51**.

A control is filed under the service whose API the script actually calls. When the official title points somewhere else, `alignment` and `discrepancies` say so. Defender workload checks that the script reads from Intune `deviceConfigurations` stay in `defender.json`, and each setting's `source` is the Intune URL.

`1.5.0.0` (public website TLS) is in `governance-manual.json` because none of the workload files own external TLS. It is covered, not dropped.

SharePoint and Teams files contain only the tenant-settings snapshot. Neither script asserts a sharing level or a Teams policy value.

## Schema

Service files are UTF-8 JSON, no BOM, two-space indent.

Each control:

- `id`, `name` (official catalog name when the id is in the catalog), `levels` (the control id; the scripts store no certification tier), `domain` (1-5, or null for additional checks)
- `intent` and `intentKey`. Intent is `Get-SMB1001ControlIntent` for that key. A bare catalog id such as `2.1.0.0` returns the default sentence, because the switch keys have a suffix.
- `automated` and `assessmentMode`. `automated` is true only when the script sets COMPLIANT or NON_COMPLIANT or REVIEW_REQUIRED from a count or a threshold. `existence` means the gate is "at least one matching object". `threshold` means a numeric comparison. `manual`, `hardcoded-compliant`, and `inventory` are not automated.
- `exporterCheckId`, `exporterCheckName`, `alignment` (`EXACT`, `RELATED`, `NONE`), `alignmentNote`, `supportsOfficialControlId`
- `settings[]`: `name`, `expected`, `comparison`, `source`, `notes`
- `comparison` is `equals`, `<=`, `>=`, `exists`, `contains`, or `matches`. `matches` is PowerShell `-match`. `contains` covers `-like` and manual "must include" steps. `>=` with `expected` 1 is a count greater than zero.
- `expected` null with `exists` means the script reads the property and does not require a value.
- `requiredPermissions` is the relevant subset of the main script's `Connect-SMB1001Graph` scopes. The full lists are on each file as `declaredGraphScopes`.
- `remediation`: `steps` (the template `primary_fix`, then manual validation steps), `portalPath`, `script` (the graph or DNS template), `licence`, `effort` (minutes), `rollback`, `userImpact`
- `discrepancies` for catalog/intent/device-script drift on that control

`controls-catalog.json` lists every official control once, with the service file it lives in, plus `exporterOnlyChecks` for script checks that are not catalog rows.

## Discrepancies

### Catalog name, intent, and check do not describe the same thing

| Id | Catalog name | What the main script checks | Alignment |
| --- | --- | --- | --- |
| `1.1.0.0` | Engage a Technical Support Specialist (MSP with GDAP) | Global Administrator member count <= 2. No GDAP query. | EXACT |
| `1.6.0.0` | Ensure All Servers Are Updated and Patched | Web-filter policy display name | RELATED to 1.6.0.0 |
| `1.7.0.0` | Perform External Vulnerability Scanning | EASM service-plan name, plus Exchange email-policy counts | RELATED to 1.7.0.0 |
| `2.1.0.0` | Deactivate Unused Accounts | Authorization policy properties. No password length. | RELATED to 2.3.0.0 |
| `2.3.0.0` | Enforce Complex Passphrases | At least one user object | RELATED to 2.1.0.0 |
| `2.4.0.0` | Use Password Manager for Administrative Accounts | Conditional Access session controls | NONE |
| `2.7.0.0` | Secure VPN Access with MFA | Any device compliance policy | NONE |
| `2.8.0.0` | Implement Privileged Access Management (PIM/Key Vault) | Any enrollment configuration | NONE |
| `2.9.0.0` | Restrict User Permissions (Least Privilege) | Device restriction or general configuration profiles | RELATED to 2.9.0.0 |
| `2.10.0.0` | Implement Account Lockout Policies | iOS or Android device configurations. No lockout threshold. | NONE |
| `2.11.0.0` | Enforce Email Security (Anti-Spam, Anti-Malware) | Any managed app protection policy | NONE |
| `2.11.1.0` | Enable Advanced Threat Protection (Safe Links and Safe Attachments) | Authentication-methods signal. Safe Links cmdlets run under 1.7.0.0. | EXACT by id, evidence does not match the title |
| `2.12.0.0` | Configure SPF Records | SPF TXT lookup in the main script. Remote wipe in the device script. | EXACT |

Control 2.1 is the clearest naming drift. The catalog says deactivate unused accounts. The intent key `2.1.0.0_Password_Policy` says enforce tenant password policy. The collection key is `2.1.0.0_Password_Policies` (plural), so the HTML report's intent lookup misses and shows the default sentence. The exporter title is Configure Strong Password Policies. Alignment then points this check at official 2.3.0.0, whose catalog name is Enforce Complex Passphrases, while the 2.3 check itself is account inventory and is aligned back to 2.1.0.0.

Intent suffix mismatches that make `Get-SMB1001ControlIntent` return the default sentence for the collection key:

- `1.10.0.0_Office_Macro_ASR` versus intent `1.10.0.0_Office_Macro_Blocking`
- `1.12.0.0_EDR_Defender_Endpoint` versus intent `1.12.0.0_EDR_MDE`
- `2.1.0.0_Password_Policies` versus intent `2.1.0.0_Password_Policy`

### Checks that only test existence, or that hard-code a result

These gates do not compare a configuration value:

- Firewall, anti-virus, BitLocker, application control, ASR, EDR, browser, web filter, updates, local admin, device restrictions, MDM, app protection, compliance, and enrollment: a matching policy count of at least 1. Name filters such as `*Admin*`, `*Update*`, `*Edge*`, and `*Encrypt*` decide the match.
- Conditional Access `2.6.0.0`: any policy, including `disabled`.
- Account management `2.3.0.0`: any user object.
- MFA `2.5.0.0`: status is the literal `COMPLIANT` after a successful read. The phishing-resistant signal is calculated and then ignored by that status. The device script hard-codes the same status and does not calculate the signal.
- Authorization policy flags on `2.1.0.0` are read and not required to be false or true. There is no password length, complexity, or lockout number in either script. Official control `2.10.0.0` is account lockout, and the check never reads a lockout setting.
- SharePoint settings, Teams settings, Exchange admin settings, security defaults, and Secure Score are retrieved. No property is compared. `sharingCapability` is not read.
- `3.3.0.0` is named 30-day retention. No retention number is compared to 30.

### The two scripts disagree

- `2.12.0.0`. Main collection and catalog: SPF. Device collection: remote wipe, status `CAPABILITY_AVAILABLE`. Main `Get-SMB1001RawQueryHint` and `Get-SMB1001SourceEndpoints` still return Intune wipe and retire for every id that starts with `2.12.0.0`, including the SPF key.
- `1.7.0.0`. Main name: Perform External Vulnerability Scanning, with an EASM plan-name signal and nested email-policy counts, status manual. Device name: Configure Email Spam & Virus Scanning, and the email-policy count is the control status. Device has no EASM check.
- `1.5.0.0`. Main probes TCP 443 and still leaves the control manual. Device stores four required actions and does not probe.
- `2.1.0.0`. Device reads three authorization flags only. Main also reads `allowEmailVerifiedUsersToJoinOrganization`, `guestUserRoleId`, and a user aggregate.
- Present in the main script and absent from the device script: `2.3.0.0`, `2.4.0.0`, `2.5.1.0`, `2.6.1.0`, `2.9.1.0`, `2.10.1.0`, `2.11.1.0`, `2.12.1.0`, `3.1.0.0` through `3.6.0.0`, Domain 4, Domain 5, and `A.M365TenantWideSMB1001Settings`.
- `3.0.0.0` is a device-script overview and is not a catalog id. The main script uses `3.0.0.0` only as a selector that includes `3.1.0.0` through `3.6.0.0`.
- Graph scopes. The device script does not request `Policy.Read.All`, `Application.Read.All`, `RoleManagement.Read.All`, `SharePointTenantSettings.Read.All`, or `Reports.Read.All`. `Reports.Read.All` is declared by the main script and is not used by a collection function. `Domain.Read.All` is not declared, and the script still calls `/domains`.

### Remediation switch

The switch matches the numeric id, so the fix text follows the exporter's numbering rather than the catalog title. `2.1.0.0` gets password remediation, `2.3.0.0` gets account-lifecycle remediation, `2.4.0.0` gets session controls, `2.7.0.0` gets device compliance, `2.8.0.0` gets enrollment, `2.10.0.0` gets mobile MDM, `2.11.0.0` gets app protection, and `1.6.0.0` gets web filtering.

Ids `2.5.1.0`, `2.6.1.0`, `2.9.1.0`, `2.10.1.0`, and `2.11.1.0` do not match the `2.5.0.0*` style patterns, so they receive the generic Intune template. Domain 4 and Domain 5 receive that same generic template. `3.*` replaces the fix text and licence and leaves the Intune unassign rollback in place. SPF and DKIM leave `licence` as Microsoft Intune Plan 1.

Supplemental finding text for TLS, SPF, backup, and the manual domains is a second copy of the validation steps with small wording differences. The steps in these files are the ones in the domain collection functions.

## What was not mapped to a workload service

`1.5.0.0` is the only official control that is not an Entra, Exchange, SharePoint, Teams, Intune, Defender, or Purview setting. It is stored in `governance-manual.json` and marked as external TLS.

Nothing from either script was left out of these files. Exporter-only rows cover inventory, Windows Hello, health scripts, the backup overview, and the tenant-wide snapshots.

