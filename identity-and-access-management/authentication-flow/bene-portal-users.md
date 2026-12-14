# Bene Portal Users

<figure><img src="../../.gitbook/assets/IAM-Auth-Flow-Bene.png" alt=""><figcaption></figcaption></figure>

## Applications for Bene Users

Bene Users (Web UI) are authenticated through eSignet, and IAM defines no roles for them. They do not get a page of tiles, and no application is greyed out.

The Bene Portal uses the IAM `applications` table, with `user-type = bene`, to discover the registries and other applications it can talk to, and the URL of each one. It connects to those URLs to fetch data.

* **Access:** a Bene User has access to every `user-type = bene` application.
* **Context:** every request is restricted to the Beneficiary ID taken from the token, so the user sees only their own data.

For the tile rules that apply to Staff Users and Agent Users, see [Application tiles](README.md#application-tiles).
