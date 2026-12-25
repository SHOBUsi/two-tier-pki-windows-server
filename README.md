# Two-Tier PKI on Windows Server

A hands-on lab by Soriful Islam Shoaib: designing and building a two-tier Public Key Infrastructure (PKI) on Windows Server, from an empty server to a website secured with HTTPS. It was MSc Cyber Security coursework for a fictional organisation called **SELDOM**.

## What I did

- Installed a standalone Root CA with an RSA 4096-bit key and SHA-256, published a Certificate Revocation List (CRL) and exported the root certificate.
- Promoted a Windows Server to the first domain controller of a new forest, `seldom.local`, with integrated DNS.
- Installed an Enterprise Subordinate CA as the Issuing CA, and had the Root CA sign its certificate.
- Requested a TLS certificate through IIS Manager and bound it to HTTPS on port 443.
- Verified the result in a domain-joined browser: `https://www.seldom.test` loads with a valid padlock and the full certificate chain.

![https://www.seldom.test open in a browser with a padlock and the full certificate chain](screenshots/04-web-server/04-final-https-proof.png)

*The final result. The chain runs `seldom-ROOT-CA-CA` → `seldom-DOMAINCONTROLER-CA-1` → `www.seldom.test`, and the status is "This certificate is OK".*

## Architecture

```mermaid
flowchart LR
    subgraph AWS["AWS EC2 virtual machines"]
        ROOT["Root CA<br/>Standalone, powered off after setup<br/>RSA 4096 / SHA-256<br/>seldom-ROOT-CA-CA"]
        ISS["Issuing CA<br/>Enterprise CA on the domain controller<br/>seldom-DOMAINCONTROLER-CA-1"]
        WEB["IIS web server<br/>www.seldom.test<br/>Port 443"]
    end
    ROOT -->|"signs subordinate certificate"| ISS
    ISS -->|"issues TLS certificate"| WEB
    WEB -->|"HTTPS"| B["Domain-joined browser"]
```

The Root CA key would do the most damage if it were stolen, so it is kept off the network. The Issuing CA works with Active Directory and handles day-to-day certificates.

## Environment

| Item | Value |
| --- | --- |
| Cloud provider | AWS (EC2) |
| Operating system | Windows Server |
| Servers | Root CA, domain controller with Issuing CA, IIS web server |
| Domain | `seldom.local`, Windows Server 2016 functional level |
| Root CA | `seldom-ROOT-CA-CA`, standalone |
| Issuing CA | `seldom-DOMAINCONTROLER-CA-1`, Enterprise Subordinate |
| Certificate services | AD CS: Certification Authority and Web Enrollment |
| Website | `https://www.seldom.test`, IIS Default Web Site |
| Cryptography | RSA 4096-bit, SHA-256, X.509, PKCS#10 (`.req`), PKCS#7 (`.p7b`) |
| Tools | Server Manager, `certsrv.msc`, Certificates MMC snap-in, IIS Manager, Certificate Import and Export Wizards |

> The server name is spelled `DomainControler` in the lab, so the Issuing CA's name has the same spelling.

## Documentation

| Document | Contents |
| --- | --- |
| [Walkthrough](docs/walkthrough.md) | The full build in five phases, with screenshots |
| [Root CA screenshots](screenshots/01-root-ca/) | CA type, cryptography and CRL |
| [Domain controller screenshots](screenshots/02-domain-controller/) | AD DS role and new forest |
| [Issuing CA screenshots](screenshots/03-issuing-ca/) | Role services, confirmation, root import and running CA |
| [Web server screenshots](screenshots/04-web-server/) | Certificate request, HTTPS binding and final result |

## Key takeaways

- Splitting the CA into two tiers keeps the most sensitive key offline while certificates can still be issued every day.
- An Enterprise CA needs Active Directory, so the domain has to be built before the Issuing CA.
- A browser trusts the website only when it trusts the Root CA at the top of the chain.
- In production, Group Policy would deliver the root certificate to every machine.

## Scope

This was a group coursework submission for the Network Security module at Northumbria University. This repository covers the implementation, which I personally delivered: the PKI build, the certificate issuance and the IIS setup. Other group members wrote the threat modelling and the ethical and legal analysis, so those are not included.

## Acknowledgements

- Northumbria University, MSc Cyber Security programme.
- Microsoft's Active Directory Certificate Services documentation and the wider community.

Released under the [MIT Licence](LICENSE).

> This is a learning lab, not a production design. It runs the Issuing CA on the domain controller.
