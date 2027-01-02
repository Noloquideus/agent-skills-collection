# Security engineering and supply chain

Defensive reviews and authorized tests on owned or isolated systems. Keep credentials and internal findings out of public repositories. Prefer scoped permissions, existing trust boundaries and verifiable mitigations.

## Standards and application review

| Name | URL | Use for |
| --- | --- | --- |
| OWASP Top 10 | https://owasp.org/www-project-top-ten/ | Web application risk categories |
| OWASP ASVS | https://owasp.org/www-project-application-security-verification-standard/ | Verification requirements |
| OWASP API Security | https://owasp.org/API-Security/ | API security guidance |
| OWASP Cheat Sheet Series | https://cheatsheetseries.owasp.org/ | Practical defensive patterns |
| CWE | https://cwe.mitre.org/ | Weakness taxonomy |
| NIST SSDF | https://csrc.nist.gov/projects/ssdf | Secure software development practices |

## Code, dependencies and secrets

| Name | URL | Use for |
| --- | --- | --- |
| Trivy | https://github.com/aquasecurity/trivy | Vulnerabilities, configurations and SBOMs |
| Semgrep | https://semgrep.dev/ | Static application analysis |
| Gitleaks | https://github.com/gitleaks/gitleaks | Detect accidentally committed secrets |
| OSV-Scanner | https://google.github.io/osv-scanner/ | Dependency vulnerability checks |
| pip-audit | https://github.com/pypa/pip-audit | Python dependency vulnerability audit |
| CodeQL | https://codeql.github.com/ | Semantic code analysis |
| Syft | https://github.com/anchore/syft | Software bill of materials |

## Build trust and AI safety

| Name | URL | Use for |
| --- | --- | --- |
| Sigstore | https://www.sigstore.dev/ | Artifact signing and verification |
| SLSA | https://slsa.dev/ | Supply-chain integrity framework |
| OpenSSF Scorecard | https://github.com/ossf/scorecard | Upstream security heuristics |
| OWASP GenAI Security Project | https://genai.owasp.org/ | LLM and agent security risks |
| MITRE ATLAS | https://atlas.mitre.org/ | AI threat-model knowledge base |
| MCP security guidance | https://modelcontextprotocol.io/specification/latest/basic/security_best_practices | MCP trust boundaries and authorization |
