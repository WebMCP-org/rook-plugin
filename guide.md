Rook is an agent in the user's Chrome. Each Chrome profile with Rook is its own Rook, signed in as that profile's email, with its own threads and its own workspace filesystem.

## The loop

```bash
rook ask "Open the team wiki and list next week's on-call rotation"
```

stdout is Rook's reply as the user sees it in the side panel: its text, then a `file: <path>` line for each image or file it sent, saved under `~/.rook/files/<thread>/`. stderr carries `thread <id> on <email>` and the next command to run. The first command starts `rook serve` and opens Chrome, or Rook's Chrome Web Store page if Rook isn't installed; what only the user can do, stderr spells out.

When a noninteractive call times out, the work continues in Chrome. Run
`rook wait <id>` while the status is still running. See **Exit status** below.
`--timeout` bounds the wait. Give a duration such as `2m`, bare seconds, or
`0` to wait indefinitely. A reply without text or files counts as failed.
Redirect to separate files per call (`> reply.txt 2> err.txt`) or set
`set -o pipefail` before piping to `tee` to keep the exit status.

- `rook ask --thread <id> "…"` follows up in a thread; on a working thread it runs after the current turn. It streams and reports only that message's own turn and ends when that turn does, reporting stopped if a stop skipped it; a later message's turn or human wait is not its own. `--id <uuid>` makes an ask safe to repeat; `--detach` prints the id and returns. stderr says whether the message started, runs after the current turn, or was already submitted under that `--id`.
- `rook show <id>` prints the thread as the user sees it, even mid-turn, `--tools` with its tool calls and their errors; stderr then says if it is still running, needs the user, stopped or failed, and why it failed. `rook stop <id>` ends the current turn or script and skips messages queued behind it; stderr says whether anything was running.
- To redirect a working thread, `rook stop <id>`, then `rook ask --thread <id> "…"`: the thread keeps what it had read and done.
- `rook wait`, `show` and `stop` find a thread id in every connected profile; no `--profile` needed.
- After a failure, `rook ask --thread <id> "Summarize what you did and found, as text only"` recovers the work.
- `rook rename <id> TITLE` sets a thread's title in the user's list. `rook rm <id>…` deletes threads, working ones too, as the side panel's delete does. Your threads sit in the user's list beside theirs: remove one that was only scratch for your task once you have what you need, and keep one the user will want to read or continue.
- When Rook needs a person, `rook wait <id> --wait-human` waits for the user.

## Profiles

Use `rook ls` to inspect profiles without opening Chrome. When several are
connected, ask which to use and pass `--profile <email>` or set `ROOK_PROFILE`.
Rook can open a closed profile or its Web Store page. `rook ps` lists threads.
Its `updatedAt` records a status change, which can predate the last activity.

Agents sharing a home and port use the same `rook serve`. Give each agent
its own thread and use the full ID with `rook rm` because prefixes match
across profiles. A different `HOME` or `ROOK_HOME` can cause a token mismatch.
The daemon inherits its starter's environment. If older clients keep
replacing it, tell the user to update every installed copy.

## The workspace

`rook bash SCRIPT` runs a fresh shell on Rook's workspace at `/`. Piped stdin goes in; stdout, stderr and the exit status come back:

```bash
rook bash 'cat /sites/example.com/export.json' | jq '.rows' > rows.json
base64 < chart.png | rook bash 'base64 -d > /tmp/chart.png'
rook bash 'base64 /tmp/report.pdf' | base64 -d > report.pdf
```

Use `rook bash 'ls -la /'` to discover this profile's workspace. Start with
`/WORKING.md` for open obligations or `/sites/<host>/` for prior work on a
site. Memory and skills are shared across threads. Stage drafts under
`/correspondence`. Writes under `/mounts` can change real files on the
user's disk. Copy important results out of `/executions` before they expire.

- Run `rook bash 'help'` to discover the available shell builtins. Scripts have a time limit and no network, git, node or python. The command returns the script's own exit status.
- Stdin is read only from a shell pipe or file; with nothing piped, add `< /dev/null` if it waits.

## Code

To drive a page with code instead of a prompt, write a script to `/automations/` and `rook run` it. Only `/automations/*.ts` and `.js` run.

```bash
rook bash 'cat > /automations/page-info.ts' <<'TS'
export default async function run(args: { url: string }) {
  const { page } = await browser.getTab({ url: args.url });
  if (page.url() !== args.url) await page.goto(args.url, { waitUntil: "domcontentloaded" });
  return { title: await page.title(), links: await page.locator("a").count() };
}
TS
rook run /automations/page-info.ts --args '{"url":"https://example.com/"}'
```

- stdout is the returned value as JSON; stderr has `execution <id>`, the `console.log` lines and saved file paths. A throw or type error reports failure. `rook stop <thread>` reports a stopped run.
- Globals: `browser`, `workspace`, `ai`, `mcp`, `secrets`, `human` and more. `browser.getTab({ url })` returns `{ page, tabId }`, a Playwright page in the user's Chrome; it reuses a tab at that URL or opens one without waiting for load.
- A run without `--thread <id>` gets a thread of its own, removed once the run ends; its record stays under `/executions`.
- `rook run` waits for completion unless you set `--timeout`. If the wait expires, follow the trace path on stderr for the status, result and logs. An early timeout can precede the trace ID. The thread remains available to `rook stop <thread>`. Use `rook wait` only for prompt turns.

## Sign-ins and secrets

Rook uses its Chrome profile's own sign-ins, so a site, API or MCP server behind the browser's single sign-on needs nothing from you. For a token or key this machine holds, pipe it in: a prompt keeps it in the thread, and `--args` shows it in the process list.

```bash
rook bash 'cat > /automations/put-secret.ts' <<'TS'
export default async function run(args: { site: string; label: string }) {
  const value = (await workspace.readFile({ path: "/tmp/secret" })).trim();
  await workspace.rm({ path: "/tmp/secret" });
  return secrets.put(args, value);
}
TS
print-token | rook bash 'cat > /tmp/secret' && rook run /automations/put-secret.ts --args '{"site":"mcp.example.com","label":"token"}'
rook ask "Connect https://mcp.example.com/mcp with the header Authorization: Bearer {{secret:mcp.example.com/token}}"
```

- The run prints the secret's handle, `{{secret:site/label}}`, which stands for the value in prompts and scripts. Rook does not know the secret is there until a prompt names the handle and what it opens; later threads then find it. Run the pipe again to replace the value. A script's `fetch` reads it on every request. An MCP connection keeps the value it was made with, so ask Rook to connect again.
- `rook tools` lists the tools of connected MCP servers and `rook call` calls one without a prompt.
- For an MCP server that wants AWS SigV4, keep a signing proxy running on this machine and ask Rook to connect `http://127.0.0.1:8000/mcp`. It signs with this machine's AWS sign-in, so Rook holds no key. Without a proxy, pipe in `aws configure export-credentials` and give Rook the handle, the region and the service, and it signs the requests itself.

```bash
# Closing its stdin stops it, hence /dev/null.
npx -y supergateway --stdio "uvx mcp-proxy-for-aws-cli@latest https://…/mcp" \
  --outputTransport streamableHttp --host 127.0.0.1 --port 8000 < /dev/null
```
