---
description: Step-by-step instructions for tagging and publishing a release.
---

# Cutting a release (how to tag a version)

This page is **instructions only**. For *why* it works this way — immutable versions,
promote-don't-rebuild, release lines — see
[Helm & Docker Versioning Strategy and CI](README.md).

Releasing a product that spans many repositories (libraries first, then every service
that pins them)? See [Creating a Release - Skills for AI](creating-a-release-skills-for-ai.md)
for the order and the checks; each repository is still tagged as on this page.

## The rules, in one box

{% hint style="warning" %}
1. **Push the branch first and wait for its pipeline to go GREEN. Only then push the tag.**
2. Tag name is the **bare version**: `1.1.0` — **not** `v1.1.0`.
3. Use an **annotated** tag: `git tag -a … -m "…"` (the message becomes the release notes).
4. Tag **the exact commit** whose pipeline just went green.
5. First release on a line ends in **`.0`** (`1.1.0`); then `1.1.1`, `1.1.2` — no gaps.
6. Never create a **branch** named `1.1.0` — the branch is `1.1`, the tag is `1.1.0`.
7. Never **move** a tag once its pipeline has published. A fix is the next patch (`1.1.1`).
{% endhint %}

## A. Standard release (from a release line)

Use this whenever you want a maintenance line you can cut patches from later.

**Step 1 — create the release line branch and push it**

```bash
git checkout develop
git pull
git checkout -b 1.1
git push -u origin 1.1
```

**Step 2 — wait for the `1.1` pipeline to finish GREEN**

It publishes `1.1.0-rc.<n>` (images + chart). Do not continue until it is green.

**Step 3 — tag that exact commit, annotated**

```bash
git tag -a 1.1.0 -m "First 1.1 release.

Highlights:

- Redesigned onboarding (G2P-100)
- Drops the legacy /v0 endpoints"
```

**Step 4 — push the tag**

```bash
git push origin refs/tags/1.1.0
```

Pushing `refs/tags/1.1.0` rather than `1.1.0` pushes the tag even in a repository that
has a branch of the same name (some older repositories do).

**Step 5 — check the tag pipeline is green.** It does **not** rebuild: it promotes the
already-tested `1.1.0-rc.<n>` image digest to `1.1.0` and publishes the chart at `1.1.0`.

## B. One-off release straight from develop

No maintenance line needed? Tag `develop` directly.

{% hint style="warning" %}
**Pick the version by what changed, not by the branch.** List the commits since the last
release (`git log 1.0.2..develop`). If any of them is a feature, the release is a **minor**
one (`1.1.0`), not a patch (`1.0.3`). See the [Versioning policy](../versioning-policy.md).
{% endhint %}

1. Push your work to `develop` and **wait for the pipeline to go GREEN** (it publishes
   `0.0.0-develop.<n>`).
2. Tag and push that same commit:

```bash
git checkout develop
git pull
git tag -a 1.1.0 -m "Release notes here"
git push origin refs/tags/1.1.0
```

Create a `1.1` branch later only when you need to cut `1.1.1` while develop moves on.

## C. Patch release (1.1.1, 1.1.2 …)

Keep using the **same** `1.1` branch — one branch, many tags. Never create `1.1.1`
as a branch.

```bash
git checkout 1.1
git pull
# ... commit the fix ...
git push origin 1.1
# wait for the pipeline to go GREEN (publishes 1.1.1-rc.<n>)
git tag -a 1.1.1 -m "Fix X"
git push origin refs/tags/1.1.1
```

**A patch straight from develop.** If `1.1.0` was tagged on `develop` and develop holds
only fixes since then (check with `git log 1.1.0..develop`), commit the fix there, wait for green and tag `1.1.1` on
develop, as in B. This works only while the last tag of the line is in develop's history:
the no-gaps rule counts only tags merged into the branch being tagged. If the last
release (say `1.1.4`) was tagged on a `1.1` branch never merged back, develop still sees
`1.1.3`, so `1.1.5` on develop "skips a patch". Cut the patch on the `1.1` branch, or
release from develop as `1.2.0`.

## Verify the release

* The **tag pipeline** is green.
* The **image** exists at `…:1.1.0` (Container Registry / Docker Hub).
* The **chart** `1.1.0` appears in the Helm repository.
* The **changelog** shows a `1.1.0` page with your **Release notes**, at
  [openg2p.github.io/versions](https://openg2p.github.io/versions/). It appears a few
  minutes after the pipeline ([Changelogs](changelogs.md)).

## Do not do this

| Don't | What happens |
| --- | --- |
| Push the branch **and** the tag together | Two pipelines race. The tag's promote step usually runs before the RC image is built and **fails** with _"nothing to promote"_. |
| Tag a commit CI never built | Same failure — a release **promotes** an existing digest, it never builds one. |
| Tag a commit whose push built nothing: a `[skip ci]` commit, or a push the workflow's path filter skipped (e.g. `open-agri-stack` builds only when `composite/` changes, so an empty "trigger" commit builds nothing) | Same failure. First run **Build & Publish** on the branch by hand (Actions → Build & Publish → Run workflow, or `gh workflow run build-publish.yml --ref develop`), wait for green, then tag. |
| Tag with a `v` prefix (`v1.1.0`) | Pipeline stops: _"tag 'v1.1.0' is not N.N.N"_. |
| Create a branch named `1.1.0` | Pipeline stops: use branch `1.1` + tag `1.1.0`. |
| Skip a patch number (e.g. `1.1.3` after `1.1.1`) | Pipeline stops: _"tag … skips a patch"_. |
| Use a lightweight tag (`git tag 1.1.0`) | Release publishes fine, but the page has **no Release notes** section. |
| Move a tag to another commit after its pipeline published | Pipeline stops: the version already exists from a different commit, and it never overwrites. Charts that already include the version keep their copy of it. Release the fix as the next patch (`1.1.1`) instead. |

## Libraries

Libraries (code that services build with, such as `openg2p-fastapi-common`, `notifications` and `openg2p-data`) are tagged the same way, straight on `develop`, with no branch. Nothing is built: the tag only publishes a release page under **Libraries** in [OpenG2P Versions](https://openg2p.github.io/versions/index.html). Their workflow runs on tags only, so pushes to `develop` add nothing to the catalogue. A library tag may be `1.3.0` or, where the repo already uses them, `v1.3.0`.

A library tag does not change any service by itself: services pick a library up by the git ref in their Dockerfile, at build time. To release services on a frozen library, tag the library, pin the services to that tag, let `develop` build, and only then tag the services.

## If something goes wrong

**"nothing to promote for … Tried: 1.1.0-rc.N 0.0.0-develop.N"**

The tagged commit has no built image. Usually the tag was pushed before (or without)
its branch build.

* If the branch pipeline is still running or has since gone green:
  **re-run the failed tag pipeline.** Nothing else to do — no re-tag, no cleanup.
* If the commit was genuinely never built: delete the tag, push the branch, wait for
  green, then re-tag that commit.

```bash
git push origin :refs/tags/1.1.0
git tag -d 1.1.0
```

{% hint style="info" %}
A failed tag pipeline publishes **nothing** — no image, no chart, and no changelog
entry. There is no half-released state to clean up.
{% endhint %}

**The chart job failed while publishing to the Helm repository**

Every repository publishes its chart to the same `gh-pages` branch, so pipelines that
publish at the same moment race; the job retries five times and can still lose. Nothing
is half-published: re-run the failed job (`gh run rerun <run-id> --failed`). When tagging
several repositories, push the tags about 90 seconds apart.

**Tag pushed with the wrong notes?** Don't re-tag. Put the corrected notes in a
GitHub Release for the tag and re-run the workflow — see
[Editing release notes later](changelogs.md#editing-release-notes-later-without-moving-the-tag).

## Related

* [Helm & Docker Versioning Strategy and CI](README.md) — the concepts (immutable
  versions, promote vs rebuild, release lines).
* [Changelogs](changelogs.md) — release notes, what each page shows.
* [CI pipeline](ci-pipeline.md) — what each job does.
* [Creating a Release - Skills for AI](creating-a-release-skills-for-ai.md) — releasing
  across many repositories: the order, and the checks at each step.
