# Troubleshooting certificate errors

[← Back to the README](../README.md)

## Seen in this lab: "Not secure" in Edge

**Symptom.** Edge showed a privacy error for `https://localhost`, although the Issuing CA had issued the certificate.

![Edge privacy error with the certificate details open](../screenshots/04-web-server/03-browser-certificate-viewer.png)

**What the screenshot shows**

| Check | Finding |
|---|---|
| Who issued it? | `netsec-ISSUING-CA-CA`, the lab's own Issuing CA |
| Is it in date? | Yes, 6 August 2025 to 6 August 2026 |
| Does the name match? | **No.** The address is `localhost`; the certificate is for `www.net-sec.local` |

**Cause.** The name in the address bar did not match the certificate.

**In the final build.** The site was opened by the name on its certificate, `www.seldom.test`, and Windows reported "This certificate is OK".

**Still to improve.** That final test used Internet Explorer 11, which accepts a certificate's common name. Current browsers need a Subject Alternative Name (SAN). The [build guide](build-guide.md#for-current-browsers-include-a-san) shows how to request one.

## General checklist

These are common causes for reference. Apart from the name mismatch above, they are not a record of faults in this lab.

| Symptom | Likely cause | What to check |
|---|---|---|
| `ERR_CERT_AUTHORITY_INVALID` | The computer does not trust the root | Is the root in **Trusted Root Certification Authorities** for the Local Machine? Run `gpupdate /force` if Group Policy delivers it |
| `ERR_CERT_COMMON_NAME_INVALID` | Wrong name, or no SAN | Compare the address with the certificate's SAN |
| `ERR_CERT_DATE_INVALID` | Expired certificate, or a wrong clock | Check the validity dates, then the computer's date and time |
| Page does not load at all | DNS, firewall or IIS | `Resolve-DnsName`, then `Test-NetConnection -Port 443`, then the IIS binding. On AWS, check the security group too |
| Certificate missing from the IIS list | No private key on this server | Open the certificate and look for "You have a private key" |
| Issuing CA will not start: revocation server offline | The root's CRL is expired or unreachable | Run `certutil -verify -urlfetch` on the CA certificate, then publish a fresh root CRL |

Work in this order: name resolution, network port, IIS binding, certificate name, dates, trust chain, revocation.
