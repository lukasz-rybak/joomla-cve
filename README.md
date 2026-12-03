# Joomla extension CVE proof of concepts

Research and local lab PoCs by Łukasz Rybak. This repository includes only findings whose CVE records were **PUBLISHED** in the official CVE API on 2026-12-03. Each PoC corresponds to a locally verified finding; scripts are configured for the local Joomla lab at `127.0.0.1:8890` and may require a specific extension version, fixture, or test account. Read each script before use.

| CVE | Extension | Finding | PoC |
|---|---|---|---|
| [CVE-2026-74253](https://www.cve.org/CVERecord?id=CVE-2026-74253) | Sourcerer | Unauthenticated PHP execution | [sourcerer_unauth_contact_rce.sh](CVE-2026-74253/sourcerer_unauth_contact_rce.sh) |
| [CVE-2026-101127](https://www.cve.org/CVERecord?id=CVE-2026-101127) | Balbooa Forms | Upload filename stored XSS | [balbooa_forms_upload_filename_stored_xss.py](CVE-2026-101127/balbooa_forms_upload_filename_stored_xss.py) |
| [CVE-2026-102424](https://www.cve.org/CVERecord?id=CVE-2026-102424) | Balbooa Forms | Guest path traversal in mail attachments | [balbooa_forms_unauth_mail_attachment_lfi.py](CVE-2026-102424/balbooa_forms_unauth_mail_attachment_lfi.py) |
| [CVE-2026-102425](https://www.cve.org/CVERecord?id=CVE-2026-102425) | Balbooa Forms | PHP shortcode injection | [balbooa_forms_unauth_php_action_rce.py](CVE-2026-102425/balbooa_forms_unauth_php_action_rce.py) |
| [CVE-2026-102779](https://www.cve.org/CVERecord?id=CVE-2026-102779) | TF Content | Forced execution of published tasks | [tfcontent_2_9_2_unauth_forced_task_execution.py](CVE-2026-102779/tfcontent_2_9_2_unauth_forced_task_execution.py) |
| [CVE-2026-102780](https://www.cve.org/CVERecord?id=CVE-2026-102780) | TF Content | Guest record publication and mass assignment | [tfcontent_2_9_2_guest_record_publish_bypass.py](CVE-2026-102780/tfcontent_2_9_2_guest_record_publish_bypass.py) |
| [CVE-2026-117542](https://www.cve.org/CVERecord?id=CVE-2026-117542) | jDownloads | Authenticated path traversal | [jdownloads_update_file_path_traversal.py](CVE-2026-117542/jdownloads_update_file_path_traversal.py) |
| [CVE-2026-117543](https://www.cve.org/CVERecord?id=CVE-2026-117543) | jDownloads | Redirect based SSRF | [jdownloads_redirect_ssrf.py](CVE-2026-117543/jdownloads_redirect_ssrf.py) |
| [CVE-2026-117544](https://www.cve.org/CVERecord?id=CVE-2026-117544) | jDownloads | Restricted download IDOR | [jdownloads_other_file_cross_category_disclosure.py](CVE-2026-117544/jdownloads_other_file_cross_category_disclosure.py) |
| [CVE-2026-117550](https://www.cve.org/CVERecord?id=CVE-2026-117550) | jDownloads | Frontend publication bypass | [jdownloads_low_user_mass_assignment.py](CVE-2026-117550/jdownloads_low_user_mass_assignment.py) |
| [CVE-2026-129411](https://www.cve.org/CVERecord?id=CVE-2026-129411) | Visforms | Frontend data view SQL injection | [visforms_6_2_1_unauth_order_by_sqli.py](CVE-2026-129411/visforms_6_2_1_unauth_order_by_sqli.py) |
| [CVE-2026-129411](https://www.cve.org/CVERecord?id=CVE-2026-129411) | Visforms | Radius filter SQL injection | [visforms_6_2_1_unauth_radius_filter_sqli.py](CVE-2026-129411/visforms_6_2_1_unauth_radius_filter_sqli.py) |
| [CVE-2026-129411](https://www.cve.org/CVERecord?id=CVE-2026-129411) | Visforms | Local lab Super User hash extraction | [visforms_6_2_1_guest_order_sqli_hash.py](CVE-2026-129411/visforms_6_2_1_guest_order_sqli_hash.py) |
| [CVE-2026-129418](https://www.cve.org/CVERecord?id=CVE-2026-129418) | Phoca Gallery | YouTube link stored XSS | [phoca_gallery_low_user_youtube_stored_xss.py](CVE-2026-129418/phoca_gallery_low_user_youtube_stored_xss.py) |
| [CVE-2026-129419](https://www.cve.org/CVERecord?id=CVE-2026-129419) | Akeeba SocialLogin | OAuth state validation failure | [sociallogin_oauth_state_account_takeover.py](CVE-2026-129419/sociallogin_oauth_state_account_takeover.py) |
| [CVE-2026-129424](https://www.cve.org/CVERecord?id=CVE-2026-129424) | Solidres | Guest reservation stored XSS | [solidres_guest_stored_xss.py](CVE-2026-129424/solidres_guest_stored_xss.py) |
| [CVE-2026-133333](https://www.cve.org/CVERecord?id=CVE-2026-133333) | VirtueMart | Unpaid order confirmation | [virtuemart_paypal_ordercompleted_bypass.sh](CVE-2026-133333/virtuemart_paypal_ordercompleted_bypass.sh) |
| [CVE-2026-133334](https://www.cve.org/CVERecord?id=CVE-2026-133334) | VirtueMart | Cross product paid file disclosure | [virtuemart_istraxx_cross_media_download.py](CVE-2026-133334/virtuemart_istraxx_cross_media_download.py) |
| [CVE-2026-133336](https://www.cve.org/CVERecord?id=CVE-2026-133336) | ChronoForms | Arbitrary file upload via Filename Provider | [chronoforms8_filename_provider_rce.py](CVE-2026-133336/chronoforms8_filename_provider_rce.py) |
| [CVE-2026-133337](https://www.cve.org/CVERecord?id=CVE-2026-133337) | ChronoForms | Public table sorting SQL injection | [chronoforms8_unauth_order_by_sqli.py](CVE-2026-133337/chronoforms8_unauth_order_by_sqli.py) |
| [CVE-2026-133338](https://www.cve.org/CVERecord?id=CVE-2026-133338) | ChronoForms | DB Table stored XSS | [chronoforms8_public_table_stored_xss.py](CVE-2026-133338/chronoforms8_public_table_stored_xss.py) |
| [CVE-2026-133397](https://www.cve.org/CVERecord?id=CVE-2026-133397) | Solidshop | Cross product variant price manipulation | [solidshop_cross_product_variant_price.sh](CVE-2026-133397/solidshop_cross_product_variant_price.sh) |

## Scope

These PoCs reproduce behavior in a controlled local Joomla installation. They do not include vendor installers, database dumps, account credentials, cookies, or private disclosure packets. Parameters and fixture IDs are lab examples; successful reproduction depends on the configuration described in each CVE record.

The CVE links above are the publication and affected-version authority. The proof scripts are research artifacts, not compatibility guarantees for other versions.
