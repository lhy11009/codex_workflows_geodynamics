# Local commit workflow

Perform development directly on the existing local branch.

Do not create a separate working branch or interact with remote repositories.

For each task, follow these steps in order:

## 1. Verify the local repository and branch

Locate the existing local repository in the expected project directory.

Verify the repository status and current branch:

```bash
git status
git branch --show-current
```

If the user specifies a local branch, verify that it exists and switch to that branch.

Otherwise, use the current local branch.

If the repository or requested branch does not exist, stop and report the problem.

Do not clone repositories, create new branches, or fetch from remote repositories.

If untracked files or directories exist, including an existing `my.patch`, do not stop. Proceed with the workflow and modify relevant untracked files when needed.

Preserve existing changes unrelated to the current task. Do not include them in the new commit.

## 2. Make the requested changes

Make the requested changes directly on the selected local branch.

Inspect the existing implementation before making changes.

Keep the changes focused on the requested task and avoid unrelated modifications.

## 3. Run tests and checks

Run the relevant tests and checks before committing the changes.

Fix failures caused by the changes when appropriate.

If a required test cannot be run or a failure cannot be resolved safely, report the issue rather than bypassing the test.

## 4. Commit the changes

Review the changes before committing:

```bash
git status
git diff
```

Stage only the files or changes relevant to the current task.

Commit the completed and tested changes to the existing local branch.

Use a descriptive commit message.

Do not include unrelated changes or `my.patch` in the commit.

Do not automatically amend existing commits or rewrite branch history. Only do that when the user requires so.

## 5. Create a change patch

Create a patch containing only the changes introduced by the new commit:

```bash
git diff HEAD~1 HEAD > my.patch
```

Save `my.patch` in the repository root.

If a previous `my.patch` exists, overwrite it.

Verify that `my.patch` contains only the intended changes.

## 6. Stop for user review

Stop after the commit and `my.patch` have been created and verified.

Report:

- the repository location;
- the local branch name;
- the commit hash and message;
- the modified files;
- the test results; and
- the location of `my.patch`.

Do not push, pull, or fetch from remote repositories.

Do not create a pull request.

Do not create, delete, or merge branches.

I will review the commit and patch and decide how to proceed.

---

# Verification workflow

This workflow serves to verify the local commit workflow defined above.

Do not execute this workflow unless specifically asked for workflow verification.

Follow the local commit workflow strictly in the order specified. Do not skip, reorder, or substitute steps.

For each step:

1. State briefly what you are about to verify or do.
2. Perform the required operation.
3. Verify that the operation succeeded before proceeding.
4. Report the successful result briefly.

## Test feature to implement

On the existing local branch, create a file named `codex_message.txt` in the repository root with the following contents:

```text
This verifies the code-manager workflow
```

Commit this change and generate `my.patch` following the local commit workflow.

## Failure handling

If any step fails, produces an unexpected result, or conflicts with the repository state:

- Stop immediately.
- Do not attempt subsequent steps.
- Do not change Git remotes, credentials, authentication settings, or repository configuration.
- Report which step failed, the command or operation that failed, and the relevant error or output.
- Wait for my instructions before continuing.

Follow all applicable restrictions in `AGENTS.md`.