# Phishing Email Investigation

This project is a small hands-on exercise for analyzing suspicious emails from a SOC analyst point of view.

I worked with three `.eml` samples and followed the same process for each one: reading the headers, checking the sender information, reviewing SPF/DKIM/DMARC, looking for suspicious links or domains, checking relevant indicators with threat-intelligence tools, and then deciding whether the message was phishing or benign.

The three cases include two phishing emails and one benign email.

## What I Looked At

- From, Reply-To and Return-Path
- Received headers and sending IP
- SPF, DKIM and DMARC
- Sender and domain mismatches
- URLs, domains and IP addresses
- Email content and social-engineering signs
- VirusTotal and URLScan results
- Final verdict and recommended response

## Cases

### Case 01 — Microsoft Account Phishing

The message pretends to be from Microsoft and uses an account-security warning to create urgency.

Main findings:

- Sender domain: `microsoftonline-verify.com`
- SPF: Fail
- DKIM: Fail
- DMARC: Fail
- Microsoft branding and an urgent sign-in warning
- Shortened Bitly URL

The checked indicators did not have current malicious reputation hits in VirusTotal, but the email was still classified as **Phishing** based on the sender, authentication results, URL and message content.

### Case 02 — Benign Example Corp Email

This message looked like a normal company newsletter.

Findings:

- SPF: Pass
- DKIM: Pass
- DMARC: Pass
- From, Reply-To and Return-Path matched
- No obvious credential request or urgent action
- URL matched the sender domain

The final verdict was **Benign**.

### Case 03 — PayPal Phishing

This email claims to be from PayPal and says the account has been limited.

Main findings:

- Lookalike sender domain using `paypa1`
- Different Reply-To and Return-Path domains
- SPF: Fail
- DKIM: None
- DMARC: Fail
- Urgent 24-hour account warning
- Links pointing to unrelated/test domains
- Direct IP-based verification link

The final verdict was **Phishing**.

## Investigation Process

```text
.EML file
    ↓
Header analysis
    ↓
SPF / DKIM / DMARC
    ↓
Sender and domain checks
    ↓
IOC extraction
    ↓
VirusTotal / URLScan
    ↓
Email content analysis
    ↓
Verdict
    ↓
Recommended response

```

## Tools Used

`Email raw source / header analysis`

`VirusTotal`

`URLScan`

`Basic IOC analysis`

## Repository Structure


```Phishing-email-investigation/


├── emails/
├── cases/
│   ├── 01-phishing-email.md
│   ├── 02-benign-email.md
│   └── 03-phishing-email.md
│
├── screenshots/
│   ├── case-01/
│   ├── case-02/
│   └── case-03/
│
├── README.md
└── methodology.md
```

What I Learned

The main goal was not just to identify obvious phishing emails, but to look at the available evidence before deciding on a verdict.

The benign case was also useful because not every unusual-looking message should be treated as malicious. The headers, authentication results, sender details, links and message content all need to be considered together.

This project helped me practice email header analysis, SPF/DKIM/DMARC checks, IOC extraction, threat-intelligence lookups and basic phishing triage.
