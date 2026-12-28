# Custom frontend kit

Unofficial project based on [T3 Code](https://github.com/pingdotgg/t3code). Unaffiliated with T3 Tools, Inc. The initial pin matches desktop v0.1.12-nightly.20261125.5230 and preserves its appearance for local testing.

## Build and install

Use Bash, Git, zip, unzip, Node 26.13.1 and pnpm 12.14.0
(`npm install -g pnpm@12.14.0`). Run `./frontend build` from this repository.
It fetches the commit in `upstream.sha`, applies patches in filename order,
installs from the frozen upstream lockfile and builds the web app.
The ignored checkout is in `upstream/`. The verified archive is
`dist/frontend.zip`, with index.html and license notices at its root.
Builds use pinned source and dependencies. ZIP timestamps can differ.

On a desktop supporting custom frontends, choose **View → Use Custom Frontend**
and select the ZIP. If the picker asks for a directory, extract the ZIP
and choose the folder containing index.html. Reload if needed. Only install
trusted builds. The frontend runs with access to your desktop session.
The matching nightly source has no obvious entry for this command.
If absent, use a desktop that supports it and check compatibility before sharing.
Opening index.html directly bypasses the desktop services it needs.

## Customize

1. Run `./frontend prepare` or build once. Edit files under `upstream/apps/web/`.
2. Run `./frontend build` to try local changes. Review `git -C upstream diff`
   and `git -C upstream ls-files --others --exclude-standard apps/web`.
3. Run `./frontend save 0001-colors`. This captures all unstaged web edits
   including new nonignored files. Use increasing four-digit prefixes.
   The helper owns the upstream Git index. Leave staging and commits there to it.
4. Inspect the patch for unintended files or private data, then run
   `git add patches && git commit -m "Customize colors"` in this repository.
   Builds include unsaved edits locally. CI sees only committed patches.

## Update or replay

Save edits first. Move the ignored checkout aside with `mv upstream ../upstream-backup`
choosing an unused destination.
Resolve the desired desktop tag with
`git ls-remote https://github.com/pingdotgg/t3code.git 'refs/tags/vVERSION*'`.
Put the full commit SHA (peeled for annotated tags) in `upstream.sha`.
Run `./frontend build`. If a patch fails, preserve the failed checkout,
adjust the patch against the new source and retry with a fresh checkout.
Check the UI against the matching desktop, update the version and toolchain
here and in CI as needed, then commit the pin and patches together.

## Share

The unmodified baseline retains upstream branding. Before distributing a build,
replace protected branding, clearly identify the build as unofficial and review
[upstream branding requirements](https://github.com/pingdotgg/t3code/blob/ca81b7b97a1c4b91e5ac25768d0f6629f37732fd/TRADEMARK.md).
Keep LICENSE, TRADEMARK.md, NOTICE.txt and third-party-licenses.json in the ZIP.
Review any added dependencies and assets for additional notices.

Share a reviewed ZIP with the compatible desktop version, or share the kit
and patches for others to build. Once hosted on GitHub with Actions enabled,
pushing a tag such as `v0.1.0` runs the build and attaches the ZIP to a draft
release. Review branding, notices and compatibility before publishing manually.
