# Security Policy

## Baseline
- Apply least privilege to accounts, tokens, repositories, and deployments.
- Enable multi-factor authentication on GitHub and critical accounts.
- Never commit secrets, private keys, tokens, passwords, or production data.
- Use `.gitignore` and secret scanning; remember that ignore rules do not remove already tracked secrets.
- Rotate any secret that may have been exposed. Removing it from the latest commit is not sufficient.
- Keep dependencies minimal and update them deliberately.
- Validate and encode untrusted input at system boundaries.
- Use HTTPS for network communication.
- Avoid logging credentials, session identifiers, payment data, or unnecessary personal data.
- Back up important data and periodically verify restoration.

## Secret handling
Preferred order:
1. Platform secret manager / deployment environment variables.
2. Local untracked `.env` or config file with restrictive permissions, where appropriate.
3. Manual entry into protected platform settings.

Never put real values in sample files. Use placeholders such as `YOUR_TOKEN_HERE`.

## Repository protection
- Keep repositories private when source contains proprietary logic or internal information.
- Protect the default branch where available.
- Review diffs before pushing.
- Use a local secret scanner such as Gitleaks when available. Otherwise review all files and outgoing commits before publication and record the scope of review. Follow the [Git policy](git-policy.md) if anything is uncertain.
- Do not assume a clean scan proves the project is secure.

## Incident response
If a secret or sensitive dataset is exposed:
1. Stop further distribution, notify the project owner, and preserve sanitized evidence.
2. Revoke or rotate the exposed credential immediately.
3. Identify affected systems and access logs.
4. Remove exposed data from active repository history where appropriate, without treating history rewrite as a substitute for rotation.
5. Assess impact and notify affected parties where required.
6. Verify containment and record the outcome, cause, and preventive action.

## Scope limitation
This policy is a baseline, not a formal compliance certification or substitute for professional security review.
