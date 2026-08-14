---
name: Workspace archive restores
description: Reliable validation order for uploaded pnpm workspace archives
---

When restoring a full pnpm workspace from an uploaded archive, source files, generated client output, and emitted library declarations can be out of sync even when the lockfile is present. Reinstall from the lockfile, rebuild composite libraries, then typecheck the API and app packages.

**Why:** An imported workspace can appear to run in Vite while API and app typechecks still resolve stale declarations or missing installed packages.

**How to apply:** After copying an archive into the workspace, run `pnpm install --frozen-lockfile`, `pnpm run typecheck:libs`, and the relevant package typechecks before declaring the app restored.