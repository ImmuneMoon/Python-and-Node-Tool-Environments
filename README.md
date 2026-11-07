# 🧰 Python and Node Tool Environments on Windows

![Windows 11](https://img.shields.io/badge/Windows-11-0078D4?logo=windows&logoColor=white)
![Python 3.15](https://img.shields.io/badge/Python-3.15-3776AB?logo=python&logoColor=white)
![Node.js LTS](https://img.shields.io/badge/Node.js-LTS-5FA04E?logo=nodedotjs&logoColor=white)
[![Last updated](https://img.shields.io/github/last-commit/ImmuneMoon/Python-and-Node-Tool-Environments?label=updated)](https://github.com/ImmuneMoon/Python-and-Node-Tool-Environments/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](LICENSE)

**📄 [Download the PDF](Python-and-Node-Tool-Environments.pdf)**

## 📖 Overview
**Python and Node Tool Environments on Windows** shows how to set up Python and Node.js so that every tool you use gets its own tidy, separate space. It covers:
- installing Python, and fixing the Microsoft Store shortcut that hijacks the `python` command;
- creating a Python virtual environment (venv) for each tool, and running it without activating it;
- installing packages with pip, saving them in `requirements.txt`, and rebuilding or deleting a venv;
- a simple folder layout for personal tools that you can run from anywhere;
- installing Node.js, npm global installs versus `npx`, and running a different Node version for one command.

## ⚠️ Important Notes
* **Never install packages into your main Python.** Give each tool its own venv. It keeps tools from breaking each other, and a venv is easy to delete.
* **Turn off the Microsoft Store "python" shortcut** if typing `python` opens the Store (Section 3).
* **Installing a package runs someone else's code.** Read the [Safer Package Installs guide](https://github.com/ImmuneMoon/Safer-Package-Installs-npm-and-pip) before you add packages.
* **Versions change.** Python's Windows installer is changing (Section 2), and npm 12 changed how install scripts work. Check the official pages linked in **Sources**.

## 🚀 How to Use
Download the PDF above, or read on below. For Python, work through Sections 2 to 9 in order. Section 10 shows a layout for your own tools, and Sections 11 to 14 cover Node.js.

This guide works alongside these others:
* [CLI Cheat Sheet](https://github.com/ImmuneMoon/CLI-Cheat-Sheet) - winget installs of Python, Node.js and Git, plus everyday terminal commands.
* [Building Firebase Apps in Google Antigravity IDE](https://github.com/ImmuneMoon/Building-Firebase-Apps-in-Google-Antigravity-IDE) - Installing Node.js and npm step by step, for Windows, macOS and Linux.
* [Safer Package Installs with npm and pip](https://github.com/ImmuneMoon/Safer-Package-Installs-npm-and-pip) - Lockfiles, install scripts, pinned versions and audits.
* [Packaging Windows Apps with PyInstaller and Inno Setup](https://github.com/ImmuneMoon/Packaging-Windows-Apps-PyInstaller-Inno-Setup) - Turning a tool in a venv into an `.exe` and an installer.
* Real tools set up this way, each in its own venv and run by full path: [Transcribing Videos with yt-dlp and faster-whisper](https://github.com/ImmuneMoon/Transcribing-Videos-with-yt-dlp-and-faster-whisper), [PDF and Document Tools](https://github.com/ImmuneMoon/PDF-and-Document-Tools) and [Batch Image and 3D Tools](https://github.com/ImmuneMoon/Batch-Image-and-3D-Tools-GIMP-Blender-Pillow).
* [Learn Front-End Web Development](https://github.com/ImmuneMoon/Learn-Front-End-Web-Development#7-nodejs-npm-and-vite-your-tooling) - What Node.js, npm and Vite do in a web project.
* [Learn Back-End Web Development](https://github.com/ImmuneMoon/Learn-Back-End-Web-Development#7-http-rest-apis-and-json) - A small Flask and Express API to try in a venv or a Node project.
* [Learn Data Science](https://github.com/ImmuneMoon/Learn-Data-Science#72-set-up-a-project-with-jupyter) - A venv with JupyterLab for notebooks.

---

<!-- guide:start -->

Throughout, replace:

| Placeholder | With |
|---|---|
| `<tool-name>` | a short folder name for one tool, such as `pdf-tool` |
| `<your-folder>` | the folder you're working in |
| `<package>` | the name of a package you want to install |

## Contents

1. [Why Each Tool Gets Its Own Environment](#1-why-each-tool-gets-its-own-environment)
2. [Install Python](#2-install-python)
3. [Turn Off the Microsoft Store Shortcut](#3-turn-off-the-microsoft-store-shortcut)
4. [py or python?](#4-py-or-python)
5. [Create a Virtual Environment](#5-create-a-virtual-environment)
6. [Run a Venv Without Activating It](#6-run-a-venv-without-activating-it)
7. [Activate a Venv, and the PowerShell Script Error](#7-activate-a-venv-and-the-powershell-script-error)
8. [Install Packages with pip](#8-install-packages-with-pip)
9. [Upgrade, Rebuild or Delete a Venv](#9-upgrade-rebuild-or-delete-a-venv)
10. [A Layout for Personal Tools](#10-a-layout-for-personal-tools)
11. [Install Node.js](#11-install-nodejs)
12. [Global Installs Versus npx](#12-global-installs-versus-npx)
13. [Run Another Node Version for One Command](#13-run-another-node-version-for-one-command)
14. [Node Version Managers](#14-node-version-managers)
15. [Troubleshooting](#15-troubleshooting)
16. [Sources](#16-sources)

---

## 1. Why Each Tool Gets Its Own Environment

A **virtual environment** (venv) is a folder that holds its own copy of pip and its own installed packages, linked to a Python you've already installed. Each tool gets one.

| Without venvs | With a venv per tool |
|---|---|
| Every tool shares one set of packages | Each tool has only the packages it needs |
| Tool A needs version 1 of a package, tool B needs version 2, and one of them breaks | Each tool keeps the version it was built with |
| Removing a tool leaves its packages behind | Delete the tool's folder and everything is gone |
| A bad install can damage the Python everything else relies on | A bad install only affects one folder, which you can rebuild in a minute |

Python's own documentation describes a venv as disposable: easy to delete and create again, and not something to move or copy. So the habit to build is: **keep a list of what's installed, and rebuild rather than repair.**

Node.js works differently. Each project already gets its own `node_modules` folder, so you don't need anything like a venv. What you sometimes need is a different **Node version**, which Sections 13 and 14 cover.

---

## 2. Install Python

Python's Windows installer is changing. From Python 3.14, python.org recommends the new **Python install manager**, and the traditional installer is deprecated: python.org says it won't be produced for Python 3.16 or later. Either way works for everything in this guide.

**Which version?** The current release is **Python 3.15** (first released October 9, 2026; 3.15.2 as of November 2026). Python 3.14 still gets bug fixes, and 3.11 to 3.13 get security fixes only. The examples use 3.15. A brand-new Python sometimes waits a few months for some packages to catch up, so if pip can't install a package on 3.15, build that tool's venv with 3.14 instead (`py install 3.14`, then `py -3.14 -m venv .venv`).

### Option A: the Python install manager (recommended for new setups)

1. Open **PowerShell** and install the manager with winget:
   ```powershell
   winget install --id Python.PythonInstallManager -e
   ```
   You can also get it from the Microsoft Store, or download it from [python.org/downloads](https://www.python.org/downloads/).
2. Open a **new** PowerShell window and install a Python version:
   ```powershell
   py install 3.15
   ```
3. If it asks whether to add a folder to your `PATH`, you can say yes. It's optional, but it makes commands like `python3.15` work too.
4. Check what's installed:
   ```powershell
   py list
   ```

### Option B: the traditional installer

1. Download the installer from [python.org/downloads](https://www.python.org/downloads/), run it, and tick the option to add Python to your `PATH`. Or use winget. The [CLI Cheat Sheet](https://github.com/ImmuneMoon/CLI-Cheat-Sheet) lists the same command pattern for other tools. First see which versions winget has:
   ```powershell
   winget search --id Python.Python
   winget install --id Python.Python.3.14 -e
   ```
   As of November 2026, winget has `Python.Python.3.14` but no `Python.Python.3.15` package yet. If the search lists 3.15, install that instead. If you install 3.14, use `py -3.14` wherever this guide says `py -3.15`.
2. Open a **new** PowerShell window and check it:
   ```powershell
   python --version
   py -0p
   ```
   `py -0p` lists every Python the `py` command can find, with its location. It works with both options.

> **macOS and Linux:** use the `python3` command. On macOS, install Python from python.org or with `brew install python`. On Linux, your distribution's Python is fine for creating venvs, though some distributions need an extra package, such as `python3-venv` on Debian and Ubuntu.

---

## 3. Turn Off the Microsoft Store Shortcut

Windows includes two shortcuts named `python.exe` and `python3.exe` that open the Microsoft Store page for Python. If Windows finds one of them before your real Python, typing `python` opens the Store, or prints a message saying Python was not found.

1. Open **Settings** > **Apps** > **Advanced app settings** > **App execution aliases**. You can also search the Start menu for **Manage app execution aliases**.
2. Find the **python.exe** and **python3.exe** entries that belong to **App Installer**, and switch both **Off**.
3. Open a **new** terminal and run `python --version` again.

> **Using the Python install manager (Option A)?** Leave its own **Python** aliases **On**. Those are the real commands. Python's documentation suggests switching them off and on again if `python` stops working.

Some people report that Windows turns the Store shortcuts back on after an update. If `python` opens the Store again later, repeat these steps.

---

## 4. py or python?

| Command | What it runs | Best for |
|---|---|---|
| `python` | Whichever Python is found first on your `PATH`, or the active venv | Everyday use, inside an activated venv |
| `py` | The Python launcher, which picks an installed version for you | Choosing a version, such as `py -3.15` |
| `C:\...\.venv\Scripts\python.exe` | That one venv's Python, nothing else | Running tools by full path (Section 6) |

`py -3.15` asks for Python 3.15 specifically. It works with both the install manager and the older launcher. Use it when you create a venv, so you always know which Python the venv is built on.

---

## 5. Create a Virtual Environment

1. Go to your tool's folder:
   ```powershell
   cd C:\Tools\<tool-name>
   ```
2. Create a venv called `.venv` inside it:
   ```powershell
   py -3.15 -m venv .venv
   ```
   `python -m venv .venv` does the same, using whichever Python `python` runs.
3. Look inside. You'll see a `Scripts` folder (`bin` on macOS and Linux) holding `python.exe` and `pip.exe`, and a `Lib\site-packages` folder where packages go.

Since Python 3.13, the venv also gets its own `.gitignore`, so Git won't pick up the folder if your tool is in a repository.

> **macOS and Linux:**
> ```bash
> python3 -m venv .venv
> ```

> **Using Jupyter notebooks?** Give the notebook project its own venv in the same way and install JupyterLab into it. [Section 7.2 of Learn Data Science](https://github.com/ImmuneMoon/Learn-Data-Science#72-set-up-a-project-with-jupyter) walks through it.

---

## 6. Run a Venv Without Activating It

You don't have to activate a venv. Python's documentation says you can run the venv's own `python.exe` by its full path, and it uses that venv's packages. This is the most reliable way to run tools, because it works from any folder, in any terminal, and from scheduled tasks or shortcuts.

1. Install packages with the venv's own Python:
   ```powershell
   C:\Tools\<tool-name>\.venv\Scripts\python.exe -m pip install <package>
   ```
2. Run a script with it:
   ```powershell
   C:\Tools\<tool-name>\.venv\Scripts\python.exe C:\Tools\<tool-name>\main.py
   ```
3. Commands that packages install, such as `.venv\Scripts\<command>.exe`, also run by full path.

**Paths with spaces in PowerShell:** put the path in quotes, and start the line with `&`, which tells PowerShell to run it:

```powershell
& "C:\My Tools\<tool-name>\.venv\Scripts\python.exe" "C:\My Tools\<tool-name>\main.py"
```

In Command Prompt, quotes alone are enough. On macOS and Linux, the path is `.venv/bin/python`.

---

## 7. Activate a Venv, and the PowerShell Script Error

Activating changes the current terminal window so that `python` and `pip` mean the venv's copies. It's handy while you're working on a tool, and it only lasts until you close the window.

| Shell | Command |
|---|---|
| PowerShell | `.venv\Scripts\Activate.ps1` |
| Command Prompt | `.venv\Scripts\activate.bat` |
| macOS and Linux | `source .venv/bin/activate` |

Your prompt shows `(.venv)` while it's active. Type `deactivate` to leave.

### "running scripts is disabled on this system"

PowerShell may refuse to run `Activate.ps1` with an error saying the file "cannot be loaded because running scripts is disabled on this system". That's PowerShell's **execution policy**. On Windows client PCs, if nothing has been set, the effective policy is **Restricted**, which blocks every script.

Pick one fix:

1. **Allow it for this window only.** Nothing is saved, and it resets when you close the window:
   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
   ```
2. **Allow it for your account.** This is the change Python's documentation suggests:
   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```
   **RemoteSigned** runs scripts made on your PC, but blocks unsigned scripts downloaded from the internet.
3. **Don't activate at all.** Run the venv's `python.exe` by full path (Section 6), or use Command Prompt's `activate.bat`.

Check the current settings with:

```powershell
Get-ExecutionPolicy -List
```

> Microsoft notes that the execution policy isn't a security boundary. It stops scripts running by accident, not a determined attacker, so keep the narrowest setting that works for you.

---

## 8. Install Packages with pip

Use `python -m pip` rather than plain `pip`. It guarantees pip installs into the Python you named, which Python's documentation recommends. The examples below assume the venv is active. If it isn't, put the venv's full path in place of `python` (Section 6).

1. Install a package:
   ```powershell
   python -m pip install <package>
   ```
2. Install an exact version:
   ```powershell
   python -m pip install <package>==1.2.3
   ```
3. Save what's installed, with exact versions, to `requirements.txt`:
   ```powershell
   python -m pip freeze | Out-File -Encoding utf8 requirements.txt
   ```
   In Command Prompt or PowerShell 7, `python -m pip freeze > requirements.txt` is enough. Windows PowerShell 5.1's `>` writes UTF-16 text, which pip can read but which looks like binary to Git and some editors.
4. Install everything from that file, on a new PC or into a fresh venv:
   ```powershell
   python -m pip install -r requirements.txt
   ```
5. List installed packages, or those with newer versions:
   ```powershell
   python -m pip list
   python -m pip list --outdated
   ```

`pip freeze` lists **every** package, including the ones your packages pulled in. That's what you want for rebuilding a tool exactly. For extra protection with hashes, see [Section 8 of the Safer Package Installs guide](https://github.com/ImmuneMoon/Safer-Package-Installs-npm-and-pip#8-pip-pin-versions-and-check-hashes).

---

## 9. Upgrade, Rebuild or Delete a Venv

### Upgrade pip inside a venv

```powershell
python -m pip install --upgrade pip
```

### Rebuild a venv

Rebuild when a venv stops working, after you upgrade to a new Python version (such as 3.14 to 3.15), or after you move the tool's folder. A venv remembers the exact location of the Python it was made from and its own folder, so moving either one breaks it.

1. Make sure `requirements.txt` is up to date (Section 8, step 3), if the venv still runs.
2. Delete the old venv:
   ```powershell
   Remove-Item -Recurse -Force .venv
   ```
3. Create it again and reinstall:
   ```powershell
   py -3.15 -m venv .venv
   .venv\Scripts\python.exe -m pip install -r requirements.txt
   ```

`py -3.15 -m venv --clear .venv` empties and recreates the venv in one step.

### Delete a venv

Delete the `.venv` folder, as in step 2 above. Nothing else on your PC depends on it. To remove a tool completely, delete its whole folder.

---

## 10. A Layout for Personal Tools

Give every tool its own folder in one place, such as `C:\Tools`:

```
C:\Tools\
  <tool-name>\
    .venv\              the tool's own Python and packages
    main.py             the script
    requirements.txt    exact package versions, from pip freeze
    README.md           what it does, and the command to run it
```

### Set up a new tool

1. Create the folder and the venv:
   ```powershell
   mkdir C:\Tools\<tool-name>
   cd C:\Tools\<tool-name>
   py -3.15 -m venv .venv
   ```
2. Install what it needs, then save the list:
   ```powershell
   .venv\Scripts\python.exe -m pip install <package>
   .venv\Scripts\python.exe -m pip freeze | Out-File -Encoding utf8 requirements.txt
   ```
3. Write the run command at the top of `README.md`, with full paths, so you can copy it in a year's time:
   ```powershell
   C:\Tools\<tool-name>\.venv\Scripts\python.exe C:\Tools\<tool-name>\main.py "<input>"
   ```

Because the command uses full paths, you can run it from any folder. Your current folder stays wherever your files are, so relative paths like `.\photo.jpg` still mean files in that folder.

### Optional: a short command

To type `<tool-name>` instead of the full path, make a small `.cmd` file in a folder that's on your `PATH`, such as `C:\Tools\bin`:

```cmd
@echo off
"C:\Tools\<tool-name>\.venv\Scripts\python.exe" "C:\Tools\<tool-name>\main.py" %*
```

Save it as `C:\Tools\bin\<tool-name>.cmd`. The `%*` passes along anything you type after the command. To add `C:\Tools\bin` to your `PATH`, search the Start menu for **Edit environment variables for your account**, select **Path**, click **Edit**, then **New**, and open a new terminal afterwards.

---

## 11. Install Node.js

Node.js comes with **npm**, its package manager, and **npx**, which runs package commands.

1. Install the current LTS (long-term support) version with winget:
   ```powershell
   winget install OpenJS.NodeJS.LTS
   ```
   [Section 1 of Building Firebase Apps in Google Antigravity IDE](https://github.com/ImmuneMoon/Building-Firebase-Apps-in-Google-Antigravity-IDE#1-local-runtime-environment-setup) walks through this, and macOS and Linux, in more detail. The [CLI Cheat Sheet](https://github.com/ImmuneMoon/CLI-Cheat-Sheet) has the same commands side by side.
2. Open a **new** terminal and check it:
   ```powershell
   node -v
   npm -v
   ```

Use an LTS version unless a tool asks for something else. The Node.js project recommends only LTS releases for anything you rely on. In November 2026, Node.js 26 is the Active LTS, and 24 and 22 are still in maintenance.

> **Note your npm version.** npm 12 blocks packages' install scripts by default, and npm 11 doesn't. The [Safer Package Installs guide](https://github.com/ImmuneMoon/Safer-Package-Installs-npm-and-pip) explains what that means for you.

---

## 12. Global Installs Versus npx

| | `npm install -g <package>` | `npx <package>` |
|---|---|---|
| **What it does** | Installs the package's commands for your whole account | Runs a package's command, downloading it to npm's cache if needed |
| **Versions** | One version for everything on your PC | Any version, chosen each time, such as `npx <package>@1.2.3` |
| **Updating** | Only when you update it | Uses the cached copy, or the version you name |
| **Good for** | Tools you run every day, such as the Firebase CLI | Occasional tools, or a specific version for one job |

### Global installs

```powershell
npm install -g <package>
npm ls -g --depth=0
npm uninstall -g <package>
```

`npm ls -g --depth=0` lists your global packages. On Windows, their commands live in `%AppData%\npm`, which the Node.js installer adds to your `PATH`.

### npx

1. **Inside a project,** `npx <command>` runs the copy in that project's `node_modules` first. This is the best way to run a project's tools, because everyone on the project gets the same version.
2. **Outside a project,** npx asks before downloading a package it hasn't seen. That question is a guard against typing the wrong name, so read it. `-y` (`--yes`) skips the question, so only use it with a name you've checked.
3. **Name a version** to get exactly that one:
   ```powershell
   npx -y <package>@1.2.3 --help
   ```

---

## 13. Run Another Node Version for One Command

Sometimes one tool needs an older or newer Node than your default. Rather than reinstalling Node, you can borrow another version for a single command with npx:

```powershell
npx -y -p node@22 node --version
```

`-p` (`--package`) tells npx which package to download, and the `node` after it is the command to run from that package. The same pattern runs a script:

```powershell
npx -y -p node@22 node .\script.js
```

**What this downloads.** The `node` package on npm is not published by the Node.js project. It comes from a community project, node-bin-gen, which repackages official Node.js builds. It contains no Node.js itself: a **preinstall script** downloads a second package for your system, such as `node-win-x64` on 64-bit Windows.

**When install scripts are blocked,** that preinstall script never runs, so the command fails. This happens if you've set `ignore-scripts=true`, as the [Safer Package Installs guide](https://github.com/ImmuneMoon/Safer-Package-Installs-npm-and-pip) suggests, and it can also happen on npm 12, which blocks install scripts by default. On 64-bit Windows, ask for the platform package directly instead. It holds `node.exe` itself, with no install scripts:

```powershell
npx -y -p node-win-x64@22 node --version
```

Keep these points in mind:

- The first run downloads it, and it takes up about 87 MB once unpacked. After that it comes from npm's cache.
- It changes only `node`. The `npm` you're running stays your default version.
- `node-win-x64` is for 64-bit Windows only. Other systems have their own packages, so check the name on [npmjs.com](https://www.npmjs.com/) before using one.
- Both packages come from the same community project, not from nodejs.org. If you need another version regularly, a version manager (Section 14) is the cleaner choice.

---

## 14. Node Version Managers

A version manager installs several Node versions side by side and switches between them. Install it **instead of** the plain Node.js installer, or check its documentation first, so the two don't fight over which `node` runs.

### fnm (Fast Node Manager)

1. Install it:
   ```powershell
   winget install Schniz.fnm
   ```
2. Make sure your PowerShell profile exists, then open it:
   ```powershell
   if (!(Test-Path $PROFILE)) { New-Item -Path $PROFILE -ItemType File -Force }
   notepad $PROFILE
   ```
3. Add this line at the end, save, and open a new PowerShell window:
   ```powershell
   fnm env --use-on-cd --shell powershell | Out-String | Invoke-Expression
   ```
   The profile is a script, so it needs the execution policy from Section 7.
4. Install and use versions:
   ```powershell
   fnm install 26
   fnm install 22
   fnm use 22
   fnm default 26
   fnm list
   ```
5. Run one command with another version, without switching:
   ```powershell
   fnm exec --using=22 node --version
   ```

`--use-on-cd` switches automatically when you enter a folder with a `.node-version` or `.nvmrc` file.

### nvm-windows

[NVM for Windows](https://github.com/coreybutler/nvm-windows) is the other common choice on Windows. It's a separate project from `nvm` on macOS and Linux. Read its install notes before installing, then:

```powershell
winget install CoreyButler.NVMforWindows
nvm install 22
nvm use 22
```

> **macOS and Linux:** fnm works there too, or use [nvm](https://github.com/nvm-sh/nvm). The [CLI Cheat Sheet](https://github.com/ImmuneMoon/CLI-Cheat-Sheet) lists the install commands.

---

## 15. Troubleshooting

| What you see | Why | What to do |
|---|---|---|
| Typing `python` opens the **Microsoft Store**, or says **Python was not found** | Windows' Store shortcut runs before your real Python | Turn off the **App Installer** `python.exe` and `python3.exe` aliases (Section 3), or use `py` |
| `py` says it **can't open file** | The older Python launcher is installed alongside the install manager and takes priority | Python's docs say to uninstall **Python launcher** from **Installed apps** |
| `Activate.ps1` **cannot be loaded because running scripts is disabled** | PowerShell's execution policy blocks scripts | Use one of the fixes in Section 7, or run the venv's `python.exe` by full path |
| **No Python at** a path, when running a venv | The Python it was made from was removed, upgraded or moved | Rebuild the venv (Section 9) |
| A venv's commands fail after **moving the folder** | Venvs store absolute paths | Rebuild the venv in its new place (Section 9) |
| `pip install` worked, but the tool says **No module named** | The package went into a different Python | Install with the venv's own Python: `.venv\Scripts\python.exe -m pip install ...` |
| **No module named 'docx'** or **'rapidocr'** | A different Python runs the script, or the package name differs from the import name (`python-docx` installs `docx`) | Run the script with the venv's Python. [PDF and Document Tools](https://github.com/ImmuneMoon/PDF-and-Document-Tools#7-troubleshooting) lists the right package for each |
| pip **can't find a version** of a package on a new Python | The package hasn't released files for that Python yet | Build that tool's venv with the previous Python, such as `py -3.14` (Section 2) |
| PowerShell treats your quoted path as **text**, not a command | PowerShell needs `&` to run a quoted path | Start the line with `&` (Section 6) |
| A **global npm command isn't recognized** | `%AppData%\npm` isn't on your `PATH` yet | Open a new terminal. If it still fails, check `PATH` includes that folder |
| `npx -y -p node@22 node` **fails or finds no node** | Install scripts are blocked, so the `node` package never fetched its binary | Use `node-win-x64@22` on 64-bit Windows (Section 13) |
| `fnm` or `node` is **not recognized** after installing fnm | The profile line isn't loaded | Add the line in Section 14, step 3, and open a new window |

---

## 16. Sources

**Python**
- [venv: creation of virtual environments](https://docs.python.org/3/library/venv.html)
- [Using Python on Windows (install manager, `py`, aliases)](https://docs.python.org/3/using/windows.html)
- [Python downloads](https://www.python.org/downloads/)
- [pip: `pip install`](https://pip.pypa.io/en/stable/cli/pip_install/)
- [pip: `pip freeze`](https://pip.pypa.io/en/stable/cli/pip_freeze/)

**PowerShell**
- [about_Execution_Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies)

**Node.js and npm**
- [Node.js releases](https://nodejs.org/en/about/previous-releases)
- [npx](https://docs.npmjs.com/cli/v11/commands/npx)
- [npm install](https://docs.npmjs.com/cli/v11/commands/npm-install)
- [npm folders (where global packages go)](https://docs.npmjs.com/cli/v11/configuring-npm/folders)
- [node-bin-gen (the project behind the `node` npm package)](https://github.com/aredridel/node-bin-gen)

**Version managers**
- [fnm](https://github.com/Schniz/fnm) and [its commands](https://github.com/Schniz/fnm/blob/master/docs/commands.md)
- [NVM for Windows](https://github.com/coreybutler/nvm-windows)

<!-- guide:end -->

## ☕ Support the Project

If you find this project helpful and want to support further development by Fulllion Creative Works, consider leaving a tip!

* [Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=LCDZX75HR4CLC)
* [Support on Ko-fi](https://ko-fi.com/fulllion)

---
© 2026 Fulllion Creative Works. All rights reserved.
