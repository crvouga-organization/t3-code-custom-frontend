# Thread maps for T3 Code

Unofficial project based on [T3 Code](https://github.com/pingdotgg/t3code). Unaffiliated with T3 Tools, Inc. This kit targets `v0.1.19-nightly.20261228.6911`.

## Play

Open **Thread maps** with the gamepad in the sidebar footer, next to Settings.
The **Map** selector switches between Office (six desks per room) and Plantation
(four people per area). It remembers your choice locally. Switching maps keeps
the selected thread and uses the same T3 conversations, drafts and permissions.

- Click a character or focus the map and walk with WASD or the arrow keys. N cycles through threads.
- E zooms in on a monitor or ledger. Choose **Open full thread** to reply, review diffs or handle approvals. Go back to return to the same inspection and press Esc to step away.
- Use the project filter or thread directory to jump directly to a thread. **Needs you** cycles through requests and failures. **New thread** opens T3's composer for the selected project.
- In the office, Space slams a desk and B barks an order. Both effects stay local. The plantation map uses a fictional historical setting and omits those actions.
- The maps use the currently loaded visible thread summaries. Archived and deleted threads stay off the map. Older conversations that T3 has unloaded may require opening them in the sidebar first.

The [office](docs/office.html) and [plantation](docs/plantation.html) sketches run offline with sample conversations. See the [design notes](docs/office-plan.md) for the original plan.

## Build and install

Use Bash, Git, zip, unzip, Node 26.15.1 and pnpm 12.26.0
(`npm install -g pnpm@12.26.0`). Run `./frontend build` from this repository.
It fetches the commit in `upstream.sha`, applies patches in filename order,
installs from the frozen upstream lockfile and builds the web app.
The ignored checkout is in `upstream/`. The verified archive is
`dist/frontend.zip`, with index.html and license notices at its root.
Builds use pinned source and dependencies. ZIP timestamps can differ.

In the desktop app, choose **View → Use Custom Frontend…** and enter the
absolute path to `upstream/apps/web/dist`. On a different machine, extract
`dist/frontend.zip` there and choose the folder containing `index.html`.
Only use trusted builds because the frontend has access to your session.
Choose **View → Restore Bundled Frontend** to switch back.

## Test

After building, run the map tests from the pinned checkout with Chromium installed for Playwright.

```sh
cd upstream
pnpm exec vp test run apps/web/src/components/workplace
```

## Customize

1. Run `./frontend prepare` or build once. Edit files under `upstream/apps/web/`.
2. Run `./frontend build` to try local changes. Review `git -C upstream diff`
   and `git -C upstream ls-files --others --exclude-standard apps/web`.
3. Run `./frontend save 0002-colors`. This captures all unstaged web edits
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
[upstream branding requirements](https://github.com/pingdotgg/t3code/blob/1be7e267b44342544bbde1aceb999282330f6e98/TRADEMARK.md).
Keep LICENSE, TRADEMARK.md, NOTICE.txt and third-party-licenses.json in the ZIP.
Review any added dependencies and assets for additional notices.

Share a reviewed ZIP with the compatible desktop version, or share the kit
and patches for others to build. Once hosted on GitHub with Actions enabled,
pushing a tag such as `v0.1.0` runs the build and attaches the ZIP to a draft
release. Review branding, notices and compatibility before publishing manually.
