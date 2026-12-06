# Phishing Email Investigation

A hands-on email security investigation project documenting how I triage suspicious messages from a SOC analyst's perspective. The repository contains three raw `.eml` samples, case-by-case investigation notes, and supporting screenshots.

The focus is on examining the evidence behind an email verdict — not relying on a subject line, a single indicator, or an automated score.

## Project overview

I investigated three email samples: two phishing cases and one benign case. For each message, I reviewed the available headers and authentication results, checked sender and URL consistency, identified social-engineering indicators, and documented a verdict with recommended response actions.

| Case | Verdict | Key findings |
|---|---|---|
| [01 — Microsoft account impersonation](reports/01-case.md) | **Phishing** | Lookalike sender domain, SPF/DKIM/DMARC failures, urgent account-security message, shortened URL |
| [02 — Example Corp newsletter](reports/02-case.md) | **Benign** | SPF/DKIM/DMARC passed, sender fields aligned, link matched the sender domain, no obvious credential or payment request |
| [03 — PayPal account impersonation](reports/03-case.md) | **Phishing** | `paypa1` lookalike domain, mismatched Reply-To and Return-Path, SPF/DMARC failures, absent DKIM, unrelated URLs and IP-based link |

## Investigation workflow

I followed the same triage process for each sample:

1. **Review the raw email** — inspect the `.eml` source, message metadata and relevant headers.
2. **Examine the sender** — compare From, Reply-To and Return-Path; look for impersonation and domain inconsistencies.
3. **Review email authentication** — interpret SPF, DKIM and DMARC results where available.
4. **Inspect the route and indicators** — review Received headers, sending IPs, URLs and domains.
5. **Check threat intelligence** — look up relevant indicators and record the results available at the time of investigation.
6. **Review the message content** — identify urgency, account-threat language, credential requests and other social-engineering signals.
7. **Document the outcome** — record the verdict, supporting evidence and practical response recommendations.

```text
Raw .eml
   |
   v
Header and sender review
   |
   v
SPF / DKIM / DMARC
   |
   v
URL, domain and IP inspection
   |
   v
Threat-intelligence checks
   |
   v
Content and social-engineering review
   |
   v
Evidence-based verdict
   |
   v
Recommended response
```

## Skills demonstrated

- **Email analysis:** reading raw email source and interpreting common message headers.
- **Email authentication:** understanding SPF, DKIM and DMARC results and their role in sender validation.
- **Phishing indicators:** identifying sender impersonation, lookalike domains, mismatched reply paths, suspicious links and urgency-based social engineering.
- **IOC review:** extracting URLs, domains and IP addresses and checking available threat-intelligence reputation.
- **SOC documentation:** writing investigation findings, explaining verdicts and outlining containment and follow-up actions.

## Tools and evidence

| Tool / evidence | How it was used |
|---|---|
| Raw `.eml` files | Primary source for reviewing message headers and content |
| Email authentication results | Reviewing SPF, DKIM and DMARC outcomes |
| VirusTotal | Checking the reputation of relevant indicators |
| URL and domain inspection | Reviewing link destinations and sender-domain consistency |
| Screenshots | Retaining visual evidence alongside the written case notes |

## Repository structure

```text
phishing-email-investigation/
├── emails/
│   ├── legitimate_sample.eml
│   ├── real phishing.eml
│   └── sus email.eml
├── reports/
│   ├── 01-case.md
│   ├── 02-case.md
│   └── 03-case.md
├── screenshots/
│   ├── 01-case/
│   ├── 02-case/
│   └── 03-case/
└── README.md
```

## Case reports

Each report contains the email details, relevant header and indicator analysis, findings, verdict, reasoning and recommended response.

- [Case 01 — Microsoft account phishing](reports/01-case.md)
- [Case 02 — Benign email investigation](reports/02-case.md)
- [Case 03 — PayPal phishing](reports/03-case.md)

## Investigation notes and limitations

- The verdicts are based on the evidence documented in each case. A failed authentication result or suspicious-looking URL is an indicator to investigate, not proof on its own.
- In Case 01, the recorded VirusTotal checks did not show positive malicious-reputation detections at the time of review; the phishing verdict was based on the combined sender, authentication, URL and content evidence.
- Cases 02 and 03 use example/test domains and documentation IP addresses. They are illustrative samples, not evidence of attacks against the organizations named in the messages.
- Threat-intelligence results can change. The findings in these reports reflect the checks recorded during the investigation.
- This repository documents manual analysis. It does not contain an automated detection engine, malware sandbox, mail-gateway integration or production response workflow.

## Purpose

I built this project to practise a repeatable email-triage workflow and improve how I collect, interpret and communicate evidence during a phishing investigation. It reflects the kind of structured analysis and clear case documentation expected in entry-level SOC and security analyst work.

---

*For educational and defensive security learning. Do not interact with suspicious links or attachments on a production system.*
