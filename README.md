# Ethical Hacking: Creating and Defending Against Phishing Attacks on Kali Linux Using Gophish

![Kali Linux](https://img.shields.io/badge/Platform-Kali%20Linux-557C94?logo=kalilinux&logoColor=white)
![Gophish](https://img.shields.io/badge/Tool-Gophish-blue)
![Security](https://img.shields.io/badge/Focus-Phishing%20Awareness-success)
![Testing](https://img.shields.io/badge/Testing-Authorized%20Simulation-orange)
![Status](https://img.shields.io/badge/Project-Defensive%20Security-brightgreen)

## 1. Project Overview

Phishing is a form of social engineering in which attackers use deceptive emails, messages, or websites to manipulate users into performing actions that may compromise their accounts, personal information, or organizational systems.

It is one of the common techniques used in cyberattacks because it targets human behavior rather than relying exclusively on technical vulnerabilities.

**Gophish** is an open-source phishing simulation framework that helps security professionals conduct authorized phishing-awareness exercises and evaluate how users respond to simulated phishing messages.

This project demonstrates how to deploy Gophish on Kali Linux, configure a controlled phishing-awareness campaign, analyze simulation results, and implement defensive measures against phishing attacks.

The project covers:

- Installing and configuring Gophish.
- Accessing the Gophish administration interface.
- Creating an authorized test recipient group.
- Designing a controlled phishing-awareness email.
- Creating a safe landing page that does not collect passwords.
- Launching a test campaign to an authorized mailbox.
- Analyzing email delivery, opening, and link-click events.
- Identifying phishing awareness gaps.
- Implementing technical and organizational phishing defenses.
- Developing a continuous security-awareness program.

> [!IMPORTANT]
> This project is designed for authorized phishing-awareness simulations. Use only test mailboxes or recipients covered by explicit organizational authorization. Do not collect real passwords, MFA codes, financial information, or other sensitive credentials. Do not impersonate real organizations or send deceptive campaigns to people outside the approved scope.

## 2. Project Objectives

1. Understand phishing attacks and social engineering techniques.
2. Understand the role of Gophish in security-awareness testing.
3. Install and configure Gophish on Kali Linux.
4. Create controlled email templates and landing pages.
5. Configure an authorized test recipient group.
6. Launch a phishing-awareness simulation.
7. Analyze email opens and link-click events.
8. Identify weaknesses in user awareness.
9. Understand email authentication and filtering controls.
10. Implement MFA and other account-protection measures.
11. Develop a continuous phishing-awareness training program.

## 3. Lab Environment and Architecture

### 3.1 Lab Components

| Component | Description | Example |
|---|---|---|
| Assessment Machine | Kali Linux running Gophish | `192.168.1.100` |
| Test Mailbox | Mailbox controlled by the lab administrator | `lab-user@example.test` |
| Gophish Admin Interface | Campaign management interface | `127.0.0.1:3333` |
| Gophish Landing Page | Local simulation landing page | `127.0.0.1:8080` |
| Email Service | Authorized SMTP service | Configured SMTP provider |
| Browser | Used to access Gophish and test landing pages | Firefox |

The example addresses and mailbox are placeholders. Replace them with your own authorized lab values.

### 3.2 Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing and lab environment |
| Gophish | Phishing-awareness simulation framework |
| SMTP Server | Sending authorized test messages |
| Web Browser | Accessing the Gophish interface and landing page |
| HTML | Designing the simulation email and landing page |
| Email Security Controls | SPF, DKIM, DMARC, and filtering |
| MFA | Additional authentication protection |

### 3.3 Lab Architecture

```mermaid
flowchart TD
    A["Kali Linux<br/>Gophish Server"]
    B["Gophish Admin Interface<br/>127.0.0.1:3333"]
    C["Authorized SMTP Service"]
    D["Test Mailbox<br/>Controlled Recipient"]
    E["Safe Simulation Landing Page"]
    F["Campaign Results"]
    G["Security Awareness Report"]

    A --> B
    B --> C
    C --> D
    D -->|"Authorized test link"| E
    E --> F
    D -->|"Email interaction events"| F
    F --> G

    style A fill:#dbeafe,stroke:#2563eb,color:#111827
    style B fill:#ede9fe,stroke:#7c3aed,color:#111827
    style C fill:#fef3c7,stroke:#d97706,color:#111827
    style D fill:#dcfce7,stroke:#16a34a,color:#111827
    style E fill:#cffafe,stroke:#0891b2,color:#111827
    style F fill:#fce7f3,stroke:#db2777,color:#111827
    style G fill:#e0e7ff,stroke:#4f46e5,color:#111827
```

## 4. Prerequisites

Before starting, ensure that you have:

- Kali Linux installed.
- Basic knowledge of email communication.
- Basic understanding of SMTP and HTTP/HTTPS.
- Familiarity with Linux command-line operations.
- Internet connectivity for downloading Gophish.
- An authorized test mailbox.
- Access to an SMTP service that permits the intended test messages.
- A modern web browser.

### 4.1 Important Email Concepts

| Term | Description |
|---|---|
| SMTP | Simple Mail Transfer Protocol, used for sending email |
| SPF | Sender Policy Framework, which identifies authorized sending servers |
| DKIM | DomainKeys Identified Mail, which provides cryptographic email signatures |
| DMARC | Domain-based Message Authentication, Reporting, and Conformance |
| URL | Uniform Resource Locator, used to identify a web resource |
| MFA | Multi-Factor Authentication |
| Social Engineering | Manipulating people into revealing information or performing actions |
| Phishing Simulation | An authorized exercise designed to measure awareness of phishing threats |

## 5. Project Implementation

### Task 1: Update Kali Linux and Prepare the Environment

**Objective:** Prepare Kali Linux for the Gophish installation.

**Execution environment:** Kali Linux terminal.

#### Step 1.1: Update the Package Repository

```bash
sudo apt update
```

#### Step 1.2: Install Supporting Utilities

```bash
sudo apt install -y wget unzip curl
```

#### Step 1.3: Verify the Installation

```bash
wget --version
unzip -v
curl --version
```

**Expected Output:**

The terminal should display the installed versions of the supporting utilities.

**Validation:**

Confirm that all commands execute without installation errors.

---

### Task 2: Download and Install Gophish

**Objective:** Download the official Gophish release and prepare it for execution.

**Execution environment:** Kali Linux terminal.

#### Step 2.1: Open the Official Gophish Release Page

Visit:

https://github.com/gophish/gophish/releases

Download the latest stable release appropriate for your Kali Linux architecture.

For most standard 64-bit Kali installations, select the Linux 64-bit ZIP archive.

#### Step 2.2: Navigate to the Download Directory

```bash
cd ~/Downloads
```

#### Step 2.3: Extract the Downloaded Archive

The following example assumes the downloaded file is named `gophish-vX.X.X-linux-64bit.zip`.

```bash
unzip gophish-vX.X.X-linux-64bit.zip -d gophish
```

Replace the example filename with the actual downloaded release filename.

#### Step 2.4: Navigate to the Gophish Directory

```bash
cd ~/Downloads/gophish
```

#### Step 2.5: Inspect the Extracted Files

```bash
ls -lah
```

The directory should contain the Gophish executable and supporting files, including its configuration file.

#### Step 2.6: Check the Binary Architecture

```bash
file gophish
```

#### Step 2.7: Set Executable Permission if Necessary

```bash
chmod +x gophish
```

**Expected Output:**

The Gophish executable should be available in the extracted directory.

**Validation:**

```bash
./gophish --help
```

If the executable starts the server instead of displaying help, stop it with `Ctrl + C` and continue with the configuration.

> [!NOTE]
> Gophish releases are distributed as pre-built binaries. The archive extension and filename may change between releases. Always use the actual filename shown on the official release page.

Official resource: https://github.com/gophish/gophish/releases

---

### Task 3: Configure Gophish Securely

**Objective:** Configure the administration and landing-page listeners for a local laboratory.

Gophish uses a `config.json` file to define its administration server, phishing server, and database settings.

#### Step 3.1: Back Up the Original Configuration

From the Gophish directory:

```bash
cp config.json config.json.backup
```

#### Step 3.2: Edit the Configuration File

```bash
nano config.json
```

For a local-only lab, configure the server listeners as follows while preserving the other required configuration fields:

```json
{
  "admin_server": {
    "listen_url": "127.0.0.1:3333",
    "use_tls": true,
    "cert_path": "gophish_admin.crt",
    "key_path": "gophish_admin.key",
    "trusted_origins": []
  },
  "phish_server": {
    "listen_url": "127.0.0.1:8080",
    "use_tls": false,
    "cert_path": "example.crt",
    "key_path": "example.key"
  },
  "db_name": "sqlite3",
  "db_path": "gophish.db",
  "migrations_prefix": "db/db_",
  "contact_address": "",
  "logging": {
    "filename": "",
    "level": ""
  }
}
```

This is an example configuration. Preserve any additional settings required by the Gophish version you downloaded.

**Configuration explanation:**

| Parameter | Description |
|---|---|
| `admin_server.listen_url` | Local address for the administration interface |
| `admin_server.use_tls` | Enables HTTPS for the administration interface |
| `admin_server.cert_path` | Administration TLS certificate |
| `admin_server.key_path` | Administration TLS private key |
| `phish_server.listen_url` | Local address and port for landing pages |
| `db_name` | Database type |
| `db_path` | Gophish database location |

The administration interface should remain bound to localhost.

The landing-page listener is also bound to localhost for this local exercise. A second machine cannot access it unless the lab is deliberately redesigned with an isolated, restricted network.

#### Step 3.3: Protect the Configuration File

```bash
chmod 600 config.json
```

This restricts file access to the file owner.

#### Step 3.4: Start Gophish

```bash
./gophish
```

**Expected Output:**

Gophish should initialize its database and display startup messages identifying the administration and phishing server addresses.

The first-run administrative password is printed in the terminal log. Record that temporary password securely.

#### Step 3.5: Access the Administration Interface

Open the following address in Firefox:

```text
https://127.0.0.1:3333
```

Log in using:

```text
Username: admin
Password: <INITIAL_PASSWORD_FROM_TERMINAL>
```

Change the temporary password when prompted or immediately after the first login.

> [!WARNING]
> Do not assume that `admin/gophish` is the current default login. Current Gophish versions generate an initial administrative password and display it in the startup output. The administration interface should never be exposed to the public internet.

#### Step 3.6: Verify Gophish Is Running

Open another terminal:

```bash
ss -lntp | grep -E '3333|8080'
```

**Expected Result:**

The administration service should listen on `127.0.0.1:3333`, and the landing-page service should listen on `127.0.0.1:8080`.

---

### Task 4: Create an Authorized Test Recipient Group

**Objective:** Create a recipient group containing only mailboxes controlled by the lab administrator or explicitly approved for the exercise.

**Execution environment:** Gophish Web Interface.

#### Step 4.1: Open the Gophish Dashboard

```text
https://127.0.0.1:3333
```

#### Step 4.2: Navigate to Users & Groups

1. Open **Users & Groups**.
2. Select **New Group**.
3. Enter a descriptive group name:

```text
Authorized Phishing Awareness Lab
```

#### Step 4.3: Add the Test Recipient

Use a mailbox that you own and control.

Example:

| Field | Example |
|---|---|
| First Name | Lab |
| Last Name | User |
| Email | your-controlled-test-mailbox@example.com |
| Position | Security Lab Participant |

Do not enter real employee information without approval.

#### Step 4.4: Save the Group

Save the recipient group.

**Expected Output:**

The dashboard should display the newly created test group.

**Validation:**

Confirm that the recipient list contains only authorized test accounts.

---

### Task 5: Create a Safe Phishing-Awareness Email Template

**Objective:** Create a controlled simulation email that teaches users to inspect links and verify unexpected requests.

The template below is designed for an authorized awareness exercise. It uses a generic training scenario rather than impersonating a real organization.

#### Step 5.1: Navigate to Email Templates

1. Open **Email Templates**.
2. Select **New Template**.
3. Enter a descriptive template name.

```text
Security Awareness - Account Notification Simulation
```

#### Step 5.2: Configure the Email

**Subject:**

```text
Security Awareness Exercise - Account Notification
```

**From:**

```text
Security Awareness Lab <training@example.test>
```

**Email Body:**

```html
<html>
<body>
    <h2>Security Awareness Exercise</h2>

    <p>Hello {{.FirstName}},</p>

    <p>
        This is an authorized security-awareness simulation
        conducted as part of a controlled training exercise.
    </p>

    <p>
        Please review the training scenario using the link below.
    </p>

    <p>
        <a href="{{.URL}}">Open Security Awareness Exercise</a>
    </p>

    <p>
        Remember to inspect unexpected links and verify requests
        through trusted communication channels.
    </p>

    <p>
        Security Awareness Training Team
    </p>
</body>
</html>
```

The `{{.URL}}` variable is replaced by Gophish with the campaign-specific tracking URL.

#### Step 5.3: Save the Template

Save the email template.

**Expected Output:**

The Gophish dashboard should display the newly created email template.

> [!NOTE]
> Email-open tracking may depend on remote image loading and mail-client privacy settings. A missing open event does not necessarily mean that a recipient did not read the email.

---

### Task 6: Create a Safe Landing Page

**Objective:** Create a training landing page that records the simulation interaction without collecting credentials.

#### Step 6.1: Navigate to Landing Pages

1. Open **Landing Pages**.
2. Select **New Page**.
3. Enter the page name:

```text
Security Awareness Training Page
```

#### Step 6.2: Configure the Landing Page

Use the following HTML:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Security Awareness Training</title>
</head>

<body>
    <h1>Security Awareness Exercise</h1>

    <p>
        You have reached the training page for an authorized
        phishing-awareness simulation.
    </p>

    <h2>What should you check before clicking an email link?</h2>

    <ul>
        <li>Verify the sender's email address.</li>
        <li>Inspect the actual destination of hyperlinks.</li>
        <li>Be cautious of unexpected requests.</li>
        <li>Do not disclose passwords or MFA codes.</li>
        <li>Report suspicious messages to the IT security team.</li>
    </ul>

    <p>
        This exercise does not request or collect your password
        or other authentication credentials.
    </p>

    <p>
        Thank you for participating in security awareness training.
    </p>
</body>
</html>
```

#### Step 6.3: Configure Page Options

For this project:

- Do not enable credential capture.
- Do not add username or password fields.
- Do not clone a real login page.
- Do not enable password submission.
- Do not collect financial or personal information.

Save the landing page.

**Expected Output:**

The dashboard should display the new training landing page.

**Validation:**

Open the local landing-page address in Firefox:

```text
http://127.0.0.1:8080
```

The training page should display correctly.

---

### Task 7: Configure and Launch the Test Campaign

**Objective:** Combine the authorized recipient group, email template, landing page, and sending profile into a controlled campaign.

#### Step 7.1: Configure an Authorized Sending Profile

Navigate to **Sending Profiles**.

Configure an SMTP profile using a mail service that you own or are authorized to use.

Typical settings include:

| Setting | Description |
|---|---|
| Name | Lab SMTP Profile |
| Interface Type | SMTP |
| SMTP Host | Authorized SMTP server |
| Port | Provider-supported SMTP port |
| Username | Authorized SMTP account |
| Password | SMTP credential or app password |
| From Address | Authorized sender address |

Use the SMTP provider's supported authentication and TLS configuration.

Do not use an organization-wide sender address without permission.

#### Step 7.2: Test the SMTP Configuration

Use Gophish's test-email functionality to send a message to your own authorized mailbox.

Verify:

- The email is successfully delivered.
- The sender address is correct.
- The email content displays correctly.
- The tracking URL points to the intended lab landing page.
- The landing page does not request credentials.

#### Step 7.3: Create the Campaign

Navigate to **Campaigns** and select **New Campaign**.

Configure the following:

| Field | Example |
|---|---|
| Campaign Name | Authorized Phishing Awareness Lab |
| Email Template | Security Awareness Simulation |
| Landing Page | Security Awareness Training Page |
| URL | `http://127.0.0.1:8080` |
| Sending Profile | Lab SMTP Profile |
| Groups | Authorized Phishing Awareness Lab |
| Launch Date | Immediate or scheduled test time |

#### Step 7.4: Verify Campaign Scope

Before launching:

- Confirm that the recipient group contains only approved test mailboxes.
- Confirm that the SMTP profile is authorized.
- Confirm that the landing page does not collect credentials.
- Confirm that the campaign URL is correct.
- Confirm that the test is within the approved scope.

#### Step 7.5: Launch the Campaign

Select **Launch Campaign** when all settings have been validated.

**Expected Output:**

Gophish should process the authorized test campaign and begin recording campaign events.

> [!IMPORTANT]
> In this local-only configuration, the landing page is reachable only from the Kali host. If a separate test machine is required, redesign the exercise using an isolated lab network and a restricted landing-page listener. Do not expose the Gophish administration interface to make the test work.

---

### Task 8: Analyze Phishing Simulation Results

**Objective:** Review campaign activity and evaluate the effectiveness of the awareness exercise.

#### Step 8.1: Open the Campaign Results

Navigate to **Campaigns** and select the completed campaign.

#### Step 8.2: Review Available Events

Gophish can record campaign events such as:

| Event | Meaning |
|---|---|
| Email Sent | Gophish attempted to send the email |
| Email Opened | An email tracking image was requested |
| Clicked Link | The campaign link was accessed |
| Submitted Data | Data was submitted to a configured landing page, if such functionality is enabled |
| Email Reported | A recipient reported the message, where reporting integration is configured |

For this project, credential submission is deliberately disabled.

#### Step 8.3: Analyze Link-Click Activity

Review the recipients who accessed the training page.

Consider:

- How many authorized test messages were sent?
- How many were delivered?
- How many generated open events?
- How many generated click events?
- How many recipients reported the message?
- Did users complete the awareness exercise?

#### Step 8.4: Calculate the Click Rate

Use the following formula:

\[
\text{Click Rate} =
\frac{\text{Unique Recipients Who Clicked}}
{\text{Successfully Delivered Emails}}
\times 100
\]

Example:

If 20 test messages were delivered and 4 unique recipients clicked:

\[
\frac{4}{20}\times100=20\%
\]

This is an illustrative calculation, not an actual campaign result.

#### Step 8.5: Prepare a Simulation Report

| Metric | Description |
|---|---|
| Total Recipients | Number of approved test recipients |
| Emails Sent | Messages attempted by Gophish |
| Emails Delivered | Messages successfully delivered, if delivery status is available |
| Open Events | Recorded email tracking events |
| Link Clicks | Recorded campaign link visits |
| Reports | Messages reported by recipients, if integrated |
| Training Completion | Recipients who completed the awareness material |

**Expected Output:**

A campaign report showing the available interaction events and helping identify areas where additional security awareness may be needed.

> [!NOTE]
> An email-open event is not a reliable measure of human reading because mail clients, security gateways, and privacy features may block or automatically fetch tracking images. Treat click and report events as indicators, not definitive measures of user competence.

---

### Task 9: Implement Technical Defenses Against Phishing

**Objective:** Understand and implement controls that reduce the likelihood and impact of phishing attacks.

#### Step 9.1: Configure Email Authentication

Organizations should configure:

**SPF (Sender Policy Framework)**

SPF identifies the mail servers authorized to send email for a domain.

**DKIM (DomainKeys Identified Mail)**

DKIM adds a cryptographic signature that receiving mail systems can use to verify message integrity and domain association.

**DMARC (Domain-based Message Authentication, Reporting, and Conformance)**

DMARC allows domain owners to define how receiving mail systems should handle messages that fail authentication alignment.

Recommended implementation approach:

1. Inventory all legitimate email-sending services.
2. Configure SPF for authorized senders.
3. Enable DKIM signing.
4. Publish a DMARC record.
5. Monitor authentication reports.
6. Progress toward an enforcement policy after validating legitimate mail flows.

Do not publish an aggressive DMARC enforcement policy without identifying legitimate third-party senders first.

#### Step 9.2: Enable Multi-Factor Authentication

MFA adds another authentication factor beyond a password.

Recommended practices:

- Enable MFA for email accounts.
- Prefer phishing-resistant authentication such as FIDO2 security keys or passkeys.
- Protect privileged accounts with stronger authentication requirements.
- Review legacy authentication protocols.
- Monitor unusual sign-in activity.

#### Step 9.3: Configure Email Filtering

Email security solutions should inspect:

- Suspicious sender domains.
- Malicious URLs.
- Suspicious attachments.
- Impersonation attempts.
- Authentication failures.
- Known malicious IP addresses and domains.

#### Step 9.4: Implement Endpoint Protection

Use endpoint protection and monitoring to identify:

- Malicious attachments.
- Suspicious scripts.
- Unauthorized downloads.
- Unusual browser behavior.
- Suspicious process execution.

#### Step 9.5: Establish a Phishing Reporting Process

Provide users with a simple method to report suspicious emails.

Security teams should:

1. Receive reported messages.
2. Examine message headers.
3. Review sender authentication results.
4. Analyze URLs and attachments safely.
5. Determine whether other recipients received the same message.
6. Block confirmed malicious indicators.
7. Notify affected users when necessary.

**Expected Outcome:**

Improved email security, stronger account protection, and better visibility into phishing attempts.

---

### Task 10: Develop a Phishing Awareness Program

**Objective:** Establish an ongoing training program that helps users recognize and report phishing attempts.

#### Step 10.1: Define Training Objectives

Training should help users:

- Identify suspicious sender addresses.
- Recognize unusual requests.
- Inspect URLs before opening them.
- Avoid unexpected attachments.
- Never share passwords or MFA codes through email links.
- Report suspicious messages promptly.

#### Step 10.2: Establish a Training Schedule

Example awareness program:

| Period | Activity | Objective |
|---|---|---|
| Month 1 | Initial awareness session | Introduce phishing risks |
| Month 2 | Authorized simulation | Establish a baseline |
| Month 3 | Targeted awareness training | Address identified knowledge gaps |
| Month 4 | Follow-up simulation | Evaluate improvements |
| Month 6 | Security awareness review | Assess long-term progress |

#### Step 10.3: Measure Improvement

Use metrics such as:

- Phishing simulation click rate.
- Email reporting rate.
- Time taken to report suspicious messages.
- Training completion rate.
- Repeat interaction rate across simulations.

Do not rely on click rate alone. Consider the difficulty of each simulation, user role, previous training, and reporting behavior.

#### Step 10.4: Provide Feedback

After each simulation:

- Explain the warning signs.
- Provide a short learning resource.
- Encourage users to report suspicious messages.
- Avoid publicly shaming individuals.
- Offer additional training where appropriate.

**Expected Outcome:**

A measurable and repeatable phishing-awareness program that improves employee understanding and reporting behavior.

---

## 6. Understanding Phishing Attack Indicators

The following indicators can help users recognize suspicious messages.

| Indicator | Explanation |
|---|---|
| Unexpected Urgency | Messages pressure users into immediate action |
| Suspicious Sender | Sender address does not match the claimed organization |
| Unexpected Attachments | Attachments arrive without a valid business reason |
| Unusual Links | Hyperlink destination differs from the displayed text |
| Credential Requests | Unexpected requests for passwords or MFA codes |
| Payment Requests | Unusual or unverified financial instructions |
| Poor Context | Message lacks relevant organizational or transaction details |
| Unusual Communication | Sender requests actions through an unfamiliar channel |

### 6.1 Phishing Investigation Workflow

```mermaid
flowchart TD
    A["Suspicious Email Received"]
    B["Inspect Sender and Headers"]
    C["Review URLs and Attachments"]
    D["Check SPF, DKIM and DMARC"]
    E["Analyze Security Gateway Results"]
    F["Determine Whether Message Is Malicious"]
    G["Block Indicators and Notify Users"]
    H["Record Incident and Lessons Learned"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H

    style A fill:#fef3c7,stroke:#d97706,color:#111827
    style F fill:#dbeafe,stroke:#2563eb,color:#111827
    style G fill:#dcfce7,stroke:#16a34a,color:#111827
```

## 7. Troubleshooting

### Problem 1: Gophish Does Not Start

Check the executable:

```bash
ls -l gophish
```

Set executable permissions:

```bash
chmod +x gophish
```

Check the configuration file:

```bash
python3 -m json.tool config.json
```

This verifies that the JSON syntax is valid.

Review terminal output for errors.

### Problem 2: Cannot Access the Administration Interface

Check the listening port:

```bash
ss -lntp | grep 3333
```

Confirm the browser address:

```text
https://127.0.0.1:3333
```

If the browser displays a certificate warning, verify that you are accessing the local Gophish administration service and understand that its default self-signed certificate is not publicly trusted.

### Problem 3: Login Fails

Check the terminal output from the first Gophish startup.

Use the generated initial administrative password rather than assuming a fixed default password.

If the password has been changed, use the current administrator credentials and follow the official recovery guidance if necessary.

### Problem 4: SMTP Email Is Not Delivered

Verify:

- SMTP hostname.
- SMTP port.
- SMTP username.
- SMTP authentication.
- Provider-specific application-password requirements.
- TLS configuration.
- Sender address authorization.
- Provider sending restrictions.

Check the Gophish terminal logs for SMTP errors.

### Problem 5: Landing Page Cannot Be Accessed

Check the configured listener:

```bash
ss -lntp | grep 8080
```

Confirm the browser address:

```text
http://127.0.0.1:8080
```

Check the `phish_server.listen_url` setting in `config.json`.

### Problem 6: Campaign Click Events Are Not Recorded

Check that:

- The email uses the `{{.URL}}` variable.
- The campaign URL is correct.
- The landing-page server is running.
- The recipient can access the landing page.
- Email security scanners are not being mistaken for human clicks.

Automated security scanners may visit links before the intended recipient. Therefore, campaign click data should be interpreted carefully.

---

## 8. Security Best Practices

Follow these practices when conducting phishing-awareness simulations:

1. **Obtain Authorization:** Obtain documented approval before conducting simulations.
2. **Define Scope:** Identify the approved recipients, dates, mailboxes, and systems.
3. **Use Controlled Templates:** Avoid impersonating real external organizations.
4. **Do Not Collect Credentials:** Use safe landing pages without password fields.
5. **Protect SMTP Credentials:** Do not expose email account passwords or application tokens.
6. **Protect Gophish Administration:** Keep the administration interface private.
7. **Use HTTPS:** Use trusted TLS certificates for any non-local deployment.
8. **Protect Campaign Data:** Restrict access to recipient information and interaction records.
9. **Avoid Public Exposure:** Do not expose an unprotected simulation server to the internet.
10. **Use Ethical Reporting:** Do not publicly shame individuals based on simulation results.
11. **Retain Data Responsibly:** Establish retention and deletion policies.
12. **Provide Training:** Use simulation results to improve awareness rather than punish users.

> [!CAUTION]
> Gophish is a powerful simulation platform. An incorrectly configured campaign can send messages to unintended recipients or expose sensitive information. Verify the recipient group, sending profile, landing-page behavior, and campaign URL before every launch.

## 9. Cleanup and Lab Teardown

After completing the exercise:

1. Stop the Gophish process using `Ctrl + C` in its terminal.
2. Remove the SMTP sending profile if it is no longer required.
3. Delete test campaigns when their results have been securely retained.
4. Remove test recipient information according to your retention policy.
5. Protect or remove the local Gophish database if the lab is no longer needed.
6. Revoke any SMTP credentials or application passwords created exclusively for the exercise.
7. Remove temporary configuration backups if they contain sensitive information.

If you want to remove the entire local lab directory, first make sure that all required project evidence has been backed up securely.

## 10. Learning Outcomes

After completing this project, you should understand:

- What phishing attacks are and how social engineering works.
- The purpose of Gophish in authorized awareness simulations.
- How to install and configure Gophish on Kali Linux.
- How to configure email templates and landing pages.
- How to create an authorized test recipient group.
- How to configure SMTP sending profiles.
- How to launch and monitor a controlled simulation.
- How to interpret email-open and link-click events.
- Why email authentication is important.
- How SPF, DKIM, and DMARC help protect email domains.
- How MFA reduces the impact of compromised passwords.
- How to create an ongoing phishing-awareness program.

## 11. Technical Corrections and Implementation Notes

| Original Item | Technical Correction |
|---|---|
| Gophish installation using a `.tar.gz` archive | Official releases commonly provide platform-specific ZIP archives. Use the actual release filename. |
| Fixed default credentials `admin/gophish` | Current Gophish startup generates an initial password and prints it in the terminal. |
| Administration URL `https://localhost:3333` | `https://127.0.0.1:3333` is used in this local lab. |
| Capturing usernames and passwords | Replaced with a safe landing page that does not collect credentials. |
| Company impersonation | Replaced with a controlled training identity. |
| Phishing email with a threat of account lockout | Replaced with an authorized awareness exercise. |
| Campaign results based on captured credentials | Replaced with email delivery, open, click, and reporting metrics. |
| Exposing the phishing server to other devices | The initial configuration binds to localhost for local testing. |
| Treating all email opens as genuine user activity | Open tracking can be affected by privacy settings, proxies, and automated systems. |

## 12. Additional Resources and Official Documentation

### Gophish

- [Gophish Official Website](https://getgophish.com/)
- [Gophish GitHub Repository](https://github.com/gophish/gophish)
- [Gophish Official Releases](https://github.com/gophish/gophish/releases)
- [Gophish Installation Guide](https://docs.getgophish.com/user-guide/installation)
- [Gophish Configuration Documentation](https://docs.getgophish.com/user-guide/documentation/configuration)
- [Gophish Campaign Documentation](https://docs.getgophish.com/user-guide/documentation/campaigns)

### Email Security

- [CISA Phishing Guidance](https://www.cisa.gov/topics/cyber-threats-and-advisories/phishing)
- [CISA Implementing Phishing-Resistant MFA](https://www.cisa.gov/resources-tools/resources/implementing-phishing-resistant-mfa)
- [DMARC Official Website](https://dmarc.org/)
- [Google Email Sender Guidelines](https://support.google.com/a/answer/81126)

### Security Awareness

- [NIST Phish Scale User Guide](https://www.nist.gov/publications/nist-phish-scale-user-guide)
- [NIST Cybersecurity and Privacy Learning Program](https://csrc.nist.gov/pubs/sp/800/50/r1/final)
- [Anti-Phishing Working Group](https://apwg.org/)

## 13. Project Summary

This project demonstrates how Gophish can be used on Kali Linux to conduct an authorized phishing-awareness simulation and evaluate user responses.

By creating controlled email templates, safe landing pages, and test campaigns, security professionals can understand how users interact with suspicious messages without collecting real authentication credentials.

The project also emphasizes the importance of technical defenses such as SPF, DKIM, DMARC, email filtering, MFA, endpoint protection, and user education.

**Key takeaway:** Effective phishing defense requires both technical security controls and informed users. Phishing simulations are most valuable when their results are used to improve security awareness, reporting behavior, and organizational resilience.

---

**Disclaimer:** This project is intended for cybersecurity education, defensive security testing, and authorized phishing-awareness training. Conduct simulations only with appropriate permission and within a clearly defined scope.
