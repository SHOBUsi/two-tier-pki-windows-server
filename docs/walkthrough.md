# Build walkthrough

- [How the pieces fit together](#how-the-pieces-fit-together)
- [Phase 1: Install the Root CA](#phase-1-install-the-root-ca)
- [Phase 2: Build the domain controller](#phase-2-build-the-domain-controller)
- [Phase 3: Install the Issuing CA](#phase-3-install-the-issuing-ca)
- [Phase 4: Secure the website](#phase-4-secure-the-website)
- [Phase 5: Verify the result](#phase-5-verify-the-result)

> **About the screenshots:** I built the lab in two rounds, first as `netsec.local` and then as the final `seldom.local`. The steps were the same. Captions marked *first round* show the earlier names.

## How the pieces fit together

| Component | Role in this lab |
| --- | --- |
| Root CA | The top of the chain of trust. It signs the Issuing CA's certificate and is then powered off. |
| Domain controller | Runs the `seldom.local` domain and DNS. It also hosts the Issuing CA. |
| Issuing CA | Issues certificates day to day, using Active Directory. |
| IIS web server | Hosts `https://www.seldom.test` with a certificate from the Issuing CA. |
| CRL | The list of certificates that have been revoked. |
| CSR | The request that a server sends to a CA to get a certificate signed. |

The lab ran on three AWS EC2 virtual machines. Hyper-V, VMware or VirtualBox would work in the same way.

## Phase 1: Install the Root CA

**Goal:** create the trust anchor for the whole PKI.

1. On `root-CA`, install **Active Directory Certificate Services**.
2. Configure it as a **Standalone CA**, and choose **Root CA** as the CA type.
3. Set the key length to **4096** and the hash algorithm to **SHA256**.
4. In `certsrv.msc`, publish a new CRL.
5. Export the root certificate.

![Root CA selected as the CA type](../screenshots/01-root-ca/01-select-root-ca-type.png)
*Choosing Root CA as the CA type (first round).*

![RSA with a 4096-bit key and SHA256 selected](../screenshots/01-root-ca/02-cryptography-rsa4096-sha256.png)
*Choosing the key length and hash algorithm (first round).*

![Publish CRL window with New CRL selected](../screenshots/01-root-ca/03-publish-crl.png)
*Publishing a new CRL (first round).*

**Why it matters:** every certificate in the lab depends on this key. RSA 4096 with SHA-256 is stronger than the CA/Browser Forum minimum and gives the root a long usable life.

## Phase 2: Build the domain controller

**Goal:** create the Active Directory domain that the Issuing CA needs.

1. In Server Manager, add the **Active Directory Domain Services** role.
2. Promote the server and select **Add a new forest**.
3. Enter the root domain name `seldom.local`, and install DNS.

![Active Directory Domain Services role selected](../screenshots/02-domain-controller/01-add-ad-ds-role.png)
*Adding the AD DS role.*

![New forest with the root domain name seldom.local](../screenshots/02-domain-controller/02-new-forest-seldom-local.png)
*Creating the `seldom.local` forest.*

## Phase 3: Install the Issuing CA

**Goal:** add a second CA, signed by the root, that issues certificates day to day.

1. On the domain controller, install AD CS with **Certification Authority** and **Certification Authority Web Enrollment**.
2. Configure it as an **Enterprise CA**, and choose **Subordinate CA** as the CA type.
3. Generate a certificate request (CSR) and have the Root CA sign it.
4. Import the Root CA certificate into **Trusted Root Certification Authorities**.
5. Install the signed certificate chain and start the CA.

![Certification Authority and Web Enrollment selected](../screenshots/03-issuing-ca/01-adcs-role-services.png)
*Selecting the AD CS role services (first round).*

![Confirmation page for the Enterprise Subordinate CA](../screenshots/03-issuing-ca/02-subordinate-ca-confirmation.png)
*Confirming the Issuing CA's name, key length and parent CA.*

![Certificate Import Wizard with Local Machine selected](../screenshots/03-issuing-ca/04-import-root-certificate.png)
*Importing the certificate for the local machine (first round).*

![Issuing CA running in certsrv](../screenshots/03-issuing-ca/03-issuing-ca-running.png)
*The Issuing CA running (first round).*

**Why it matters:** this is where the chain of trust begins. Machines that trust the root also trust what the Issuing CA signs.

## Phase 4: Secure the website

**Goal:** get a TLS certificate from the Issuing CA and use it in IIS.

1. In IIS Manager, open **Server Certificates** and click **Create Domain Certificate**.
2. Enter the certificate details. The common name in the final build was `www.seldom.test`.
3. Select the Issuing CA and give the certificate a friendly name.
4. On the Default Web Site, add an **https** binding on port **443** and select the new certificate.

![Certificate details entered in IIS](../screenshots/04-web-server/01-create-domain-certificate.png)
*Entering the certificate details (first round).*

![Issuing CA selected in IIS](../screenshots/04-web-server/05-select-issuing-ca.png)
*Selecting the Issuing CA (first round).*

![HTTPS binding on port 443 with the certificate selected](../screenshots/04-web-server/02-iis-https-binding.png)
*Adding the HTTPS binding (first round).*

## Phase 5: Verify the result

**Goal:** prove that the website is trusted through the full chain.

1. Open the certificate in the browser and check who issued it and when it expires.
2. Browse to `https://www.seldom.test` and confirm that the padlock appears.
3. Open the **Certification Path** tab and confirm all three levels.

| Check | Result |
| --- | --- |
| Address | `https://www.seldom.test` loads with a padlock |
| Certification path | `seldom-ROOT-CA-CA` → `seldom-DOMAINCONTROLER-CA-1` → `www.seldom.test` |
| Certificate status | "This certificate is OK" |

![Certificate viewer opened from https://localhost](../screenshots/04-web-server/03-browser-certificate-viewer.png)
*Checking the certificate details (first round). The browser shows "Not secure" here because the page was opened as `localhost`, which is not the name on the certificate.*

![Final HTTPS page with the full certification path](../screenshots/04-web-server/04-final-https-proof.png)
*The final build: a trusted HTTPS page with the full certificate chain.*
