---
description: >-
  Change the catalogue's admin UI for a deployment from your own repository,
  without forking the Master Data Service: how it works, and a step-by-step
  guide for implementers
---

# UI Customisations

An implementer often needs the catalogue's admin UI to look or work differently
for one deployment: their logo and colours, other menu items, reworded labels, a
screen of their own. They make these changes in a repository of their own,
**`catalogue-customisations`**, and never fork or change the Master Data Service
repository. OpenG2P keeps publishing the standard UI; the implementer's
repository builds a customised UI image from it, and the deployment runs that
image in place of the standard one.

{% hint style="info" %}
**This page is about the UI only.** Datasets, entries and the geography are data,
not code: they need no customisation (see the [Admin Guide](admin-guide.md) and
[Country Packs](country-packs.md)). Changes to the catalogue API are not covered
here.
{% endhint %}

## Concepts

### Two repositories

| Repository | Owned by | Holds | Changed for a deployment? |
|---|---|---|---|
| [`master-data-service`](https://github.com/OpenG2P/master-data-service) | OpenG2P | The catalogue API, the standard UI (`master-data-ui/`), their images and the `openg2p-master-data` Helm chart | **Never** |
| [`catalogue-customisations`](https://github.com/OpenG2P/catalogue-customisations) | OpenG2P as a template; each implementer keeps their own copy | Only the changed UI files, plus what builds and deploys the customised UI | Yes: this is where the changes go |

A deployment that needs no changes uses the standard images and never touches
`catalogue-customisations`.

### How the customised UI is built

1. `ui-source.json` names the catalogue UI to start from: the
   `master-data-service` repository, a **ref** (a release tag, a branch or a
   commit) and the folder `master-data-ui`.
2. The build fetches the catalogue UI at that ref.
3. It copies the files in **`ui-overrides/`** on top: each replaces the file at the
   same path, or is added if the catalogue has no file there.
4. It builds the UI (Next.js) and packages it the same way as the standard image:
   same port, same user, same start command.
5. The deployment points the catalogue's UI image at the new image. The catalogue
   API and everything else stay standard.

The same steps run on a developer's machine ([`scripts/ui.sh`](https://github.com/OpenG2P/catalogue-customisations/blob/develop/scripts/ui.sh)) and in the image
build ([`docker/ui/Dockerfile`](https://github.com/OpenG2P/catalogue-customisations/blob/develop/docker/ui/Dockerfile)), so what you try locally is what the image holds.

{% hint style="info" %}
**Why the UI is rebuilt, not patched.** A built Next.js app is one compiled
bundle; a file cannot be swapped inside it. So the customised image is built
from the catalogue's UI source, at the same version, with your files on top.
{% endhint %}

### Overrides

`ui-overrides/` mirrors the folders of `master-data-ui/`. To change
[`src/components/Sidebar.tsx`](https://github.com/OpenG2P/master-data-service/blob/develop/master-data-ui/src/components/Sidebar.tsx), put your version at
`ui-overrides/src/components/Sidebar.tsx`. To add a page, put a new file where
the catalogue has none.

It may hold anything from one file to the whole UI. The trade-off is upgrades:

* A file you **do not** override comes from the catalogue, so a newer catalogue
  version brings its fixes and features with no work from you.
* A file you **do** override stays as you wrote it. At each upgrade you compare
  it with the catalogue's new version and bring the changes in by hand.

So override as little as you need. Deleting an override brings back the
catalogue's own file.

### Protected files

Some files handle sign-in, session cookies, CSRF protection and the calls to the
catalogue API. The build **fails** if `ui-overrides/` holds any of them, so they
always come from the catalogue and keep getting its fixes. They are listed in
`ui-protected-paths.txt`:

| Files | What they do |
|---|---|
| `src/app/api/_lib/`, `src/app/api/login/`, `src/app/api/logout/`, `src/app/api/me/`, `src/app/api/permissions/` | Sign-in, session cookies and the proxy to the catalogue API |
| [`src/proxy.ts`](https://github.com/OpenG2P/master-data-service/blob/develop/master-data-ui/src/proxy.ts), [`src/shared/utils/csrf.ts`](https://github.com/OpenG2P/master-data-service/blob/develop/master-data-ui/src/shared/utils/csrf.ts) | Request checks and CSRF protection |
| [`src/context/AuthProviders.tsx`](https://github.com/OpenG2P/master-data-service/blob/develop/master-data-ui/src/context/AuthProviders.tsx), `Authcontext.tsx`, `RbacContext.tsx` | The signed-in user and their permissions |
| `src/app/api/attributes/`, `geo/`, `catalogue/`, `catalogue-boundary/`, `awe/` | Routes that forward the screens' calls to the catalogue API. They follow the API, so replacing them gains nothing and can break at the next version |

Three files may be replaced, with a warning: `package.json`,
`package-lock.json` and `next.config.ts`. Replacing them freezes the UI's
packages and build settings at your copy, so do it only to add a package, and
replace `package.json` and `package-lock.json` together.

The catalogue API checks every permission itself, whatever the UI shows, so the
protected list does not guard against misuse. It keeps the parts that are easy to
break, and hard to notice when broken, in the catalogue's hands.

### Keeping the UI and the API in step

The screens call the catalogue API, so build the customised UI from the **same
catalogue version as the API the deployment runs**. A UI from another version may
call operations the API does not have, or miss fields it requires.

To find the ref for the version you run, take the tag of the catalogue API image
in your release (the version pinned in `commons-services`; see
[Versions](versions.md)):

* **A release (`1.2.0`):** the ref is the git tag of the same name.
* **A development or release-candidate version (`0.0.0-develop.144`,
  `1.2.0-rc.5`):** the ref is the commit recorded on the image:

  ```bash
  docker buildx imagetools inspect openg2p/master-data-ui:0.0.0-develop.144 \
    --format '{{ json .Image.Config.Labels }}'
  ```

  Use the value of `org.opencontainers.image.revision`.

Upgrade the API and the customised UI together.

### What the chart expects from the UI image

The `openg2p-master-data` chart runs the customised image exactly like the
standard one, so the image must keep:

* serving on **port 3000**, and answering `GET /` (the chart's health checks);
* reading its settings from the same **environment variables**: `BACKEND_URL`,
  `IAM_URL`, `LOGIN_PROVIDER_ID`, `APPLICATION_MNEMONIC`, `COOKIE_DOMAIN` and
  `DEFAULT_LOCALE`;
* running as a non-root user.

The Dockerfile in `catalogue-customisations` does all of this, and the files that
read the variables are protected, so you only need to keep it in mind if you
change the Dockerfile.

### What is in the repository

| Path | What it is |
|---|---|
| `ui-overrides/` | Your changed and added files, at the same paths as in `master-data-ui/` |
| `ui-source.json` | The catalogue UI to build on: `repo`, `ref` and `path` |
| `ui-protected-paths.txt` | Files that `ui-overrides/` must not replace |
| `scripts/ui.sh` | Local development: `setup`, `sync`, `dev`, `build`, `reset` |
| [`scripts/fetch-ui-source.sh`](https://github.com/OpenG2P/catalogue-customisations/blob/develop/scripts/fetch-ui-source.sh), [`scripts/apply-ui-overrides.sh`](https://github.com/OpenG2P/catalogue-customisations/blob/develop/scripts/apply-ui-overrides.sh) | Fetch the catalogue UI and apply `ui-overrides/`; used by `ui.sh` and the image build |
| `docker/ui/Dockerfile` | Builds the customised UI image |
| [`helm/commons-services-values.yaml`](https://github.com/OpenG2P/catalogue-customisations/blob/develop/helm/commons-services-values.yaml) | The values that run your image in place of the standard UI |
| `.github/workflows/build-publish.yml` | CI that builds and publishes the image |

## Guide for implementers

### Before you start

You need Git, Node.js 20 or later, `rsync`, and Docker (or a CI service that
builds images), plus an image registry you can push to and access to the
deployment's `commons-services` release.

### 1. Create your repository

1. Copy [`catalogue-customisations`](https://github.com/OpenG2P/catalogue-customisations)
   into your own organisation, under a name such as
   `<country>-catalogue-customisations`.
2. Set your image name in `.github/workflows/build-publish.yml` (`repo`) and in
   `helm/commons-services-values.yaml` (`repository`).

### 2. Choose the catalogue version

Set `ref` in `ui-source.json` to the catalogue version your deployment runs (see
[Keeping the UI and the API in step](#keeping-the-ui-and-the-api-in-step)):

```json
{
  "repo": "https://github.com/openg2p/master-data-service",
  "ref": "1.2.0",
  "path": "master-data-ui"
}
```

Leave `repo` and `path` as they are.

### 3. Set up local development

```bash
scripts/ui.sh setup    # fetches the catalogue UI into .ui-source/, makes .app/, installs packages
cp .app/.env.example .app/.env    # then set the URLs of an environment you can reach
scripts/ui.sh dev      # starts the UI at http://localhost:3000
```

`.ui-source/` (the catalogue UI as fetched) and `.app/` (that plus your
overrides) are generated, and Git ignores them. **Never edit `.app/`**: the next
sync overwrites it.

### 4. Make your changes

1. Find the file to change in `.app/` (it has the catalogue's folder layout).
2. Copy it to the same path under `ui-overrides/`, and edit that copy.
3. Run `scripts/ui.sh sync`. A running dev server picks the change up.

Where common changes go:

| Change | Override or add |
|---|---|
| Menu items, sidebar colours | `src/components/Sidebar.tsx` |
| Logo | [`public/openg2p-logo-horizontal.svg`](https://github.com/OpenG2P/master-data-service/blob/develop/master-data-ui/public/openg2p-logo-horizontal.svg) (keep the file name) |
| Header and browser icon | [`public/openg2p-icon.svg`](https://github.com/OpenG2P/master-data-service/blob/develop/master-data-ui/public/openg2p-icon.svg) |
| Header, footer, page frame | [`src/components/Header.tsx`](https://github.com/OpenG2P/master-data-service/blob/develop/master-data-ui/src/components/Header.tsx), `Footer.tsx`, `Layout.tsx` |
| Browser tab title | `src/app/[locale]/layout.tsx` (keep its sign-in and permission wrappers) |
| Global styles | [`src/app/globals.css`](https://github.com/OpenG2P/master-data-service/blob/develop/master-data-ui/src/app/globals.css) |
| Labels and messages | [`locales/en.json`](https://github.com/OpenG2P/master-data-service/blob/develop/master-data-ui/locales/en.json) |
| Another language | `locales/<code>.json`, and the language list in [`src/i18n/routing.ts`](https://github.com/OpenG2P/master-data-service/blob/develop/master-data-ui/src/i18n/routing.ts) |
| A screen | Its files under `src/features/` |
| A new page | A new `src/app/[locale]/<name>/page.tsx`, plus a menu item in `Sidebar.tsx` |

{% hint style="warning" %}
**Replacing a messages file replaces all of it.** If you override
`locales/en.json`, labels the catalogue adds in later versions are missing from
your copy, and the screens show their keys (for example `cat_feed_hint`) until
you add them. Bring new keys in at each upgrade.
{% endhint %}

Before you push, check that the UI builds as the image will:

```bash
scripts/ui.sh build
```

### 5. Build and publish the image

**With the included CI.** Every push builds and publishes the image, once
`ui-overrides/` holds at least one file. While it is empty (as in OpenG2P's own
copy), CI builds nothing: the image would just repeat the standard UI. The
catalogue ref is read from `ui-source.json`, resolved to a commit, and recorded
on the image as the label `org.openg2p.pin.catalogue-ui-ref`. The workflow uses
OpenG2P's shared packaging pipeline, which also needs registry credentials as
repository secrets and publishes a changelog to OpenG2P's
[versions site](https://openg2p.github.io/versions/). Outside OpenG2P, you can
replace it with any CI that runs the build below.

**By hand:**

```bash
docker build -f docker/ui/Dockerfile -t <your-org>/catalogue-customisations-ui:<tag> .
docker push <your-org>/catalogue-customisations-ui:<tag>
```

The build uses the ref in `ui-source.json`. To build another ref, add
`--build-arg CATALOGUE_UI_REF=<tag, branch or commit>`. Inside the image,
`/app/.catalogue-ui-source` records the repository, ref and commit it was built
from.

### 6. Deploy

The catalogue is installed by the `commons-services` chart (see
[Deployment](deployment.md)). Set your image and tag in
`helm/commons-services-values.yaml`:

```yaml
masterData:
  masterDataUi:
    image:
      repository: <your-org>/catalogue-customisations-ui
      tag: <tag>
```

Then apply it to the `commons-services` release: with Helm, add
`-f helm/commons-services-values.yaml` to the upgrade; in Rancher, fill in
**Master Data Console Image** and **Master Data Console Image Tag** in the
**Master Data** group of the form. Only the UI image changes: the catalogue API,
its data and every other setting stay as they are.

If you install the `openg2p-master-data` chart on its own, use the same keys
without the `masterData:` level; its Rancher form has the same two fields in the
**General** group.

To go back to the standard UI, remove these values. In the `commons-services`
form, leave both fields empty for the standard UI; once you have typed in a
field, do not just clear it, as an empty value replaces the chart's own image.

### 7. Upgrade to a newer catalogue version

1. Set `ref` in `ui-source.json` to the new version, the one the API is moving to.
2. Run `scripts/ui.sh reset`. It fetches the new version and applies your
   overrides.
3. Read its summary. A file listed under **Added** that used to be listed under
   **Replaced** was moved or renamed by the catalogue: your copy no longer
   replaces anything, so move it to the new path.
4. For each replaced file, see what the catalogue changed in it, and bring those
   changes into your copy. In a clone of `master-data-service`:

   ```bash
   git diff <old-ref> <new-ref> -- master-data-ui/<path>
   ```

5. If you override `locales/en.json`, add the keys the new version introduced.
6. Run `scripts/ui.sh build`, test, then publish and deploy the UI together with
   the API upgrade.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Build stops with "ui-overrides/ holds protected files" | `ui-overrides/` contains a [protected file](#protected-files) | Remove it. If you need a change there, raise it with the OpenG2P team for the catalogue itself |
| `npm ci` fails: `package.json` and `package-lock.json` not in sync | Only one of the two is overridden | Override both: run `npm install <package>` in `.app/`, then copy both files to `ui-overrides/` |
| Screens show keys such as `cat_feed_hint` instead of text | Your messages file lacks keys a newer catalogue version added | Add the missing keys to your `locales/*.json` |
| Screens fail with errors from the API | The UI was built from another catalogue version than the API runs | Build from the API's version; see [Keeping the UI and the API in step](#keeping-the-ui-and-the-api-in-step) |
