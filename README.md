# AUR Sentinel

A visual auditor for AUR packages: it checks a package against patterns from documented AUR malware incidents **before** you build or install it.

## Requirements 🚨

AUR Sentinel assumes you already run Arch Linux (or a distro compatible with AUR packages) and use yay. It was designed mainly for Arch with KDE Plasma, but works in other environments as long as the dependencies are installed.

Dependencies:

- Arch Linux or another `pacman`-based system
- `git`
- `base-devel`
- `makepkg`
- `pacman`
- `bsdtar`
- `file`
- Qt/KDE libraries as required by the package

AUR Sentinel **does not replace pacman or makepkg, and it is not a traditional AUR helper**. It is a visual tool to audit AUR packages before installing them.

## How to use ❓

Download the latest `.pacman` package from the [releases page](https://github.com/Kxinha/Aur-Sentinel/releases) and install it: 🚀

```bash
sudo pacman -U aursentinel-*.pacman
```

The standard Arch package format is also available:

```bash
sudo pacman -U aursentinel-*.pkg.tar.zst
```

Then open it from the KDE menu or from a terminal:

```bash
aursentinel
```

### Updating

Aur Sentinel looks for a new version once a day (Help menu to turn it off). When there is one, **Update to X** appears in the toolbar: one click downloads it, checks its SHA256, installs it with pacman and restarts the app.

## Why it exists ❓

As more people use Arch Linux, AUR usage grows too. The AUR is one of Arch's greatest strengths, but it demands care: packages are maintained by the community and users are expected to review what will run before installing.

AUR Sentinel helps Arch users use the AUR with more clarity, less fear and more control. The point is not to scare anyone or claim every AUR package is dangerous; it is to show, visually and simply, whether a package has patterns similar to documented AUR incidents.

It doesn't try to replace technical knowledge. It organizes the first pass of the review so you can clearly see what is going on before running `makepkg`.

## What can it do ❓

From the home screen you search for AUR packages, pick one and start a visual audit. Before allowing any installation, the audit:

* clones the package's AUR repository into your Downloads folder
* lists the package's tracked files
* shows the latest commits
* shows the diff of the latest commit
* analyzes the PKGBUILD
* looks for patterns matching documented AUR incidents
* detects suspicious use of `.install`
* detects commands such as `curl`, `wget`, `npm`, `bun`, `node`, `systemctl`, `setcap`, `dkms` and other sensitive patterns
* stops before `makepkg` if anything matches known incidents
* validates sources and checksums
* builds the package without installing it
* inspects the final package
* checks for an `Install Script`
* checks sensitive paths such as systemd, udev, polkit, sudoers, cron and kernel modules
* checks setuid, setgid and Linux capabilities
* produces a full report you can copy and send to an AI for analysis

The result is shown plainly:

* 🟢 **OK — safe to install**
* 🔴 **UNSAFE — manual review required**
* 🟡 **Audit error**

## What does it protect against ❓

It focuses on patterns used in documented AUR incidents, such as:

* **2018**: AUR packages with remote execution via `curl | bash` and downloads of external scripts
* **2025**: packages like `librewolf-fix-bin`, `firefox-patch-bin` and `zen-browser-patched-bin`, tied to remote scripts / RATs
* **2026**: campaigns adopting orphaned packages and abusing `npm`, `atomic-lockfile`, `lockfile-js` and `js-digest`
* **2026**: a new wave using `bun`, `execa`, `commander` and similar patterns

It also checks sensitive elements such as:

* `.install` files and install hooks
* `systemd`, `udev`, `polkit`, `sudoers`
* `dkms`, `setcap`
* `Install Script`
* setuid/setgid and Linux capabilities
* sensitive paths in the final package

## How it checks ❓

AUR Sentinel is **fail-closed**: if anything sensitive is found, it stops before running `makepkg`.

1. you search for an AUR package
2. the package is cloned into Downloads
3. the repository files are analyzed
4. recent commits are shown
5. the latest diff is inspected
6. the PKGBUILD is analyzed
7. sensitive patterns are searched for
8. if anything is found, the audit is blocked
9. if nothing is found, sources are validated
10. the package is built without installing
11. the final package is inspected
12. the result is shown clearly

## What "OK — safe to install" means ❓

The package passed the filter against patterns used in known AUR incidents:

* no sensitive pattern in the tracked files
* no sensitive file in the AUR repository
* sources/checksums validated
* the package built without being installed
* the final package was found
* the final package has no `Install Script`
* it installs nothing into sensitive paths
* it has no setuid/setgid files
* it has no Linux capabilities

This is not a full audit of the upstream code, but a practical check against known AUR attack vectors.

## What "UNSAFE — manual review required" means ❓

Something matching documented AUR incidents was found, for example:

* `curl` or `wget`
* `npm`, `bun`, `node`, `npx`, `pnpm` or `yarn`
* `.install` files
* `systemctl` or `setcap`
* files installed into sensitive paths
* `sudoers`, `polkit`, `udev`, `dkms`
* `SKIP` in checksums
* commands like `bash -c`, `sh -c`, `eval`, `base64`
* setuid/setgid files
* capabilities in the final package

It does not automatically mean the package is malware. It means it needs manual review before installing.

## Copy for AI 🤖

**Copy for AI** generates a technical Markdown report with:

* package name, audit date and time, working directory
* final status and the reason for the decision
* patterns and sensitive files found
* recent history and the diff of the latest commit
* PKGBUILD summary
* output of `makepkg --verifysource` and `makepkg -sr`
* final package metadata and the files it would install
* final checks and conclusion

You can paste it into an AI or send it to someone more experienced.

## Why Arch ❓

Arch stands for freedom, control and learning. The AUR is a key part of that ecosystem, and it also demands responsibility. AUR Sentinel lowers the barrier and helps people use the AUR more consciously.

It never takes control away from you: it shows what is analyzed, where the package was downloaded, which commands would run and why a package was approved or blocked.

## What it does not do ❓

AUR Sentinel does not promise absolute security. It does not guarantee that:

* the upstream code is 100% safe
* there is no sophisticated backdoor in the source code
* the upstream maintainer will never be compromised
* every approved AUR package is perfect
* every future attack will be detected automatically

What it does is block patterns matching known AUR incidents and give you a clear first analysis before installing.

## Philosophy 🛡️

**The AUR doesn't have to be used in the dark.**

* simple for beginners
* clear for intermediate users
* useful for anyone who wants to review packages quickly
* conservative when it finds dangerous patterns
* transparent about what was analyzed

Green means good to go, red means review it, and an error means the audit itself failed.

## License

[GPL-3.0-or-later](LICENSE). Copyright (C) 2026 Kxinha.

You can use, change and share this project. If you share it, changed or not, the source code has to stay open under the same license, and the credit to Kxinha with the link to this repository has to stay. That credit is an additional term under section 7(b) of the GPL, written at the end of [LICENSE](LICENSE).
