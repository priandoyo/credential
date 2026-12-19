# Credential Compromise Workshop

A hands-on API security workshop demonstrating three types of credential compromise using fictional banking and digital wallet applications: **AlphaBank** and **NovaPay**.

**Repository:** https://github.com/priandoyo/credential

## 1. Workshop Overview

This workshop introduces participants to API authentication, credential exposure, and credential compromise through three practical scenarios.

Participants will explore how credentials are used when applications communicate through APIs, how different credentials can be compromised, and what an attacker may be able to do with compromised credentials.

The workshop uses:

- Google Colab
- Python
- Gradio
- Gradio Client
- PyJWT
- AlphaBank — fictional banking API provider
- NovaPay — fictional digital wallet API consumer

## 2. Learning Objectives

By completing this workshop, participants should be able to:

1. Understand the relationship between an API provider and an API consumer.
2. Understand username/password authentication.
3. Understand API key-based authentication.
4. Understand JWT access-token issuance and validation.
5. Differentiate customer credentials, application credentials, and access tokens.
6. Understand credential exposure, theft, and replay.
7. Identify security implications of compromised credentials.

## 3. Fictional Application Architecture

The workshop uses two fictional applications.

| Application | Role | Description |
|---|---|---|
| AlphaBank | API Provider | Provides customer information through API endpoints. |
| NovaPay | API Consumer | Requests customer information from AlphaBank through APIs. |

The business operation remains consistent throughout the workshop:

**NovaPay requests a customer's phone number from AlphaBank.**

Only the authentication mechanism changes.

### Architecture

```text
+-----------------------+
|       NovaPay         |
|                       |
|   API Consumer        |
+-----------+-----------+
            |
            | REST API
            |
            v
+-----------------------+
|      AlphaBank        |
|                       |
|   API Provider        |
|                       |
| Customer Information  |
+-----------------------+
```

## 4. Fictional Customer Dataset

The same five fictional customer accounts are used throughout the workshop.

| No. | Username | Password | Phone Number | Card Number | Balance |
|---:|---|---|---|---|---:|
| 1 | indonesia | jakarta | 0811111111 | 4111-1111-1111-1111 | Rp10,000,000 |
| 2 | japan | tokyo | 0822222222 | 4222-2222-2222-2222 | Rp20,000,000 |
| 3 | korea | seoul | 0833333333 | 4333-3333-3333-3333 | Rp30,000,000 |
| 4 | malaysia | kualalumpur | 0844444444 | 4444-4444-4444-4444 | Rp40,000,000 |
| 5 | thailand | bangkok | 0855555555 | 4555-5555-5555-5555 | Rp50,000,000 |

All customer records and credentials are fictional training data.

## 5. Workshop Scenarios

### Scenario 1 — Customer Credential Compromise

**Credential:** Username and password

**Architecture:** Direct username/password authentication

NovaPay submits the customer's username and password to the AlphaBank API. AlphaBank validates the credentials and returns the customer's phone number.

The scenario demonstrates how an exposed customer username and password can allow an unauthorized person to authenticate as that customer.

**Security concern:** Customer credential compromise and potential account takeover.

**Exercise:** Log in using a fictional customer's credentials. Discuss how someone could obtain and misuse those credentials.

### Scenario 2 — Application Credential Compromise

**Credential:** API key

**Architecture:** API key-based authentication

NovaPay sends its application API key and the customer's username to AlphaBank. AlphaBank validates the API key before processing the request.

The scenario deliberately embeds the API key in NovaPay's source code to simulate an exposed application secret.

Example API key:

`ALPHABANK-NOVAPAY-SECRET-2026`

**Security concern:** API key exposure, application impersonation, and unauthorized API access.

**Exercise:** Inspect the NovaPay source code. Identify the exposed API key and discuss how an attacker could use it.

### Scenario 3 — Access Token Compromise

**Credential:** JWT access token

**Architecture:** Token-based authentication

NovaPay first authenticates the customer with AlphaBank. AlphaBank validates the customer's credentials and issues a signed JWT access token.

NovaPay subsequently uses the JWT to request customer information.

The scenario has two parts:

1. Legitimate NovaPay obtains a JWT from AlphaBank.
2. A simulated attacker copies and reuses the JWT without knowing the customer's password.

**Security concern:** Access-token theft and replay.

**Exercise:** Obtain a JWT, copy it into the simulated attacker interface, and replay it without submitting the customer's password.

## 6. Scenario Comparison

| Dimension | Scenario 1 | Scenario 2 | Scenario 3 |
|---|---|---|---|
| Credential | Username/password | API key | JWT |
| Credential owner | Customer | Application | Issued access grant |
| Identity represented | Customer | Application | Authorized access identity |
| Authentication | Direct credentials | API key validation | Token validation |
| Compromise | Customer credential | Application credential | Access token |
| Potential impact | Account takeover | Unauthorized application access | Unauthorized token reuse |

All three scenarios demonstrate credential compromise, but involve different credentials and trust relationships.

## 7. Notebook Structure

The workshop is delivered through one Google Colab notebook containing six main code cells.

| Cell | Application | Description |
|---|---|---|
| 1 | AlphaBank | Username/password authentication API |
| 2 | NovaPay | Customer credential compromise |
| 3 | AlphaBank | API key authentication API |
| 4 | NovaPay | Application credential compromise |
| 5 | AlphaBank | JWT issuance and validation API |
| 6 | NovaPay | JWT theft and replay |

## 8. How to Run the Workshop

### Step 1 — Open Google Colab

Open the notebook:

`credential_compromise_workshop.ipynb`

### Step 2 — Run the cells in order

Execute the six cells sequentially.

For each scenario:

1. Run the AlphaBank API provider cell.
2. Wait for the Gradio public URL.
3. Run the corresponding NovaPay API consumer cell.
4. Perform the exercise.

Keep the AlphaBank cell running while testing the corresponding NovaPay application.

Do not restart the Google Colab runtime between the two cells of a scenario.

### Step 3 — Perform the exercises

**Scenario 1:**

- Log in using `indonesia` / `jakarta`.
- Observe the customer authentication response.
- Discuss how an unauthorized person could use compromised customer credentials.

**Scenario 2:**

- Inspect the NovaPay application code.
- Identify the embedded API key.
- Discuss what could happen if the key were exposed.

**Scenario 3:**

- Log in using `indonesia` / `jakarta`.
- Obtain a JWT.
- Copy the JWT into the simulated attacker interface.
- Replay the token without entering the customer's password.
- Observe the API response.

## 9. Key Security Lessons

### Customer credential security

- Protect customer usernames and passwords.
- Apply strong authentication and multi-factor authentication where appropriate.
- Detect unusual login activity.
- Protect credentials during transmission and storage.

### API key security

- Never embed production API secrets in publicly accessible source code or client-side applications.
- Store API secrets securely on the server side.
- Apply appropriate API scopes and permissions.
- Rotate compromised API keys.
- Monitor API usage and detect abnormal activity.

### JWT security

- Validate JWT signatures, expiration, audience, and permissions.
- Use HTTPS to protect tokens in transit.
- Store tokens securely.
- Apply short token lifetimes where appropriate.
- Implement appropriate revocation and refresh-token controls.
- Monitor suspicious token reuse.

## 10. Important Technical Notes

This workshop is an intentionally simplified educational demonstration. It does not implement a complete production-grade banking security architecture.

In particular:

- Scenario 1 demonstrates simplified direct username/password authentication. Real third-party integrations should use a suitable authorization flow, such as OAuth 2.0, rather than collecting customers' banking passwords in the third-party application.
- Scenario 2 intentionally embeds a fictional API key in NovaPay's source code to demonstrate exposure. Production secrets must not be embedded in publicly accessible client-side code.
- Scenario 3 uses HS256 for simplicity. Production systems should carefully manage signing keys and consider asymmetric signing algorithms where appropriate.
- JWT payloads are signed, not encrypted. Do not place confidential information in JWT claims.
- The JWT example does not implement a complete token revocation or refresh-token mechanism.
- The `scope` claim in this exercise is checked by the AlphaBank API to demonstrate basic authorization.

## 11. Safety Disclaimer

All customer records, passwords, API keys, and tokens in this workshop are fictional.

Do not use real customer information, banking credentials, production API keys, or actual access tokens.

Gradio share URLs may make demonstration applications accessible over the internet while they are running. Stop the applications after the workshop and never expose real credentials or sensitive information.

This repository is intended solely for cybersecurity education and authorized training.

## 12. Author

**Anjar Priandoyo**

GitHub: https://github.com/priandoyo

Workshop: Credential Compromise — Customer Credentials, API Keys, and JWT Access Tokens.
