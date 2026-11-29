# CLAUDE.md

Notes for making changes. User-facing docs are in README.md.

## Shape

- One executable file, `adguard-manager` (no `.py`), Python 3.9+, stdlib only. Keep it that way: no deps, no package split.
- No tests, no CI. Check with `python3 -m py_compile adguard-manager` and a manual run against AdGuard Home (tested on v0.107.79).
- Screenshots: `tools/screenshot out.png [KEY ...]` runs the app in a pty against a fake AdGuard Home with sample data and saves a PNG (also prints the screen as text). Keys: `F2`, `Down`, `Enter`, `Esc`, `wait:2`, or text to type. `--new-every 2` adds a query every 2s to show refreshes; `--slow 3` makes the fake server take 3s per answer. `--entries 1500` sets the fake log size (default 60; over 500 to show loading older entries). Before shot: `git fetch origin main && git show origin/main:adguard-manager > /tmp/old && tools/screenshot --app /tmp/old before.png ...`. Needs `python3 -m pip install pyte pillow` (the tool only; the app stays stdlib). UI-changing PRs attach before/after shots.
- PRs are squash-merged with a short plain-English title, e.g. `Ctrl+Q quits like F10 (#6)`.

## Map (top to bottom)

| Part | What |
|------|------|
| constants | `LOG_LIMIT`, `FIRST_PAGES`, `PAGES`, `KEEP`, `OLDER`, `AUTO`, `PAD`, `CLIENT_MAX`, `DETAIL_ROWS`: all tuning lives here |
| `Api` | thin urllib wrapper over `/control/*`. `request()` maps 401/403 to `AuthError`, everything else (HTTP, URL, timeout, 429) to `RuntimeError` |
| `load_conf`/`save_conf` | JSON at `$XDG_CONFIG_HOME/adguard-manager.json`, mode 600. Keys: `url`, `cookie`, `ignore`, `client` |
| curses helpers | `addstr` (clips, never raises), `footer`/`footer_layout`, `scroll`, `more_marks` (▲/▼ on the first/last list row when more is hidden), `in_thread`, `mouse`, `Field` |
| popups | `login_form`, `choose` (filterable list), `ask` (one-line input), `confirm` |
| `RulesView` | F2 screen: custom rules list; edit/add/delete change `rules` locally and log `ops`; Back (`leave()`) asks, then `submit()` |
| log helpers | `verdict`, `client_name`, `qname`, `levels`, `covers`, `clip`, `row_buttons`, `key`, `fetch_new` |
| `LogView` | main screen: query log, details pane, F-key actions, background fetching |
| `main` | colors, mouse, IXON off, login loop, write conf on exit if changed |

## Conventions

- Keys come from `get_wch()`: `str` for characters, `int` for `curses.KEY_*`. Check both forms where needed (`"\x7f"`, `"\b"`, `KEY_BACKSPACE`; `"\n"`, `"\r"`, `KEY_ENTER`). Ctrl+Q is `"\x11"`.
- Commands live on F-keys only, because any printable key types into the filter. Each view has an `actions` dict `{KEY_Fn: method}` in its run loop; F9/F10 are handled before it.
- Adding a key means updating three places: the `actions` dict, `keys()`/`KEYS` (footer), and the README key table plus the module docstring.
- Footer labels must be `"F<n>"` when the list is passed to `mouse()`; it turns a footer click into `KEY_F0 + int(key[1:])`. `login_form` uses other labels and does not pass them to `mouse()`.
- Errors: actions raise `RuntimeError` and the loop shows it in `self.msg`. `AuthError` is not caught in views; it goes up to `main`, which drops the cookie and shows the login form again.
- Status text goes in `self.msg` (right side of the footer). Messages are prepended like `"Ignoring x; " + self.msg` after `apply()` rewrites it.
- After a popup closes, `choose`/`ask` call `scr.touchwin()`, so the caller just redraws.
- Mouse: `main()` sets `mouseinterval(0)`, so ncurses reports raw press/release; `mouse()` treats BUTTON1_PRESSED as the click and times double clicks itself (`DOUBLE_CLICK`). Don't go back to BUTTON1_CLICKED: touchpad taps with libinput tap-and-drag hold the release back past ncurses' 166ms click window, so taps never became clicks.
- Mouse: a row click sets `self.pad = 0` for one draw so the clicked row doesn't move. Buttons (`row_buttons`) show only on the selected row and map to F4/F6. On the selected row a client click calls `set_client`, a domain click sets `self.part = (entry, suffix_at(...))`, which F4/F6 use instead of their menu; a second click on that part offers F6/F4 in a `choose` popup; any other click on the row clears it, and `draw()` drops it once the selection moves. `self.on_client` is the same for a picked client. Left/Right/Enter go through `row_key()`, which returns an F key to run (clicks reuse it by turning into `"\n"`).

## LogView data flow (the tricky part)

- `cache[search] -> entries`, newest first. `search` is the client IP while filtering by client (the server search also matches domains, so `apply()` filters on the exact IP too), else `""`. `all` = `cache[search]`.
- `apply(keep, jump)` rebuilds `rows` from `all` in one pass (it runs on every key typed, over up to `KEEP` entries): client filter, ignore list (`ignored()` against a set, skipped while `show_ign`), typed filter. `keep` is found by identity. Call it after anything that changes `all`, `ignore`, `show_ign`, `typed` or `client`.
- `set_client` seeds `cache[ip]` from `cache[""]` (and `more[ip]` from its oldest time), so a client filter shows at once and only fetches the gap and older pages.
- Loading: `got_first` (20 rows) -> `got_more` pages of 100 until `LOG_LIMIT`, with `more[search]` holding the `older_than` cursor. While no row has arrived yet, an empty page with a cursor (quiet client, partial scan) keeps `more` going, since `want_older()` needs an oldest entry. `fetch_new` goes backwards from newest and stops at the first known `key()`; if the gap is more than `KEEP` the list is replaced.
- Older than the first load: `want_older()` is true while the end of the list is on screen (`top + body >= len(rows)`: scrolled to the bottom, or a filter leaves the screen part empty), the first load is done and `len(all) < KEEP`. `idle()` then fetches `OLDER` entries older than `older_cursor()` (kind `"older"`, after `"more"` pages and after due new entries) and `got_older` appends them. **AdGuard scans only part of the log per search request** (real server 2026-11-28: about 4h per request; a rare term gets 6-30 rows, a missing one 0 rows, each with a cursor), so a short or empty page is NOT the end: only an empty `oldest` cursor is. `older_at[search] = (key(all[-1]), cursor)` keeps the server's cursor while it still follows the list's oldest entry, and `older_cursor()` falls back to `all[-1]["time"]` otherwise. `fetch_new` likewise goes on past short or empty pages, until the cursor passes the newest known entry's time (then everything newer was scanned); an auto refresh stops at the first empty page instead (a client quiet for days would cost a dozen long scans every interval; F5 scans deep), and running out of pages with few new entries is complete, not a list replacement. `bottom` holds searches whose oldest entry is the server's oldest (an empty cursor); a `KEEP` cut-off in `got_new` clears it. The fake server scans `Fake.scan` (2000) entries per search request to match. `got_new` never cuts the rows on screen or above them (scrolled down in a busy log, each refresh would otherwise drop the rows being read), and `got_older` doesn't cut at all, so `all` can pass `KEEP` while the bottom is in view; the next refresh after scrolling up trims it.
- Typed filter + older entries: `want_older()` stands back while a term is typed and `want_deep()` takes over (end of list on screen, `TYPE_PAUSE` after the last key). It asks the server with `search=deep_term()` (the longest wanted term, as the server's search is one literal substring with no AND; all-clients view only, as a client view's server search is the client) for `OLDER` entries older than the loaded list, so every row is a match. They go in records in `deep` (a list of up to `DEEP_KEEP` dicts: `used` terms searched, `anchor` = key(all[-1]), `rows`, `cursor` = the server's `older_than` to go on from, `done` = empty cursor), not in `cache`, so the unfiltered list never gets holes. A record is valid while every term in `used` is a substring of some wanted typed term, as each shown row must then contain it and its pages hold all such rows over their time range, and while `all[-1]` is still its anchor (`got_new` doesn't cut while any valid record exists, even one with no rows yet). `deep_record()` picks among valid ones: done first, then the one reaching furthest back. Going on with a new longer term makes a copy with that term added, so the shorter term's record survives: "fi" → "fid" → Backspace → "fid" searches only twice ("net" → "net facebook" keeps the rows and goes on with the longest term). `apply()` walks `all` then `deep_rows()`. AdGuard's `search` is a case-insensitive substring of domain, client IP or client name (checked on the real server 2026-11-28); the fake server matches the same. A failed older fetch sets `older_after` 30s ahead instead, so it can't retry in a tight loop.
- Background: all query log fetches run in a thread, one at a time. `idle()` runs on every loop pass (key or not): it collects a finished job, or starts one when `due()`. `self.job = (kind, search, base list, Future, start time)`. The result is thrown away if the view switched or the list object changed (`is not base`). `wait_ms()` sets the `get_wch` timeout (50ms while a job runs).
- `refresh()` (F5, F3, client clicks) never waits on the server: it shows what is cached, drops a job for another view, and sets `asked`, so `idle()` fetches new entries next (before older pages) and reports "N new". `status()` adds "Loading…" / "Waiting for the server Ns…" to the footer while a job runs. Filter list names (`lists`) load once in `lists_job`.
- F6, the rules screen and logout still make network calls on the main thread and block; `Api.waiting` (set to `LogView.busy`) puts "Waiting for <url>…" in the footer before each one. Threads never touch curses, so `request()` calls it only on the main thread. A view that blocks for long (`RulesView.run`) calls `scr.timeout(-1)`, and `LogView.run` resets it on exit for the login form.
- F6 stores undo state on the entry dict itself: `f6` (ops list) and `was_reason`/`was_rules`/`was_service_name`. Prepending new entries keeps the same dicts; a full list replacement loses it.
- Rule edits always re-read rules from the server first (`user_rules()`), change that list, then `set_user_rules()`, so web UI edits made meanwhile are kept. Keep this when adding rule operations. `RulesView` batches: it compares the fresh list to `saved` (as loaded) and, if they differ, replays `ops` by rule text.
- `check_host` matches by name only; answer-IP rules don't show there, so `toggle_block` still adds the allow rule when other rules matched.

## Drawing

- `LogView.draw`: header row, list (`body` rows), `─ Details ─` pane (`DETAIL_ROWS`, grows for wrapped text, dropped when the screen is too short), footer on the last line. The client column width fits the visible names (also while filtering by client), capped at `CLIENT_MAX`; it grows at once, but shrinks one cell per second and only while scrolling (`cw`, `cw_at`).
- `addstr` drops the last cell of the bottom row (curses errors writing the bottom-right corner). Always draw through it, never `win.addstr` directly.
- Colors: pair 1 red (BLOCK/errors), 2 green (ALLOW, `@@` rules), 3 cyan (REWR), 4 grey (ignored rows, shown with F7); default background.

## Disk/network goals (keep them)

- The config file is written only at login and, on exit, when it differs from disk. No writes on refresh.
- Small first fetch, small refresh pages; never refetch what's cached.
