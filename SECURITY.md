# Security Policy

## Supported versions

Only the **latest release** of bidesk receives security fixes. Installed apps update themselves, so
keeping bidesk up to date is the main protection.

| Version | Supported |
| --- | --- |
| Latest release | Yes |
| Older releases | No — update to the latest release |

## Reporting a vulnerability

Please **do not** report security problems in public issues, discussions or social media.

Report them privately through GitHub:
**[Report a vulnerability](https://github.com/sourcemarts/bidesk/security/advisories/new)**
(Security tab → *Report a vulnerability*).

Include, as far as you can:

- the bidesk version and your operating system;
- what an attacker can do and what is needed (for example a malicious file, a crafted link or a
  compromised database server);
- steps to reproduce, or a proof of concept;
- whether the problem is already public.

Do not include real passwords, tokens or personal data. Use test accounts and test data.

## What happens next

- We aim to acknowledge a report within **7 days** and to keep you informed while we investigate.
- When a fix is ready we publish a new release, which installed apps pick up through the signed
  updater, and a security advisory in this repository.
- We credit reporters in the advisory unless you ask us not to.

## Scope

In scope:

- the bidesk desktop app and its installers published in this repository;
- the update channel (`latest.json` and signed update files);
- the bidesk account and billing endpoints the app uses (`/api/bidesk/*` on the Sourcemart service).

Out of scope:

- vulnerabilities in the database servers, Kaggle, PayPal, Fintar or GitHub themselves (report them to
  those vendors);
- attacks that need an already compromised device or administrator access;
- denial of service, spam, social engineering and physical attacks;
- reports from automated scanners without a demonstrated impact.

## Good-faith research

We will not take legal action against research that follows this policy: test only with your own
accounts and data, do not access or change other people's data, do not disrupt the service, and give
us reasonable time to fix the problem before you disclose it.

## How bidesk protects you

- Updates are verified with bidesk's signing key (minisign) before they are installed; only HTTPS
  download sources are used.
- Saved database passwords and tokens are stored in the operating system's credential store and are
  never sent to the app's user interface; imported data is kept in an encrypted local warehouse.
- Connections to your databases are read-only, and free-form SQL runs in a sandbox with time and row
  limits.
- A strict content-security policy restricts what the app's interface can load; notebook code runs
  in isolated workers, and R runs in a separate isolated origin.
- bidesk does not collect telemetry.
