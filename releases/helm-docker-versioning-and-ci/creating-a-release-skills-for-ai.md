---
description: >-
  Instructions an AI agent follows to cut a multi-repository OpenG2P release: the rules, the order, and the checks at every step.
---

# Creating a Release - Skills for AI

This page is a **skill**: a set of instructions an AI coding agent, such as Claude Code, follows to cut a release that spans many repositories. Examples are an Agri Stack release, or any product whose charts install other OpenG2P services and libraries. People can follow it too. It was written while cutting [Agri Stack 1.0.0](../../open-agri-stack/versions/1.0.0.md); the [release audit](../../open-agri-stack/versions/1.0.0-release-audit.md) shows it applied end to end.

How one repository is tagged, and how versions are built and promoted, is in [Cutting a release](cutting-a-release.md). This page is about doing that **across** repositories, in the right order, without breaking anything already published.

{% hint style="info" %}
**Skill or prompt?** Both. Pasted into a chat, this page works as a prompt. Saved as a skill, the agent loads it whenever a release is asked for. For Claude Code, save a file `.claude/skills/cut-release/SKILL.md` in the repository you work from:

```markdown
---
name: cut-release
description: Cut a multi-repository OpenG2P release - tag libraries, re-pin and tag every parent service, publish the release notes. Use when asked to tag or cut a release.
---
Follow the page "Creating a Release - Skills for AI" in the OpenG2P documentation
(<link to this page>) exactly: its rules, its order and its checks.
```
{% endhint %}

## What the person gives the agent

* The product and its release version, for example _Agri Stack 1.0.0_.
* What is in scope: usually everything the product's charts install, minus products named as out of scope (for Agri Stack 1.0.0: not PBMS, G2P Bridge, SPAR or G2P Insights).
* Who commits, pushes and tags: the agent, or the person.
* Whether the clusters are upgraded to the release afterwards.

## Rules

These hold for the whole release. When one cannot be kept, stop and ask.

1. **Never move, delete or overwrite a published version**: no moved tag, no re-pushed chart or image under an existing version. Versions are published to the Helm and Rancher indexes, Docker Hub and the [versions catalogue](https://openg2p.github.io/versions/index.html) the moment a tag builds. Parent charts embed their subcharts, so a changed child would also mean republishing every parent. A fix is always a **new patch version**.
2. **Leave releases older than this one as they are.** If one has a flaw, work around it in the parent that pins it, for example a values override of an image tag, and flag it.
3. **Already tagged and pinned: reuse it.** List it in the release notes and do nothing else.
4. **Choosing versions.** Tags are bare `N.N.N`, annotated, and never skip a patch on a line.
   * A new release of a repository raises the second digit: `1.4.4` → `1.5.0`.
   * A repository's first release is `1.0.0`.
   * A fix to a version made in this same release raises the patch: `1.3.0` → `1.3.1`.
   * Tell the person when a change looks big enough for a new first digit.
   * A repository whose last tag is on a branch that was never merged back into develop cannot take a patch on develop. Raise the second digit.
5. **Change only versions and pins.** Flag anything else to the person before committing, even a comment or a values override.
6. **Show the version map first** (Step 0), and wait for the person's go-ahead.
7. **One step at a time.** After each step of the [order](#order), report the outcome and wait for the person to check it.
8. **Commit messages** start with the release ticket and say what changed, including what was pinned (was → now). They don't name the version the commit is meant to become or the release it is for: a commit may end up tagged as another version, or in another release. Those belong in the tag message and the release notes. Follow the team's rule on attribution lines.
9. **Public docs** carry no security-vulnerability details. Never print secret values, not even ones from a local render.

## Step 0: the version map

Build the full list before changing anything.

1. **Start from the top-level charts**: the product's charts and the Commons charts. Walk down every dependency:
   * chart dependencies, recursively, including sub-subcharts;
   * Dockerfile `ARG …_REF` and `…_BRANCH` values;
   * the pipeline's `images` → `pins` (`arg`, `repo`, `ref`);
   * UI source clones (`deps.json` `ref`);
   * npm and PyPI dependencies of OpenG2P libraries.
2. **For each repository, note:**
   * what it is pinned at now (branch, `develop`, `0.0.0-develop.N`, `N.N.N-rc.N` or a tag);
   * its last tag, and whether that tag is in develop's history;
   * its latest green build;
   * the proposed version.
3. **Check that no proposed version already exists**, as a tag, a chart version or an image tag.
4. **If asked, check what the clusters run.** The image labels show the source commit (`org.opencontainers.image.revision`) and each pinned library's commit (`org.openg2p.pin.<arg>`).
5. **Show the map to the person**: previous and new version of every repository, and anything already pinned that is reused. Wait.

## Order

Work bottom-up: a repository is tagged only after everything it pins is tagged.

1. Libraries, and services nothing else of ours is built from.
2. Services that use them (for example IAM).
3. The shared services (Consent Manager, Partner Management, Master Data, AWE).
4. The platform (Registry Platform).
5. The products (the registries, the Composite).
6. The umbrella charts (Commons Base and Commons Services).
7. Optionally, the clusters. Upgrade with `helm upgrade --reset-then-reuse-values`: plain `--reuse-values` keeps the old chart's values, image tags included. Record a baseline first, then compare after the upgrade:
   * pods, images and restarts;
   * the charts' sanity and seed jobs;
   * exact row counts per table;
   * every UI and API answering;
   * a real end-to-end call, for example a partner query, with its response compared field by field.
8. The docs.

## For each repository

1. **Start clean.** Fetch, check out the line being released (`develop`, or a release line such as `1.3`), and pull. Confirm there are no local changes.
   * Check for work not on the line: open pull requests (Dependabot's included) and remote branches ahead of it. Ask the person whether any of it belongs in the release.
   * Check the security alerts: `gh api 'repos/<org>/<repo>/dependabot/alerts?state=open'`, and `npm audit` in each UI, with and without `--omit=dev`. Before tagging, show the person what is open and whether each alert applies to how the service runs: the base image (Alpine is musl, not glibc), the features the code uses, and whether the package ships in the image or is only used to build it. Fix within the same minor version where possible (for example Next.js 16.4.0 → 16.4.6, not 16.5). Keep the details out of public docs.
2. **Re-pin to tags:**
   * Dockerfile `ARG`: the plain tag (`ARG FASTAPI_COMMON_REF=1.4.0`).
   * Pipeline pins: `"<tag>^{}"` for an annotated tag, which resolves to its commit. Use the plain tag for a lightweight one: check with `git ls-remote <repo> '<tag>^{}'`, which prints nothing for a lightweight tag.
   * Chart dependencies: exact released chart versions.
   * UI source clones (`deps.json`): the tag, not the branch.
   * Seed data refs (`OPENG2P_DATA_BRANCH`): the tag.

   If the repository has its own bump script, use it. For example, each registry's `scripts/bump-rp-version.sh` pins Registry Platform in both the images and the chart.
3. **Set the version strings** to the new version: `__version__`, and `package.json` with the root entries of `package-lock.json`. Leave generated files such as OpenAPI specs.
4. **Look for leftovers:** search for `develop`, branch names, `0.0.0-develop.`, `-rc.` and `latest` in Dockerfiles, the pipeline, charts and `deps.json`.
5. **Render the chart and compare.** Run `helm dependency update --skip-refresh <chart>`, then `helm template`, before and after the change. Only these may differ:
   * versions and chart labels;
   * image tags;
   * checksums;
   * job names that carry a version hash;
   * random defaults generated at render time.

   Print counts, not values.
6. **Run pre-commit** where the repository has it.
7. **Commit and push. Wait for Build & Publish and Checks to go green.**
   * Re-run a failed job only when the cause is transient: a gh-pages push race, or a font download.
   * Tagging a commit whose push built nothing fails ([Cutting a release](cutting-a-release.md)). Run Build & Publish by hand first.
8. **Verify the build:**
   * The image labels name the tagged library commits.
   * The chart in the Helm index lists the exact dependency versions.
   * A UI build log shows `Cloning … @ <tag>`.
9. **Tag:**
   * Recheck that the branch head is the verified commit.
   * Check that the tag exists neither locally nor on the remote.
   * Create an annotated tag at that commit. Its message says what the release contains and what it pins. It names the tag's own version, not the product release it is meant for: that can change.
   * When the release carries code changes, not only pins, hold the tag until the review and the tests are done. A tag can't be moved, so a regression found after it means another patch version.
   * Push only that tag, `git push origin refs/tags/<tag>`, never with `--force`.
10. **Verify the release:**
    * Each release image has the **same digest** as the build it promotes, because a release is retagged, not rebuilt.
    * The chart is in the Helm index, and in the Rancher index for charts shown in Rancher.
    * The catalogue page exists, and its "since" line names the expected baseline.
11. **Record it in the audit:** repository, previous tag, new tag, tagged commit, what changed, the checks, and any change other than versions.

**A library** (`changelog_kind: library`) is only tagged; nothing is built. Its catalogue page appears when the tag's workflow runs. Pin the services to it next ([Cutting a release](cutting-a-release.md#libraries)).

## Before the docs: the final check

Download every top-level chart **as published**, render it, and list every image. Include all the subcharts, down to the sub-subcharts.

* **Every OpenG2P image must have a version tag:** no `develop`, no `latest`, no branch name. Check the rendered output, not `Chart.yaml`. A subchart can pull a moving tag from its own defaults. In Agri Stack 1.0.0, Postgres Init charts before 1.2.0 default their image to `develop`; three charts still had one, which needed the patch versions.
* **List the third-party images on moving tags** (`latest`, `stable`) for the release notes' known issues.

## The docs

1. **Release notes**: the product's page under its _Versions_. Include:
   * the modules with their chart versions;
   * a Services table, a Libraries table and a Third-party services table, covering only what this product runs;
   * known issues.

   Link each version to its catalogue entry: `https://openg2p.github.io/versions/<repo>/CHANGELOG.html#v-<version with dots as dashes>`.
2. **Release audit**: a human-readable page of what was done, step by step. Include the tables from each step, the checks, and every change other than versions.
3. **This page**: add the lessons the release taught.

## A patch with code changes

Fixes found while testing a release ship as patch versions of the fixed repositories (rule 1). The release notes then list the final versions, and the audit records the patch. A tag message that names a release the patch did not end up in is left as it is. Before tagging such a patch:

* **Tests:** run the repository's tests, and add one per fix that fails without it.
* **Review:** review the diff against the previous release. Have it reviewed once more, independently, from the code rather than from your conclusions.
* **Chart:** render it before and after; only the intended lines may differ.
* **UI:** after a framework or dependency update, build it before and after and compare the route list. Start the built server and load every page.
* **Images:** compare the Python packages in the old and new images (`pip` list in a throwaway pod). Unpinned dependencies change between builds without any change in git.
* **Cluster:** deploy to a test cluster and check the changed behaviour there, and in the UI.

## Pitfalls

Lessons from Agri Stack 1.0.0 and its patches.

* **Parallel chart publishes race** on the shared `gh-pages` branch, which retries five times. Push tags about 90 seconds apart, and re-run a failed publish with `gh run rerun <id> --failed`.
* **The published Helm index lags** the `gh-pages` branch by a minute or two. Scripts that read `openg2p.github.io/openg2p-helm/index.yaml` report a new version missing until then. `raw.githubusercontent.com/OpenG2P/openg2p-helm/<commit>/index.yaml` reads the latest.
* **Catalogue pages appear a few minutes after the build**: a Pages deploy, plus a 10-minute cache.
* **Changelog baselines** ([Changelogs](changelogs.md)):
  * A release page compares against the nearest release tag **in its history**, so it skips a release tagged on a branch never merged back.
  * The first rc of a new patch compares against the develop build where its line was cut.
  * The builds are fine; only the pages' ranges are longer.
* **Lightweight tags** resolve to nothing with `^{}`. Pin them by their plain name.
* **A UI that clones another repository's source** (`deps.json`) at a branch is an unpinned dependency, even when the Dockerfiles are pinned.
* **A subchart's default image tag may be `develop`.** Only a render shows it.
* **A version range** (`openg2p-g2pconnect-common-lib >=1.1.0`) is fixed in a built image but may change on a rebuild. Record the version the release images contain.
* **`helm dependency update` can hang** on its repository refresh. Run `helm repo update` once, then use `--skip-refresh`.
* **macOS has no `timeout` command.**
* **The Registry Widgets workflow can publish by mistake.** It checks out only the last two commits. On a push of several commits, its "did the widgets change?" diff fails and counts as a change. It then publishes a dev version of the widgets and re-pins the Staff UI to it. That dev version was not downloadable, so the next Staff UI build broke. Until the workflow is fixed, push Registry Platform commits one at a time.
* **A local `next build` may refuse an affected Next.js version** and stop with a security error, even where CI built the same commit.
* **Repositories not on the shared pipeline**, Postgres Init and notifications, have no catalogue page. Link their versions to the tagged source.

## Helpers

Two small Python scripts for Docker Hub's public API. They need no Docker daemon and no login.

**Compare two tags' digests.** A release must match the build it promotes. Run it as `python3 digest.py openg2p/<image>:<release>:<build> …`:

```python
import json, sys, urllib.request
ACCEPT = ",".join([
    "application/vnd.oci.image.index.v1+json",
    "application/vnd.docker.distribution.manifest.list.v2+json",
    "application/vnd.oci.image.manifest.v1+json",
    "application/vnd.docker.distribution.manifest.v2+json"])
def get(url, tok=None, method="GET"):
    h = {"Accept": ACCEPT}
    if tok: h["Authorization"] = "Bearer " + tok
    return urllib.request.urlopen(urllib.request.Request(url, headers=h, method=method), timeout=30)
for spec in sys.argv[1:]:
    repo, a, b = spec.split(":")
    tok = json.load(get(f"https://auth.docker.io/token?service=registry.docker.io&scope=repository:{repo}:pull"))["token"]
    d = [get(f"https://registry-1.docker.io/v2/{repo}/manifests/{t}", tok, "HEAD").headers["Docker-Content-Digest"][7:19] for t in (a, b)]
    print(f"{repo} {a}={d[0]} {b}={d[1]} {'SAME' if d[0] == d[1] else 'DIFF'}")
```

**Read an image's source commit and library pins.** Run it as `python3 labels.py openg2p/<image>:<tag> …`:

```python
import json, sys, urllib.request
ACCEPT = ",".join([
    "application/vnd.oci.image.index.v1+json",
    "application/vnd.docker.distribution.manifest.list.v2+json",
    "application/vnd.oci.image.manifest.v1+json",
    "application/vnd.docker.distribution.manifest.v2+json"])
def get(url, tok, accept=ACCEPT):
    h = {"Authorization": "Bearer " + tok, "Accept": accept}
    return json.load(urllib.request.urlopen(urllib.request.Request(url, headers=h), timeout=30))
for ref in sys.argv[1:]:
    repo, tag = ref.rsplit(":", 1)
    tok = json.load(urllib.request.urlopen(f"https://auth.docker.io/token?service=registry.docker.io&scope=repository:{repo}:pull"))["token"]
    m = get(f"https://registry-1.docker.io/v2/{repo}/manifests/{tag}", tok)
    if "manifests" in m:
        amd64 = [x for x in m["manifests"] if x.get("platform", {}).get("architecture") == "amd64"][0]
        m = get(f"https://registry-1.docker.io/v2/{repo}/manifests/{amd64['digest']}", tok)
    labels = get(f"https://registry-1.docker.io/v2/{repo}/blobs/{m['config']['digest']}", tok, "*/*").get("config", {}).get("Labels") or {}
    pins = {k.split("org.openg2p.pin.")[1]: v[:7] for k, v in labels.items() if k.startswith("org.openg2p.pin.")}
    print(ref, "rev=" + labels.get("org.opencontainers.image.revision", "?")[:7], pins or "-")
```
