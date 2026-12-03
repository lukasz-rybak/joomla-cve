# Joomla CVEs

PoCs for 20 publicly disclosed Joomla extension vulnerabilities. I verified the CVE records as **PUBLISHED** in the official CVE API on 2026-12-03. The scripts use my local Joomla lab at `127.0.0.1:8890` and may require a specific extension version, fixture, or test account.

## Findings by extension

### Akeeba SocialLogin

| CVE | Finding | Technical description and PoC |
|---|---|---|
| [CVE-2026-129419](https://www.cve.org/CVERecord?id=CVE-2026-129419) | Account takeover through missing OAuth state validation | [Read](CVE-2026-129419/README.md) |

### Balbooa Forms

| CVE | Finding | Technical description and PoC |
|---|---|---|
| [CVE-2026-101127](https://www.cve.org/CVERecord?id=CVE-2026-101127) | Stored XSS through uploaded filename | [Read](CVE-2026-101127/README.md) |
| [CVE-2026-102424](https://www.cve.org/CVERecord?id=CVE-2026-102424) | Guest path traversal through auto-reply attachments | [Read](CVE-2026-102424/README.md) |
| [CVE-2026-102425](https://www.cve.org/CVERecord?id=CVE-2026-102425) | Guest PHP execution through field shortcode injection | [Read](CVE-2026-102425/README.md) |

### ChronoForms

| CVE | Finding | Technical description and PoC |
|---|---|---|
| [CVE-2026-133336](https://www.cve.org/CVERecord?id=CVE-2026-133336) | Arbitrary file upload through Filename Provider | [Read](CVE-2026-133336/README.md) |
| [CVE-2026-133337](https://www.cve.org/CVERecord?id=CVE-2026-133337) | SQL injection in public table sorting | [Read](CVE-2026-133337/README.md) |
| [CVE-2026-133338](https://www.cve.org/CVERecord?id=CVE-2026-133338) | Stored XSS in DB Table cells | [Read](CVE-2026-133338/README.md) |

### jDownloads

| CVE | Finding | Technical description and PoC |
|---|---|---|
| [CVE-2026-117542](https://www.cve.org/CVERecord?id=CVE-2026-117542) | Authenticated path traversal through `update_file` | [Read](CVE-2026-117542/README.md) |
| [CVE-2026-117543](https://www.cve.org/CVERecord?id=CVE-2026-117543) | SSRF through external URL redirects | [Read](CVE-2026-117543/README.md) |
| [CVE-2026-117544](https://www.cve.org/CVERecord?id=CVE-2026-117544) | Restricted file download through `other_file_id` | [Read](CVE-2026-117544/README.md) |
| [CVE-2026-117550](https://www.cve.org/CVERecord?id=CVE-2026-117550) | Publication and ownership policy bypass | [Read](CVE-2026-117550/README.md) |

### Phoca Gallery

| CVE | Finding | Technical description and PoC |
|---|---|---|
| [CVE-2026-129418](https://www.cve.org/CVERecord?id=CVE-2026-129418) | Stored XSS through YouTube links | [Read](CVE-2026-129418/README.md) |

### Solidres

| CVE | Finding | Technical description and PoC |
|---|---|---|
| [CVE-2026-129424](https://www.cve.org/CVERecord?id=CVE-2026-129424) | Stored XSS through Guest reservation details | [Read](CVE-2026-129424/README.md) |

### Solidshop

| CVE | Finding | Technical description and PoC |
|---|---|---|
| [CVE-2026-133397](https://www.cve.org/CVERecord?id=CVE-2026-133397) | Cross-product variant price manipulation | [Read](CVE-2026-133397/README.md) |

### Sourcerer

| CVE | Finding | Technical description and PoC |
|---|---|---|
| [CVE-2026-74253](https://www.cve.org/CVERecord?id=CVE-2026-74253) | Unauthenticated PHP execution through reflected input | [Read](CVE-2026-74253/README.md) |

### TF Content

| CVE | Finding | Technical description and PoC |
|---|---|---|
| [CVE-2026-102779](https://www.cve.org/CVERecord?id=CVE-2026-102779) | Guest-triggered execution of published automation tasks | [Read](CVE-2026-102779/README.md) |
| [CVE-2026-102780](https://www.cve.org/CVERecord?id=CVE-2026-102780) | Guest record edits and mass assignment | [Read](CVE-2026-102780/README.md) |

### VirtueMart

| CVE | Finding | Technical description and PoC |
|---|---|---|
| [CVE-2026-133333](https://www.cve.org/CVERecord?id=CVE-2026-133333) | Unpaid order confirmation through PayPal Checkout | [Read](CVE-2026-133333/README.md) |
| [CVE-2026-133334](https://www.cve.org/CVERecord?id=CVE-2026-133334) | Cross-product paid file download | [Read](CVE-2026-133334/README.md) |

### Visforms

| CVE | Finding | Technical description and PoC |
|---|---|---|
| [CVE-2026-129411](https://www.cve.org/CVERecord?id=CVE-2026-129411) | SQL injection in frontend data-view filters | [Read](CVE-2026-129411/README.md) |

## Scope

These PoCs reproduce behavior in a controlled local Joomla installation. They do not include vendor installers, database dumps, account credentials, cookies, or private disclosure packets. Parameters and fixture IDs are lab examples; successful reproduction depends on the configuration described in each CVE record.

The CVE links above are the publication and affected-version authority. The proof scripts are research artifacts, not compatibility guarantees for other versions.
