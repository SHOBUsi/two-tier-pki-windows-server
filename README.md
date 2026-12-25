# Two-Tier PKI on Windows Server

A two-tier certificate authority built with Active Directory Certificate Services (AD CS) on AWS EC2, used to secure an IIS website over HTTPS. MSc Cyber Security coursework, August 2025, for a fictional organisation called **SELDOM**.

**Result:** `https://www.seldom.test` loads with a padlock, and Windows reports "This certificate is OK" for the full chain.

![Browser showing https://www.seldom.test with a padlock and the three-level certification path](screenshots/04-web-server/04-final-https-proof.png)

## At a glance

| | |
|---|---|
| **Built** | Root CA, Active Directory domain with DNS, Enterprise Issuing CA, IIS website with HTTPS |
| **Platform** | Windows Server virtual machines on AWS EC2 |
| **Tools** | Server Manager, AD CS, AD DS, DNS, IIS Manager, `certsrv.msc`, Certificate Import Wizard |
| **Cryptography** | RSA 4096-bit CA keys, SHA-256, X.509 certificates |
| **My part** | The implementation in this repository, from a group assignment ([details](#scope)) |

**Read next:** [Build guide](docs/build-guide.md) · [Troubleshooting](docs/troubleshooting.md) · [All screenshots](screenshots/)

## Architecture

```mermaid
flowchart TD
    R["<b>Root CA</b><br/>seldom-ROOT-CA-CA<br/>Standalone, offline by design"]
    I["<b>Issuing CA</b><br/>seldom-DOMAINCONTROLER-CA-1<br/>Enterprise Subordinate, on the domain controller"]
    W["<b>IIS web server</b><br/>www.seldom.test, port 443"]
    C["<b>Browser</b><br/>Trusts the Root CA certificate"]
    R -- "signs the CA certificate" --> I
    I -- "issues the TLS certificate" --> W
    W -- "presents its certificate over HTTPS" --> C
```

`DOMAINCONTROLER` is spelled that way in the lab: the server was named with one "L", and the CA took its name from the server.

### Why two tiers?

- **The root key is the one that cannot be lost.** Every certificate depends on it, so the design uses it only to sign the Issuing CA and keeps it offline the rest of the time.
- **The Issuing CA does the daily work.** It is joined to Active Directory, so domain machines can request certificates from it directly.
- **Damage can be contained.** If the Issuing CA is compromised, the root can revoke it and sign a replacement. Clients keep the same trusted root.

## What was built

The lab was built twice on the same day: a trial run in a `netsec.local` domain, then the final build in `seldom.local`. Some screenshots come from the trial, so each one is labelled.

| Stage | What was done | Screenshots |
|---|---|---|
| 1. Root CA | Installed AD CS as a Root CA with RSA 4096 and SHA-256, then published a certificate revocation list (CRL) | [CA type](screenshots/01-root-ca/01-select-root-ca-type.png), [cryptography](screenshots/01-root-ca/02-cryptography-rsa4096-sha256.png), [CRL](screenshots/01-root-ca/03-publish-crl.png) (trial) |
| 2. Domain controller | Installed AD DS and created the `seldom.local` forest with DNS | [Role](screenshots/02-domain-controller/01-add-ad-ds-role.png), [new forest](screenshots/02-domain-controller/02-new-forest-seldom-local.png) (final) |
| 3. Issuing CA | Installed an Enterprise Subordinate CA and had the Root CA sign its certificate | [Configuration](screenshots/03-issuing-ca/02-subordinate-ca-confirmation.png) (final); [role services](screenshots/03-issuing-ca/01-adcs-role-services.png), [root import](screenshots/03-issuing-ca/04-import-root-certificate.png), [CA running](screenshots/03-issuing-ca/03-issuing-ca-running.png) (trial) |
| 4. Website | Requested a TLS certificate through IIS and bound it to port 443 | [Request](screenshots/04-web-server/01-create-domain-certificate.png), [choose CA](screenshots/04-web-server/05-select-issuing-ca.png), [binding](screenshots/04-web-server/02-iis-https-binding.png) (trial); [working site](screenshots/04-web-server/04-final-https-proof.png) (final) |

### The Issuing CA in the final build

![AD CS confirmation page: Enterprise Subordinate CA, RSA 4096, SHA256, on DomainControler.seldom.local](screenshots/03-issuing-ca/02-subordinate-ca-confirmation.png)

## A problem worth showing

During the trial, Microsoft Edge marked the site **Not secure** even though the Issuing CA had issued its certificate.

![Edge showing Not secure for https://localhost, with a certificate issued to www.net-sec.local](screenshots/04-web-server/03-browser-certificate-viewer.png)

The address bar says `localhost`, but the certificate was issued to `www.net-sec.local`. A browser checks that a certificate matches the name the user typed as well as checking who issued it. In the final build, the address and the certificate name are both `www.seldom.test`.

[Troubleshooting](docs/troubleshooting.md) covers this and other certificate errors.

## Limitations

This was a short-lived lab. A production PKI would need these changes:

| In this lab | In production |
|---|---|
| The Issuing CA shares a server with the domain controller | A dedicated CA server, protected as strictly as a domain controller |
| CA keys are held in Windows software storage | A hardware security module (HSM) |
| The final Issuing CA was configured against an online parent, `root-CA.seldom.local` | A root that never joins the network, with requests carried on removable media |
| The working site was tested in Internet Explorer 11 | A certificate with a Subject Alternative Name (SAN), tested in current browsers |
| Revocation was not tested end to end | CRLs published over HTTP, with a test that a revoked certificate is rejected |
| Everything was set up by hand | Scripted builds, monitoring, and tested CA backups |

## Repository structure

```
two-tier-pki-windows-server/
├── README.md
├── LICENSE
├── .gitignore                  blocks private keys from being committed
├── docs/
│   ├── build-guide.md          build steps, with PowerShell equivalents
│   └── troubleshooting.md      certificate errors and how to check them
└── screenshots/
    ├── 01-root-ca/
    ├── 02-domain-controller/
    ├── 03-issuing-ca/
    └── 04-web-server/
```

## Scope

This was a group assignment for the Network Security module at Northumbria University. This repository covers only the implementation, which I delivered. Other group members wrote the threat modelling and the ethical and legal analysis, so those sections are not included.

## Licence

[MIT](LICENSE)

## Author

**Soriful Islam Shoaib** · [Portfolio](https://shobusi.github.io) · [LinkedIn](https://www.linkedin.com/in/soriful-islam-shoaib/) · [GitHub](https://github.com/SHOBUsi)
