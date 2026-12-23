# File deletion — trash command only

When removing files or directories, **always** use the macOS `trash` CLI, in any shell command. This applies to cleanup, refactors, temp files, and build artifacts.

## Required workflow

1. Tell the user the **exact path(s)** to remove (unless they already asked to delete those paths).
2. Wait for **explicit approval** before running `trash` (unless the user already approved those paths in the same request).
3. Run only `trash "/absolute/path/to/file_or_directory"`. Use absolute paths when possible. Multiple paths: `trash path1 path2`.

## Forbidden — never use these to delete

- `rm`, `rm -f`, `rm -r`, `rm -rf`, or any `rm` variant
- `unlink`, `find ... -delete`, or any other permanent delete, from the shell or from code
- Emptying Trash programmatically without user request

## If trash is missing

Ask the user to install it (`brew install trash` on macOS). **Do not** fall back to `rm`.
