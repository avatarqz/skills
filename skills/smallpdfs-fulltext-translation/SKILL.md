---
name: smallpdfs-fulltext-translation
description: "Run, resume, and monitor the background full-text Chinese translation of smallpdfs PDFs (translate_all.py). Use when the user asks to start/continue/check the smallpdfs translation, reports it stopped at [n/629], or wants to re-run the job. Covers the resumable cache, status checks, duplicate-process avoidance, and result interpretation."
metadata:
  origin: project
tools: Read, Bash
---

# smallpdfs Full-Text Translation (background job)

## When to Use

- User asks to start / continue / resume the smallpdfs full-text translation ("继续翻译", "now?", "retry").
- User reports the log stopped at `[n/629]` and wants it continued.
- User wants to check translation progress or confirm completion.
- Any work on `/home/webadmin/codebuddy/scripts/translation/translate_all.py` or its cache/logs.

## Key Facts

- **Script**: `/home/webadmin/codebuddy/scripts/translation/translate_all.py`
- **Python interpreter**: the shell PATH is broken for `python3` in this environment. Always invoke `/usr/bin/python3.10` explicitly. `python3` alone reports "command not found".
- **Source PDFs**: `/home/webadmin/codebuddy/pic_site_build/smallpdfs/*.pdf`
- **Output md**: `/home/webadmin/codebuddy/pic_site_build/smallpdfs/zh/*.md`
- **Page-count map**: `/tmp/smallpdfs_pages.json` (one JSON dict of `filename.pdf -> pages`)
- **Per-item cache**: `/tmp/smallpdfs_full_cache/<stem>.json` — written incrementally per block, so the job is **resumable**; re-running skips work already cached.
- **Failure log**: `/tmp/smallpdfs_full_failures.log`
- **Logs**: `log()` appends to `/tmp/smallpdfs_full.log` (script constant `LOG`). A parallel run may also have output redirected to `/tmp/smallpdfs_full_run.log`. Both tails show the same `[n/629]` progress.
- **Total items**: 629 (derived from the page-count map).

## How It Works

1. `main()` reads the page-count map, sorts items by page count ascending (shortest first), then processes each stem.
2. `process()` skips an item if:
   - the md already contains the marker `## 全文（机器翻译）` → status `skip`, or
   - it is a large multi-chapter full text (>100KB and >=3 `### ` headings) → status `skip`.
3. Otherwise it extracts PDF text (`pdftotext`, with EPUB/OCR fallbacks), splits into blocks, translates each block via `translate_pdfs.BingFree` (free Microsoft/Bing web API), and writes the translated body into the md while preserving title / author / year / PDF link / footnotes.
4. Items whose PDF has no extractable text (scans / encrypted / corrupt) are appended to the failure log and return `no-text` (these will **never** translate — that is expected, not a bug).
5. Final log line is `完成：{'skip': N, 'ok': N, 'no-text': N, ...}` — seeing this line means the run finished.

## CLI Options

```bash
/usr/bin/python3.10 /home/webadmin/codebuddy/scripts/translation/translate_all.py --limit 5        # small validation batch
/usr/bin/python3.10 /home/webadmin/codebuddy/scripts/translation/translate_all.py --only smoking   # stems containing keyword
/usr/bin/python3.10 /home/webadmin/codebuddy/scripts/translation/translate_all.py --max-pages 200   # skip >200-page items
/usr/bin/python3.10 /home/webadmin/codebuddy/scripts/translation/translate_all.py                   # full run (resumable)
```

## Standard Procedure

### 1. Check status FIRST (never launch blindly)

```bash
/usr/bin/python3.10 - <<'PY'
import os, glob
# live translate procs (exclude this -c inspector)
alive = []
for p in os.listdir('/proc'):
    if p.isdigit():
        try:
            cmd = open('/proc/%s/cmdline' % p, 'rb').read().replace(b'\0', b' ').decode('utf8', 'replace').strip()
        except Exception:
            continue
        if 'translate_all.py' in cmd and '-c' not in cmd:
            alive.append((p, cmd[:50]))
print('translate procs:', alive if alive else 'NONE')
for log in ['/tmp/smallpdfs_full.log', '/tmp/smallpdfs_full_run.log']:
    if os.path.exists(log):
        lines = open(log, encoding='utf8', errors='ignore').read().splitlines()
        print(f'{log}: {len(lines)} lines | last: {lines[-1] if lines else "none"} | 完成: {"完成" in "".join(lines)}')
full = glob.glob('/home/webadmin/codebuddy/pic_site_build/smallpdfs/zh/*.md')
ok = sum(1 for f in full if '## 全文（机器翻译）' in open(f, encoding='utf8', errors='ignore').read())
print('md total:', len(full), '| with fulltext:', ok)
PY
```

Interpretation:
- **A translate proc is alive and last line is advancing** → do NOT launch another run; just wait. Two concurrent runs write the same md/cache and clobber each other.
- **`完成：{...}` present** → that run is done. Report the final stat; do not restart.
- **No proc and no `完成`** → the run was interrupted; it is safe to (re)launch below.

### 2. Launch / resume in background (only when no live proc)

```bash
/usr/bin/python3.10 /home/webadmin/codebuddy/scripts/translation/translate_all.py 2>&1
```

Use the Bash tool with `run_in_background: true`. Capture the returned `task_id`. The script is resumable, so it skips already-cached items and continues from where it stopped.

### 3. Monitor

- Poll the background task with `TaskOutput(task_id, ...)` or re-run the status snippet.
- Avoid tight loops; check at natural milestones (user "now?" messages or after a reasonable interval).
- When `完成：{...}` appears, report the final stat once and stop.

## Common Pitfalls

- **"Log stopped at [521/629]"** — usually the process is still alive and just slow on a large PDF (e.g. a 200+ page book can take >20 min). Confirm with the `/proc` check before assuming it is stuck.
- **Two different runs** — a manually launched background task (its own stdout log) and a direct `python3 translate_all.py` process (PID like 2036787) can coexist. The one holding `/tmp/smallpdfs_full.log` open is the one writing that file. Check `/proc/<pid>/fd` if you need to know which owns a log.
- **`no-text` items are intentional** — they are scans/encrypted/corrupt PDFs; they cannot be translated and remain in the failure log. Do not treat them as failures to retry endlessly.
- **Do not delete the cache** — `/tmp/smallpdfs_full_cache/<stem>.json` holds partially translated blocks; deleting it discards resume progress.
- **Shell PATH is broken** — `ls`, `grep`, `find`, `python3`, etc. report "command not found". Use `/usr/bin/python3.10` for all Python, and the Glob/Grep/Read tools for file inspection.

## Reference

- Script docstring options and behavior: `/home/webadmin/codebuddy/scripts/translation/translate_all.py` (top of file, `process()`, `main()`).
- Underlying translator: `translate_pdfs.py` (`BingFree`, `_translator`).
- Project memory: `project_smallpdfs_full_translation.md` in this project's memory dir.
