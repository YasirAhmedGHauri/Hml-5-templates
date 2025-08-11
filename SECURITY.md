# Security Policy

## Supported Versions

Use this section to tell people about which versions of your project are
currently being supported with security updates.

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |

## Reporting a Vulnerability

We take the security of HTML5 Templates Collection seriously. If you believe you have found a security vulnerability, please report it to us as described below.

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, please report them via email to [security@yourdomain.com](mailto:security@yourdomain.com).

You should receive a response within 48 hours. If for some reason you do not, please follow up via email to ensure we received your original message.

Please include the requested information listed below (as much as you can provide) to help us better understand the nature and scope of the possible issue:

* **Type of issue** (buffer overflow, SQL injection, cross-site scripting, etc.)
* **Full paths of source file(s) related to the vulnerability**
* **The location of the affected source code (tag/branch/commit or direct URL)**
* **Any special configuration required to reproduce the issue**
* **Step-by-step instructions to reproduce the issue**
* **Proof-of-concept or exploit code (if possible)**
* **Impact of the issue, including how an attacker might exploit it**

This information will help us triage your report more quickly.

## Preferred Languages

We prefer all communications to be in English.

## Policy

HTML5 Templates Collection follows the principle of [Responsible Disclosure](https://en.wikipedia.org/wiki/Responsible_disclosure).

## Security Best Practices

When using these templates, please follow these security best practices:

1. **Keep dependencies updated** - Regularly update any external libraries or frameworks
2. **Validate user input** - Always validate and sanitize any user input
3. **Use HTTPS** - Always serve templates over HTTPS in production
4. **Content Security Policy** - Implement CSP headers to prevent XSS attacks
5. **Regular security audits** - Conduct regular security reviews of your implementation

## Security Features

Our templates include several security features by default:

- **XSS Protection**: Proper HTML escaping and sanitization
- **CSRF Protection**: Form tokens where applicable
- **Secure Headers**: Recommendations for security headers
- **Input Validation**: Client-side validation examples

## Acknowledgments

We would like to thank all security researchers and contributors who help us maintain the security of this project by responsibly reporting vulnerabilities.
