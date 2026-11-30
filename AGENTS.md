# invideo CLI for agents

The contract an agent needs to drive `invideo`. Paste this file, or the part you
need, into your own agent instructions. `invideo help <topic>` gives the same
facts from the binary itself.

## Setup

- Install: `curl -fsSL https://agents.invideo.io | sh` on macOS and Linux. It
  needs no sudo and writes only `~/.local/bin/invideo`. Windows and the other
  ways are in the [README](README.md#install). `invideo version` prints the
  version.
- Sign in once, as the person: `invideo auth login`. With no browser (over ssh,
  in a container, on Linux with no desktop) it prints a link and a code to enter
  on another device; `INVIDEO_NO_BROWSER=1` asks for that anywhere.
  `invideo auth status` says who is signed in.
- Docs: every command and flag at https://docs.invideo.io/reference/cli, a
  page per job at https://docs.invideo.io (index: https://docs.invideo.io/llms.txt;
  a page's markdown is its URL plus `.md`).
- The sign-in lives in the system credential store. Nothing else is stored.

## The five rules

1. **`--json` on every command.** Without it an answer is `key: value` text, on
   a terminal or in a pipe; `--tsv` gives a list as tab-separated rows with the
   rest on stderr. `--json` is one object on stdout, and a refusal is one object
   on stderr. A usage error (exit 2) is plain text on stderr.
2. **Read, then change, with the token.** `edit show` answers a `state_token`.
   Every change (`edit change`, `branch checkpoint`, `branch restore`,
   `branch new`, `branch final`) takes it as `--token`. A stale token is refused
   with exit 3 and `code: revision_conflict`: read again, rebuild the change
   from what is there now.
3. **`--dry-run` first.** `edit change --dry-run` checks the operations without
   applying them. `gen run --dry-run` prices a generation and checks its inputs;
   nothing starts. `gen run --max-credits <n>` refuses to start when the
   estimate is higher.
4. **Jobs answer a URL; follow it.** Generations and exports answer at once, with
   what they make in `.sequences`. `invideo status <url> … --wait` checks back
   until they are over (`--timeout <s>`, 30 minutes by default, then exit 10; the
   job goes on). Only `status` takes `--wait`; any other command refuses it.
   Then `invideo notebook show <url> --out <dir>` saves the files; `status`
   gives none.
5. **Take a name.** In a project, `invideo agent register --name scout` once,
   then `--as scout` on every command there, or `export INVIDEO_AS=scout`.
   Unnamed commands act as `invideo-cli-<username>`, which every unnamed command
   of that person shares.

## Answers

Every `--json` answer is one object. Besides its own fields it carries:

- `next`: what to run now, in plain words with the commands to use.
- `notice`: something to know, like acting unnamed.
- `as`: the name the command acted as.
- `url`: the URL of what it acted on.

Lists come with `next_offset` when there is more; pass it as `--offset`.

An error is one object on stderr:

```json
{"status":"refused","code":"revision_conflict","message":"Someone's change landed since your read. Read the edit again (`invideo edit show`) and build the change from what is there now.","url":"https://invideo.io/@ws/launch/tree/main/seq-1.1"}
```

## Exit codes

| Code | Meaning | Do |
| --- | --- | --- |
| 0 | ok | |
| 1 | failed (ours, or unknown) | read `message` |
| 2 | usage, or a request that can't be done as asked | fix the command |
| 3 | conflict: the edit changed since your read | `edit show` again, rebuild the change |
| 4 | not signed in | `invideo auth login` |
| 5 | a limit: credits or quota | stop; tell the person |
| 6 | held by moderation: a safety review, not a refusal | wait; `status <url>` again; do not resend. If it ends `failed`, change the input it flagged |
| 7 | transient: nothing ran | run the same command again; `status --wait` retries itself |
| 8 | needs the person's confirmation | stop; ask |
| 9 | update required | `invideo update`, then run it again |
| 10 | `--wait` ran out of `--timeout` | the job goes on: `status` again |

Nothing ran after a 7, so running it again never starts anything twice.
`--idempotency-key <text>` on `gen run`, `edit export` and the `media` commands
that make a file makes any repeat safe.

## Arguments

A command's arguments are flags: `--name value` or `--name=value`.

| Form | Meaning |
| --- | --- |
| `--dry-run` | a true-or-false flag takes no value (`--dry-run=false` turns it off) |
| `--at 1 --at 3.5`, `--at 1,3.5` | a list repeats its flag, takes commas, or JSON |
| `--permissions '{"a":1}'` | an object takes JSON |
| `--operations @ops.json` | `@path` reads a value from a file; `-` reads stdin |
| `--input payload.json` | the whole payload as a JSON object; flags add to it |
| `-i prompt="slow push"` | a model's own inputs, one each, so they never clash with the command's flags; `-i prompt=@prompt.txt` reads a file |

`invideo <command> <subcommand> --help` lists a command's flags.

## URLs

A URL is the handle: every command takes the URL of what it acts on and every
answer gives the URLs to use next. A project's URL names its notebook; under it:

| URL | What |
| --- | --- |
| `<project>` | the project and its notebook |
| `<project>/notebook/<page>` | a page; `#thread-<n>` a thread; `/notebook/seq-<n>.<m>` a sequence (an edit, a generation, an export) |
| `<project>/context`, `/context/<entry>` | the project's context entries and briefs |
| `<project>/assets`, `/assets/<file>` | the project's files |
| `<project>/agents`, `/remote-agents/<name>` | the agents in the project |
| `<project>/tree/<branch>/<seq>` | an edit on a branch |

Give the person the URLs you make: each opens what it names in invideo Editor.

## A session

```sh
invideo project new --title "Launch teaser" --json                 # .url
invideo agent register <project-url> --name scout --json
export INVIDEO_AS=scout

invideo asset upload <project-url> ./shots/*.mp4 --json            # .url of each file
invideo status <upload-url> --wait --json

invideo edit new <project-url> --name "Teaser v1" --json           # .url; exit 7 while the project opens: run it again
invideo edit show <edit-url> --json                                # .state_token, .timeline_id, .objects
invideo edit catalog <edit-url> --ops trim_clip,add_transition --json
invideo edit change <edit-url> --timeline T1 --token <state_token> --operations @ops.json --dry-run --json
invideo edit change <edit-url> --timeline T1 --token <state_token> --operations @ops.json --json
invideo edit check <edit-url> --json                               # .ok, .findings
invideo edit capture <edit-url> --at 1,3.5 --out ./frames --json
invideo branch checkpoint <edit-url> --title "rough cut" --token <state_token> --json

invideo edit export <edit-url> --format video --quality 1080 --json   # .sequences[0]
invideo status <export-url> --wait --json
invideo notebook show <export-url> --out . --json                  # .files
```

Reading a big edit: `edit show` reads a window (`--mode window --start-seconds
0 --end-seconds 30`) or lists one kind of object (`--mode collection
--collection clip`), paged with `--limit`, `--offset` and `--snapshot`.
`edit inspect --ids C4,C7` gives every property you can change on those objects.

Generating: `gen models <project-url> --query "lip sync" --json` finds a model,
`gen model <project-url> --model <id> --json` lists its inputs, then
`gen run <page-url> --model <id> -i prompt="…" --max-credits 50 --json`, then
`status <sequence-url> --wait --json` and
`notebook show <sequence-url> --out . --json`.

## Edit scripts

When a list of operations isn't enough, write the edit as a TypeScript script
that invideo runs on the server:

```sh
invideo sdk types --json                                           # .path (./invideo-sdk.d.ts), .version
invideo edit script <edit-url> --code @cut.ts --mode check --json  # type-checks on the server
invideo edit script <edit-url> --code @cut.ts --mode plan --json   # previews the change and its credits; nothing lands
invideo edit script <edit-url> --code @cut.ts --mode apply --token <state_token> --json
```

- Scripts import from `@iv/*`: `import edit, { frames, seconds } from "@iv/edit"; import { gen } from "@iv/gen"`.
  These modules exist only when invideo runs the script: do not install them
  or run the script locally. The default export does the edit; `--inputs` is
  its argument, as JSON. Only what the declarations name is available:
  anything else is a type error.
- With a shell, include `invideo-sdk.d.ts` in `tsconfig.json` (`"target":
  "ES2022", "module": "ESNext", "moduleResolution": "Bundler", "lib":
  ["ES2022"], "strict": true, "noEmit": true`; scripts have no browser DOM
  globals) and run `tsc --noEmit`. Without one, `--mode check` type-checks the
  script on the server.
- `--mode plan` previews the change and the credits it would spend without
  changing anything; `--mode apply` takes the `--token` from your latest
  `edit show`. A script that generates needs `--max-credits`: the cap the
  person approved, at least what plan says. Never raise it on your own.
- When the version `sdk types` prints differs from the one you saved, the
  declarations changed: save them again. `--version 1.0` pins a release line;
  `--modules @iv/edit` saves fewer.
- Over MCP, `get_sdk_definitions` answers the same declarations (look up a
  name, or search), and `run_script` takes the same modes.

## What mutates and what spends

Safe to run freely: every `show`, `list`, `catalog`, `inspect`, `check`,
`capture`, `media metadata`, `media video.frames`, the `media audio.*` reads
(all but `audio.transcript`), `search`, `status`, `models`, `model`, `inbox`,
`edit script --mode check` and `--mode plan`, `sdk types` (it writes only the
file it names), and any `--dry-run`.

Changes the project: `edit change`, `edit script --mode apply`, `edit new`,
`branch *`, `asset upload`, `asset add`, `context write`, `context edit`,
`notebook new-page`, `notebook mark`, `export *`, `agent register`,
`agent message`, `project new`, `rename`, `media document.pages`, and every `media`
command that makes a new file.

Spends the person's credits: `gen run`, `edit script --mode apply` when the
script generates, `asset add --stock`,
`media audio.transcript` and `media describe` (priced by the file's length;
reading one already made is free), `media ask`, and the `media` commands that
run a model
(`audio.separate`, `audio.clean`, `video.upscale`, `image.upscale`,
`video.removeBackground`, `image.removeBackground`). The other `media`
commands that make a file, like `video.trim`, are free.
Cap `gen run`, `edit script` and those `media` commands with `--max-credits`;
`--dry-run` prices them first (`--mode plan` for a script). `edit export` is
free, and changes the project.

## Working with other agents

Any number of agents, on any number of machines, work in one project.
`agent list` names them, `agent message <agent-url> --text "…"` sends,
`agent inbox <project-url>` reads what came back. invideo's own agents answer
too. `edit point <edit-url>` points at a time or clips for the people watching.
