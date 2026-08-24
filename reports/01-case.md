# Case 01 – Microsoft Account Phishing Email

## Email Details

- From: "Microsoft Account Team" <noreply@microsoftonline-verify.com>
- To: jacobcookofficial@gmail.com
- Subject: [Action Required] Unusual sign-in activity on your account
- Return-Path: noreply@microsoftonline-verify.com
- Date: 2026-02-06 17:14:18 UTC

## Header Analysis

- Sending IP: 178.238.225.91
- Sending host: vps-291847.contabo.net
- SPF: Fail
- DKIM: Fail
- DMARC: Fail

## Suspicious Indicators

- Sender domain: microsoftonline-verify.com
- URL: https://bit.ly/3vF9xKz
- IP mentioned in email: 91.234.99.42

## Social Engineering Indicators

- Urgent account-security message
- Request to review recent sign-in activity
- Microsoft branding
- Shortened URL
- "Action Required" subject

## Threat Intelligence

### URL

- URL: https://bit.ly/3vF9xKz
- Current status: 404
- Content type: text/html
- No security vendors currently flagged the URL as malicious

### Sender Domain

- Domain: microsoftonline-verify.com
- No security vendors currently flagged the domain as malicious

### Sending IP

- IP: 178.238.225.91
- ASN: AS51167 – Contabo GmbH
- No security vendors currently flagged the IP as malicious

## Findings

The email claims to be from Microsoft but uses the domain `microsoftonline-verify.com`.

SPF, DKIM, and DMARC all failed for the message. The email also uses an urgent account-security theme and contains a shortened Bitly URL.

Although the checked indicators were not currently flagged as malicious by VirusTotal, the email contains multiple characteristics consistent with phishing.

## Verdict

Phishing

## Reason

The sender domain does not match Microsoft's normal domain, all three email authentication checks failed, and the message uses urgency and a shortened URL to direct the recipient to review account activity.

## Recommended Response

- Block the sender domain and URL if confirmed malicious.
- Search for similar messages in the environment.
- Remove matching messages from affected mailboxes.
- Check whether the recipient interacted with the link.
- Reset credentials if credentials were submitted.
