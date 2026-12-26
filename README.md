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

1. Open **PowerShell**: press the **Windows key**, type `powershell`, and press **Enter**. A window opens with a line ending in `>`, where you type commands. Install the manager with winget:
   ```powershell
   winget install --id Python.PythonInstallManager -e
   ```
   `winget` is Windows' own app installer. `install --id` names the exact package to install, and `-e` (`--exact`) means match that name exactly, not anything similar.
   - **Questions:** the first time you use winget, it may ask `Do you agree to all the source agreements terms?` Type `Y` and press **Enter** to agree and go on, or `N` to stop. Windows may also show a **User Account Control** box asking whether to allow the app to make changes to your device; click **Yes** to let the install run.
   - **Went well:** it ends with `Successfully installed`.
   - **If you see** `No package found matching input criteria.`, check the command was copied exactly, then run it again.
   - **The window:** wait until it's back at the `>` prompt, then close it. The next step needs a **new** window.

   You can also get it from the Microsoft Store, or download it from [python.org/downloads](https://www.python.org/downloads/).
2. Open a **new** PowerShell window (**Windows key**, type `powershell`, **Enter**) and install a Python version:
   ```powershell
   py install 3.15
   ```
   `py` is the Python install manager's command, and `install 3.15` asks it to download and set up Python 3.15.
3. If it asks whether to add a folder to your `PATH`, you can say yes. It's optional, but it makes commands like `python3.15` work too. (`PATH` is the list of folders Windows searches when you type a command. The folder is `%LocalAppData%\Python\bin`.) The exact wording of the question isn't shown in Python's documentation **(unsure)**; read it, then type your answer and press **Enter**.
   - **Went well:** it finishes and returns to the `>` prompt with no error. Keep this window open for the next step.
   - **If you see** an error that `py` is not recognized, the manager isn't installed yet, or the window was opened before it was. Close it, open a new one, and try again.
4. Check what's installed:
   ```powershell
   py list
   ```
   `py list` shows every Python version the manager has installed.
   - **Went well:** a table that includes a line for 3.15.
   - **If you see** no 3.15, run step 2 again and read any error it prints.
   - **The window:** you can close it now.

### Option B: the traditional installer

1. Download the installer from [python.org/downloads](https://www.python.org/downloads/), run it, and tick the option to add Python to your `PATH`. Or use winget. The [CLI Cheat Sheet](https://github.com/ImmuneMoon/CLI-Cheat-Sheet) lists the same command pattern for other tools. First see which versions winget has:
   ```powershell
   winget search --id Python.Python
   winget install --id Python.Python.3.14 -e
   ```
   As of November 2026, winget has `Python.Python.3.14` but no `Python.Python.3.15` package yet. If the search lists 3.15, install that instead. If you install 3.14, use `py -3.14` wherever this guide says `py -3.15`.

   To download it in your browser instead: open your web browser, click in the address bar at the top, type `python.org/downloads`, and press **Enter**. Find the Windows installer for the version you want (the page's link names are changing with the new install manager **(unsure)**), then open the downloaded file. On the installer's first screen, tick **Add python.exe to PATH** at the bottom before clicking **Install Now**.

   To use winget: open PowerShell (press the **Windows key**, type `powershell`, press **Enter**) and run the two commands one at a time.
   - `winget search --id Python.Python` lists the Python packages winget has, with their IDs and versions. **Went well:** a table with names such as `Python.Python.3.14` in the **Id** column.
   - `winget install --id Python.Python.3.14 -e` installs that exact package. The first time, winget may ask `Do you agree to all the source agreements terms?`; type `Y` and press **Enter**. If a **User Account Control** box asks to allow changes, click **Yes**. **Went well:** `Successfully installed`. **If you see** `No package found matching input criteria.`, the ID is wrong; copy it from the search results.
   - **The window:** close it once it's back at the `>` prompt. The next step needs a new window.
2. Open a **new** PowerShell window (**Windows key**, type `powershell`, **Enter**) and check it:
   ```powershell
   python --version
   py -0p
   ```
   `python --version` prints the version of the Python that `python` runs. `py -0p` lists every Python the `py` command can find, with its location. It works with both options.
   - **Went well:** `python --version` prints `Python 3.` followed by the rest of the version number, and `py -0p` lists that version with a folder path.
   - **If you see** `Python was not found; run without arguments to install from the Microsoft Store...` or the Microsoft Store opens, do Section 3, then try again.
   - **If you see** that `python` is not recognized, the window was opened before the install finished, or Python isn't on your `PATH`. Open a new window and try again; if it still fails, use `py` instead.
   - **The window:** you can close it.

> **macOS and Linux:** use the `python3` command. On macOS, install Python from python.org or with `brew install python`. On Linux, your distribution's Python is fine for creating venvs, though some distributions need an extra package, such as `python3-venv` on Debian and Ubuntu.

---

## 3. Turn Off the Microsoft Store Shortcut

Windows includes two shortcuts named `python.exe` and `python3.exe` that open the Microsoft Store page for Python. If Windows finds one of them before your real Python, typing `python` opens the Store, or prints a message saying Python was not found.

1. Open **Settings** > **Apps** > **Advanced app settings** > **App execution aliases**. To get there: click the **Start** button, type `Settings`, press **Enter**, then click **Apps** in the list on the left, **Advanced app settings**, and **App execution aliases**. You can also search the Start menu for **Manage app execution aliases**: click **Start**, type `app execution aliases`, and press **Enter**.
2. Find the **python.exe** and **python3.exe** entries that belong to **App Installer**, and switch both **Off**. Each entry shows both the app's name and the command it creates; there may be other **python** entries, so go by the **App Installer** label, not by where they sit in the list. The switch saves as soon as you click it.
3. Open a **new** terminal (**Windows key**, type `powershell`, **Enter**) and run `python --version` again.
   - **Went well:** it prints `Python 3.` and the rest of the version number.
   - **If you see** an error that `python` is not recognized, the Store shortcut is off but your real Python isn't on your `PATH`. Use `py` instead (Section 4), or reinstall with the `PATH` option ticked (Section 2).
   - **The window:** you can close it, and close **Settings**.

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

1. Open PowerShell (press the **Windows key**, type `powershell`, press **Enter**), make your tool's folder, and go into it:
   ```powershell
   mkdir C:\Tools\<tool-name> -Force
   cd C:\Tools\<tool-name>
   ```
   Put your tool's folder name in place of `<tool-name>` in both lines.
   - `mkdir` makes the folder (and `C:\Tools` too, if it doesn't exist yet). `-Force` means it's fine if the folder is already there. It prints a short table with the folder's **Name**.
   - `cd` (change directory) moves this window into that folder, so the next commands work there.
   - **Went well:** the prompt changes to end in `C:\Tools\<tool-name>>`.

   Another way in: open the folder in File Explorer, click in the address bar at the top, type `powershell`, and press **Enter**. A PowerShell window opens already in that folder.
2. Create a venv called `.venv` inside it:
   ```powershell
   py -3.15 -m venv .venv
   ```
   `py -3.15` picks Python 3.15, `-m venv` runs Python's built-in venv module, and `.venv` is the name of the folder to create. `python -m venv .venv` does the same, using whichever Python `python` runs.
   - **Went well:** after a few seconds it returns to the prompt without printing anything, and a `.venv` folder appears.
   - **If you see** an error that Python 3.15 isn't installed or can't be found, install it (Section 2), or use a version that `py list` or `py -0p` shows, such as `py -3.14`.
   - **The window:** keep it open in this folder if you're going on to the next sections. If you close it, `cd` back into the tool's folder first.
3. Look inside. In File Explorer, open your tool's folder, then the `.venv` folder (folders starting with a dot are not hidden on Windows). You'll see a `Scripts` folder (`bin` on macOS and Linux) holding `python.exe` and `pip.exe`, and a `Lib\site-packages` folder where packages go.

Since Python 3.13, the venv also gets its own `.gitignore`, so Git won't pick up the folder if your tool is in a repository.

> **macOS and Linux:**
> ```bash
> python3 -m venv .venv
> ```

> **Using Jupyter notebooks?** Give the notebook project its own venv in the same way and install JupyterLab into it. [Section 7.2 of Learn Data Science](https://github.com/ImmuneMoon/Learn-Data-Science#72-set-up-a-project-with-jupyter) walks through it.

---

## 6. Run a Venv Without Activating It

You don't have to activate a venv. Python's documentation says you can run the venv's own `python.exe` by its full path, and it uses that venv's packages. This is the most reliable way to run tools, because it works from any folder, in any terminal, and from scheduled tasks or shortcuts.

These commands work in any PowerShell window, from any folder (press the **Windows key**, type `powershell`, press **Enter**).

1. Install packages with the venv's own Python:
   ```powershell
   C:\Tools\<tool-name>\.venv\Scripts\python.exe -m pip install <package>
   ```
   The first part is the venv's own Python, by its full path. `-m pip` runs pip with that Python, and `install <package>` downloads the package into this venv only.
   - **Went well:** the last line starts with `Successfully installed` and names the package and its version. A `[notice] A new release of pip is available` line after it is harmless (Section 9 shows the upgrade).
   - **If you see** `ERROR: Could not find a version that satisfies the requirement` and `ERROR: No matching distribution found`, check the package's spelling, or see the "can't find a version" row in Section 15.
   - **If you see** that the path is not recognized, the venv doesn't exist at that path yet. Check the folder name, or create the venv (Section 5).
2. Run a script with it:
   ```powershell
   C:\Tools\<tool-name>\.venv\Scripts\python.exe C:\Tools\<tool-name>\main.py
   ```
   The first path is the venv's Python, and the second is the script for it to run.
   - **Went well:** whatever your script prints, and no `Traceback` lines.
   - **If you see** `ModuleNotFoundError: No module named ...`, that package isn't in this venv. Install it with step 1.
   - **The window:** keep it open until the script finishes and the prompt comes back, because closing it stops the script.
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

Run the command in a terminal that's already in the tool's folder, the one that holds `.venv` (Section 5, step 1, shows how to get there). The path is relative, so it only works from that folder.

Your prompt shows `(.venv)` while it's active. Type `deactivate` to leave.

- **Went well:** `(.venv)` appears at the start of the prompt line.
- **If you see** that the file "cannot be loaded because running scripts is disabled on this system", read the next part.
- **If you see** that `.venv\Scripts\Activate.ps1` is not recognized, you're in the wrong folder, or the venv doesn't exist yet (Section 5).
- **The window:** closing it ends the activation. Nothing is lost; activate again in the next window.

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

`Set-ExecutionPolicy` changes which scripts PowerShell may run. `-ExecutionPolicy RemoteSigned` is the setting to use, and `-Scope` says where it applies: `Process` for this window only, `CurrentUser` for your own Windows account. Neither needs an administrator window.

- **Question:** Windows PowerShell may show **Execution Policy Change** and ask `Do you want to change the execution policy?`, with `[Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help (default is "N")`. Type `Y` and press **Enter** to make the change. `N`, or just **Enter**, leaves the policy as it was. PowerShell 7 may not ask at all.
- **Went well:** it returns to the prompt with no red text. Then run `.venv\Scripts\Activate.ps1` again.
- **If you see** that PowerShell updated your execution policy successfully, but the setting is overridden by a policy defined at a more specific scope, your PC's administrator (or a group policy) has set a rule that wins. Use fix 3 instead.
- **The window:** after fix 1, the setting ends when you close the window. After fix 2, it stays for every new window.

Check the current settings with:

```powershell
Get-ExecutionPolicy -List
```

This shows the policy at each scope, in a table with **Scope** and **ExecutionPolicy** columns. **Went well:** after fix 2, the **CurrentUser** row shows `RemoteSigned`. `Undefined` on a row just means nothing is set there.

> Microsoft notes that the execution policy isn't a security boundary. It stops scripts running by accident, not a determined attacker, so keep the narrowest setting that works for you.

---

## 8. Install Packages with pip

Use `python -m pip` rather than plain `pip`. It guarantees pip installs into the Python you named, which Python's documentation recommends. The examples below assume the venv is active. If it isn't, put the venv's full path in place of `python` (Section 6).

Run these in a PowerShell window in the tool's folder, with `(.venv)` showing at the start of the prompt (Sections 5 and 7 show how).

1. Install a package:
   ```powershell
   python -m pip install <package>
   ```
   Downloads the package, and anything it needs, into the active venv.
   - **Went well:** the last line starts with `Successfully installed`. A `[notice] A new release of pip is available` line is harmless.
   - **If you see** `ERROR: No matching distribution found`, check the spelling, or see Section 15.
2. Install an exact version:
   ```powershell
   python -m pip install <package>==1.2.3
   ```
   `==1.2.3` asks for exactly that version. Put the version you want in place of `1.2.3`. Output is as in step 1.
3. Save what's installed, with exact versions, to `requirements.txt`:
   ```powershell
   python -m pip freeze | Out-File -Encoding utf8 requirements.txt
   ```
   `pip freeze` lists every installed package as `name==version`. The `|` passes that list on, and `Out-File -Encoding utf8 requirements.txt` saves it to a file of that name in the current folder, as UTF-8 text.
   - **Went well:** nothing is printed, and a `requirements.txt` file appears in the folder. Open it in Notepad to see one `name==version` line per package.
   - **If you see** a much longer list than you expected, the venv wasn't active, so it saved your main Python's packages. Activate the venv (Section 7) and run it again.

   In Command Prompt or PowerShell 7, `python -m pip freeze > requirements.txt` is enough. Windows PowerShell 5.1's `>` writes UTF-16 text, which pip can read but which looks like binary to Git and some editors.
4. Install everything from that file, on a new PC or into a fresh venv:
   ```powershell
   python -m pip install -r requirements.txt
   ```
   `-r` means "read the package list from this file".
   - **Went well:** the last line starts with `Successfully installed`, or every line says `Requirement already satisfied`.
   - **If you see** `ERROR: Could not open requirements file: [Errno 2] No such file or directory`, the window isn't in the folder that holds `requirements.txt`. `cd` into it and run it again.
5. List installed packages, or those with newer versions:
   ```powershell
   python -m pip list
   python -m pip list --outdated
   ```
   `pip list` shows a table with **Package** and **Version** columns. `--outdated` shows only packages with a newer release, adding a **Latest** column. An empty result from `--outdated` means everything is up to date.

   **The window:** you can close it after any of these. If you do, `cd` back into the tool's folder and activate the venv again before the next pip command.

`pip freeze` lists **every** package, including the ones your packages pulled in. That's what you want for rebuilding a tool exactly. For extra protection with hashes, see [Section 8 of the Safer Package Installs guide](https://github.com/ImmuneMoon/Safer-Package-Installs-npm-and-pip#8-pip-pin-versions-and-check-hashes).

---

## 9. Upgrade, Rebuild or Delete a Venv

### Upgrade pip inside a venv

```powershell
python -m pip install --upgrade pip
```

Run it with the venv active (Section 7), or with the venv's full path in place of `python` (Section 6). `--upgrade pip` replaces the venv's pip with the newest release.

- **Went well:** `Successfully installed pip-` and the new version, or `Requirement already satisfied` if it was already the newest.
- **The window:** you can close it when it's back at the prompt.

### Rebuild a venv

Rebuild when a venv stops working, after you upgrade to a new Python version (such as 3.14 to 3.15), or after you move the tool's folder. A venv remembers the exact location of the Python it was made from and its own folder, so moving either one breaks it.

1. Make sure `requirements.txt` is up to date (Section 8, step 3), if the venv still runs.
2. Delete the old venv:
   ```powershell
   Remove-Item -Recurse -Force .venv
   ```
   Run it in a PowerShell window in the tool's folder (Section 5, step 1). If the venv is active, type `deactivate` first. `Remove-Item` deletes, `-Recurse` includes everything inside the folder, and `-Force` includes hidden and read-only files. It deletes straight away, without the Recycle Bin, so check you're in the right folder first.
   - **Went well:** nothing is printed, and the `.venv` folder is gone.
   - **If you see** an error that a file is being used by another process, a program is still running from the venv. Close it (and any editor or terminal using the venv), then run the command again.
3. Create it again and reinstall:
   ```powershell
   py -3.15 -m venv .venv
   .venv\Scripts\python.exe -m pip install -r requirements.txt
   ```
   The first line makes a fresh venv. The second installs every package listed in `requirements.txt` into it, using the new venv's Python.
   - **Went well:** the second command ends with `Successfully installed` and the packages.
   - **If you see** `ERROR: Could not open requirements file`, there was no `requirements.txt` in this folder. Install the packages one by one (Section 8, step 1), then save the list.
   - **The window:** keep it open until the install finishes, then you can close it.

`py -3.15 -m venv --clear .venv` empties and recreates the venv in one step.

### Delete a venv

Delete the `.venv` folder, as in step 2 above. Nothing else on your PC depends on it. To remove a tool completely, delete its whole folder (in File Explorer, click it once and press the **Delete** key; it goes to the Recycle Bin).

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

1. Open PowerShell (press the **Windows key**, type `powershell`, press **Enter**), then create the folder and the venv:
   ```powershell
   mkdir C:\Tools\<tool-name>
   cd C:\Tools\<tool-name>
   py -3.15 -m venv .venv
   ```
   - `mkdir` makes the folder (and `C:\Tools` too, if it doesn't exist yet). It prints a short table with the new folder's **Name**.
   - `cd` moves the window into it, and `py -3.15 -m venv .venv` creates the venv there (Section 5).
   - **Went well:** the prompt ends in `C:\Tools\<tool-name>>` and the last command prints nothing.
   - **If you see** `An item with the specified name ... already exists`, the folder is already there. Carry on with the `cd` line.
2. Install what it needs, then save the list:
   ```powershell
   .venv\Scripts\python.exe -m pip install <package>
   .venv\Scripts\python.exe -m pip freeze | Out-File -Encoding utf8 requirements.txt
   ```
   The first line installs a package into this tool's venv; the second saves the venv's exact package list to `requirements.txt` (both explained in Section 8). **Went well:** `Successfully installed` after the first, nothing after the second. **The window:** you can close it once both have finished.
3. Write the run command at the top of `README.md`, with full paths, so you can copy it in a year's time. To make the file, open **Notepad** (**Windows key**, type `notepad`, **Enter**), type the command, then **File** > **Save as**, go to the tool's folder, set **Save as type** to **All files (\*.\*)**, and name it `README.md`:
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

Save it as `C:\Tools\bin\<tool-name>.cmd`. The `%*` passes along anything you type after the command. `@echo off` stops the window from printing each line before it runs it.

To make the file: create the `C:\Tools\bin` folder in File Explorer if it isn't there yet, open **Notepad** (**Windows key**, type `notepad`, **Enter**), paste the two lines with your tool's name in place of `<tool-name>`, then **File** > **Save as**. Go to `C:\Tools\bin`, set **Save as type** to **All files (\*.\*)** so Notepad doesn't add `.txt`, type the file name, and click **Save**.

To add `C:\Tools\bin` to your `PATH`, search the Start menu for **Edit environment variables for your account**, select **Path**, click **Edit**, then **New**, and open a new terminal afterwards. In full:
1. Click the **Start** button, type `environment variables`, and choose **Edit environment variables for your account**. The **Environment Variables** window opens.
2. In the top box (your user variables), click the line whose **Variable** is **Path**, then click **Edit...**.
3. Click **New**, type `C:\Tools\bin`, and press **Enter**.
4. Click **OK**, then **OK** again in the **Environment Variables** window, to save.
5. Open a new PowerShell window and type `<tool-name>` with your tool's name. **Went well:** your tool runs. **If you see** that it is not recognized, check the `.cmd` file's name and folder, and that you opened the window after saving the `PATH`.

---

## 11. Install Node.js

Node.js comes with **npm**, its package manager, and **npx**, which runs package commands.

1. Install the current LTS (long-term support) version with winget. Open PowerShell first (press the **Windows key**, type `powershell`, press **Enter**):
   ```powershell
   winget install OpenJS.NodeJS.LTS
   ```
   `winget install` downloads and runs the installer for the package named after it, here Node.js's LTS release.
   - **Questions:** winget may ask `Do you agree to all the source agreements terms?` the first time; type `Y` and press **Enter**. If a **User Account Control** box asks to allow changes to your device, click **Yes**.
   - **Went well:** it ends with `Successfully installed`.
   - **If you see** `No package found matching input criteria.`, check the name was copied exactly.
   - **The window:** close it once it's back at the prompt. Node.js commands only work in windows opened after the install.

   [Section 1 of Building Firebase Apps in Google Antigravity IDE](https://github.com/ImmuneMoon/Building-Firebase-Apps-in-Google-Antigravity-IDE#1-local-runtime-environment-setup) walks through this, and macOS and Linux, in more detail. The [CLI Cheat Sheet](https://github.com/ImmuneMoon/CLI-Cheat-Sheet) has the same commands side by side.
2. Open a **new** terminal (**Windows key**, type `powershell`, **Enter**) and check it:
   ```powershell
   node -v
   npm -v
   ```
   `node -v` prints Node.js's version, and `npm -v` prints npm's.
   - **Went well:** each prints a version number. Node's starts with `v`, such as `v26.` followed by more digits.
   - **If you see** that `node` is not recognized, the window was opened before the install finished. Close it and open a new one.
   - **If you see** that `npm.ps1` "cannot be loaded because running scripts is disabled on this system", that's PowerShell's execution policy. Use a fix from Section 7, or type `npm.cmd -v` instead, which isn't blocked.
   - **The window:** you can close it.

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

Run these in any PowerShell window, one at a time. `npm install -g <package>` installs a package for your whole account (`-g` means global). `npm ls -g --depth=0` lists what's installed globally, without the packages those depend on. `npm uninstall -g <package>` removes one.

- **Went well:** `npm install -g` ends with a line such as `added 12 packages in 3s` (the numbers vary). `npm ls -g --depth=0` prints a folder path, then one line per package with its version. `npm uninstall -g` ends with `removed` and a count.
- **If you see** lines starting with `npm error`, read them. `404 Not Found` means no package has that name, so check the spelling.
- **The window:** keep it open until the prompt comes back, then you can close it. A newly installed command works in that window and in new ones.

### npx

1. **Inside a project,** `npx <command>` runs the copy in that project's `node_modules` first. This is the best way to run a project's tools, because everyone on the project gets the same version.
2. **Outside a project,** npx asks before downloading a package it hasn't seen. That question is a guard against typing the wrong name, so read it. `-y` (`--yes`) skips the question, so only use it with a name you've checked.
   - **The question:** `Need to install the following packages:`, then the package name and version, then `Ok to proceed? (y)`. Check the name is the one you meant. Type `y` and press **Enter** to download and run it, or `n` and **Enter** to stop without downloading.
3. **Name a version** to get exactly that one:
   ```powershell
   npx -y <package>@1.2.3 --help
   ```
   `<package>@1.2.3` names the package and version, and `--help` is passed on to the package's own command, which then prints its help text.
   - **Went well:** the command's help text, or whatever the command prints.
   - **If you see** lines starting with `npm error` and `404`, the package or version doesn't exist. Check both on [npmjs.com](https://www.npmjs.com/).
   - **The window:** keep it open until the command finishes and the prompt comes back.

---

## 13. Run Another Node Version for One Command

Sometimes one tool needs an older or newer Node than your default. Rather than reinstalling Node, you can borrow another version for a single command with npx:

```powershell
npx -y -p node@22 node --version
```

`-p` (`--package`) tells npx which package to download, and the `node` after it is the command to run from that package. `-y` skips npx's download question, and `--version` asks that Node to print its version. The same pattern runs a script:

```powershell
npx -y -p node@22 node .\script.js
```

`.\script.js` means `script.js` in the current folder, so run this from the folder that holds your script.

- **Went well:** the first command prints `v22.` followed by more digits. The first run takes a while as it downloads; later runs are quick.
- **If you see** an error, or no version printed, install scripts are probably blocked. Read the next part.
- **The window:** keep it open until the prompt comes back.

**What this downloads.** The `node` package on npm is not published by the Node.js project. It comes from a community project, node-bin-gen, which repackages official Node.js builds. It contains no Node.js itself: a **preinstall script** downloads a second package for your system, such as `node-win-x64` on 64-bit Windows.

**When install scripts are blocked,** that preinstall script never runs, so the command fails. This happens if you've set `ignore-scripts=true`, as the [Safer Package Installs guide](https://github.com/ImmuneMoon/Safer-Package-Installs-npm-and-pip) suggests, and it can also happen on npm 12, which blocks install scripts by default. On 64-bit Windows, ask for the platform package directly instead. It holds `node.exe` itself, with no install scripts:

```powershell
npx -y -p node-win-x64@22 node --version
```

The same command, with `node-win-x64@22` (64-bit Windows Node.js, version 22) as the package. **Went well:** it prints `v22.` followed by more digits.

Keep these points in mind:

- The first run downloads it, and it takes up about 87 MB once unpacked. After that it comes from npm's cache.
- It changes only `node`. The `npm` you're running stays your default version.
- `node-win-x64` is for 64-bit Windows only. Other systems have their own packages, so check the name on [npmjs.com](https://www.npmjs.com/) before using one.
- Both packages come from the same community project, not from nodejs.org. If you need another version regularly, a version manager (Section 14) is the cleaner choice.

---

## 14. Node Version Managers

A version manager installs several Node versions side by side and switches between them. Install it **instead of** the plain Node.js installer, or check its documentation first, so the two don't fight over which `node` runs.

### fnm (Fast Node Manager)

1. Install it. Open PowerShell (press the **Windows key**, type `powershell`, press **Enter**) and run:
   ```powershell
   winget install Schniz.fnm
   ```
   winget downloads and installs fnm. If it asks `Do you agree to all the source agreements terms?`, type `Y` and press **Enter**. **Went well:** `Successfully installed`. Keep the window open for the next step.
2. Make sure your PowerShell profile exists, then open it:
   ```powershell
   if (!(Test-Path $PROFILE)) { New-Item -Path $PROFILE -ItemType File -Force }
   notepad $PROFILE
   ```
   Your **profile** is a script PowerShell runs each time a window opens, and `$PROFILE` holds its path. The first line creates the file if it doesn't exist yet (`Test-Path` checks, `New-Item` creates it and any missing folder). The second opens it in Notepad.
   - **Went well:** the first line prints a short table naming the new file, or nothing if it already existed. Notepad then opens the file (empty if new).
   - **If you see** Notepad ask whether to create a new file, the first line didn't run. Run it again on its own, then the second line.
3. Add this line at the end, save, and open a new PowerShell window:
   ```powershell
   fnm env --use-on-cd --shell powershell | Out-String | Invoke-Expression
   ```
   The profile is a script, so it needs the execution policy from Section 7.

   This line asks fnm for its settings (`fnm env`) and runs them in each new window (`Invoke-Expression`), so `node` points at fnm's chosen version. In Notepad, paste it on a new line at the end, press **Ctrl+S** to save, and close Notepad. Close the PowerShell window too, and open a new one.
   - **Went well:** the new window opens with no red text.
   - **If you see** that `Microsoft.PowerShell_profile.ps1` "cannot be loaded because running scripts is disabled on this system", use fix 2 in Section 7, then open another new window.
4. Install and use versions:
   ```powershell
   fnm install 26
   fnm install 22
   fnm use 22
   fnm default 26
   fnm list
   ```
   - `fnm install 26` and `fnm install 22` download Node.js 26 and 22.
   - `fnm use 22` switches this window to Node 22.
   - `fnm default 26` makes 26 the version every new window starts with.
   - `fnm list` shows the versions you have, marking the default.
   - **Went well:** each install says it's installing that Node version and returns to the prompt without an error; `fnm list` shows both (exact wording **(unsure)**). `node -v` then prints `v22.` in this window.
   - **If you see** that `fnm` is not recognized, the window was opened before fnm was installed. Open a new one.
5. Run one command with another version, without switching:
   ```powershell
   fnm exec --using=22 node --version
   ```
   `fnm exec --using=22` runs the command after it with Node 22, just this once. **Went well:** `v22.` followed by more digits.

**The window:** close it when you're done. The default version (`fnm default`) applies to every new window; a `fnm use` switch ends when the window closes.

`--use-on-cd` switches automatically when you enter a folder with a `.node-version` or `.nvmrc` file.

### nvm-windows

[NVM for Windows](https://github.com/coreybutler/nvm-windows) is the other common choice on Windows. It's a separate project from `nvm` on macOS and Linux. Read its install notes before installing, then:

```powershell
winget install CoreyButler.NVMforWindows
nvm install 22
nvm use 22
```

To read its install notes, open your web browser, click in the address bar, type `github.com/coreybutler/nvm-windows`, and press **Enter**; the notes are on that page. Then open PowerShell (**Windows key**, type `powershell`, **Enter**) for the commands:
- `winget install CoreyButler.NVMforWindows` installs it (answer `Y` if winget asks about source agreements, and **Yes** to a **User Account Control** box). Close the window afterwards and open a new one, so the `nvm` command is found.
- `nvm install 22` downloads Node.js 22. `nvm use 22` switches to it.
- **Went well:** `nvm use 22` says it's now using Node 22 (exact wording **(unsure)**), and `node -v` prints `v22.` followed by more digits.
- **If you see** an access denied error from `nvm use`, nvm-windows may need an administrator window for switching **(unsure)**. Check its install notes.
- **The window:** you can close it. Unlike fnm, the `nvm use` choice stays for new windows **(unsure)**.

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
