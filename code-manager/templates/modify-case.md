# Modify an ASPECT Case Setup

## Purpose

Modify an existing ASPECT case setup according to user-provided requirements while preserving the original files and recording all changes.

## Inputs

- An original ASPECT parameter file (`.prm`).
- An original Geodynamic World Builder file (`.wb`), if applicable.
- User-provided requirements describing the modifications.
- Optional additional files involved in the case setup.

## Workflow

### 1. Identify original files

- Locate the original `.prm`, `.wb`, and any additional files that need modification.
- Read the files and identify the sections relevant to the requirements.
- Preserve all unrelated settings and file contents.

### 2. Back up original files

Before making any modifications:

- Generate a timestamp tag using the local date and time in the format `YYYYMMDD_HHMM`.
- Back up each file that will be modified.
- Append `_{tag}` to the original filename, before its extension.

For example:

```text
case.prm → case_20261121_1030.prm
case.wb  → case_20261121_1030.wb
```

- Keep the backup files in the same directory as the originals.
- Never overwrite an existing backup. If a timestamp conflicts, generate a new unique tag.
- Do not modify the backup files after creation.

### 3. Modify case setup

- Modify the original files in place according to the user-provided requirements.
- Make only the changes necessary to satisfy the requirements.
- Preserve the original formatting and organization whenever possible.
- Do not change unrelated parameters or settings.

### 4. Generate a diff patch

After completing the modifications:

- Compare every modified file against its timestamped backup.
- Generate a single patch containing the differences across all modified files.
- Use the standard Git unified diff format, including `diff --git`, `---`, `+++`, and `@@` headers.
- Use the original relative file paths in the patch headers so the patch can be applied to the case setup.
- Save the patch as `diff_{tag}.patch` in the case directory.
- Include all modified files in the same patch, even if they are located in different subdirectories.
- Do not include unrelated changes or the backup files themselves.

Example:

```text
case.prm
case.wb
case_20261121_1030.prm
case_20261121_1030.wb
diff_20261121_1030.patch
```

### 5. Verify and report

- Confirm that all requested modifications have been applied.
- Confirm that the backups preserve the original file contents.
- Confirm that the patch represents the complete differences between the original and modified files.
- Check that the patch can be applied cleanly to the original files.
- Report the modified files, backup filenames, patch location, and a brief summary of the changes.
- Report any requirements that could not be implemented or verified.

## Rules

- **Always back up files before modifying them.**
- **Never modify or overwrite the backups.**
- Use one timestamp tag consistently for all backups and the patch within a single modification task.
- Make minimal changes to the original case setup.
- Generate one `diff_{tag}.patch` for all modified files.
- Do not run ASPECT simulations unless explicitly requested. Only run a verification for the case setup.
