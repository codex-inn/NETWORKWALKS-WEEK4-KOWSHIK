# Week 4 — Milestone 1: Initial Access / Reconnaissance

**Client:** Mediroza General Hospital  
**Target specified in project brief:** https://medirozahospital.com  
**Assessment type:** Black-box penetration testing  
**Intern:** Kowshik S  
**Activity documented:** Passive public-page review and read-only HTTP, TLS, and DNS checks  
**Observation date:** 30 November 2026

## 1. Objective

Document publicly accessible website pages and information visible during initial manual reconnaissance, together with basic read-only checks of public HTTP response metadata, the TLS certificate presented by the host, and DNS records.

## 2. Scope and limitations

The Week 4 brief describes a black-box test limited to the target domain and prohibits social engineering, denial of service, and testing outside the agreed scope. This report records manual browsing of public pages, inspection of the public sitemap and robots.txt file, and read-only HTTP, TLS-certificate, and DNS queries.

No active vulnerability scanning, authentication testing, access-control bypass, exploitation, retrieval of confidential patient PDFs, or access to staff/patient records was performed or verified. The written scope and lab instructions should be reconfirmed before any active testing. The solution guide's example outcomes are not treated as findings unless independently observed in an authorised test environment.

## 3. Method

- Opened the target homepage in a web browser.
- Manually reviewed publicly linked About, Doctors, and Contact pages.
- Opened the publicly accessible sitemap.
- Retrieved the public robots.txt file with a read-only HTTP GET request.
- Retrieved homepage response headers with an HTTP HEAD request.
- Read the presented TLS certificate's subject, issuer, and validity dates.
- Queried the domain's A, MX, and NS DNS records using DIG.
- Saved terminal outputs in `M1-Evidence/` and captured screenshots of public pages.

## 4. Observations

### 4.1 Homepage

The homepage loaded during the observation. Public navigation displayed Home, About, Doctors, Contact, Patient Portal, and Staff Login links. The homepage also displayed appointment and doctor-navigation links and descriptions of hospital departments.

### 4.2 Sitemap

The public sitemap displayed four URLs:

1. https://medirozahospital.com/index.html
2. https://medirozahospital.com/about.html
3. https://medirozahospital.com/doctors.html
4. https://medirozahospital.com/contact.html

The browser's message that the XML document has no associated style information is normal for a raw XML sitemap and is not itself a security issue.

### 4.3 About page

The page states that the hospital has served the Johannesburg community since 2003, has 250 beds and more than 40 specialists, and lists several medical departments. These are website claims and have not been independently verified.

### 4.4 Doctors page

The page publicly lists six doctors with professional titles and specialities. This report does not reproduce additional personal information.

### 4.5 Contact page

The page publicly displays a hospital address in Johannesburg, South Africa, a telephone number, an email address, and 24-hour operating hours. Contact details are omitted here to avoid unnecessary republication.

### 4.6 Authentication-related navigation

Patient Portal and Staff Login links were visible in the site's navigation. Their presence alone does not establish a vulnerability. No login attempts or access-control tests were conducted.

### 4.7 robots.txt review

**Request:** `GET https://medirozahospital.com/robots.txt`  
**Observed HTTP status:** `200`

The retrieved file contained these directives:

- `Disallow: /patient/`
- `Disallow: /staff/`
- `Disallow: /old/`
- Sitemap declaration: `https://medirozahospital.com/sitemap.xml`

**Observation:** The public robots.txt file discloses these path names to visitors. A robots.txt Disallow directive is intended for crawler guidance; it is not an access-control mechanism and does not prove that a path is accessible or vulnerable.

### 4.8 Homepage HTTP response headers

**Request:** `HEAD https://medirozahospital.com/`  
**Observed status:** `HTTP/2 200`

Captured response fields:

| Header | Observed value |
|---|---|
| Content-Type | `text/html` |
| Last-Modified | `Fri, 04 Sep 2026 02:03:12 GMT` |
| Accept-Ranges | `bytes` |
| Content-Length | `5445` |
| Server | `LiteSpeed` |
| X-Turbo-Charged-By | `LiteSpeed` |

**Observation:** The response identifies the web server as LiteSpeed. The captured response did not show common browser security headers such as Content-Security-Policy, Strict-Transport-Security, X-Content-Type-Options, or X-Frame-Options. This single HEAD response is preliminary evidence only; header configuration should be confirmed against the relevant responses and deployment configuration before reporting a confirmed weakness.

### 4.9 TLS certificate details

The certificate presented by the host returned the following fields:

- Subject: `CN=medirozahospital.com`
- Issuer: `C=US, O=SSL Corporation, CN=SSL.com TLS Issuing RSA CA R1`
- Not Before: `14 August 2026 20:59:46 GMT`
- Not After: `28 February 2027 21:05:45 GMT`

**Observation:** The displayed certificate Common Name matches the target hostname, and the validity dates include the observation date (30 November 2026). The command used to collect these fields did not independently verify the full certificate chain or hostname validation result.

### 4.10 DNS enumeration

**Tool:** DIG  
**Resolver shown in output:** `8.8.8.8`  
**DNS response status:** `NOERROR`

| Record | Observed value |
|---|---|
| A | `199.188.201.16` |
| MX (priority 5) | `mx1-hosting.jellyfish.systems.` |
| MX (priority 10) | `mx2-hosting.jellyfish.systems.` |
| MX (priority 20) | `mx3-hosting.jellyfish.systems.` |
| NS | `dns1.namecheaphosting.com.` |
| NS | `dns2.namecheaphosting.com.` |

**Observation:** The domain resolved to an IPv4 address and returned three MX records and two NS records. These records disclose public DNS configuration; the queries did not establish a DNS vulnerability.

## 5. Evidence register

Text evidence saved in `M1-Evidence/`:

- `robots.txt`
- `homepage-headers.txt`
- `ssl-certificate.txt`
- `dns-records.txt`

Public-page screenshots previously captured:

- `M1-01-Homepage.png`
- `M1-02-Departments.png`
- `M1-03-Footer.png`
- `M1-04-Page-Layout.png`
- `M1-05-Sitemap.png`
- `M1-06-Contact.png`
- `M1-07-Doctors.png`
- `M1-08-About.png`

The screenshots are referenced by their intended names; the uploaded image filenames should be mapped to these names only after checking their contents. Only upload screenshots after checking that they do not expose patient information, credentials, session tokens, or other sensitive data.

## 6. Assessment status

Passive reconnaissance and the read-only checks listed above were completed. The homepage, sitemap, About, Doctors, and Contact pages were accessible during manual review. The robots.txt file, homepage response headers, presented certificate fields, and DNS records were collected.

No security vulnerability or unauthorised access has been confirmed by these checks. Potentially absent security headers and publicly disclosed robots.txt paths are observations requiring further authorised validation, not confirmed exploitable findings.

## 7. Recommendations

- Do not rely on robots.txt to protect sensitive paths; enforce authentication and server-side authorisation.
- Review HTTP security-header configuration and validate it across relevant responses.
- Maintain valid TLS certificates and monitor renewal dates.
- Protect DNS account access and monitor DNS records for unauthorised changes.
- Use approved test accounts and synthetic data for any further authorised application testing.

## 8. Conclusion

Initial passive reconnaissance and read-only evidence collection have been documented. Any further testing must remain within the written authorisation and confirmed lab scope. Do not attempt to obtain real patient records, employee salary details, or other confidential data; use approved test data and redacted proof only.
