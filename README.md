# Playwright QA workspace quick start

Use this guide for the first setup in your team's **QA automation repository**. The workspace gives GitHub Copilot CLI instructions for taking one Azure DevOps (ADO) ticket through exploration, Playwright testing, failure diagnosis and a shared daily pull request.

If your team has already committed a configured `qa-workspace/`, pull the latest changes, check `qa-workspace/setup/prerequisites.md` on your machine and skip to the pilot. Keep the team's configuration intact.

## 1. Download both files

On your work computer, save these files in the same download folder.

- [qa-workspace.zip](./qa-workspace.zip) contains the workspace instructions and configuration templates.
- [copilot-setup-prompt.txt](./copilot-setup-prompt.txt) contains the complete first-run prompt. If GitHub opens a preview, use **Download raw file**.

You'll need a local clone of the QA repository, Git and a signed-in GitHub Copilot CLI. Have your team's GitHub and Azure DevOps access ready. Copilot will check the other tools during setup. The two Playwright skills require separate installation.

## 2. Put the workspace in the repository root

Open a terminal in the QA repository, in the folder containing `package.json`. Check your current branch and local changes. Start from your team's usual base branch and create a setup branch.

```sh
git status
git switch -c feature/qa-workspace
```

Extract the ZIP in your downloads folder. Copy the entire **qa-workspace** folder, including hidden files, into the repository root. Leave the ZIP and prompt outside the repository.

Check that the folder appears exactly once in the path to `qa-workspace/CLAUDE.md`.

```text
your-qa-repo/
├── package.json
├── playwright.config.ts
└── qa-workspace/
    ├── .github/
    ├── .gitignore
    ├── CLAUDE.md
    ├── CONTEXT.md
    ├── setup/
    ├── shared/
    ├── skills/
    └── stages/
```

Keep your existing tests, scripts and repository-level Copilot instructions in place.

## 3. Start the first setup

From the **QA repository root**, launch Copilot CLI.

```sh
copilot
```

Open `copilot-setup-prompt.txt` in a text editor. Copy the full contents, paste them into the Copilot conversation and submit. The prompt is for Copilot, not the terminal shell.

1. Copilot inspects the repository, existing scripts and tools in read-only mode. It should pause with an automation inventory, a gap analysis and eight questions with suggested answers.
2. Review the answers together. Confirm the app tags, exact ADO state names, DEV and TEST URLs, login helper, seeder and shared daily branch settings. Correct anything missing or inaccurate. Keep credentials out of the chat and tracked files.
3. After you reply, Copilot fills in the workspace settings and integrates routing into the repository's existing Copilot instructions. Review any proposed installations separately. The setup session should leave tickets, test data, commits and remote branches untouched.

## 4. Review before running a ticket

- Check `qa-workspace/shared/project.md` and `qa-workspace/shared/qa-conventions.md` for accurate settings and any unresolved placeholders.
- Review the local inventory and gap analysis under `qa-workspace/setup/reports/`. Resolve any blockers for the pilot. The setup prompt leaves missing automation for separate implementation.
- Follow `qa-workspace/skills/setup.md` for missing skills and `qa-workspace/prerequisites/CONTEXT.md` for tool checks.
- Run `git status --short --untracked-files=all` and `git diff`. Inspect new files separately. Keep local reports, credentials, browser state, traces and application clones out of Git.

## 5. Run a controlled pilot

Choose a small, previously tested ticket in an approved test environment. Start a fresh Copilot CLI session from the QA repository root. Replace `12345` with the ticket ID and paste the following message.

```text
qa 12345

Read qa-workspace/CLAUDE.md and follow the QA workflow.
For this pilot, run stages 01 through 06 only. Stop before stage 07.
Do not push, open or update a PR, or write to Azure DevOps.
Keep defect drafts local. Report AC coverage, test results, failure
classifications, blockers and elapsed time per stage.
```

The pilot can create a local worktree, change test files and seed test data. Compare the results with the known ticket behavior before adopting the workflow. Once reviewed, share the configured workspace through your team's normal PR process.

## Everyday use

Enter these messages inside Copilot CLI after setup. They are conversational triggers.

| Message | Purpose |
|---|---|
| `qa setup` | Review setup or check local prerequisites |
| `qa status` | Show progress for the current ticket and run |
| `qa 12345` | Start the full workflow, including daily PR integration when eligible |

If Copilot misses a trigger, ask it to read `qa-workspace/CLAUDE.md` and check that the repository's root `.github/copilot-instructions.md` points there.
