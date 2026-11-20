# Windows Setup — Adopt PSES with GitHub Desktop

PSES is a set of files. Use File Explorer to copy them and a text editor to read them. Phase 1 requires no Docker, database, paid API, or additional automation.

## Choose one GitHub Desktop route

### You have a local folder and no remote repository

1. Open the extracted folder in File Explorer. Check that it directly contains `README.md`, `AGENTS.md`, and `VERSION`.
2. On the welcome screen, choose **Skip this step** if you only need a local rehearsal. In GitHub Desktop, choose **File → Add Local Repository**, then select the folder. If Desktop reports there is no Git repository, use its option to create one and confirm the displayed path is the existing folder.
3. Open **Changes**. Review the selected files and their contents before committing. Leave out credentials, exports, customer records, and unrelated files. Follow the [Git checks](../01-governance/git-policy.md) before any push.
4. Enter a short commit summary and commit the reviewed files. Confirm the repository and branch shown at the top of Desktop.
5. Sign in to the intended GitHub account when you are ready to publish. Select **Publish repository** only when the owner has approved publication. Confirm the destination account or organization, repository name, and **Keep this code private** before publishing. Verify the resulting repository and visibility in GitHub.

### The remote repository already exists

1. In GitHub Desktop, choose **File → Clone repository…** (Ctrl+Shift+O), select the exact remote or enter its URL, and choose a fresh local folder. Verify the account, owner, and repo name before proceeding.
2. In File Explorer, copy or merge the intended files into the cloned folder. Preserve existing project files and history. Keep the clone’s `.git` metadata intact.
3. Review **Changes** and commit the reviewed files. Before **Push origin**, verify the current repository, branch, GitHub visibility, and outgoing changes. On a shared project, follow the branch and review rules agreed with the owner.
4. If the folder is already connected to the intended remote, add it instead of cloning again. If Desktop reports an existing remote, conflicts, or a rejected push, pause and confirm the intended repo and branch before continuing.

You can complete local onboarding before signing in or publishing.

## Apply PSES to a project

1. Follow the [onboarding checklist](../ONBOARDING-CHECKLIST.md). Use File Explorer to create the destination folders and verify the copied filenames. Check **File name extensions** in File Explorer if filenames are unclear.
2. Open the project folder in Codex or another approved coding agent. Start with: “Read the root AGENTS.md and the project facts. Identify the applicable policies and profiles. Report any gaps and explain what would require owner approval. Keep the task read-only.”
3. Check the file paths the agent cites. If the agent does not discover the instructions automatically, attach or open the files explicitly and repeat the read-only check. Use only synthetic data while testing a new agent or integration.
