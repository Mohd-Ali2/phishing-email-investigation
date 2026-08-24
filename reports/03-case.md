# Case 03 – PayPal Phishing Email Investigation

## Email Details

- From: "PayPal Security" <no-reply@paypa1-support.test>
- To: dana.ruiz@corp.lab
- Subject: [Action Required] Your account has been limited
- Reply-To: recover@account-verify-center.test
- Return-Path: billing@secure-paypa1-support.test
- Date: 2024-05-01 04:22:07 UTC
- Message-ID: <9f2c1a44-0001@paypa1-support.test>

## Header Analysis

- Sending IP: 198.51.100.42
- Sending host: secure-paypa1-support.test
- SPF: Fail
- DKIM: None
- DMARC: Fail

The message was received from `198.51.100.42`, while the sender addresses use different domains.

## Sender Analysis

The message claims to be from PayPal, but the sender uses:

`paypa1-support.test`

The domain uses `paypa1` instead of `paypal`, which is a clear lookalike.

The Reply-To address also points to a different domain:

`account-verify-center.test`

The Return-Path uses another domain:

`secure-paypa1-support.test`

These differences are strong phishing indicators.

## URL Analysis

The email contains two links:

- `http://account-verify-center.test/login?id=8842&ref=ppl`
- `http://198.51.100.42/verify`

Both links point away from a normal PayPal domain.

## Attachment

- Filename: `account_statement.txt`
- Type: Plain text
- Attachment content: Synthetic test text

The attachment is not itself the main concern in this case. The email links and sender information are the main indicators.

## Social Engineering Indicators

- Urgent account limitation message
- 24-hour deadline
- Threat of permanent suspension
- Request to confirm identity
- PayPal impersonation
- Lookalike sender domain
- Different Reply-To domain
- Direct link to an IP address

## Findings

The email is designed to impersonate PayPal and create urgency around an account restriction.

SPF failed, DKIM was not present, and DMARC failed. The From, Reply-To, and Return-Path domains also do not match.

The email contains links to unrelated domains and directly to an IP address instead of a normal PayPal domain.

## Verdict

**Phishing**

## Reason

The message contains multiple phishing indicators, including PayPal impersonation, lookalike domains, failed email authentication, mismatched sender addresses, urgent language, and suspicious links.

## Recommended Response

- Block the sender and related domains.
- Block the URLs and IP if confirmed malicious.
- Search for similar emails in the environment.
- Remove the message from affected mailboxes.
- Check whether the recipient interacted with the links.
- Reset credentials if the recipient entered account information.
