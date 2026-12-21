# 30 Days of Claude Skills

One new [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) every day for 30 days. Each one fixes a specific thing AI gets wrong, lives in its own repo, and comes with a before/after demo you can run.

| Day | Skill | What it fixes |
|---|---|---|
| 1 | [tests-that-bite](https://github.com/arfin-parween/tests-that-bite) | Green tests that catch no bugs. Plants realistic bugs and hardens tests until they're caught. |
| 2 | [bill-shock](https://github.com/arfin-parween/bill-shock) | Code that can run up a surprise cloud or AI bill. Puts a ceiling on every paid code path and shows the cost before and after. |
| 3 | [penny-drift](https://github.com/arfin-parween/penny-drift) | Money code that's off by a cent. Runs 10,000 random orders against an exact reference and fixes the code until zero are wrong. |
| 4 | [migration-rehearsal](https://github.com/arfin-parween/migration-rehearsal) | Migrations that quietly lose data. Runs them on a copy, compares every row, and tests that the rollback really restores the data. |
| 5 | [works-in-my-timezone](https://github.com/arfin-parween/works-in-my-timezone) | Date bugs your own zone hides. Runs your tests in 8 time zones at risky clock times and fixes the code until every run passes. |
| 6 | [worth-the-weight](https://github.com/arfin-parween/worth-the-weight) | Dependencies added for one function. Weighs each against what the code uses, replaces the ones not worth it, and proves with tests nothing changed. |
| 7 | [when-it-breaks](https://github.com/arfin-parween/when-it-breaks) | Error handling nobody tested. Breaks your CLI or job 14 realistic ways and fixes it until every failure says what happened and what to do. |
| 8 | [logs-at-3am](https://github.com/arfin-parween/logs-at-3am) | Logs nobody can use during an incident. Writes the on-call questions first, then fixes the logging until one grep-able line answers each, with no secrets logged. |
| 9 | [form-sense](https://github.com/arfin-parween/form-sense) | Forms that reject real people. Runs your validators against 79 names, emails, phones, postcodes and passwords people really type, and fixes them until nobody is turned away. |
| 10 | [breaking-news](https://github.com/arfin-parween/breaking-news) | Release notes written from commit messages. Diffs the code between versions, finds every breaking change, and fixes the notes and the version until each one is named. |
| 11 | [ten-rows](https://github.com/arfin-parween/ten-rows) | Code that's fast on ten rows. Runs it at growing data sizes, measures queries and time, and fixes N+1 queries and quadratic loops with identical output. |
| 12 | [green-once](https://github.com/arfin-parween/green-once) | Tests that pass once and fail at random. Runs the suite many times, one change at a time, finds why each test flakes, and fixes the cause instead of adding retries. |
| 13 | [eyes-closed](https://github.com/arfin-parween/eyes-closed) | Pages that only work with eyes and a mouse. Prints what a screen reader says at each Tab stop, walks a real task to where it gets stuck, and fixes it with native HTML. |
| 14 | [thirty-chars](https://github.com/arfin-parween/thirty-chars) | Regexes that hang on one bad input (ReDoS). Times every regex on attack strings built from its structure, rewrites the dangerous ones, and proves the fix matches the same inputs. |
| 15 | [at-once](https://github.com/arfin-parween/at-once) | Endpoints that break when requests arrive together (race conditions). Fires the same request many times at the same instant, fixes the race in the database, and proves it holds across several server instances. |
| 16 | [slow-leak](https://github.com/arfin-parween/slow-leak) | Memory that grows with every request until the worker gets OOMKilled. Runs the server under thousands of requests, names the containers that keep growing, and proves memory stays flat after the fix. |
| 17 | [every-row](https://github.com/arfin-parween/every-row) | Paginated APIs and exports that skip or repeat rows when data changes between pages. Walks every page while rows are added and deleted, and proves every row comes back exactly once after the fix. |
| 18 | [charged-twice](https://github.com/arfin-parween/charged-twice) | Retries that charge, book or email twice when a response gets lost. Runs requests through a proxy that drops responses after the server did the work, and proves each operation happens exactly once after the fix. |
| 19 | [every-deploy](https://github.com/arfin-parween/every-deploy) | Servers and workers that cut off requests and leave work half done on every deploy. Sends SIGTERM in the middle of real traffic, counts the damage, and proves a clean shutdown after the fix. |
| 20 | [stay-put](https://github.com/arfin-parween/stay-put) | Pages that jump while they load (layout shift). Loads the page in headless Chrome on a slow network at phone and desktop size, names the cause of every shift, and proves CLS 0 after the fix. |
| 21 | [one-slow-call](https://github.com/arfin-parween/one-slow-call) | One slow or dead dependency that takes the whole app down. Makes it hang under real traffic, measures every endpoint including the ones that never call it, and proves the rest stays up after the fix. |
| 22 | [longer-in-german](https://github.com/arfin-parween/longer-in-german) | UIs that break once they're translated. Renders the page in a pseudo-locale and real translations at phone and desktop size, lists every clipped, truncated, spilling or overlapping label plus untranslated strings and glued sentences, and proves 0 after the fix. |
| 23 | [hundred-misses](https://github.com/arfin-parween/hundred-misses) | Caches that send a crowd to the database every time an entry expires (cache stampede). Runs steady traffic from a cold start, counts backend calls that duplicate one already in flight, and proves one call per key per refresh after the fix. |
| 24 | [excel-ate-it](https://github.com/arfin-parween/excel-ate-it) | Correct CSV exports that Excel damages when someone opens them: lost zeros, IDs as 4.5E+15, sizes turned into dates, notes that run as formulas. Checks every cell against real Excel's rules and proves 0 damaged after the fix. |
| 25 | [mid-rollout](https://github.com/arfin-parween/mid-rollout) | Deploys that break while the old and new version share one database, or after a rollback. Runs both versions side by side through migration, overlap and rollback, counts failed requests and silently wrong data, and proves 0 after the fix. |
| 26 | [half-written](https://github.com/arfin-parween/half-written) | Programs that lose or double data when they're killed while saving. Kills yours dozens of times as its files change, checks what's left, runs it again, and proves every kill ends in a good state after the fix. |
| 27 | [not-yours](https://github.com/arfin-parween/not-yours) | APIs that check you're logged in but not that the thing is yours. Replays one user's requests as another user, checks what really leaked or changed, and proves everyone but the owner is refused after the fix. |
| 28 | [never-restored](https://github.com/arfin-parween/never-restored) | Backups that say "ok" every night and can't be restored. Backs up while the app is busy, restores and compares, breaks the source to see if anyone would notice, and proves complete restores and loud failures after the fix. |
| 29 | [last-save-wins](https://github.com/arfin-parween/last-save-wins) | Edits that vanish when two people have the same form open. Lets two people edit the same record in every way that matters, lists each change lost while both saw "Saved", and proves none are after the fix. |
| 30 | [own-medicine](https://github.com/arfin-parween/own-medicine) | Skills whose own files aren't true any more. Runs every documented command and README demo, asks Claude real questions to see if the skill opens, and found something to fix in 10 of the other 29. |

## Install a skill

Every skill installs the same way, with one command:

```bash
git clone https://github.com/arfin-parween/<skill-name> ~/.claude/skills/<skill-name>
```

Each skill's README has the details and a demo.

## License

MIT
