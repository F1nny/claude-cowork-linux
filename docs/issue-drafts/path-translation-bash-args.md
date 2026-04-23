# Issue draft: cowork path translation doesn't cover bash command arguments

> Status: **draft, not yet filed**. Suggested fix below is a starting hypothesis,
> not a validated patch — left intentionally open for whoever knows the codebase
> best to confirm or rework.

## Symptom

When Cowork sessions on Linux spawn `bash -c "..."` calls that reference the
macOS-style VM path layout (`/sessions/<sessionName>/mnt/<key>/...`), the paths
reach the shell verbatim and fail with `No such file or directory`. Claude
typically retries 1–3 times with different path guesses before stumbling onto
the real host path or asking the user.

## Repro

Install via `launch.sh` (or any setup that wires up `frame-fix-entry.js`).
Drop a file into a directory you've shared with Cowork (e.g., `~/Documents/Claude/foo.xlsx`)
and ask Claude to read it. Watch
`~/.local/state/claude-cowork/logs/claude-swift-trace.log` — you'll see entries like:

```
[TRACE] vm.spawn() command=bash
[TRACE] vm.spawn() args=["-c","ls -la /sessions/trusting-brave-newton/mnt/Claude"]
[TRACE] vm.spawn() additionalMounts={"Claude":{"path":"home/craig/Documents/Claude","mode":"rw"}, ...}
```

The arg `/sessions/trusting-brave-newton/mnt/Claude` is what the bundled SDK
constructs from its VM mental model; on Linux without a VM, that path doesn't exist.

## Why it happens

`stubs/cowork/asar_adapter.js` already ships path-rewriting infrastructure
(`DEFAULT_FILESYSTEM_PATH_ALIASES`, `isFileSystemPathRewriteChannel`,
`rewriteAliasedFilePath`, etc.) and it works for IPC channels — file open
dialogs, preview generation, and similar operations transparently translate
VM paths to host paths.

That same translation does not appear to be applied to `vm.spawn` command
arguments. So shell tool calls bypass the rewriter entirely and the SDK's
VM-style paths reach `/usr/bin/bash` unchanged.

## Suggested fix (unconfirmed — please validate)

Two possible approaches; **I haven't tested either thoroughly enough to recommend
one over the other**:

### Approach A: arg rewriting in vm.spawn

Extend `session_orchestrator.js`'s `vm.spawn` (or the equivalent translation
layer it calls) to rewrite occurrences of `/sessions/<sessionName>/mnt/<key>/...`
in each `args[]` entry, using the per-session `additionalMounts` dict already
in scope. Roughly:

```js
function rewriteVmPathsInArg(arg, sessionName, additionalMounts) {
  if (typeof arg !== 'string') return arg;
  const prefix = `/sessions/${sessionName}/mnt/`;
  if (!arg.includes(prefix)) return arg;
  let result = arg;
  for (const [mountKey, mountInfo] of Object.entries(additionalMounts)) {
    const vmPath = prefix + mountKey;
    const hostPath = '/' + mountInfo.path.replace(/^\/+/, '');
    // Replace whole-segment matches only (avoid partial-key collisions)
    result = result.split(vmPath).join(hostPath);
  }
  return result;
}
```

**Open questions:**
- Is `/sessions/<sessionName>/mnt/<key>` always the exact prefix, or are there
  variants (`/sessions/<sessionName>/work/`, `/sessions/<sessionName>/tmp/`,
  per-key subdirs, etc.) the SDK uses?
- Naive `split().join()` substitution could over-match if mount keys overlap
  (e.g. `Claude` and `Claude-archive`). Worth a stricter regex with end-of-segment
  anchors.
- Do we want to also rewrite paths in `args[]` that aren't shell args —
  e.g., env vars, cwd? Currently this only handles positional args.
- How do escaped/quoted paths inside `bash -c "..."` strings behave?
  The arg is a single quoted shell string; substring replacement on it is
  probably fine but not bulletproof.

### Approach B: per-session bind mounts

Create the `/sessions/<sessionName>/mnt/<key>` directory tree at session
start as actual symlinks (or `bwrap` bind mounts) pointing at the host paths.
The SDK's VM-style paths then resolve correctly without arg rewriting.

**Pros:** No string mangling; identical behavior to macOS VM.
**Cons:** Requires write access to `/sessions/` (which doesn't exist on Linux);
either needs root, a privileged helper, or a per-user namespaced approach
(`bwrap`, `systemd-run --user`, etc.). Significantly more complex.

## What I'd want clarified before committing to a fix

1. Is there a reason the existing `asar_adapter.js` rewriter doesn't already
   cover bash args? Intentional security boundary, or just an unfilled gap?
2. Is the macOS-VM behavior the canonical contract Claude expects, or is the
   SDK supposed to be told a different path layout on Linux?
3. Are the `additionalMounts` keys / VM session names stable across the
   session lifetime, or is there renaming I'd need to handle?
4. Would Approach B's bubblewrap requirement be acceptable given `bwrap`
   is already an `optdepend` for sandbox isolation?

## Severity

**Low.** Claude self-corrects on failed paths — it's an annoyance and a bit of
wasted context, not a blocker. Worth fixing for polish but not urgent.

## Notes

This issue is currently invisible in the AUR PKGBUILD because that build
doesn't wire up `frame-fix-entry.js` at all (so cowork orchestration never
runs). Once a PR for the PKGBUILD lands that does wire it up, this gap will
be visible to AUR users too.
