# Install the Board Room skills (new user, Claude Code)

This guide takes you from a clean computer to the **full setup**: the same
tools, skills and connections the Board Room uses. It takes about 30-45
minutes, mostly waiting for downloads. The skills live in a public GitHub repo
(`lalofonseca100/tcc-founder-skills-board-room`), so you don't need a GitHub
account.

Follow **Part A (Mac)** or **Part B (Windows)**, then **Part C** (skills) and
**Part D** (connections). Both are the same on Mac and Windows.

**Golden rule:** passwords only go in a **terminal** (the Terminal app, or the
terminal panel in Claude Desktop), **never in the chat box**. Nothing shows on
screen while you type a password; that's normal.

## What you install and why

| Tool | What uses it |
| --- | --- |
| A Claude plan with Claude Code (Pro, Max, Team or Enterprise) | Everything. Free plans don't include Claude Code. |
| Claude Code (desktop app or terminal) | Runs the skills. |
| Git | Downloads the skills and their updates. |
| Python 3 + Python libraries | Tools for CFO, pricing, consumer panel, tax, legal, supply, plan and research; Word/Excel/PowerPoint/PDF files. |
| Node.js + Playwright + Chromium | Reading JavaScript-heavy web pages (founder-cto); Word and slide files. |
| ffmpeg, yt-dlp | founder-research: watching videos (frames and captions). |
| poppler (pdftotext) | Reading PDFs (research, legal). |
| pandoc | Turning Word contracts into text (founder-legal). |
| LibreOffice | Converting Word/PowerPoint to PDF and checking how they look. |
| Founder skills (this repo) | The 24 founder skills. |
| Document skills (Anthropic) | Making Word, Excel, PowerPoint and PDF files. |
| Connectors: Todoist, Google Drive, Google Calendar, Microsoft 365 (optional) | Tasks, files and calendar inside Claude. |

---

## Part A. Mac

Open the **Terminal** app (Cmd+Space, type "Terminal", Enter). Paste one
block at a time and wait for it to finish before the next.

### A1. Install Homebrew (the Mac installer for everything else)
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
- It asks for **your Mac login password** (the one you unlock the laptop with).
  Type it in the Terminal, press Enter. Your account must be an administrator.
- If a pop-up asks to install "Command Line Developer Tools", click **Install** and wait.
- At the end it prints **"Next steps"** with 2-3 lines starting with `echo` or
  `eval`. **Copy and run those lines**, then close and reopen Terminal.

Check: `brew --version` prints a version number.

### A2. Install all the programs
```
brew install git python node ffmpeg poppler yt-dlp pandoc
brew install --cask libreoffice
```
Check: `git --version`, `python3 --version` (3.10 or newer), `node --version`.

### A3. Install the Python and Node libraries
```
python3 -m pip install --user --break-system-packages python-docx python-pptx openpyxl pandas pypdf pdfplumber reportlab matplotlib markitdown
npm install -g playwright docx pptxgenjs
npx playwright install chromium
```
(The `--break-system-packages` flag is normal with Homebrew's Python; it only
installs for your user.)

### A4. Install Claude Code
Either install **Claude Desktop** (https://claude.com/download) and use its
**Code** tab, or install the terminal version:
```
curl -fsSL https://claude.ai/install.sh | bash
```
Close and reopen Terminal, then check: `claude --version`.

Now go to **Part C**.

---

## Part B. Windows (10 or 11)

Open **PowerShell** (Start, type "PowerShell", open it). Paste one block at a
time. If Windows asks "Do you want to allow this app to make changes", click **Yes**.

### B1. Install all the programs
```
winget install --id Git.Git -e
winget install --id Python.Python.3.12 -e
winget install --id OpenJS.NodeJS.LTS -e
winget install --id Gyan.FFmpeg -e
winget install --id yt-dlp.yt-dlp -e
winget install --id oschwartz10612.Poppler -e
winget install --id JohnMacFarlane.Pandoc -e
winget install --id TheDocumentFoundation.LibreOffice -e
```
Close and reopen PowerShell, then check: `git --version`, `python --version`,
`node --version`.

If `python` opens the Microsoft Store instead: Settings → Apps → Advanced app
settings → **App execution aliases**, turn **off** "python.exe" and
"python3.exe", then reopen PowerShell.

(No winget? Download the installers from each tool's website instead. In the
Python installer, **tick "Add python.exe to PATH"** on the first screen.)

### B2. Install the Python and Node libraries
```
python -m pip install --user python-docx python-pptx openpyxl pandas pypdf pdfplumber reportlab matplotlib markitdown
npm install -g playwright docx pptxgenjs
npx playwright install chromium
```

### B3. Install Claude Code
Either install **Claude Desktop** (https://claude.com/download) and use its
**Code** tab, or install the terminal version:
```
irm https://claude.ai/install.ps1 | iex
```
Close and reopen PowerShell, then check: `claude --version`.

Now go to **Part C**.

---

## Part C. Install the skills (Mac and Windows)

### C1. Make your business folder and open Claude Code there
Create a folder for your business, for example `Documents/MyBusiness`.

- **Claude Desktop:** open the **Code** tab, start a new session, choose
  **Local** (not cloud) under the message box, then **Select folder** →
  `MyBusiness`. A cloud session can't see your computer and loses its files.
- **Terminal:** `cd ~/Documents/MyBusiness` (Windows: `cd $HOME\Documents\MyBusiness`), then type `claude`.

The first time, sign in with your Claude account. When asked whether you trust
the folder, choose **Yes**.

### C2. Add the founder skills and the document skills
Inside Claude Code, type these lines one at a time:
```
/plugin marketplace add https://github.com/lalofonseca100/tcc-founder-skills-board-room.git
/plugin install founder-skills@tcc-founder-skills
/plugin marketplace add https://github.com/anthropics/skills.git
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```
(`example-skills` adds extras such as skill-creator, for making your own skills.)
Then quit Claude Code (`/exit`, or close the session) and start it again.

### C3. Turn on automatic updates
Type `/plugin` → **Marketplaces** → `tcc-founder-skills` → **Enable
auto-update**. Do the same for `anthropic-agent-skills`. Claude Code checks for
new versions each time it starts.

### C4. Check that everything works
Paste this into Claude Code:
```text
Check my setup and give me a table of OK / MISSING:
1. git, python3, node, ffmpeg, yt-dlp, pdftotext, pandoc, soffice (LibreOffice), with versions.
2. Python libraries: docx, pptx, openpyxl, pandas, pypdf, pdfplumber, reportlab, matplotlib, markitdown.
3. Node: playwright with Chromium (open example.com headless and print its title).
4. Plugins: list the founder-skills skills and the document skills.
5. Run the founder-skills tool tools/founder-cfo/money_plan.py on tools/founder-cfo/plan.example.json.
For anything missing, tell me the exact command to fix it; don't ask me for passwords in the chat.
```

---

## Part D. Connect your apps (Todoist, Google Drive, Google Calendar, Microsoft 365)

Connections are made once in your Claude account and then work in the desktop
app and in Claude Code.

1. Go to https://claude.ai → **Settings** → **Connectors**.
2. Click **Browse connectors** (or **Add**), and connect **Todoist**,
   **Google Drive** and **Google Calendar**. Each one opens a sign-in page;
   accept.
   If your company works in Microsoft, also connect **Microsoft 365**
   (SharePoint, OneDrive, Outlook, Teams). With a work or school account, a
   Microsoft Entra Global Administrator must approve it once for the company,
   and on Claude Team or Enterprise an owner must enable it first. Start
   read-only; ask Claude to run founder-cio's *Connecting a document store*
   check before it reads company files. Setup guide:
   https://support.claude.com/en/articles/12542951
3. Back in Claude Code, type `/mcp` to see them listed as connected. If they
   don't show, restart Claude Code.

Check: ask Claude *"List my Todoist projects and today's calendar events."*

---

## First real use
Open `GETTING-STARTED.md` in the repo
(https://github.com/lalofonseca100/tcc-founder-skills-board-room/blob/main/GETTING-STARTED.md),
copy the kickoff prompt from section 2, and paste it into Claude Code in your
business folder. The skills save their work in a `founder/` folder there. Use
one folder per business.

## Updating by hand
```
/plugin marketplace update tcc-founder-skills
/plugin marketplace update anthropic-agent-skills
```
Then restart Claude Code. What changed is in `CHANGELOG.md` in the repo.

## If something goes wrong
- **Asked for a password**: type your computer's login password in the
  **terminal**, never in the chat box. If it was typed in the chat by mistake,
  change your computer password afterwards.
- **"command not found" / "is not recognized"** right after installing:
  close and reopen the terminal. On Mac, check you ran Homebrew's "Next steps" lines (A1).
- **`pip install` says "externally managed"** (Mac): use the exact A3 command,
  including `--break-system-packages`.
- **Asked to connect or log in to GitHub**: you don't need GitHub. Use the
  full `https://github.com/...git` addresses in C2, and use a **Local**
  session, not a cloud one or claude.ai/code.
- **Skills don't appear**: restart Claude Code, then check `/plugin` → **Installed**.
- **Playwright can't be found** by the web reader: ask Claude to set
  `NODE_PATH` to the output of `npm root -g` before running the tool.
- **Claude Code says your plan doesn't include it**: you need Pro, Max, Team
  or Enterprise.
- **Still stuck**: paste the exact error into Claude Code with "help me fix
  this". It can usually fix the setup itself.
