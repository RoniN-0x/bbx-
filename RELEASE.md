<!-- RELEASE RUNNER: pushing a v* tag creates the GitHub Release from this file with no files attached; GitHub adds the source archive. Nothing is built, signed or notarized. This comment is not rendered in the published notes. -->
# BBX v0.6.1

**An office of AI agents on your own computer, with the subscriptions you already have.**

---

## What's new in 0.6.1

- **A new name.** The app, its icon, its windows and its data folder are now BBX.
- **Nothing locked.** The leftover plan and sponsor code is gone. Every feature is included.
- **Guides that match the app.** SPEC, HIVE and DESIGN were rewritten from the code.
- **A workflow for features.** WORKFLOW.md lists what to do before and after each change.

BBX is based on Munder Difflin 0.6.1 by Chaitanya Giri and its contributors, under the MIT licence.
What changed in earlier versions is in [CHANGELOG.md](https://github.com/RoniN-0x/bbx-/blob/main/CHANGELOG.md).

## Build it

You need Node 22, your system's build tools and at least one engine CLI that is signed in.

```bash
git clone https://github.com/RoniN-0x/bbx-.git
cd bbx-
npm install
npm run dev        # run it
npm run dist       # or make an installable app
```

The pixel art is *Modern Interiors* by [LimeZu](https://limezu.itch.io/), under its own licence.
