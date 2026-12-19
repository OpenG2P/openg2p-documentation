---
description: How to get help, report issues and contribute to OpenG2P
---

# Contributing

OpenG2P is open source and built in the open. Anyone can join the [OpenG2P Community](https://community.openg2p.org) to ask questions and discuss any issue, whether it is about setting up OpenG2P, using it, its design, or a problem you have run into. Contributions are welcome from the community and from our partners: bug reports, fixes, features and documentation.

## Ask and discuss on the community

[community.openg2p.org](https://community.openg2p.org) is the place for questions, ideas and discussion. You can read and search it without an account; sign up to post.

* **Help**: questions about installing, configuring or using OpenG2P.
* **Design & Development**: ideas, proposals, architecture and code.
* **Implementations**: experiences from country programs and deployments.
* **Announcements**: releases and news from the OpenG2P team.

Search first: your question may already have an answer.

## Report a bug or request a feature

Raise issues about a product as [GitHub Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/about-issues) on the repository of the component concerned. All repositories are in the [OpenG2P GitHub organisation](https://github.com/OpenG2P). Not sure which repository? Ask on the community.

A good issue says which version you are running, the steps to reproduce the problem, what you expected and what happened. Logs and screenshots help.

The core team plans its work in [Jira](https://openg2p.atlassian.net), so commits and pull requests often carry keys like `G2P-1234`. You don't need a Jira account: GitHub Issues is the place to report.

## Report a security vulnerability

Do not open a public issue or post about a vulnerability on the community. Report it privately with **Report a vulnerability** on the repository's **Security** tab ([how to report privately](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability)). The team will work with you on a fix before anything is disclosed.

## Contribute code

We welcome pull requests (PRs). The usual path is:

1. **Discuss first.** For anything beyond a small fix, start a topic in **Design & Development** on the community, or comment on the issue, so that we agree on the approach before you write code.
2. **Open or pick a GitHub issue** on the repository, and link the community discussion.
3. **Fork** the repository and create a branch for your change.
4. **Make the change.** Keep it focused on one issue, follow the [coding conventions](#coding-conventions), and add or update tests.
5. **Open a pull request** against the repository's default branch, usually `develop`. For a fix to a released version, target its release branch, for example `1.3`. Describe what changed and why, and reference the issue (`Fixes #123`).
6. **Review.** The maintainers review your pull request and CI must pass. Once it is approved, a maintainer merges it.

## Coding conventions

* Follow the linters and formatters configured in the repository, for example its `.pre-commit-config.yaml`.
* Python: [PEP 8 – Style Guide for Python Code](https://peps.python.org/pep-0008/).
* Odoo modules: [Odoo 17 Coding Guidelines](https://www.odoo.com/documentation/17.0/contributing/development/coding_guidelines.html).

## Contribute to the documentation

This documentation is written in Markdown in the [openg2p-documentation](https://github.com/openg2p/openg2p-documentation) repository, on the `latest` branch, and published with GitBook. To report an error or a gap, open an issue on that repository. To fix it, send a pull request to `latest`, as described under [Contribute code](#contribute-code).

## Licensing of contributions

Each repository states its licence: MPL 2.0 or LGPL 3.0 (see [License](../license.md)). By submitting a pull request you agree that your contribution is licensed under that repository's licence. Documentation is licensed under CC BY 4.0.

## Code of conduct

Everyone taking part in OpenG2P community spaces is expected to follow the [Code of Conduct](code-of-conduct.md).

## Versioning and releases

See the [Versioning policy](../releases/versioning-policy.md).
