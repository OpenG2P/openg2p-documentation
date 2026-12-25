# Roadmap

What is still to be done, most useful first.

## Automatic updates

Someone runs [the update](updating.md) by hand today. The plan is a scheduled run that updates the wiki, stops on lint errors, and opens a pull request for review. To decide first: which Claude account it uses, and a spending limit if that is a paid API key.

## Content

* **Missing playbooks.** Only the Registry has an implementation playbook, and its page has been removed from the documentation. Decide whether to update it or replace it.
* **Expert knowledge.** Interview guides exist, but the answers have not been collected and turned into lessons. The MCP server does not serve lessons yet.
* **Broken links in the documentation.** Some links to code point to files that have moved, mainly for PBMS. The wiki repeats them.
* **Google Sheets with several tabs.** Only the first tab is read, so detailed test results are missing.
* **Jira issues.** The wiki keeps links to issues, but not their content or status.

## Quality

* **Compare documents in full.** The search for contradictions reads short summaries of the documents, so it misses some conflicts.
* **Automatic answer checks.** Run a fixed set of questions after each update, and compare the results with the previous run.
* **Feedback from the MCP server.** Copying the logs from the cluster is a manual step.
