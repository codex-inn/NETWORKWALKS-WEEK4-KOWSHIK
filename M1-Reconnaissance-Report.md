# Week 4 — Milestone 1: Initial Access / Reconnaissance

**Client:** Mediroza General Hospital  
**Target specified in project brief:** https://medirozahospital.com  
**Assessment type:** Black-box penetration testing  
**Intern:** Kowshik S  
**Activity documented:** Passive public-page review

## 1. Objective

Document publicly accessible website pages and information visible during initial manual reconnaissance.

## 2. Scope and limitations

The Week 4 brief describes a black-box test limited to the target domain and prohibits social engineering, denial of service, and testing outside the agreed scope. This report records only manual browsing of public pages and inspection of the public sitemap.

No active scanning, authentication testing, access-control bypass, exploitation, retrieval of confidential patient PDFs, or access to staff/patient records was performed or verified. The written scope and lab instructions should be reconfirmed before any active testing.

## 3. Method

- Opened the target homepage in a web browser.
- Manually reviewed publicly linked About, Doctors, and Contact pages.
- Opened the publicly accessible sitemap.
- Recorded visible page content and captured screenshots.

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

## 5. Evidence register

Place the corresponding screenshots in `M1-Evidence/`:

- `M1-01-Homepage.png`
- `M1-02-Departments.png`
- `M1-03-Footer.png`
- `M1-04-Page-Layout.png`
- `M1-05-Sitemap.png`
- `M1-06-Contact.png`
- `M1-07-Doctors.png`
- `M1-08-About.png`

Only upload screenshots after checking that they do not expose patient information, credentials, session tokens, or other sensitive data.

## 6. Assessment status

The public homepage, sitemap, About, Doctors, and Contact pages were accessible during manual review. No security vulnerability or unauthorised access has been confirmed by this passive reconnaissance.

## 7. Conclusion

Initial passive reconnaissance and evidence collection have been documented. Any further testing must remain within the written authorisation and confirmed lab scope. Do not attempt to obtain real patient records, employee salary details, or other confidential data; use approved test data and redacted proof only.
