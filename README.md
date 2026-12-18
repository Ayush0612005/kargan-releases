# Kargan releases

Installers for Kargan, the Windows app that gives coding jobs to Claude Code, Codex or GitHub Copilot and shows you the proof before anything changes.

Website: https://ayush0612005.github.io/kargan-releases/

**Beta.** Kargan is free. The agents' work counts against your own Claude, ChatGPT or Copilot plan.

## Install

1. Install [Git](https://git-scm.com/download/win). Kargan keeps every change in Git and stops without it.
2. Install an agent: Claude Code, Codex or GitHub Copilot CLI, signed in with your own plan.
3. Download the newest `Kargan-Setup-<version>.exe` from [Releases](../../releases/latest). Each release lists the file's size and SHA-256. To check your download, run this in PowerShell and compare:

   ```powershell
   Get-FileHash .\Kargan-Setup-<version>.exe
   ```

4. Open it. Kargan installs for your Windows user only, needs no admin rights, and keeps your data when you uninstall it.

The installer is not code-signed yet, so Windows SmartScreen may warn on first run: choose **More info**, then **Run anyway**.

## Is my project safe?

Changes wait in their own copy until you approve them. The agents still run on your PC with your permissions, so Kargan limits the commands they may run and the folders they may use, scans every change for secrets, and asks once before running code from a GitHub repository.

## Updates

Kargan checks here for updates and installs one only when you click **Restart to update**. Each release's `latest.json` is signed with the developer's key, and the installer is checked against its SHA-512 before it runs.

## Known limits

- Windows 10 and 11 only.
- The installer is not code-signed yet.
- Agents need their own CLI and plan; Kargan does not include one.
- Web projects get a screenshot and **Try it**; other projects get tests and review only.

## Troubleshooting

- **Windows blocked the installer:** choose **More info**, then **Run anyway**.
- **A job stops with a git error:** install Git, then reply "try again" in the job.
- **An agent says to sign in:** sign in to it in a terminal, then press **Check again** on Agents.
- **Still stuck:** in Kargan, open Settings, Diagnostics, **Export**. Send the file from Feedback, or [open an issue](../../issues) (remove anything private first).

Kargan's source code is not in this repository.
