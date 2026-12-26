# 🚀 Publishing to GitHub with the GitHub CLI (gh)

![GitHub CLI](https://img.shields.io/badge/GitHub%20CLI-gh-181717?logo=github&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)
[![Last updated](https://img.shields.io/github/last-commit/ImmuneMoon/Publishing-to-GitHub-with-gh?label=updated)](https://github.com/ImmuneMoon/Publishing-to-GitHub-with-gh/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](LICENSE)

**📄 [Download the PDF](Publishing-to-GitHub-with-gh.pdf)**

## 📖 Overview
**Publishing to GitHub with the GitHub CLI (gh)** shows how to put a folder on your PC online as a GitHub repository, entirely from the terminal, and how to check that what's on GitHub really matches what you pushed. It covers:
- installing `gh` and signing in;
- committing under the right name, with GitHub's private noreply email address;
- turning a local folder into a new public repository in one command, with a description and topics;
- keeping passwords and API keys out of your repository, what to do first if one leaks, and how a "public" Google API key became a secret in 2026;
- checking what's live, without being fooled by GitHub's cache;
- publishing releases with downloadable files;
- deleting a repository safely;
- the problems people hit most: "detected dubious ownership", line-ending warnings, and PDFs that break after pushing.

A Sources section links to the GitHub CLI manual, Git's documentation, GitHub Docs and the Gitleaks documentation for each step.

## ⚠️ Important Notes
* **Check for secrets before your first push.** Anything you push to a public repository can be copied within minutes, and deleting it later doesn't undo that. Use a `.gitignore`, and if a key does leak, replace it first (Section 6).
* **Use your noreply email address** if you don't want your personal email in every commit (Section 4).
* **Deleting a repository is permanent.** Archiving is usually the better choice (Section 10).
* **Never trust every folder to get rid of the "dubious ownership" error.** Trust the one folder you need (Section 11).
* **Mark PDFs and other binary files as binary** in `.gitattributes`, or Git may damage them (Section 12).
* **Only publish what you have the right to share.** Other people's documents, images, code and fonts stay under their licenses. Add a `LICENSE` file to say how others may use your own work.

## 🚀 How to Use
Download the PDF above, or read on below. To publish your first repository, work through Sections 2 to 8 in order. Sections 9 and 10 cover releases and deleting, and Sections 11 and 12 cover the errors you're most likely to meet.

This guide works alongside these others:
* [CLI Cheat Sheet](https://github.com/ImmuneMoon/CLI-Cheat-Sheet) - Installing Git with winget, and everyday Git commands such as `status`, `add`, `commit`, `pull` and `push`.
* [Connecting a Custom Domain to Firebase App Hosting](https://github.com/ImmuneMoon/Connecting-a-Custom-Domain-to-Firebase-App-Hosting) - GitHub Desktop, signing in to `gh`, and keeping secrets out of Git with `.gitignore`.
* [Packaging Windows Apps with PyInstaller and Inno Setup](https://github.com/ImmuneMoon/Packaging-Windows-Apps-PyInstaller-Inno-Setup) - Building the installers and zips you publish as releases.
* [Hosting App Releases on Your Own Domain with Cloudflare R2](https://github.com/ImmuneMoon/Hosting-App-Releases-on-Your-Own-Domain) - Moving releases off GitHub to your own domain, for example before making the repository private.
* [Web Developer Careers, Portfolio and Freelancing](https://github.com/ImmuneMoon/Web-Developer-Careers-Portfolio-and-Freelancing#33-the-github-profile) - Making your GitHub profile and pinned repositories work as a portfolio.
* [Open Source and Developer Communities](https://github.com/ImmuneMoon/Open-Source-and-Developer-Communities#6-your-first-contribution-step-by-step) - Forks and pull requests, for contributing to someone else's repository.
* [PDF and Document Tools](https://github.com/ImmuneMoon/PDF-and-Document-Tools) - Building the PDFs you might publish, such as a guide's downloadable copy.

---

<!-- guide:start -->

Throughout, replace:

| Placeholder | With |
|---|---|
| `<owner>` | your GitHub username, or an organization you belong to |
| `<repo>` | the repository's name, such as `My-Guide` |
| `<your-folder>` | the folder on your PC you're publishing |
| `<your-name>` | the name you want shown on your commits |

## Contents

1. [Git and gh: What Each One Does](#1-git-and-gh-what-each-one-does)
2. [Install the GitHub CLI](#2-install-the-github-cli)
3. [Sign In](#3-sign-in)
4. [Commit Under the Right Name and Email](#4-commit-under-the-right-name-and-email)
5. [Publish a Local Folder as a New Repository](#5-publish-a-local-folder-as-a-new-repository)
6. [Keep Secrets Out of Your Repository](#6-keep-secrets-out-of-your-repository)
7. [Add a Description and Topics](#7-add-a-description-and-topics)
8. [Check What's Live](#8-check-whats-live)
9. [Create a Release](#9-create-a-release)
10. [Delete a Repository](#10-delete-a-repository)
11. [Fix Dubious Ownership Errors](#11-fix-dubious-ownership-errors)
12. [Line Endings, PDFs and Binary Files](#12-line-endings-pdfs-and-binary-files)
13. [Troubleshooting](#13-troubleshooting)
14. [Sources](#14-sources)

---

## 1. Git and gh: What Each One Does

| Tool | What it does |
|---|---|
| **Git** (`git`) | Tracks changes to your files on your PC, as commits, and sends them to GitHub with `push`. It works with any Git host. |
| **GitHub CLI** (`gh`) | Talks to GitHub itself: creating and deleting repositories, setting descriptions and topics, making releases. It uses Git for the pushing. |

You need both. If Git isn't installed yet, the [CLI Cheat Sheet](https://github.com/ImmuneMoon/CLI-Cheat-Sheet) shows the winget command, and covers the everyday Git commands this guide doesn't repeat.

---

## 2. Install the GitHub CLI

1. In PowerShell, run:
   ```powershell
   winget install --id GitHub.cli --source winget
   ```
   To open PowerShell: press the **Windows key**, type `powershell`, and press **Enter**. `winget install` downloads and installs a program; `--id GitHub.cli` names the exact package, and `--source winget` takes it from winget's own catalog.
   - **First time using winget,** it may ask `Do you agree to all the source agreements terms?`: `Y` and **Enter** accepts the package sources' terms and carries on, `N` stops.
   - Windows may ask **Do you want to allow this app to make changes to your device?** (unsure, it depends on the install): **Yes** lets it finish, **No** cancels.
   - **Went well:** `Successfully installed`.
   - **`No package found matching input criteria.`:** the ID is mistyped. Copy it from the command above.
   - **The window** can be closed once it says `Successfully installed`; step 2 needs a new one anyway.
2. **Open a new terminal window.** The installer changes your PATH, and in Windows Terminal a new tab isn't enough. It has to be a new window.
3. Check it worked:
   ```powershell
   gh --version
   ```
   This prints the installed version.
   - **Went well:** a line starting `gh version` with a number and date, then a link to that version's release page.
   - **`The term 'gh' is not recognized`:** this window was opened before the install finished. Close it, and open a new PowerShell window (Windows key, `powershell`, **Enter**).
   - **The window:** keep it open for Section 3.

To update it later, run `winget upgrade --id GitHub.cli --source winget` (`upgrade` installs a newer version if there is one; it prints `Successfully installed` when done, or that no newer version was found). You can also download an `.msi` installer from the [GitHub CLI releases page](https://github.com/cli/cli/releases/latest).

**macOS:** `brew install gh`. **Linux:** see the [installation instructions](https://github.com/cli/cli#installation) for your distribution's package.

---

## 3. Sign In

Run `gh auth login` and answer its questions. [Section 12 of the custom-domain guide](https://github.com/ImmuneMoon/Connecting-a-Custom-Domain-to-Firebase-App-Hosting#12-signing-in-the-github-command-line) walks through each answer. The important one here is **Authenticate Git with your GitHub credentials? Yes**, which lets `git push` use the same sign-in.

Run it in PowerShell (press the **Windows key**, type `powershell`, and press **Enter**). Move between answers with the arrow keys and press **Enter** to choose. The questions, in order:

1. **Where do you use GitHub?** **GitHub.com** (the public GitHub, not a company's own GitHub server).
2. **Preferred protocol?** **HTTPS** (how Git talks to GitHub; it needs no SSH key).
3. **Authenticate Git with your GitHub credentials?** **Yes** (Git then uses this sign-in when you push, without asking for a password).
4. **How would you like to authenticate?** **Login with a web browser** (rather than pasting a token).

It then shows a one-time code (like `ABCD-1234`) and asks you to press **Enter** to open GitHub in your browser. In the browser, sign in to GitHub if asked, paste or type the code, and click **Authorize** on the page that follows. Then switch back to PowerShell.

- **Went well:** a line saying authentication is complete, and one saying you're logged in as your GitHub username.
- **The browser didn't open:** open it yourself, type `github.com/login/device` in the address bar, press **Enter**, and type the code.
- **The window** can be closed afterwards: the sign-in is kept.

Then check it:

```powershell
gh auth status
```

It shows which account you're signed in as, how Git is set to connect, and the token's **scopes** (what it's allowed to do). The minimum set is `repo`, `read:org` and `gist`, which is enough for everything here except deleting (Section 10).

- **Went well:** `Logged in to github.com account` and your username, then `Git operations protocol: https`, a `Token:` line with most of it hidden as `*`, and `Token scopes:`.
- **`You are not logged into any GitHub hosts.`:** run `gh auth login` again.
- **The window** can be closed afterwards.

---

## 4. Commit Under the Right Name and Email

Every commit records a name and an email address, and on a public repository anyone can read them. Set them **before** your first commit.

GitHub gives every account a private **noreply** address, so you don't have to publish your real one:

1. On GitHub, click your profile picture ▸ **Settings** ▸ **Emails** (under **Access**).
   To get there: open your web browser, click in the address bar at the top, type `github.com`, and press **Enter**. Click **Sign in** at the top right and sign in. Your profile picture is at the top right of the page; **Settings** is in the menu it opens, and **Emails** is in the list on the left.
2. Tick **Keep my email addresses private**. The text under it shows your noreply address.
3. Also tick **Block command line pushes that expose my email**. GitHub then refuses any push whose commits use your private address.

The address looks like this:

```
<id>+<username>@users.noreply.github.com
```

`<id>` is your account's number. If you can't find it on the page, `gh` can tell you:

```powershell
gh api user --jq ".id"
```

Switch back to PowerShell to run it. `gh api user` asks GitHub for your account's details, and `--jq ".id"` picks out just the number.

- **Went well:** a single number, such as `12345678`.
- **An error about logging in:** sign in first (Section 3).

Accounts that turned on **Keep my email addresses private** before 18 July 2017 may have the older form, `<username>@users.noreply.github.com`.

Now tell Git, for every repository on this PC:

```powershell
git config --global user.name "<your-name>"
git config --global user.email "<id>+<username>@users.noreply.github.com"
```

For one repository only, run the same commands inside its folder without `--global`. Check what Git will use with `git config user.email`.

`git config --global` saves a setting for every repository on this PC. Put your name and noreply address inside the quotes, in place of the placeholders.

- **Went well:** no output from the two `git config --global` lines. `git config user.email` then prints your noreply address.
- **`The term 'git' is not recognized`:** Git isn't installed (Section 1), or this window opened before it was. Install it, then open a new PowerShell window.
- **The window** can be closed afterwards: the settings are saved.

> **Committed with the wrong details?** If you haven't pushed yet, fix the last commit with `git commit --amend --reset-author --no-edit`. Commits already pushed to a public repository are best left alone, unless the repository is brand new and nobody else has a copy.

---

## 5. Publish a Local Folder as a New Repository

1. Open PowerShell in the folder:
   ```powershell
   cd <your-folder>
   ```
   The easiest way: in File Explorer, open the folder, click in the address bar at the top, type `powershell`, and press **Enter**. A PowerShell window opens already in that folder. Otherwise, `cd` moves an open window into the folder: type its full path in place of `<your-folder>`. Use this one window for every step below.
2. Before anything else, create a **`.gitignore`** (a text file in the folder's top level; Section 6.1 shows how to save it from Notepad) listing what must never be published: passwords, API keys, `.env` files, build output. Section 6 shows what to list and how to check it. The [custom-domain guide](https://github.com/ImmuneMoon/Connecting-a-Custom-Domain-to-Firebase-App-Hosting) covers this for web projects. If the folder has PDFs or images, add the `.gitattributes` from Section 12 now too.
3. Turn the folder into a Git repository, with `main` as its branch:
   ```powershell
   git init -b main
   ```
   Without `-b main`, Git names the first branch `master` (until Git 3.0), unless you've changed its `init.defaultBranch` setting.
   - **Went well:** `Initialized empty Git repository in` and your folder's path, ending in `.git/`.
   - **`Reinitialized existing Git repository`:** the folder was already a Git repository. Nothing was lost; carry on.
4. Stage everything, then **read the list** before committing. Anything secret here is about to go public:
   ```powershell
   git add .
   git status
   ```
   `git add .` stages every file in this folder and below (`.` means "here"), except those `.gitignore` lists. `git status` shows what's staged.
   - **Went well:** `On branch main`, `No commits yet`, then `Changes to be committed:` and a `new file:` line for each file. Check no `.env`, key or password file is in it.
   - **A secret file is in the list:** add it to `.gitignore`, then run `git rm --cached` and the file's name to unstage it (Section 6.1), and run `git status` again.
   - **`LF will be replaced by CRLF` warnings:** harmless (Section 12.1).
5. Make the first commit:
   ```powershell
   git commit -m "First version"
   ```
   This saves the staged files as the first commit; `-m` gives its message.
   - **Went well:** `[main (root-commit)` and a short ID, then `First version` and a count of files changed.
   - **`Author identity unknown`:** your name and email aren't set. Set them (Section 4), and run the commit again.
6. Create the repository on GitHub and push to it, in one command:
   ```powershell
   gh repo create <owner>/<repo> --public --source=. --remote=origin --push `
     --description "A short description of the project"
   ```
   Paste both lines together. The options are explained in the table below.
   - **Went well:** `Created repository <owner>/<repo> on GitHub` with its web address, then `Added remote` and `Pushed commits to`. Open that address in your browser to see it on GitHub.
   - **`Name already exists on this account`:** pick another name, or see Section 13.
   - **A push blocked because it contains a secret:** see Section 6.
   - **The window:** keep it open until the prompt comes back. Closing it can stop the push partway. Then it can be closed.

| Option | What it does |
|---|---|
| `<owner>/<repo>` | The new repository's name. Leave out `<owner>/` to use your own account. |
| `--public` | Anyone can see it. Use `--private` for a private one. |
| `--source=.` | Uses the folder you're in (`.`) as the repository's contents. |
| `--remote=origin` | Names the link to GitHub `origin`, the usual name. |
| `--push` | Pushes your commits straight away. |
| `--description` | The one-line summary shown at the top of the repository page. |

The backtick (`` ` ``) at the end of the first line continues the command on the next line in PowerShell. In Bash, use `\` instead.

---

## 6. Keep Secrets Out of Your Repository

A **secret** is anything that lets someone act as you or your app: passwords, API keys, access tokens, private keys (such as `.pem` files or SSH keys), database connection strings, and the `.env` files that hold them. Keys pushed to public repositories are found and misused quickly, so the aim is to never commit them at all. Even a key that was safe to publish when you published it can become a secret later, as the Google API key case in Section 6.4 shows. The steps below follow GitHub's and Git's documentation.

### 6.1 Keep secrets in a `.env` file, and ignore it

1. Put secrets in a `.env` file (or your tool's equivalent), never in your code.
2. Add these lines to `.gitignore` **before** your first `git add`:
   ```
   # Secrets
   .env
   .env.*
   !.env.example
   *.pem
   *.key
   ```
   The `!` line makes an exception, so the example file below can still be committed.
   To add them: if the folder has a `.gitignore`, right-click it in File Explorer, choose **Open with**, then **Notepad**, paste the lines at the end, and save with **Ctrl+S**. If not, open Notepad (press the **Windows key**, type `notepad`, press **Enter**), paste the lines, choose **File** ▸ **Save as**, open your project folder, set **Save as type** to **All files (\*.\*)** so Notepad doesn't add `.txt`, type `.gitignore` as the **File name**, and click **Save**.
3. Commit a **`.env.example`** that lists the names your project needs, with placeholder values, so others know what to set:
   ```
   API_KEY=<your-api-key>
   ```
   Save it from Notepad the same way, as `.env.example`. Keep the placeholder: never put a real key in this file.
4. Check that Git really ignores the file:
   ```powershell
   git check-ignore -v .env
   ```
   It prints the `.gitignore` rule that matches. If it prints nothing, the file isn't ignored.
   - **Went well:** a line such as `.gitignore:2:.env` followed by `.env`: the file, the line number and the rule that matched.
   - **Nothing printed:** check the `.env` line is in `.gitignore`, that the file is saved, and that it isn't named `.gitignore.txt`.

**`.gitignore` doesn't affect files Git already tracks.** If `.env` was committed before you ignored it, stop tracking it. This keeps the file on your PC:

```powershell
git rm --cached .env
git commit -m "Stop tracking .env"
```

`git rm --cached` removes the file from Git only (`--cached`), not from your folder. The commit records that.

- **Went well:** `rm '.env'`, then the commit's summary with `1 file changed`.
- **`did not match any files`:** Git wasn't tracking `.env`, so there's nothing to do.

That only removes it from future commits. Its contents are still in the history, so if it was ever pushed, follow Section 6.3.

### 6.2 Check before you push

1. **Read the `git status` list** before every commit (Section 5).
2. **Scan with Gitleaks,** a free, open-source (MIT) secret scanner. Install it with winget (macOS: `brew install gitleaks`):
   ```powershell
   winget install --id Gitleaks.Gitleaks --source winget
   ```
   This installs Gitleaks the same way as `gh` in Section 2. **Went well:** `Successfully installed`. If `gitleaks` is then not recognized, open a new PowerShell window in the repository's folder.
3. Inside the repository, scan every commit, then the files you haven't committed yet:
   ```powershell
   gitleaks git -v --redact
   gitleaks dir -v --redact
   ```
   Run them in PowerShell in the repository's folder. `gitleaks git` scans the commit history, `gitleaks dir` scans the files in the folder, and `-v` (verbose) prints each finding.
   - **Went well:** a few lines ending with `no leaks found`.
   - **`leaks found:`** and a number: each finding above it names the file and line. Take the secret out, and if it was ever pushed, follow Section 6.3.
   - **The window** can be closed afterwards.

   Each finding shows the file, line and commit. `--redact` hides the secret itself in the output, which helps if you're sharing your screen. Older guides use `gitleaks detect` and `gitleaks protect`, which version 8.19 deprecated in favor of `git` and `dir`.

GitHub also checks for you, but only in some places:

| Feature | What it does | On by default? |
|---|---|---|
| **Push protection for users** | Blocks a push to a **public** repository if it contains a secret in a format GitHub recognizes, such as a known provider's API key | Yes, for your personal account |
| **Secret scanning** | Scans the whole history of every branch for known secret formats. When it finds a key from a partner service, GitHub tells that provider | Yes, free, on **public** repositories |
| **Private repositories** | Not scanned on an ordinary personal account. Organizations on GitHub Team or Enterprise Cloud can add scanning with the paid **GitHub Secret Protection** | No |

GitHub's checks only recognize known formats, and you can choose to bypass a block, so don't treat them as your only check. For private repositories, your own scan is the main one.

### 6.3 If a secret gets pushed

1. **Revoke or rotate the secret first,** at the service that issued it: create a new key and delete the old one. GitHub's documentation puts this first, because once the old key stops working, the leak can't be used. Assume it's been copied, even if the repository was public for only a few minutes.
2. **Don't rely on deleting it.** Deleting the file, or committing a version without the line, leaves the secret in the earlier commits, where anyone can still read it.
3. **Put the new key where it's used,** such as your `.env` file or your hosting provider's settings.
   - **If the service shows the new key only once,** leave that page open in its own tab, and do step 3 in a **new browser tab** (**Ctrl+T**) or your editor until the new key is in place and working.
4. **Clean the history only if you need to.** GitHub's guide [Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) uses the separate `git filter-repo` tool. Rewriting history changes commit IDs and needs a force push, and it can't reach forks or other people's clones. Once the key is rotated, you may not need it at all.
5. **Close the tabs and files that showed the key,** once the new key works where it's used.

### 6.4 When a "public" key stops being safe: Google API keys and Gemini

Some keys are meant to be seen. A website that shows a Google map, or uses Firebase, ships its Google API key in the page's code, and Firebase's documentation says keys restricted to Firebase services don't need to be treated as secrets. Mattjay (Cybersecurity Guy) covers, in a short video, what happened when that stopped being true. It's based on real, published research:

* **February 25, 2026:** Truffle Security published research by Joe Leon showing that turning on the **Gemini API** (listed as the Generative Language API) in a Google Cloud project quietly gave the project's existing API keys access to Gemini too, with no warning. New keys were **unrestricted** by default, so they worked with every API turned on in the project.
* **What that exposed:** anyone holding a key that had been published for Maps or Firebase could call Gemini as that project, reading files and cached content the project had uploaded to it, and running up its bill.
* **How widespread:** scanning a public web archive from November 2025, the researchers found **2,863** live keys that worked with Gemini, including one on a public Google product site.
* **Disclosure:** they reported it to Google on November 21, 2025. Google first called it intended behavior, then reclassified it as a bug, and the 90-day disclosure window ended on February 19, 2026, before the root cause was fixed.
* **What changed since:** on **June 19, 2026**, the Gemini API stopped accepting requests from unrestricted keys. Keys made in Google AI Studio are limited to Gemini by default, and Google's Gemini documentation describes blocking leaked keys it detects. Firebase's documentation now warns never to allow the Gemini API on a publicly accessible key.

The lesson for any project: **a key is only as safe as everything it can reach, and that can change after you publish it.** So:

1. **Give every key the narrowest restrictions it can have.** In the Google Cloud console, open **APIs & Services** ▸ **Credentials**. To get there: open your web browser, click in the address bar, type `console.cloud.google.com`, press **Enter**, and sign in with your Google account. Choose your project with the project picker at the top of the page, then open the menu (☰) at the top left and choose **APIs & Services** ▸ **Credentials**. Each key is listed by the name it was given; click that name to change its restrictions. A warning icon next to a key means it's unrestricted. Under **API restrictions**, allow only the APIs that key needs, and for a key used in a web page, add a **Websites** (HTTP referrer) restriction too.
2. **Use separate keys for separate jobs,** such as one for the map on your site and a different, never-published one for anything server-side.
3. **Check which APIs each project has turned on,** under **APIs & Services** ▸ **Enabled APIs & services**, especially after adding an AI feature.
4. **If an unrestricted key has ever been public, rotate it:** create a new, restricted key, put it where it's used, then delete the old one, as in Section 6.3. On the **Credentials** page, click **+ Create credentials** ▸ **API key** for the new one, and restrict it as in step 1. To delete the old one, click its name, then **Delete** at the top of its page, and confirm (unsure of the exact labels). Once deleted, the old key stops working everywhere, so only do it after the new key is in place.
5. **Keep server-side keys out of browsers entirely.** Google's Gemini documentation says not to put Gemini keys in web or mobile app code, and to call the API from your own server instead.

---

## 7. Add a Description and Topics

**Topics** are the tags shown under a repository's description. They help people find it in GitHub's search.

```powershell
gh repo edit <owner>/<repo> --add-topic windows,guide,powershell
```

Run it in PowerShell (any folder will do, since the repository is named). `--add-topic` takes the topics separated by commas, with no spaces.

- **Went well:** the prompt comes back with no error. The topics then show under the description on the repository's page on GitHub.
- **An error naming a topic:** it breaks the rules below. Fix it, and run the command again.
- **The window** can be closed afterwards.

- Topics use lowercase letters, numbers and hyphens, up to 50 characters each.
- A repository can have up to 20.
- Remove one with `--remove-topic <topic>`.

To change the description later:

```powershell
gh repo edit <owner>/<repo> --description "A better description"
```

---

## 8. Check What's Live

`git push` saying it succeeded is a good sign, but it's worth checking GitHub really has what you meant to publish, especially for files that Git can change on the way (Section 12).

### 8.1 The repository page

```powershell
gh repo view <owner>/<repo>
```

This prints the description and README as GitHub has them. Add `--web` to open the page in your browser.

- **Went well:** the repository's name and description, then the README's text.
- **`Could not resolve to a Repository`:** the name is mistyped, or it's private and you're signed in as another account (`gh auth status`, Section 3).

### 8.2 The latest commit

Compare the commit on your PC with the one on GitHub:

```powershell
git rev-parse HEAD
git ls-remote origin refs/heads/main
```

Both print a long commit ID (a **SHA**). If they match, GitHub has exactly your latest commit.

Run them in PowerShell in your project folder. `git rev-parse HEAD` prints your latest commit's ID, and `git ls-remote origin refs/heads/main` asks GitHub (`origin`) for its `main` branch's ID. The second line shows the ID, then `refs/heads/main`.

- **The IDs differ:** push your latest commit with `git push`, and check again.
- **The second command prints nothing:** GitHub has no `main` branch yet. Push first (Section 5).

### 8.3 A single file

You can open any file's raw contents at:

```
https://raw.githubusercontent.com/<owner>/<repo>/<commit-sha>/<file>
```

**Use the commit SHA, not the branch name.** An address like `.../<repo>/main/README.md` is cached for up to five minutes, so straight after a push it can still show the old file. An address with the SHA always shows that exact version.

To check a file byte for byte, compare its Git hash on GitHub with your commit's:

```powershell
$sha = git rev-parse HEAD
$url = "https://raw.githubusercontent.com/<owner>/<repo>/$sha/README.md"
Invoke-WebRequest $url -OutFile "$env:TEMP\live-README.md"
git hash-object --no-filters "$env:TEMP\live-README.md"
git rev-parse HEAD:README.md
```

Paste all five lines into PowerShell in your project folder, with your own `<owner>` and `<repo>`. The first line stores your latest commit's ID in `$sha`, the second builds the raw address from it, `Invoke-WebRequest` downloads that file to your temporary folder (`$env:TEMP`), and the two `git` lines print the Git hash of the downloaded copy and of your commit's copy.

- **Windows PowerShell may show a security warning** before downloading, asking whether to continue (unsure, it depends on your updates). The file is only saved, not run, so `Y` and **Enter** carries on.
- **`(404) Not Found`:** the owner, repository or file name is wrong, or the repository is private (use the `gh api` command below instead).
- **The window** can be closed afterwards.

The last two lines should print the same ID. This compares what Git stored, so it isn't thrown off by Windows line endings in your working copy, as comparing the file on your disk with `Get-FileHash` can be.

For a **private** repository, raw addresses need you to be signed in. Ask the API for the file's hash instead:

```powershell
gh api "repos/<owner>/<repo>/contents/README.md?ref=$sha" --jq ".sha"
```

Run it in the same window, after the `$sha = git rev-parse HEAD` line above. It prints GitHub's hash of the file at that commit, which should match `git rev-parse HEAD:README.md`.

---

## 9. Create a Release

A **release** is a named version of your project, with notes and downloadable files (such as an installer or a zip), on the repository's **Releases** page.

```powershell
gh release create v1.0.0 MyApp-Setup-1.0.0.exe MyApp-1.0.0.zip `
  --title "Version 1.0.0" --notes "First public release."
```

- **`v1.0.0`** is the tag. If it doesn't exist yet, GitHub creates it from the latest commit on your default branch. Use `--target <branch>` to tag a different branch.
- **The files** after the tag are uploaded as downloads. Each must be under 2 GiB. To give one a friendlier label, add it after `#`, such as `"MyApp-1.0.0.zip#Portable version"`.
- **`--notes-file <file>`** reads longer notes from a file. **`--generate-notes`** writes them from your commits and pull requests.
- **`--draft`** saves it without publishing, so you can check it on GitHub first. To publish it afterwards, open the address it prints in your browser, click the edit button for the release (unsure of its label), and click **Publish release**. **`--prerelease`** marks it as a test version.

Run it in PowerShell in your project folder (in File Explorer, open the folder, click in the address bar at the top, type `powershell`, and press **Enter**), with the files to upload in that folder or named with their path. Paste both lines together: the backtick (`` ` ``) continues the command on the next line.

- **Went well:** it uploads the files, then prints the release's web address, ending in `/releases/tag/v1.0.0`. Open it in your browser to see the release on GitHub.
- **An error that a file can't be found:** the file name or path is wrong. Check it in File Explorer.
- **The window:** keep it open until the address prints. Closing it stops the upload. Then it can be closed.

Afterwards:

```powershell
gh release list
gh release upload v1.0.0 extra-file.zip
```

`gh release upload --clobber` replaces a file with the same name, but if the upload fails, the old file is already gone.

`gh release list` shows the repository's releases, one per line, with its title, tag and date; the newest is marked `Latest`. `gh release upload` adds another file to the release with that tag. Run both in the project folder; the window can be closed once the prompt comes back.

To build the files to release, see [Packaging Windows Apps with PyInstaller and Inno Setup](https://github.com/ImmuneMoon/Packaging-Windows-Apps-PyInstaller-Inno-Setup). Releasing a game? [Learn Game Development](https://github.com/ImmuneMoon/Learn-Game-Development#8-shipping-your-game) covers what to ship and where.

---

## 10. Delete a Repository

**Consider archiving first.** An archived repository becomes read-only, but stays online, and you can undo it:

```powershell
gh repo archive <owner>/<repo>
```

Run it in PowerShell. It asks whether to archive `<owner>/<repo>` (unsure of the exact wording): `y` and **Enter** archives it, anything else stops. **Went well:** a line saying the repository was archived. To undo it, open the repository on GitHub, then **Settings**, and **Unarchive this repository** near the bottom (unsure of the label).

Deleting is permanent. `gh` isn't allowed to delete by default, so you add that permission, delete, then take the permission away again:

1. Add the `delete_repo` scope. A browser window opens to approve it:
   ```powershell
   gh auth refresh -s delete_repo
   ```
   `-s` adds a scope (a permission) to your sign-in. It shows a one-time code and asks you to press **Enter** to open GitHub in your browser, as in Section 3. In the browser, type the code, click **Authorize**, then switch back to PowerShell. **Went well:** a line saying authentication is complete.
2. Delete the repository. Type its full name, so there's no doubt which one:
   ```powershell
   gh repo delete <owner>/<repo>
   ```
   It asks you to confirm. `--yes` skips the question, but only when you name the repository.
   - **The question** asks you to type the repository's full name, `<owner>/<repo>`, to confirm deletion. Typing it exactly and pressing **Enter** deletes it for good; anything else stops.
   - **Went well:** a line saying the repository was deleted.
   - **An error mentioning `delete_repo`:** step 1 didn't finish. Run it again.
3. Remove the scope again, so a mistyped command can't delete anything later:
   ```powershell
   gh auth refresh --remove-scopes delete_repo
   ```
   This takes the delete permission away. It may open the browser again, as in step 1. Check with `gh auth status` that `delete_repo` is no longer in **Token scopes**. The window can be closed afterwards.

Deleting the repository on GitHub doesn't touch the folder on your PC.

---

## 11. Fix Dubious Ownership Errors

You may see this when running Git in a folder you copied from an old Windows install, an external drive, or another user account:

```
fatal: detected dubious ownership in repository at 'D:/Projects/<repo>'
'D:/Projects/<repo>' is owned by:
	<old account>
but the current user is:
	<your account>
To add an exception for this directory, call:

	git config --global --add safe.directory D:/Projects/<repo>
```

**Why it happens:** Windows records an **owner** for every folder. Copied from an old install, the folder still belongs to the old install's account, which Windows sees as a different user. Git refuses to work in a repository owned by someone else, because a repository's settings can make Git run programs. On a shared PC, another user could plant a repository that runs their commands as you.

**Fix it in one of these ways:**

1. **Trust that one repository** (the usual fix). Use the path from the error, in quotes, with forward slashes:
   ```powershell
   git config --global --add safe.directory "D:/Projects/<repo>"
   ```
   To trust every repository inside a folder you own, end the path with `/*`, such as `"D:/Projects/*"`.
   It prints nothing. **Went well:** the Git command that failed now works. The window can be closed: the setting is saved.
2. **Run a single command without the check,** if you only need to look once (for example to copy your work out):
   ```powershell
   git -c "safe.directory=*" status
   ```
   This applies to that one command only.
3. **Take ownership of the folder** in Explorer, which needs administrator rights: right-click it ▸ **Properties** ▸ **Security** ▸ **Advanced**, then **Change** next to **Owner**, and tick **Replace owner on subcontainers and objects**. Git then needs no exception.
   - **After clicking Change:** in the box that opens, type your Windows account's name under **Enter the object name to select**, click **Check Names** (it underlines the name when found), then **OK**.
   - Tick **Replace owner on subcontainers and objects**, then click **OK**, and **OK** again on **Properties**. Windows may ask for administrator permission (unsure of the wording). For a big folder it takes a while.

> **Don't run `git config --global --add safe.directory "*"`.** It turns the protection off for every folder on your PC, permanently. Git only reads `safe.directory` from your global or system settings, or the command line, so a repository can't trust itself.

---

## 12. Line Endings, PDFs and Binary Files

### 12.1 The LF and CRLF warning

Windows ends lines of text with two characters (**CRLF**). macOS and Linux use one (**LF**). Git usually stores text with LF and, on Windows, gives you CRLF in your folder. So you'll often see:

```
warning: in the working copy of 'README.md', LF will be replaced by CRLF
the next time Git touches it
```

This is a notice, not an error. Your file is fine, and what's stored on GitHub uses LF. To make every PC handle line endings the same way, settle it in the repository with a `.gitattributes` file (below).

### 12.2 Why PDFs break

The common `.gitattributes` line `* text=auto` tells Git to **guess** whether each file is text. If Git guesses that a PDF is text, it converts its line-ending bytes, and the PDF can be damaged on GitHub, or for anyone who downloads the repository. The same can happen to other binary files.

Tell Git which files are binary, so it never converts them. Save this as `.gitattributes` in the repository's top folder (from Notepad, as for `.gitignore` in Section 6.1, with **Save as type** set to **All files (\*.\*)**):

```
# Let Git detect text files and normalise their line endings
* text=auto

# Never convert these
*.pdf binary
*.png binary
*.jpg binary
*.zip binary
*.exe binary

# Shell scripts must keep LF, even on Windows
*.sh text eol=lf
```

`binary` is Git's shorthand for "not text, don't show diffs, don't try to merge". To make the PDFs in the first place, see [PDF and Document Tools](https://github.com/ImmuneMoon/PDF-and-Document-Tools#4-markdown-to-pdf-with-headless-chrome).

### 12.3 Fixing a repository that already has damaged files

1. Add the `.gitattributes` above.
2. Make sure the copies in your folder are the good originals. Replace any that were damaged.
3. Re-apply the rules to every file Git tracks, then commit:
   ```powershell
   git add --renormalize .
   git add .
   git commit -m "Mark binary files in .gitattributes"
   git push
   ```
   Run them in PowerShell in the repository's folder. `git add --renormalize .` re-applies the `.gitattributes` rules to every tracked file, `git add .` stages the rest, the commit saves it, and `git push` sends it to GitHub.
   - **Went well:** the commit's summary, then `git push` ends with a line like `main -> main`.
   - **`nothing to commit`:** no file needed changing. Skip to step 4.
   - **The window:** keep it open until the push finishes, then it can be closed.
4. Check a PDF arrived intact, with the hash comparison in Section 8.3.

---

## 13. Troubleshooting

| What you see | Why | What to do |
|---|---|---|
| **`gh` is not recognized** | The terminal was opened before installing | Open a new terminal window, not just a tab (Section 2) |
| `gh` says you're **not logged in** | No sign-in yet, or it expired | `gh auth login`, then `gh auth status` (Section 3) |
| `git push` asks for a **password** | Git isn't using `gh`'s sign-in | Run `gh auth login` again and answer **Yes** to authenticating Git |
| Commits show the **wrong name or email** | `user.name` or `user.email` isn't set as you expect | Set them (Section 4). Amend the last commit if it isn't pushed yet |
| Push **rejected for exposing a private email** | Your commits use your real address, and you turned on the block | Set your noreply address, amend the commit, push again (Section 4) |
| `gh repo create` says the **name already exists** | You already have a repository with that name | Pick another name, or delete or rename the old one |
| A push is **blocked because it contains a secret** | Push protection found a key or token in one of your commits | Take the secret out of those commits before pushing and move it to `.env`. If it's a real key, replace it anyway (Section 6) |
| `.env` **still shows in `git status`** after adding it to `.gitignore` | Git was already tracking it | `git rm --cached .env`, then commit (Section 6.1) |
| You **pushed a key or password** | It was in a committed file | Revoke or rotate it first, then clean up (Section 6.3) |
| **`src refspec main does not match any`** | There's no commit yet, or the branch isn't called `main` | Commit first. Check the branch with `git branch` (Section 5) |
| **`fatal: not a git repository`** | You're not in the project folder, or `git init` wasn't run | `cd` to the folder, then `git init -b main` |
| A **raw file shows old contents** | The branch address is cached for a few minutes | Use the commit SHA in the address (Section 8.3) |
| **`detected dubious ownership`** | The folder belongs to another Windows account | Trust that folder with `safe.directory` (Section 11) |
| **`LF will be replaced by CRLF`** | Git is normalizing line endings | Harmless. Add `.gitattributes` for consistency (Section 12.1) |
| A **PDF won't open** after pushing or cloning | Git treated it as text | Mark it `binary` and renormalize (Section 12) |
| `gh repo delete` fails asking for **`delete_repo`** | The token lacks permission to delete | `gh auth refresh -s delete_repo` (Section 10) |
| `gh repo delete --yes` **still asks to confirm** | `--yes` only works when you name the repository | Use `gh repo delete <owner>/<repo> --yes` |
| A release file **won't upload** | It's 2 GiB or larger | Split it, or host it elsewhere (Section 9) |

---

## 14. Sources

**GitHub CLI**
- [Installing gh on Windows](https://github.com/cli/cli/blob/trunk/docs/install_windows.md)
- [GitHub CLI installation (all systems)](https://github.com/cli/cli#installation)
- [`gh auth login`](https://cli.github.com/manual/gh_auth_login)
- [`gh auth status`](https://cli.github.com/manual/gh_auth_status)
- [`gh auth refresh`](https://cli.github.com/manual/gh_auth_refresh)
- [`gh repo create`](https://cli.github.com/manual/gh_repo_create)
- [`gh repo edit`](https://cli.github.com/manual/gh_repo_edit)
- [`gh repo view`](https://cli.github.com/manual/gh_repo_view)
- [`gh repo archive`](https://cli.github.com/manual/gh_repo_archive)
- [`gh repo delete`](https://cli.github.com/manual/gh_repo_delete)
- [`gh release create`](https://cli.github.com/manual/gh_release_create)
- [`gh release upload`](https://cli.github.com/manual/gh_release_upload)

**Git**
- [git init (`-b`)](https://git-scm.com/docs/git-init)
- [git config (`safe.directory`)](https://git-scm.com/docs/git-config#Documentation/git-config.txt-safedirectory)
- [gitattributes (`text=auto`, `binary`, `eol`)](https://git-scm.com/docs/gitattributes)
- [git add (`--renormalize`)](https://git-scm.com/docs/git-add)
- [git commit (`--reset-author`)](https://git-scm.com/docs/git-commit)
- [git hash-object (`--no-filters`)](https://git-scm.com/docs/git-hash-object)
- [git ls-remote](https://git-scm.com/docs/git-ls-remote)
- [git rev-parse (`HEAD:<path>`)](https://git-scm.com/docs/git-rev-parse)
- [gitignore (files already tracked are not affected)](https://git-scm.com/docs/gitignore)
- [git check-ignore (`-v`)](https://git-scm.com/docs/git-check-ignore)
- [git rm (`--cached`)](https://git-scm.com/docs/git-rm)

**GitHub Docs**
- [Setting your commit email address](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address)
- [Email addresses reference (noreply format)](https://docs.github.com/en/account-and-profile/reference/email-addresses-reference)
- [Blocking command line pushes that expose your personal email address](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/blocking-command-line-pushes-that-expose-your-personal-email-address)
- [Classifying your repository with topics](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics)
- [About releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
- [About secret scanning](https://docs.github.com/en/code-security/concepts/secret-security/about-secret-scanning)
- [Push protection (including push protection for users)](https://docs.github.com/en/code-security/concepts/secret-security/push-protection)
- [Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)

**Secret scanning tools**
- [Gitleaks (GitHub repository and usage)](https://github.com/gitleaks/gitleaks)

**Google API keys and Gemini (Section 6.4)**
- [Truffle Security: Google API keys weren't secrets, but then Gemini changed the rules (February 25, 2026)](https://trufflesecurity.com/blog/google-api-keys-werent-secrets-but-then-gemini-changed-the-rules)
- [Google AI Developers Forum: restrict Gemini API keys by June 19 (June 18, 2026)](https://discuss.ai.google.dev/t/action-required-restrict-gemini-api-keys-by-june-19-to-avoid-service-disruption/171786)
- [Google AI Studio: using Gemini API keys](https://aistudio.google.com/docs/api-key)
- [Firebase: learn about using and managing API keys](https://firebase.google.com/docs/projects/api-keys)
- [Google Maps Platform: API security best practices](https://developers.google.com/maps/api-security-best-practices)
- Mattjay (Cybersecurity Guy), "Secrets not so secret", a short Facebook video on Google API keys and Gemini

<!-- guide:end -->

## ☕ Support the Project

If you find this project helpful and want to support further development by Fulllion Creative Works, consider leaving a tip!

* [Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=LCDZX75HR4CLC)
* [Support on Ko-fi](https://ko-fi.com/fulllion)

---
© 2026 Fulllion Creative Works. All rights reserved.
