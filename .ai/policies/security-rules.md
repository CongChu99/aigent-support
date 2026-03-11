# Security Rules

## Secret Management
- Never hardcode secrets, API keys, passwords, or tokens in source files
- Use environment variables or a secrets manager
- Never commit `.env` files, credential files, or private keys to git
- Add secret file patterns to `.gitignore`

## Input Validation
- Validate all external inputs at system boundaries (API endpoints, file uploads, CLI args)
- Never trust user-supplied data without sanitization
- Use allowlists over denylists for input validation

## Dependency Safety
- Review new dependencies before adding them to the project
- Pin dependency versions in lockfiles
- Run dependency security audits before the release step
- Remove unused dependencies

## Code Review Gate
- Security review is mandatory before every release step
- The reviewer-agent must check for OWASP Top 10 vulnerabilities:
  - Injection (SQL, command, LDAP)
  - Broken authentication
  - Sensitive data exposure
  - XML external entities
  - Broken access control
  - Security misconfiguration
  - XSS
  - Insecure deserialization
  - Using components with known vulnerabilities
  - Insufficient logging and monitoring

## Error Handling
- Never expose stack traces or internal system details to end users
- Log errors internally with sufficient context for debugging
- Fail safely — default to deny, not allow
