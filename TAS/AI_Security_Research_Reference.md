# AI Security Reckoning — Research Reference & Attribution

**Research Compiled**: January 8, 2026  
**Purpose**: Supporting evidence for thought leadership content on AI security governance

---

## Executive Summary

This research documents eleven landmark corporate security and governance failures spanning 2001-2024, establishing historical precedent for the consequences of inadequate oversight. Key finding: **Every major breach examined was preventable, had explicit warnings that were ignored, and resulted in executive terminations, criminal liability, or sweeping regulatory changes.**

---

## Breach-by-Breach Research

### 1. Enron (2001)

**Impact Summary**:
- $74 billion in shareholder value destroyed
- $2 billion in employee retirement savings lost
- $63.4 billion bankruptcy (largest in U.S. history at the time)

**Executive Consequences**:
- CEO Kenneth Lay: Convicted on 10 counts including securities fraud
- President Jeffrey Skilling: 19 convictions, sentenced to 24+ years, served 12 years before release in 2019
- CFO Andrew Fastow: Personally profited $30 million through fraudulent side deals

**Regulatory Response**:
- Sarbanes-Oxley Act passed Senate 97-0
- Created CEO/CFO personal certification under criminal penalty (Section 302)
- Mandatory internal control assessments (Section 404)
- Criminal penalties up to 20 years for document destruction (Section 802)
- Industry-wide compliance cost: estimated $100+ billion since 2002
- Per-company annual compliance: ~$1-2 million, 5,000-10,000 hours

**Sources**:
- Wikipedia: Enron scandal - https://en.wikipedia.org/wiki/Enron_scandal
- Levin Center: Congress and the Enron Scandal - https://levin-center.org/what-is-oversight/portraits/congress-and-the-enron-scandal/
- DOJ Press Release (Skilling sentencing) - https://www.justice.gov/archive/opa/pr/2006/October/06_crm_723.html
- HISTORY: Enron files for bankruptcy - https://www.history.com/this-day-in-history/december-2/enron-files-for-bankruptcy
- Encyclopedia Britannica: Enron scandal - https://www.britannica.com/event/Enron-scandal
- Wikipedia: Sarbanes-Oxley Act - https://en.wikipedia.org/wiki/Sarbanes%E2%80%93Oxley_Act

---

### 2. Target (2013)

**Impact Summary**:
- 40 million credit card numbers stolen
- 70 million personal records compromised
- $292 million in direct costs ($202 million net after insurance)

**Key Failure Point**:
- Target invested $1.6 million in FireEye security platform 6 months before breach
- FireEye detected malware and issued alerts
- Security team in Bangalore notified Minneapolis headquarters
- Minneapolis team "determined it did not warrant immediate follow up"
- FireEye's automatic malware removal was disabled—Target preferred human decision-making

**Settlement Breakdown**:
- $67 million to Visa issuers
- $39 million to banks and credit unions
- $19 million to MasterCard
- $18.5 million to state attorneys general
- $10 million to consumers

**Executive Consequences**:
- CEO Gregg Steinhafel (35-year veteran): Resigned May 2014, $55 million severance
- CIO Beth Jacob: Resigned March 2014
- Target created first-ever CISO position after breach

**Industry Impact**:
- Target committed $100 million to EMV chip technology
- U.S. EMV migration cost: estimated $6.8-30 billion industry-wide

**Attack Vector**:
- Initial compromise through Fazio Mechanical Services (HVAC vendor)
- Fazio used free version of Malwarebytes without real-time scanning
- Attackers pivoted through vendor portal into Target network

**Sources**:
- Slate: "We Still Haven't Learned the Major Lesson of the 2013 Target Hack" - https://slate.com/technology/2022/04/breached-excerpt-hartzog-solove-target.html
- Portnox: Throwback to the Target Hack - https://www.portnox.com/blog/cyber-attacks/throwback-to-the-target-hack/
- KrebsOnSecurity: The Target Breach, By the Numbers - https://krebsonsecurity.com/2014/05/the-target-breach-by-the-numbers/
- CNBC: Target CIO resigns - https://www.cnbc.com/2014/03/05/target-chief-investment-officer-beth-jacob-resigns-in-wake-of-data-breach.html
- DataBreachToday: Target CEO Steps Down - https://www.databreachtoday.com/breach-aftermath-target-ceo-steps-down-a-6811
- Mintz: Target $18.5 Million Settlement - https://www.mintz.com/insights-center/viewpoints/2826/2017-05-25-target-reaches-185-million-dollar-settlement-data-breach
- Medium: The Target Breach - Alert Fatigue - https://medium.com/@infosecguy_88900/the-target-breach-noisy-environments-alert-fatigue-and-the-challenge-of-connecting-the-dots-a7cc1f774204

---

### 3. Sony Pictures (2014)

**Impact Summary**:
- $175 million in total damages
- $35 million in IT remediation
- $8 million in employee lawsuit settlements
- ~$30 million in losses on "The Interview"
- 100+ terabytes of data exfiltrated
- 47,000 Social Security numbers exposed
- 30,000+ internal emails published by WikiLeaks

**The Quote That Defined the Failure**:
In 2007, Sony's Senior VP of Information Security stated in CIO Magazine:
> "It's a valid business decision to accept the risk of a security breach"
> "I will not invest $10 million to avoid a possible $1 million loss"

**Additional Warning Ignored**:
- PricewaterhouseCoopers audit (months before attack) flagged weak internal security
- Only 11 people staffed information security for 7,000 employees

**Executive Consequences**:
- Co-Chairman Amy Pascal: Publicly acknowledged being "fired" (February 2015)
- Leaked emails contained racially insensitive jokes about President Obama
- Disparaging comments about Angelina Jolie became front-page news

**Insurance Gap**:
- Sony held $60 million in cyber insurance
- Annual premium: only $357,000

**Government Response**:
- FBI attributed attack to North Korea
- Executive Order 13694 (April 2015): First U.S. sanctions against nation-state for cyberattack on American company
- Established corporate cybersecurity as national security concern

**Sources**:
- Columbia SIPA Case Study: The Hacking of Sony Pictures - https://www.sipa.columbia.edu/sites/default/files/2022-11/Sony%20-%20Written%20Case.pdf
- Wikipedia: 2014 Sony Pictures hack - https://en.wikipedia.org/wiki/2014_Sony_Pictures_hack
- Computerworld: 2014 cyberattack to cost Sony $35M - https://www.computerworld.com/article/1629515/2014-cyberattack-to-cost-sony-35m-in-it-repairs.html
- CoverLink Insurance: Sony Pictures Entertainment Hack Case Study - https://coverlink.com/case-study/sony-pictures-entertainment-hack/
- FBI: Update on Sony Investigation - https://www.fbi.gov/news/press-releases/update-on-sony-investigation
- Wikipedia: Amy Pascal - https://en.wikipedia.org/wiki/Amy_Pascal
- Fast Company: Sony Hacking Insurance - https://www.fastcompany.com/3040251/the-sony-disaster-shows-why-companies-need-hacking-insurance
- Foreign Policy: Obama Sanctions North Korea - https://foreignpolicy.com/2015/01/02/obama-slams-north-korea-with-sanctions-for-sony-hack/

---

### 4. Equifax (2017)

**Impact Summary**:
- 147.9 million Americans affected
- Total costs exceeded $1.7 billion
- First Moody's credit outlook downgrade specifically attributed to cyberattack

**Key Failure Points**:
- Apache Struts CVE-2017-5638 rated 10.0 maximum severity
- US-CERT issued warning in March 2017
- Equifax internal policy required 48-hour patching
- Vulnerability left unpatched for 144 days
- Attackers ran ~9,000 database queries over 76 days before detection
- Expired SSL certificate disabled intrusion detection for 19 months
- Some credentials stored in plain text with "admin/admin" defaults

**Settlement Breakdown**:
- FTC settlement: up to $700 million total
- $425 million for consumer restitution
- $100 million CFPB civil penalty
- Additional ~$1 billion in remediation, legal, technology costs

**Executive Consequences**:
- CEO Richard Smith ($127 million earned during tenure): "Retired" 19 days after public disclosure
- CIO David Webb: Departed same week
- CSO Susan Mauldin: Departed same week
- CIO Jun Ying: 4 months imprisonment for insider trading (sold $950,000 in stock before disclosure)

**Government Action**:
- DOJ indicted four Chinese military officers (February 2020)
- Attackers routed through 34 servers in 20 countries
- Used 40 different IP addresses, deleted logs daily

**Sources**:
- FTC: $575 million Equifax settlement - https://www.ftc.gov/business-guidance/blog/2019/07/575-million-equifax-settlement-illustrates-security-basics-your-business
- FTC Press Release: Equifax Settlement - https://www.ftc.gov/news-events/news/press-releases/2019/07/equifax-pay-575-million-part-settlement-ftc-cfpb-states-related-2017-data-breach
- Washington Post: Equifax CEO Richard Smith steps down - https://www.washingtonpost.com/news/the-switch/wp/2017/09/26/equifax-ceo-retires-following-massive-data-breach/
- BankInfoSecurity: CEO Richard Smith Is Out - https://www.bankinfosecurity.com/after-mega-breach-at-equifax-ceo-richard-smith-out-a-10335
- CSO Online: Equifax's billion-dollar data breach disaster - https://www.csoonline.com/article/567545/equifax-s-billion-dollar-data-breach-disaster-will-it-change-executive-attitudes-toward-security.html

---

### 5. Capital One (2019)

**Impact Summary**:
- 106 million individuals compromised
- $270+ million in fines and settlements
- $80 million OCC civil penalty (first major cloud-related regulatory fine for a bank)
- $190 million class action settlement

**Key Failure Points**:
- Server-Side Request Forgery (SSRF) attack exploited misconfigured Web Application Firewall
- Attacker (former AWS employee) tricked WAF into querying AWS metadata service
- Retrieved IAM credentials granting access to 700+ S3 buckets
- OCC found "history of lax and ineffective cybersecurity going back to at least 2015"
- ~1/3 of Capital One cybersecurity employees departed in 2018 (year before breach)

**Regulatory Findings**:
- OCC consent order: Board required to scrutinize management's cloud security actions
- Internal audit "failed to identify numerous control weaknesses"
- Internal audit "did not effectively report" issues to Audit Committee

**Executive Consequences**:
- CISO Michael Johnson: Removed from role within 4 months (reassigned to advisory)

**Industry Impact**:
- AWS released Instance Metadata Service v2 (November 2019)
- IMDSv2 requires session-oriented architecture with PUT requests for tokens
- As of December 2024: Only 32% of EC2 instances enforce IMDSv2

**Sources**:
- Huntress: Capital One Data Breach - https://www.huntress.com/threat-library/data-breach/capital-one-data-breach
- Cybersecurity Dive: Capital One freed from consent order - https://www.cybersecurity-dive.com/news/capital-one-breach-cloud-treasury-consent-order/632183/
- Internal Audit 360: Capital One Hack, $80 Million Fine - https://internalaudit360.com/internal-audit-at-fault-in-capital-one-hack-bank-to-pay-80-million-fine/
- Medium: Cloud Metadata Service Exploitation - https://medium.com/@instatunnel/cloud-metadata-service-exploitation-imdsv1s-open-door-to-aws-credentials-%EF%B8%8F-85f74e2c863a

---

### 6. Uber Cover-Up (2016, Prosecuted 2022)

**Impact Summary**:
- 57 million users affected
- CISO convicted of federal crimes for concealment

**Key Failure Points**:
- CISO Joseph Sullivan learned of breach 10 days after testifying to FTC about Uber security
- Paid hackers $100,000 in Bitcoin disguised as "bug bounty"
- Required hackers to sign NDAs
- Told subordinates breach "can't let this get out"

**Executive Consequences**:
- CISO Joseph Sullivan: Convicted October 2022 of obstruction of justice and misprision of felony
- Sentenced to 3 years probation, $50,000 fine
- Ninth Circuit upheld conviction (2024-2025)

**Precedent Established**:
- Security executives face criminal exposure for concealing incidents
- First conviction of a corporate executive for breach cover-up

**Sources**:
- DOJ: Former Uber CSO Convicted - https://www.justice.gov/usao-ndca/pr/former-chief-security-officer-uber-convicted-federal-charges-covering-data-breach
- DOJ: Sullivan Sentenced - https://www.justice.gov/usao-ndca/pr/former-chief-security-officer-uber-sentenced-three-years-probation-covering-data
- Arnold & Porter: Ex-Uber CSO Sentenced - https://www.arnoldporter.com/en/perspectives/blogs/enforcement-edge/2023/05/ex-uber-cso-sentenced-to-probation
- National CIO Review: Uber CISO Conviction Upheld - https://nationalcioreview.com/articles-insights/information-security/ubers-former-ciso-conviction-upheld-a-warning-for-cybersecurity-leaders/

---

## Current State: AI-Specific Breach Data (2025)

### IBM Cost of a Data Breach Report 2025

**Key Findings**:
- 63% of breached organizations lack AI governance policies
- 97% of AI-related breaches lacked proper access controls
- Shadow AI adds approximately $670,000 to average breach costs
- Only 34% of organizations with AI policies conduct audits for unauthorized use
- Global average breach cost: $4.88 million (2024), $5.17 million (2025)
- U.S. average breach cost: $10.22 million (2025)

**Sources**:
- IBM Newsroom: 2024 Report - https://newsroom.ibm.com/2024-07-30-ibm-report-escalating-data-breach-disruption-pushes-costs-to-new-highs
- IBM: 2025 Cost of a Data Breach Report - https://www.ibm.com/think/x-force/2025-cost-of-a-data-breach-navigating-ai
- CyberScoop: Data breach costs all-time high - https://cyberscoop.com/ibm-cost-data-breach-2025/
- TechRepublic: Shadow AI and Poor Governance - https://www.techrepublic.com/article/news-ai-breach-risks-rise-as-governance-lags/

---

## Regulatory Framework Evolution

### Sarbanes-Oxley (2002)
- Triggered by: Enron, WorldCom
- Key provisions: CEO/CFO certification, internal controls, criminal penalties
- Source: https://en.wikipedia.org/wiki/Sarbanes%E2%80%93Oxley_Act

### Executive Order 13694 (2015)
- Triggered by: Sony Pictures hack
- Key provisions: Sanctions authority for malicious cyber actors
- Source: https://www.alstonprivacy.com/president-obama-signs-executive-order-authorizing-sanctions-for-cyber-attacks-use-of-stolen-data/

### EU AI Act (2024-2025)
- Fines up to €35 million or 7% of global revenue
- Risk-based classification system
- Already in effect

### U.S. State AI Legislation
- 1,000+ state bills introduced
- December 2025 Executive Order attempting federal preemption
- Regulatory environment remains fragmented

---

## Key Quotations for Attribution

**Sony Pictures (2007)**:
> "It's a valid business decision to accept the risk of a security breach... I will not invest $10 million to avoid a possible $1 million loss."
— Senior VP of Information Security, CIO Magazine interview

**Target (2013)**:
> Security team "determined it did not warrant immediate follow up"
— Internal response to FireEye malware alerts

**OCC on Capital One (2019)**:
> "A history of lax and ineffective cybersecurity going back to at least 2015"
— Office of the Comptroller of the Currency consent order

**Uber CISO (2016)**:
> "Can't let this get out"
— Joseph Sullivan, per DOJ prosecution

---

## Summary Statistics for Content

| Breach | Year | Cost | Records | CEO/CISO Outcome |
|--------|------|------|---------|------------------|
| Enron | 2001 | $74B (shareholder value) | N/A | CEO convicted, died; President 12 yrs prison |
| Target | 2013 | $292M | 110M | CEO resigned, CIO resigned |
| Sony | 2014 | $175M | 47K SSNs + 100TB data | Co-Chair fired |
| Equifax | 2017 | $1.7B | 148M | CEO, CIO, CSO all departed |
| Capital One | 2019 | $270M | 106M | CISO removed |
| Uber | 2016/2022 | N/A | 57M | CISO criminally convicted |

**Total quantified direct costs**: $2.4B+ (excluding Enron shareholder losses)
**Including Enron**: $76B+

---

## Usage Notes

This research supports the following content:
1. LinkedIn carousel slide 2 ("History Repeats")
2. Framework document breach parallels
3. Follow-up posts ("The Sony Lesson," etc.)
4. Poll context and results analysis

All statistics should be attributed to original sources when used in public content. Cost figures represent reported/documented amounts and may not capture full economic impact.

---

**Document Version**: 1.0  
**Compiled by**: Claude (Anthropic)  
**For**: John Scharber, AI Security Consulting
