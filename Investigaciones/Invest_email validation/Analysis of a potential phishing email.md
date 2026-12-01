# Analysis of a potential phishing email with validation

**Language** \
 [Análisis de posible correo de phishing](<./Análisis de posible correo de phishing.md>) | English
## Summary
The email landed in the **spam folder** of my personal Outlook account in mid-october of the present year.

![correo\_pixelado](<./Images/correo_pixelado.png>)

At first sight, the greeting is a generic one: *Hello*, without any name. Next, the sender wants to share a *proposal* me without more details of it until I validate my email.

#### Initial hypotesis
The email is a validation survery (*email validation*). A prelude to another social engineering email. The current email doesn't have any attached file or link.

---

## Investigation

> The email was downloaded in a `.eml` format to realize this analysis

### `Received` headers analysis

```shell
$ grep 'Received' Proposal.eml
```

The most relevant headers in order are:
- `Received: from mail.tashmeduni.uz (85[.]204[.]79[.]43)`
- `Received: IP-151-117.dataclub[.]info ([109[.]248[.]151[.]117])`

Searching the obtainded email server in [VirusTotal](https://www.virustotal.com)

![virustotal\_search](<./Images/virustotal_search.png>)

In **VirusTotal** -> **0/92** security engines doesn't flag as malicious and the domain was registred 15 years ago.

Searching through [AbuseIPDB](https://www.abuseipdb.com)

![IP\_search](<./Images/IP_search.png>)

- **ISP**: SIA RixHost
- **Utilización**: Data center/Web hosting/transit
- **Country**: Latvia

![IP\_Reports](<./Images/IP_Reports.png>)

Three of four reports tags the domain as `Hacking` and the four reports agrees that it's a `Web App Attack`. The Web hosting can be responsable of this reports.

### Checking the domain `dataclub[.]info`

> In **AbuseIPDB** was reported four times. It cannot be determined if the domain is malicious.

![whois\_domain](<./Images/whois_domain.png>)

![whois-2\_domain](<./Images/whois-2_domain.png>)

- **Registered on**: 2011-05-31
- **Updated on**: 2026-08-12
- **Status**: `clientDeleteProhibited`, `clientRenewProhibited`, `clientTransferProhibited`, `clientUpdateProhibited`
- **Servers**: `ns4.dataclub[.]lv` / `ns5.dataclub[.]lv`

The domain was registered on may 31 2011 (2011-05-31) and was updated on august 12 2026 (2026-08-12), (shortly before receiving the mail at mid-october). The domain `dataclub[.]info` it seems be legitimate and not malicious.

### Seaching `Return-Path` header

```shell
$ grep 'Return-Path' Proposal.eml
Return-Path: abruev.b@tashmeduni[.]uz
```

![return-path\_domain](<./Images/return-path_domain.png>)

- **Created on**: 2025-05-08
- **Updated on**: 2026-01-20
- **Location**: Tashkent, Uzbekistan

![VirusTotal\_Return-Path](<./Images/VirusTotal_Return-Path.png>)

In **VirusTotal** -> **0/92** security engines doesn't flag as malicious. Besides is flagged as belonging to an educational institution.

### Seaching with the origin IP

```shell
$ grep 'IP' Proposal.eml
Authentication-Results: mx.microsoft.com 1; spf=pass (sender IP is
Received: from IP-151-117.dataclub[.]info ([109[.]248[.]151[.]117])
X-Sender-IP: 85[.]204[.]79[.]43
```

Searching with **AbuseIPDB**:

![Sender-IP](<./Images/Sender-IP.png>)

- **ISP**: SUVAN NET LLC
- **Usage**: Data center/Web hosting
- **Country**: Uzbekistan

![Reports\_Sender-IP](<./Images/Reports_Sender-IP.png>)

All the reports agrees that is an *Email spammer* only.

## Conclusion
After the headers analysis, domains and IPs, can be concluded that the sender is only an email spammer and a email validation suvery.

### Relevant evidence
- Generig greeting and a request to verify the email
- No attached files or links in the email
- The sender (`tashmeduni[.]uz`) belongs to an educative institution, its IP was flagged as spam sender
- The hostname (`dataclub[.]info`) and the host (SISA RixHost) it's legitimate

Although there are not signs that is a phishing email, it's recommended have caution with this domain in the future.