# Analysis of a Potential Phishing Email Aimed at Stealing Banking Credentials

**Languaje** \
[Español](Análisis%20de%20posible%20correo%20de%20phishing%20orientado%20al%20robo%20de%20credenciales%20bancarias.md) | English
## Summary
The email landed in the spam folder of my personal Outlook account in early november of this year. The sender has a generic name: **Cloud Support**, it doesn't mention any specific cloud storage service like Dropbox, Google Drive, etc.

![bandeja de entrada](./Images/bandeja_entrada.png)

At first sight, the attached image in the email is a supposed chat explaining the status of the account. The chat window has a completely generic name like the sender: **Cloud Support**.

![button\_message](./Images/button_message.png)

At the bottom of the supposed chat with technical support, a clickable button appears that leads to a external website for 'update' the payment method.

#### Initial hypotesis
The email is a phishing message that impersonates a cloud storage service. The link redirects to a unknown website where the victim will asked to enter their banking information, so that the associated card can be cloned and used to make unauthorized purchases or commit some other type of financial fraud.

## Investigation

> The email was downloaded in a `.eml` format to realize this investigation

### `Received` headers analyisis

```shell
$ grep 'Received' New-Message_Your-payment-was-declined.eml
```

The most relevant headers in order are:
- `Received-SPF.............................................Pass (protection[.]outlook[.]com: domain of urbandfgora[.]shop`
- `Received.................................................from urbandfgora[.]shop (20[.]110[.]181[.]37)`

#### Searching for the email server in [VirusTotal](https://www.virustotal.com):

![virustotal\_received](./Images/virustotal_received.png)

In **VirusTotal**: **0/92** engines flags as malicious besides, at least one of them flags as supicious:

![virustotal\_received\_suspicious](virustotal_received_suspicious.png)

#### Searching in [AbuseIPDB](https://www.abuseipdb.com)

![IP_search](./Images/abuseipdb_header.png)

Data of interest:
- **ISP**: Microsoft Corporation
- **Country**: United States
- **ASN**: Azure

The IP has recient activity and it has ten reports, four of them agrees in `Phishing` and `Spoofing` and all of them agree in the `Email Spam`:

![reports](./Images/abuseIP_reports.png)

![reports-2](./Images/abuseIP_reports-2.png)

Searching the `Authentication-Results` header to verify the 'authenticity' of the email. SPF, DKIM and DMARC succesfuly pass (`pass`), but it doesn't mean the email is trustly. Since the `pass` condition, Exchange didn't suspect of them.

```shell
$ grep -e 'spf' -e 'dkim' -e 'dmarc' New-Message_Your-payment-was-declined.eml

Authentication-Results: mx.microsoft.com 1; spf=pass (sender IP is
 20[.]110.181[.]37) smtp.mailfrom=urbandfgora[.]shop; dkim=pass (signature was
 verified) header.d=urbandfgora[.]shop;dmarc=pass action=none
 header.from=urbandfgora[.]shop;compauth=pass reason=100
```

Searching the `Message-ID` header, it contains the identifier: `geopod-ismtpd-4-4`, this identifier belongs to **SendGrid** platform. To verify if (the sender) its uses the **SendGrid** infrastructure, the (**SendGrid**) `X-SG-EID` or `X-SG-ID` headers must be included but searching for them don't match any result to determinate the usage of their infrastructure (*Spoofing*).

## Checking the domain `urbandfgora[.]shop`

> It has ten reports on **AbuseIPDB**. Some of them has the *phishing* and *spoofing* tags, the investigation into the domain need to be performed

![whois_domain](./Images/whois_domain.png)

![whois\_domain-2](./Images/whois_domain-2.png)

Data of interest:
- **Registred on**: 2026-05-31
- **Updated on**: 2026-09-10
- **Status**: `clientTransferProhibited`
- **Servers**: `dns1[.]registrar-servers[.]com` / `dns2[.]registrar-servers[.]com`

The domain was registred on May 31 2026 (**2026-05-31**) and updated in september 10 2026 (**2026-09-10**) and it started malicious activity (acording with reports from **AbuseIPDB**) one month before of the reception of the email. The newer of the domain. Since the registration is so recent and are so many reports of abuse, are indicators of high risk.

## Analyisis of the malicious link

> [!IMPORTANT]
> The [Hybrid Analysis](https://hybrid-analysis.com/) service was used as sandbox.

**Analyzed link (neutralized)**:

```
hxxp[://]nivellafinds[.]store/cl/33919_md/1007/11131474/2109/1051/6aeb1b9a691557fb45845073
```

### Hybrid Analysis results

![hybrid\_analysis-result](./Images/hybrid_analysis-result.png)

- **Threat**: 75/100, confirmed as malicious
- **AV detections**: 0/6
- **IOC**: 1 malicious, 1 suspect, 17 informative

> **Complete report** \
> https://hybrid-analysis.com/sample/ddf80efb765c9e0d806835e102273478463d1c1005cd812f605047e3e8a6ff17/6af655b2f550cab8d50ca0c1

## Indicators of Compromise (IOC) and ATT&CK techniques

> [!NOTE]
> Of the indicators mentioned above, only the most relevant **ATT&CK** techniques will be mentioned


| Technique                                                | Description                                                                                                                                                          | Observations                                                                      |
| -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| **T1204** — User Execution                               | An adversary may rely upon specific actions by a user in order to gain execution. Users may be subjected to social engineering to get them to execute malicious code | The email uses social engineering with a fake chat to 'update' the payment method |
| **T1583.001** — Aquire Infrastructure: Domains           | Adversaries may acquire domains that can be used during targeting.                                                                                                   | Dominios `urbandfgora[.]shop` y `nivellafinds[.]shop                              |
| **T1071.001** — Applicaton layer protocol: Web Protocols | Adversaries may communicate using application layer protocols associated with web traffic to avoid detection/network filtering by blending in with existing traffic. | The link generates traffic to Google domains                                      |

## Network analysis
During the sandbox execution, the link did multiple DNS and HTTP/S queries to Google services. Based on IOCs, the attacker tries to make the user login with their credentials of Google account (**T1204**), maybe a **Credential harvesting** attempt. The test can't establish the full connection, the infrastructure of the attacker maybe wasn't enable during the test.

> In the full report, there are some screenshots related with this statement

![dns\_requests](./Images/dns_requests.png)

![HTTP\_traffic](./Images/HTTP_traffic.png)

## Conclusion
After the header analysis, domain and execution of the malicious link, can be concluded:
- The email is a phishing email, impersonating a generic cloud service: "Cloud Support".
- The domain `urbanfgora[.]shop` was recently created, its related with abuse reports and is storaged in Azure infrastructure.
- The `spoofing` in the mail impersonates **SendGrid**'s services to bypass the authentication tests and gain trust.
- Based in the last point, the attacker controls the domain `urbanfgora[.]shop`. Since SPF, DKIM and DMARC passed the tests it not invalidate the malicious nature of the email.
- The link redirects to a recently created website (`nivellafinds[.]shop`) and **Hybrid Analysis** flags as malicious.
- The network's behavior suggests a possible credential harvesting (or payment methods) although no such activity was observed during the test.

### Relevant evidence
- Recently created domains (`urbanfgora[.]shop`/`nivellafinds[.]shop`).
- The link made multiple DNS and HTTP/S queries to Google services.
- The IP address (`20[.]110[.]181[.]37`) has an abuse rating of 21% on **AbuseIPDB**.
- The malicious link tries to enable connection with Google services for a possible credential harvesting
- The IOC with the **ATT&CK ID T1204** is the most significant indicator, as the attacker attempts (or will attempt) to trick the user into entering their passwords by luring them with a legitimate link.

## Lessons learned
- The authentication of a email isn't a guarantee of trust. An attacker can configure its infrastructure for bypass this filters (SPF, DKIM and DMARC in `pass`).
- The most newer domains are the most high value indicator. Adding the reports of abuse, it can determinate if the domain is malicious or at very least a little significance.
- The ATT&CK techniques are a great help to undestand how the adversary wanna make its attack.
- It's relatively easy for an attacker buy a domain and use it for malicios purposes.
- An infrastructure can be impersonated through spoofing and the owner of the original would never known about it.
- An attacker can disguise their own traffic as normal traffic to go unnoticed and bypass network filters or firewall.