# IT Titans

IT Titans GmbH is a software company from Leer, Germany. We develop software
with .NET and on Azure for our customers and work in their teams as developers.
Under the name IT Titans Software we also build tools of our own. The ones we
publish as open source are on this page.

Website: https://it-titans-gmbh.com/en/

## Repositories

Every public repository belongs to one class, named in the **Status** line of
its README. The class says what you can expect from the repository. The rules
behind the classes are in our
[repository standard](https://github.com/IT-Titans/.github/blob/main/docs/repository-standard.md).

### Product

Software that IT Titans operates or offers to others.

| Repository | What it is |
|---|---|
| [ado-auditor](https://github.com/IT-Titans/ado-auditor) | Security audit for Azure DevOps organizations: finds risky tokens, keys and permissions. .NET backend with a Nuxt frontend. We run it at [ado-auditor.com](https://ado-auditor.com) and develop it in this repository. |

### Maintained

Tools under active development whose build output people use.

| Repository | What it is |
|---|---|
| [PrivacyScanner](https://github.com/IT-Titans/PrivacyScanner) | Scans files for personal and sensitive data using configurable regex patterns and optional SpaCy NLP. A training project of our apprentices. Its results are a starting point for manual review, not certified GDPR compliance. |
| [titans-vault-sync](https://github.com/IT-Titans/titans-vault-sync) | Web tool that compares the secrets of two Azure Key Vaults and copies single secrets from one vault to the other. |

### Frozen

Examples, comparisons and proofs of concept. They are not developed further.

| Repository | What it is |
|---|---|
| [comparison-redis-sample](https://github.com/IT-Titans/comparison-redis-sample) | A brief example that illustrates similarities and differences between Redis and Valkey. |
| [comparison-valkey-sample](https://github.com/IT-Titans/comparison-valkey-sample) | A brief example that illustrates similarities and differences between Valkey and Redis. |
| [elastic-kibana-example](https://github.com/IT-Titans/elastic-kibana-example) | Minimal Docker Compose setup for running Elasticsearch and Kibana locally. Demonstration material, not hardened for production use. |
| [poc-react-logging](https://github.com/IT-Titans/poc-react-logging) | Proof of concept of a logger with two transport paths from the browser, built with React and Express. |

### Forks

| Repository | What it is |
|---|---|
| [mcp-victoriametrics](https://github.com/IT-Titans/mcp-victoriametrics) | Fork of [VictoriaMetrics/mcp-victoriametrics](https://github.com/VictoriaMetrics/mcp-victoriametrics), a Model Context Protocol server for VictoriaMetrics. It carries no changes of our own and is archived. |

## Reporting a vulnerability

Do not open a public issue. Open the affected repository, select the
**Security** tab and then **Report a vulnerability**. The report stays private
between you and the maintainers. The details are in our
[security policy](https://github.com/IT-Titans/.github/blob/main/SECURITY.md).

## Contact

- Bugs and requests: an issue in the repository concerned
- Everything else: the contact form at https://it-titans-gmbh.com/en/contact-us/
- IT Titans GmbH, Am Emsdeich 48, 26789 Leer, Germany
