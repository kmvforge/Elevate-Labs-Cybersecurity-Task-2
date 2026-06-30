# Cyber Security Internship - Task 2

# Analyze a Phishing Email Sample

## Objective

The objective of this task was to analyze a sample phishing email and identify characteristics commonly used in phishing attacks.

---

## Tools Used

- Sample Email (.txt)
- Google Admin Toolbox Messageheader Analyzer (reference)
- GitHub

---

# Procedure

### Step 1

Obtained a sample phishing email.

### Step 2

Examined the sender's email address.

### Step 3

Checked the email content for phishing characteristics.

### Step 4

Inspected hyperlinks for mismatched URLs.

### Step 5

Reviewed grammar, urgency, and social engineering techniques.

### Step 6

Documented all phishing indicators.

---

# Sample Email

```
From: PayPal Security <security@paypaI-support.com>

Subject:
Urgent! Your PayPal Account Has Been Limited

Dear Customer,

We noticed suspicious activity on your account.

Please verify your account immediately.

http://paypal-account-verify-login.com

Failure to verify within 24 hours will result in permanent suspension.
```

---

# Phishing Indicators Identified

## 1. Spoofed Sender Address

The sender's domain attempts to imitate the legitimate PayPal domain.

Example:

```
paypaI-support.com
```

instead of

```
paypal.com
```

---

## 2. Suspicious Link

The email contains a fake login URL.

Legitimate:

```
https://www.paypal.com
```

Fake:

```
http://paypal-account-verify-login.com
```

---

## 3. Urgent Language

The email attempts to create panic by threatening account suspension.

---

## 4. Generic Greeting

Uses:

```
Dear Customer
```

instead of the recipient's actual name.

---

## 5. Social Engineering

The attacker pressures the recipient into acting quickly without verification.

---

## 6. Grammar and Formatting

Minor grammatical issues and inconsistent formatting indicate a suspicious email.

---

# Potential Risks

- Credential theft
- Financial fraud
- Identity theft
- Malware infection
- Unauthorized account access

---

# Security Recommendations

- Verify the sender's email address.
- Hover over links before clicking.
- Never provide credentials through email links.
- Enable Multi-Factor Authentication (MFA).
- Report phishing emails to the email provider.
- Delete suspicious emails immediately.

---


# Outcome

Successfully analyzed a phishing email sample and identified common phishing indicators, email spoofing techniques, suspicious links, social engineering tactics, and security best practices.
