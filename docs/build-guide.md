# Build guide

[← Back to the README](../README.md)

The lab was built through the Windows graphical tools, as the screenshots show. The PowerShell blocks are **reference equivalents for rebuilding it**. They were written afterwards from Microsoft's documentation and have not been run against this lab, so test them on disposable machines first.

Screenshots marked *(trial)* come from the first run in `netsec.local`. Those marked *(final)* come from the `seldom.local` build.

## Before you start

You need three Windows Server machines:

| Server | Role | Domain |
|---|---|---|
| `root-CA` | Root CA | Workgroup, so it can stay offline |
| `DomainControler` | Domain controller, DNS and Issuing CA | `seldom.local` |
| `webserver` | IIS website | Joined to `seldom.local` |

The names match the lab, including the missing "L" in `DomainControler`. Set each server's name and a fixed private IP address first, because a server cannot be renamed once it is a CA.

## 1. Root CA

1. In Server Manager, add the **Active Directory Certificate Services** role with the **Certification Authority** role service.
2. Run the configuration wizard and choose **Standalone CA**, then **Root CA**.
3. Create a new private key: **RSA, 4096-bit, SHA256**.
4. Set the CRL and issuer certificate (AIA) addresses to a web location that stays online. Do this **before** signing anything, because the addresses are written into each certificate.
5. In `certsrv.msc`, right-click **Revoked Certificates** and choose **All Tasks → Publish**.
6. Copy the root certificate and CRL from `C:\Windows\System32\CertSrv\CertEnroll`.

![Root CA selected as the CA type](../screenshots/01-root-ca/01-select-root-ca-type.png)
*Choosing Root CA (trial)*

![RSA, 4096-bit key and SHA256 selected](../screenshots/01-root-ca/02-cryptography-rsa4096-sha256.png)
*Key length and hash algorithm (trial)*

![Publish CRL window](../screenshots/01-root-ca/03-publish-crl.png)
*Publishing a new CRL (trial)*

<details>
<summary>PowerShell equivalent</summary>

```powershell
Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools

Install-AdcsCertificationAuthority -CAType StandaloneRootCA `
    -CACommonName "seldom-ROOT-CA-CA" `
    -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" `
    -KeyLength 4096 -HashAlgorithmName SHA256 `
    -ValidityPeriod Years -ValidityPeriodUnits 10

# Replace the default CRL and AIA addresses with one that stays online.
# pki.seldom.local is an example: it needs a DNS record and an IIS site.
Get-CACrlDistributionPoint | Remove-CACrlDistributionPoint -Force
Add-CACrlDistributionPoint -Uri 'C:\Windows\System32\CertSrv\CertEnroll\%3%8.crl' -PublishToServer -Force
Add-CACrlDistributionPoint -Uri 'http://pki.seldom.local/pki/%3%8.crl' -AddToCertificateCdp -Force
Get-CAAuthorityInformationAccess | Remove-CAAuthorityInformationAccess -Force
Add-CAAuthorityInformationAccess -Uri 'http://pki.seldom.local/pki/%1_%3%4.crt' -AddToCertificateAia -Force

# The Issuing CA certificate will last 5 years, and the root CRL 26 weeks
certutil -setreg CA\ValidityPeriodUnits 5
certutil -setreg CA\ValidityPeriod "Years"
certutil -setreg CA\CRLPeriodUnits 26
certutil -setreg CA\CRLPeriod "Weeks"
certutil -setreg CA\CRLDeltaPeriodUnits 0

Restart-Service certsvc
certutil -crl
```

</details>

## 2. Domain controller

1. Add the **Active Directory Domain Services** role.
2. Choose **Promote this server to a domain controller**, then **Add a new forest** named `seldom.local`.
3. Keep DNS selected, set the recovery (DSRM) password, and let the server restart.
4. Join `webserver` to the domain.

![Active Directory Domain Services role selected](../screenshots/02-domain-controller/01-add-ad-ds-role.png)
*Adding the AD DS role (final)*

![New forest named seldom.local](../screenshots/02-domain-controller/02-new-forest-seldom-local.png)
*Creating the forest (final)*

<details>
<summary>PowerShell equivalent</summary>

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "seldom.local" -InstallDns   # prompts for the DSRM password

# After the restart: create the website's DNS zone and record.
# Replace the example address with the web server's private IP.
Add-DnsServerPrimaryZone -Name "seldom.test" -ReplicationScope Forest
Add-DnsServerResourceRecordA -ZoneName "seldom.test" -Name "www" -IPv4Address "10.0.0.30"
```

</details>

## 3. Issuing CA

1. On the domain controller, add AD CS with **Certification Authority** and **Certification Authority Web Enrollment**.
2. In the configuration wizard, choose **Enterprise CA**, **Subordinate CA**, then **RSA, 4096-bit, SHA256**.
3. For an offline root, choose **Save a certificate request to file**.
4. Carry the request to the Root CA. In `certsrv.msc`, submit it, then issue it from **Pending Requests**.
5. Export the signed certificate and carry it back with the root certificate and CRL.
6. Import the root certificate into **Trusted Root Certification Authorities** for the **Local Machine**.
7. In `certsrv.msc`, choose **Install CA Certificate**, then start the service.
8. Shut the Root CA down.

The confirmation page from the final build lists an online parent CA (`root-CA.seldom.local`). The file-based steps above keep the root off the network, and are the better choice for a rebuild.

![Certification Authority and Web Enrollment role services selected](../screenshots/03-issuing-ca/01-adcs-role-services.png)
*Choosing the role services (trial)*

![Enterprise Subordinate CA confirmation page](../screenshots/03-issuing-ca/02-subordinate-ca-confirmation.png)
*Confirming the Issuing CA settings (final)*

![Certificate Import Wizard with Local Machine selected](../screenshots/03-issuing-ca/04-import-root-certificate.png)
*Importing a certificate for the whole computer, not just one user (trial)*

![Issuing CA running in certsrv](../screenshots/03-issuing-ca/03-issuing-ca-running.png)
*The green tick shows that the CA service is running (trial)*

<details>
<summary>PowerShell equivalent</summary>

```powershell
# On the domain controller: install the CA and create the request file
Install-WindowsFeature ADCS-Cert-Authority, ADCS-Web-Enrollment -IncludeManagementTools
Install-AdcsCertificationAuthority -CAType EnterpriseSubordinateCA `
    -CACommonName "seldom-DOMAINCONTROLER-CA-1" `
    -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" `
    -KeyLength 4096 -HashAlgorithmName SHA256 `
    -OutputCertRequestFile "C:\issuing-ca.req"

# On the Root CA: submit, approve and export (use the request ID shown)
certreq -submit C:\issuing-ca.req
certutil -resubmit 2
certreq -retrieve 2 C:\issuing-ca.crt

# Back on the domain controller: publish the root to the domain, then start the CA
certutil -dspublish -f C:\root-ca.crt RootCA
gpupdate /force
certutil -installcert C:\issuing-ca.crt
Start-Service certsvc
Install-AdcsWebEnrollment -Force
```

Publishing with `-dspublish` makes domain-joined machines trust the root after a Group Policy refresh, so it does not need importing on each one.

</details>

## 4. HTTPS website

1. Install IIS on the web server.
2. In IIS Manager, open **Server Certificates** and choose **Create Domain Certificate**.
3. Set the **Common name** to the exact address users will type: `www.seldom.test`.
4. Choose the Issuing CA and give the certificate a friendly name.
5. On the website, choose **Bindings → Add**, then **https**, port **443**, the same host name, and the new certificate.
6. Browse to `https://www.seldom.test` from a machine that trusts the root.

![Certificate name details in IIS](../screenshots/04-web-server/01-create-domain-certificate.png)
*Entering the certificate details (trial)*

![Choosing the Issuing CA in IIS](../screenshots/04-web-server/05-select-issuing-ca.png)
*Choosing the Issuing CA (trial)*

![HTTPS binding on port 443](../screenshots/04-web-server/02-iis-https-binding.png)
*Adding the HTTPS binding. The host name here, `net-sec.local`, does not match the certificate name `www.net-sec.local`; they should be identical (trial)*

![Working HTTPS site with full certification path](../screenshots/04-web-server/04-final-https-proof.png)
*The working site and its certificate chain (final)*

### For current browsers, include a SAN

Chrome, Edge and Firefox ignore the common name and check the Subject Alternative Name (SAN) instead. The IIS form above has no SAN field, so request the certificate with `certreq` when it must work in those browsers.

<details>
<summary>Requesting a certificate with a SAN, and binding it</summary>

Save this as `C:\web.inf`:

```ini
[Version]
Signature="$Windows NT$"

[NewRequest]
Subject = "CN=www.seldom.test"
KeyLength = 2048
HashAlgorithm = SHA256
MachineKeySet = TRUE
Exportable = FALSE
RequestType = PKCS10

[Extensions]
2.5.29.17 = "{text}"
_continue_ = "dns=www.seldom.test"

[RequestAttributes]
CertificateTemplate = WebServer
```

Then run this in an elevated window, using an account allowed to enrol for the Web Server template:

```powershell
certreq -new C:\web.inf C:\web.req
certreq -submit -config "DomainControler.seldom.local\seldom-DOMAINCONTROLER-CA-1" C:\web.req C:\web.cer
certreq -accept C:\web.cer

Import-Module WebAdministration
$cert = Get-ChildItem Cert:\LocalMachine\My |
    Where-Object Subject -eq "CN=www.seldom.test" |
    Sort-Object NotAfter -Descending | Select-Object -First 1
New-WebBinding -Name "Default Web Site" -Protocol https -Port 443 -HostHeader "www.seldom.test" -SslFlags 1
(Get-WebBinding -Name "Default Web Site" -Protocol https -HostHeader "www.seldom.test").AddSslCertificate($cert.Thumbprint, "My")
```

</details>

## 5. Check it works

| Check | Command or step | Expected result |
|---|---|---|
| The name resolves | `Resolve-DnsName www.seldom.test` | The web server's address |
| The port is open | `Test-NetConnection www.seldom.test -Port 443` | `TcpTestSucceeded : True` |
| The CA responds | `certutil -ping` on the Issuing CA | The interface is reported as alive |
| The chain and CRLs are valid | `certutil -verify -urlfetch C:\web.cer` | No chain or revocation errors |
| The browser trusts it | Open the site and view **Certification Path** | Three levels, "This certificate is OK" |

## References

- [Test Lab Guide: Deploying an AD CS Two-Tier PKI Hierarchy](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/hh831348(v=ws.11)) (Microsoft)
- [PKI design considerations](https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/pki-design-considerations) (Microsoft)
- [certreq command reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certreq_1) (Microsoft)
