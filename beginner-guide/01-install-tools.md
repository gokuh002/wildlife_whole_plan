# 1. Install the tools (everyone, before the first team session)

Plan about one evening for this. Do it **before** week 1, because Docker Desktop and R downloads are large.
After each tool, run the **verify** command. If it does not print what is expected, fix it before moving on.

> **Terminals:** on **Windows** use **PowerShell** (Start menu → "Terminal" or "PowerShell").
> On **macOS** use **Terminal** (Cmd+Space → "Terminal").
> After installing something, **close and reopen the terminal** so it finds the new program.

## 0. Package managers (makes everything else one command)

| | Windows | macOS |
|---|---|---|
| Tool | `winget` (already built into Windows 10/11) | Homebrew |
| Install | nothing to do. Check with `winget --version` | Paste the command from <https://brew.sh> into Terminal and follow the "Next steps" it prints |
| Verify | `winget --version` | `brew --version` |

If you prefer clicking installers, every tool below also has a download link.

## 1. Git

| | Windows | macOS |
|---|---|---|
| Install | `winget install --id Git.Git -e` | `brew install git` |
| Link | <https://git-scm.com/download/win> | <https://git-scm.com/download/mac> |
| Verify | `git --version` → `git version 2.x` | same |

Configure it once, using **the same e-mail as your GitHub account**:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase false   # "git pull" merges; simplest for beginners
```

Windows only, so line endings do not break Docker files:

```powershell
git config --global core.autocrlf true
```

(The repository also gets a `.gitattributes` file that forces LF line endings. See chapter 2.)

## 2. GitHub account, GitHub Education and the GitHub CLI

1. Create an account at <https://github.com/signup> (or use your existing one).
2. Apply for **GitHub Education** with your university e-mail: <https://education.github.com/pack>.
   It gives you **GitHub Pro** (needed for branch rulesets on *private* repositories) and **Copilot for free**.
   Approval can take a few days, so **do this first**.
3. Install the **GitHub CLI** (`gh`). It handles login, so `git push` just works:

| | Windows | macOS |
|---|---|---|
| Install | `winget install --id GitHub.cli -e` | `brew install gh` |
| Login | `gh auth login` → GitHub.com → HTTPS → "Login with a web browser" | same |
| Verify | `gh auth status` → "Logged in to github.com" | same |

## 3. VS Code + GitHub Copilot

| | Windows | macOS |
|---|---|---|
| Install | `winget install --id Microsoft.VisualStudioCode -e` | `brew install --cask visual-studio-code` |
| Link | <https://code.visualstudio.com/download> | same |
| Verify | `code --version` | `code --version` (if missing: in VS Code press Cmd+Shift+P → "Shell Command: Install 'code' command in PATH") |

Extensions to install in VS Code (Extensions view, Ctrl/Cmd+Shift+X):

| Extension | Why |
|---|---|
| **GitHub Copilot** (includes Copilot Chat) | required by the course. Sign in with your GitHub account |
| **Python** + **Pylance** (Microsoft) | Python editing, running tests |
| **Ruff** (Astral) | lint + format on save |
| **Docker** / **Container Tools** (Microsoft) | see containers and logs |
| **GitHub Pull Requests** | review PRs inside VS Code |
| **Quarto** (only D) | edit `report.qmd` |

Verify Copilot: open the Chat view (Ctrl/Cmd+Alt+I). The mode drop-down should show **Ask**, **Agent** and
**Plan** (older versions call some of these "Edit"). Type "hello" and you should get an answer.

## 4. Python 3.12

| | Windows | macOS |
|---|---|---|
| Install | `winget install --id Python.Python.3.12 -e` | `brew install python@3.12` |
| Link | <https://www.python.org/downloads/> (tick **"Add python.exe to PATH"**) | same |
| Verify | `py -3.12 --version` → `Python 3.12.x` | `python3.12 --version` → `Python 3.12.x` |

You will create a **virtual environment** (`.venv`) inside the project in week 1 (chapter 3), not now.

## 5. Docker Desktop

Docker runs PostgreSQL (and later the API and web app) in **containers**, so nobody installs PostgreSQL by hand.

**Windows**

1. Docker needs **WSL 2**. Open PowerShell **as Administrator** and run `wsl --install`, then restart the PC.
2. `winget install --id Docker.DockerDesktop -e` (or <https://www.docker.com/products/docker-desktop/>).
3. Start Docker Desktop and accept the terms (personal/education use is free). Keep it running whenever you work.

**macOS**

1. `brew install --cask docker` (or download it and pick **Apple Silicon** or **Intel** correctly: Apple menu → About This Mac).
2. Start Docker Desktop from Applications once and allow what it asks.

**Verify (both)**

```bash
docker --version            # Docker version 2x.x
docker compose version      # Docker Compose version v2.x
docker run --rm hello-world # prints "Hello from Docker!"
```

> Use `docker compose` (with a space). The old `docker-compose` with a hyphen is outdated.

## 6. R + RStudio (everyone installs; D uses it daily)

| | Windows | macOS |
|---|---|---|
| R | `winget install --id RProject.R -e` or <https://cran.r-project.org/bin/windows/base/> | `brew install --cask r` or <https://cran.r-project.org/bin/macosx/> (pick arm64 for Apple Silicon) |
| RStudio | `winget install --id Posit.RStudio -e` | `brew install --cask rstudio` |
| Link | <https://posit.co/download/rstudio-desktop/> | same |
| Verify | open RStudio. The Console shows `R version 4.x` | same |

In the RStudio Console install `renv` once:

```r
install.packages("renv")
packageVersion("renv")   # prints a version number
```

(All other R packages are installed **per project** through renv in week 1. See chapter 7.)

## 7. Quarto (D must have it; others for rendering the report)

| | Windows | macOS |
|---|---|---|
| Install | `winget install --id Posit.Quarto -e` | `brew install --cask quarto` |
| Link | <https://quarto.org/docs/get-started/> | same |
| Verify | `quarto --version` and `quarto check` | same |

RStudio ships its own Quarto, but the separate install also makes it work from the terminal and in VS Code.

## 8. Optional but helpful

| Tool | Why | Install |
|---|---|---|
| **DBeaver Community** or **pgAdmin** | look at tables with a GUI | <https://dbeaver.io/download/> |
| Windows Terminal | nicer terminal | pre-installed on Windows 11 |

## Final check (copy the output into the team chat on day 1)

```bash
git --version
gh auth status
code --version
docker compose version
quarto --version
```

Then on Windows `py -3.12 --version`, or on macOS `python3.12 --version`.
In RStudio: `R.version.string`.

### Troubleshooting

| Problem | Fix |
|---|---|
| "command not found" right after installing | close and reopen the terminal, or log out and in again |
| Docker: "WSL 2 installation is incomplete" | run `wsl --update` as Administrator, then restart |
| Docker: "virtualization not enabled" | enable Intel VT-x / AMD-V (SVM) in the BIOS/UEFI |
| Windows `py` works but `python` opens the Store | use `py -3.12`, or turn off "App execution aliases" for python in Windows Settings |
| `.venv\Scripts\Activate.ps1` "running scripts is disabled" | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once |
| Copilot says "no access" | your Education approval is still pending. Wait, or use the Copilot Free plan meanwhile |
