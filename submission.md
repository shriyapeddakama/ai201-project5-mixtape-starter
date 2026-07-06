# Project 5: Mixtape Bug Hunt — Submission

## AI Usage

I used an AI coding assistant (Claude Code) throughout this project. Being specific about
how, because the collaboration mattered more in some phases than others.

**Codebase navigation (heavy, reliable).** In the orientation phase I had the assistant
summarize each `services/` file ("what is this module responsible for, what does each
function do?") and trace the route→service call chains (e.g. "how does rating a song reach a
notification?"). This was genuinely useful and low-risk: the answers were checkable against
the code, and I confirmed each trace by reading the functions myself before writing the
codebase map. AI is good at "explain this code I've already found."

**Reproduction (the part that actually caught the bugs).** The decisive tool wasn't AI
explanation — it was *running the code*. I used the assistant to write small reproduction
harnesses (Flask test-client scripts and direct service calls with controlled `datetime`
inputs), then ran them against the seeded DB. The harness output, not the AI's prose, is
what confirmed each bug. For Issue #1 this meant injecting a fixed "now" so the Sunday
condition was deterministic instead of depending on the real date.

**Where the AI (and a plausible reading) would have been wrong — Issue #3.** This is the
clearest example of why "verify by running it" matters. The issue says search shows
duplicates, and reading `search_songs()` the `outerjoin(song_tags)` *looks* exactly like a
duplicate-producing bug — a confident-sounding explanation is easy to generate. But when I
actually hit `GET /songs/search`, there were **zero** duplicates. Only by running the query
two ways (entity-select vs column-select) did the real picture emerge: SQLAlchemy's legacy
`Query.all()` de-duplicates ORM entities, so the fan-out is masked on the entity path. Had I
trusted the plausible explanation and "fixed" a visible duplicate, I'd have been fixing a
symptom that doesn't occur through the API. I used AI to *confirm* the legacy-`Query` vs
2.0-`select()` dedup behavior once I suspected it, but the suspicion came from running the
probe, not from the AI.

**Targeted fact-checks.** I used AI for small, verifiable questions once I'd already
narrowed a bug: e.g. confirming `datetime.weekday()` returns 6 for Sunday (vs
`isoweekday()` = 7) for Issue #1, and whether reusing an already-fetched ORM object after a
commit is safe for Issue #4. I treated these as things to verify, not to take on faith.

**What I did not lean on AI for.** Diagnosing a bug from a description alone before reading
the relevant code — that approach produces plausible-but-wrong leads (Issue #3 is the proof).
The workflow that worked was: read the code → form a hypothesis → run a script to confirm →
then fix. AI accelerated the reading and the script-writing; the confirmation was always
execution.

---

## Milestone 1: Codebase Map

Mixtape is a Flask + SQLAlchemy REST API for a social music app. Users share songs,
rate them, build collaborative playlists, keep listening streaks, and see what friends
are listening to. It is a pure JSON API — there are no HTML templates or frontend, and
there is **no route at `/`** (all endpoints live under `/songs`, `/playlists`, `/users`,
and `/feed`).

### How it runs
- **Entry point:** `app.py` exposes an application factory `create_app()`. Start with
  `FLASK_APP=app:create_app flask run` (PowerShell: set `$env:FLASK_APP` first).
  Do **not** run `python app.py` — it re-imports the module and triggers a SQLAlchemy
  double-registration error.
- **Database:** SQLite (`sqlite:///mixtape.db`), created automatically on startup via
  `db.create_all()`. `seed_data.py` drops and repopulates it with 5 users, 13 songs,
  3 playlists, 10 tags, listening events, and one sample notification.

---

## Main files and what each does

### `app.py` — application factory + DB handle
Defines the shared `db = SQLAlchemy()` instance and `create_app()`. The factory sets
config (DB URI, secret key), calls `db.init_app(app)`, registers the four blueprints
under URL prefixes (`/songs`, `/playlists`, `/users`, `/feed`), and runs `db.create_all()`.
Every other module imports `db` **from `app`**, which is why the factory pattern matters:
importing the app twice would register the models twice.

### `models.py` — the data model (5 entity models + 3 association tables)
Entity models:
- **`User`** — `username`, `email`, `listening_streak` (int), `last_listened_at` (datetime).
  Has a self-referential many-to-many `friends` relationship through the `friendships`
  association table.
- **`Song`** — `title`, `artist`, `album`, `genre`, `shared_by` (FK → User), `shared_at`,
  `share_note`. `shared_by` is the key field for notifications: it identifies the original
  sharer who should be notified about interactions with the song.
- **`ListeningEvent`** — a row per listen: `user_id`, `song_id`, `listened_at`. This is the
  raw event log that both the streak logic and the feeds read from.
- **`Rating`** — `user_id`, `song_id`, `score` (1–5), with a `UniqueConstraint(user_id,
  song_id)` so a user has at most one rating per song (re-rating updates the existing row).
- **`Playlist`** — `name`, `created_by`, `is_collaborative`. Songs are attached through the
  `playlist_entries` association table, **not** a direct FK.
- **`Notification`** — `user_id` (recipient), `notification_type` (e.g.
  `song_added_to_playlist`, `song_rated`), `body` (human-readable text), `read` (bool).

Association tables:
- **`friendships`** — `(user_id, friend_id)`. Symmetric but stored as two rows per
  friendship (seed inserts both directions), so friendship lookups only check one column.
- **`song_tags`** — many-to-many between songs and tags.
- **`playlist_entries`** — the important one: `(playlist_id, song_id)` **plus** a
  `position` integer, `added_by`, and `added_at`. Playlist order is an explicit `position`
  column, not insertion order — code that returns playlist songs must `ORDER BY position`.

IDs are UUID strings (`generate_uuid()`), and each model has a `to_dict()` used to build
JSON responses.

### `routes/` — thin HTTP layer (4 blueprints)
Every route follows the same shape: parse input from the request, call one service
function, and format the response. Routes contain **no business logic** — they translate
`ValueError` from services into `400`/`404` JSON responses.
- **`songs.py`** — `GET /songs/search?q=`, `GET /songs/<id>`, `POST /songs/<id>/rate`,
  `POST /songs/<id>/listen`.
- **`playlists.py`** — `POST /playlists/`, `GET /playlists/<id>`,
  `GET /playlists/<id>/songs`, `POST /playlists/<id>/songs`.
- **`users.py`** — `GET /users/<id>`, `GET /users/<id>/streak`,
  `GET /users/<id>/notifications?unread_only=`, `POST /users/notifications/<id>/read`.
- **`feed.py`** — `GET /feed/<id>/listening-now`, `GET /feed/<id>/activity`.

### `services/` — business logic (where all five bugs live)
- **`streak_service.py`** — `record_listening_event()` writes a `ListeningEvent` and calls
  `update_listening_streak()`, which compares `now.date()` to `last_listened_at.date()`:
  same day = no change, +1 day = increment, larger gap = reset to 1. `get_streak()` reads
  the stored value.
- **`feed_service.py`** — `get_friends_listening_now()` returns each friend's single most
  recent listen within a recency window; `get_activity_feed()` returns the most recent N
  friend events regardless of age.
- **`search_service.py`** — `search_songs()` matches the query against title/artist
  (case-insensitive `ILIKE`) with an `outerjoin` to `song_tags`; `get_song()` fetches one.
- **`notification_service.py`** — `create_notification()` (low-level insert),
  `add_to_playlist()` (adds a song to a playlist **and** notifies the sharer),
  `rate_song()` (upserts a `Rating`), plus `get_notifications()` / `mark_as_read()`.
- **`playlist_service.py`** — `create_playlist()`, `get_playlist_songs()` (ordered by
  `position`), `get_playlist()`, `get_user_playlists()`.

### `tests/`
`test_streaks.py`, `test_search.py`, `test_playlists.py` — pytest suites targeting three of
the buggy services. Run with `pytest tests/`.

### `seed_data.py`
Reproducible fixture builder. Notably it plants data specifically designed to expose the
bugs: songs with 3+ tags (search duplication), listening events both inside and outside the
"listening now" window (stale-feed bug), full playlists (last-song-missing bug), and a
sample playlist-add notification but **no** rating notification (missing-notification bug).

---

## Data flow trace #1 — a friend adds your song to a playlist → you get a notification

This is the notification path that currently *works*, and it's the model the broken
rating-notification path should mirror.

1. **Request:** `POST /playlists/<playlist_id>/songs` with JSON `{song_id, added_by}`.
2. **Route:** `routes/playlists.py::add_song()` validates that `song_id` and `added_by` are
   present, then calls `notification_service.add_to_playlist(playlist_id, song_id, added_by)`.
3. **Service:** `add_to_playlist()`:
   - loads the `Song`, the adder `User`, and the `Playlist` (raising `ValueError` → 400 if
     any is missing);
   - appends the song to `playlist.songs` (writing a `playlist_entries` row) if not already
     present, and commits;
   - checks `song.shared_by != added_by` — i.e. don't notify yourself — and if so calls
     `create_notification(user_id=song.shared_by, type="song_added_to_playlist", body=...)`.
4. **Result:** a `Notification` row is created for the song's **original sharer**. They see
   it later via `GET /users/<sharer_id>/notifications`.

**Key insight:** notifications are always addressed to `song.shared_by` (the sharer), and
the acting user is suppressed from notifying themselves. Any interaction that should notify
the sharer (playlist-add, rating) has to follow this same `song.shared_by` pattern.

## Data flow trace #2 — a user listens to a song → streak updates

1. **Request:** `POST /songs/<song_id>/listen` with JSON `{user_id}`.
2. **Route:** `routes/songs.py::listen()` calls
   `streak_service.record_listening_event(user_id, song_id)`.
3. **Service:** `record_listening_event()` loads the user, creates a `ListeningEvent` at
   `now`, calls `update_listening_streak(user, now)`, and commits.
4. **Streak math:** `update_listening_streak()` compares calendar dates
   (`now.date()` vs `last_listened_at.date()`) and increments, holds, or resets the
   `listening_streak`, then updates `last_listened_at`.
5. **Read back:** `GET /users/<id>/streak` → `get_streak()` returns the stored integer.

---

## Patterns I noticed

1. **Strict route ↔ service split.** Routes do only I/O (parse request, jsonify response,
   map `ValueError`→HTTP status). All logic lives in `services/`. This is why the README
   says "the bugs live in the services layer" — the routes are too thin to hide a bug.
2. **`ValueError` as the not-found / bad-input signal.** Services raise `ValueError` with a
   message; routes catch it and return 400 or 404. There's no custom exception hierarchy.
3. **Everything is UUID-keyed and `to_dict()`-serialized.** Responses are built by calling
   `to_dict()` on models, never by hand-constructing JSON in routes.
4. **Association tables carry data, not just links.** `playlist_entries` has `position`
   (ordering) and `friendships` is stored bidirectionally. Bugs here tend to be about
   *how the extra column is used* (e.g. ordering / slicing) rather than the join itself.
5. **The app factory + single shared `db`** is load-bearing: import discipline (`from app
   import db`) is why `python app.py` breaks but `flask run` works.
6. **Time is UTC-aware but stored values may be naive.** `streak_service` explicitly
   re-attaches `timezone.utc` to `last_listened_at` before comparing — a hint that
   date/time boundary handling is a theme across the streak and feed bugs.

---

## The five open issues (from README tracker)

> Full descriptions are in the Project 5 brief. Recorded here for reference before choosing
> which three to fix.

| # | Title | Affected service |
|---|-------|-----------------|
| 1 | My listening streak keeps resetting | `streak_service.py` |
| 2 | Friends Listening Now shows people from yesterday | `feed_service.py` |
| 3 | The same song keeps showing up twice in search | `search_service.py` |
| 4 | I got notified when a friend added my song to a playlist but not when they rated it | `notification_service.py` |
| 5 | The last song in a playlist never shows up | `playlist_service.py` |

---

## Milestone 2: Bug Reproduction & Root Cause

I attempted to reproduce all five issues against the seeded database before choosing which
three to fix. Results:

| # | Reproduced? | Notes |
|---|-------------|-------|
| 1 | ✅ yes | Only when "today" is a Sunday and the user listened the day before |
| 2 | ✅ yes | Viewer must have a friend whose most-recent listen was hours ago (e.g. darius/simone/kenji all see `nova` who listened 2.1h ago) |
| 3 | ⚠️ not via API, ✅ at SQL level | Search never returns duplicates via the route — SQLAlchemy's legacy `db.session.query(Song).all()` uniquifies ORM entities. The join fan-out is real though (a column-select probe returns 3 rows per 3-tag song), so I reproduced it at the SQL level and fixed the root cause (see RCA). |
| 4 | ✅ yes | Rating a song creates no notification for the sharer |
| 5 | ✅ yes | Every 7-song playlist returns only 6 songs |

**Initially chose #1, #4, #5** (three distinct root-cause archetypes — a boundary
condition, a missing side-effect, and an off-by-one), then went on to fix **#2 and #3 as
well, so all five issues are resolved.** Note on #3: it did not reproduce through the API
(see its RCA), so I reproduced the underlying join fan-out at the SQL level before fixing
it.

Reproduction was done with a harness that drives the real routes via Flask's test client
(and, for #1, calls the streak service with a controlled "now" so the Sunday condition is
deterministic rather than dependent on the wall clock).

### Issue #1 — Listening streak keeps resetting
- **Affected:** `services/streak_service.py`, `update_listening_streak()`
- **How I reproduced it:** The bug only fires on Sundays. Set a user to
  `listening_streak=5`, `last_listened_at =` Saturday 2026-07-11, then call
  `update_listening_streak(user, now=Sunday 2026-07-12)` (weekday 6).
  - **Observed:** streak drops to **1**.
  - **Expected:** streak increments to **6** (they listened on consecutive days).
  - **Control:** the same consecutive-day scenario across Sun→Mon correctly gives **6**,
    confirming the reset is specific to Sunday.
- **Root cause:** [streak_service.py:73](services/streak_service.py#L73) —
  `elif days_since_last == 1 and today.weekday() != 6:`. The `and today.weekday() != 6`
  clause means that when *today* is Sunday (weekday 6), a legitimate consecutive-day listen
  fails the `elif` and falls through to the `else` branch, which resets the streak to 1.
  There is no valid reason for Sunday to be special; the weekday clause should not exist.

### Issue #4 — No notification when a friend rates your song
- **Affected:** `services/notification_service.py`, `rate_song()`
- **How I reproduced it:** `POST /songs/<song_id>/rate` with
  `{"user_id": <darius>, "score": 5}` on a song shared by `simone`, then check simone's
  notifications (`Notification` count for `user_id=simone`).
  - **Observed:** request succeeds (HTTP 201) but simone's notification count stays at
    **0** — no `song_rated` notification is created.
  - **Expected:** simone (the sharer) should receive a notification, mirroring the
    playlist-add flow.
- **Root cause:** [notification_service.py:73-110](services/notification_service.py#L73)
  `rate_song()` saves/updates the `Rating` and commits but **never calls
  `create_notification()`**. Compare `add_to_playlist()`
  ([notification_service.py:64-70](services/notification_service.py#L64)), which correctly
  notifies `song.shared_by` when the actor isn't the sharer. `rate_song()` is missing that
  same "notify the sharer (unless they rated their own song)" step.

### Issue #5 — Last song in a playlist never shows up
- **Affected:** `services/playlist_service.py`, `get_playlist_songs()`
- **How I reproduced it:** `GET /playlists/<id>/songs` for each seeded playlist and compare
  the returned count to the actual number of `playlist_entries` rows.
  - **Observed:** all three playlists have **7** entries but the endpoint returns **6**
    songs; the song at the highest `position` is always missing.
  - **Expected:** all 7 songs returned, in position order.
- **Root cause:** [playlist_service.py:66](services/playlist_service.py#L66) —
  `return [song.to_dict() for song in songs[:-1]]`. The `[:-1]` slice drops the last
  element of the position-ordered list. The query is correct; the slice truncates it. Fix
  is to return all songs (`songs`, not `songs[:-1]`).

**Checkpoint status:** all three chosen bugs can be triggered deliberately and their root
causes are located. No application code has been modified yet.

---

## Milestone 3: Fixes & Root Cause Analysis

Baseline before fixes: `pytest tests/` = **10 passed, 3 failed**. The 3 failures were
`test_streak_increments_on_sunday`, `test_playlist_returns_all_songs`, and
`test_playlist_returns_songs_in_order` — i.e. the suite already pins the correct behavior
for Issues #1 and #5, giving me a ready-made verification harness.

### RCA — Issue #1: Listening streak keeps resetting

- **How I reproduced it:** Set a user to `listening_streak=5` with
  `last_listened_at =` Saturday 2026-07-11, then called
  `update_listening_streak(user, now=Sunday 2026-07-12)` (a controlled `now` so the result
  doesn't depend on the real date). The streak dropped to **1** instead of incrementing to
  **6**. The identical consecutive-day scenario across Sun→Mon gave the correct **6**,
  isolating the failure to Sundays. `tests/test_streaks.py::test_streak_increments_on_sunday`
  encodes the same case (Sat→Sun should give 2, not 1).
- **How I found the root cause:** Traced from the symptom top-down:
  `POST /songs/<id>/listen` → `routes/songs.py::listen()` →
  `streak_service.record_listening_event()` → `update_listening_streak()`. Reading that
  function, the only place a weekday is referenced is the `elif` on line 73. Because the
  reset only happened on Sundays, a condition that treats Sunday specially was the obvious
  suspect. I confirmed with the control run (Sun→Mon works, Sat→Sun doesn't), which pinned
  it to that exact clause rather than the date-diff math above it.
- **The root cause:** Line 73 read
  `elif days_since_last == 1 and today.weekday() != 6:`. `datetime.weekday()` returns 6 for
  Sunday. So when *today* is a Sunday, a genuine consecutive-day listen (yesterday →
  today, `days_since_last == 1`) fails the `elif` guard and falls through to the `else`
  branch, which resets `listening_streak` to 1. The extra `and today.weekday() != 6` clause
  had no legitimate purpose — a streak should extend on any two consecutive calendar days
  regardless of which day of the week it is — but it silently killed every streak whose
  second day landed on a Sunday.
- **My fix and side-effect check:** Removed the weekday clause so the branch is simply
  `elif days_since_last == 1:` ([streak_service.py:73](services/streak_service.py#L73)).
  This restores the documented rule ("listened yesterday → increment"). Side-effect check:
  ran the full `test_streaks.py` — all 5 pass, covering both sides of every boundary:
  new user starts at 1, same-day listen doesn't double-count (`days_since_last == 0`),
  consecutive day increments, and a skipped day (`days_since_last > 1`) still resets to 1.
  The reset path is untouched, so gap-day resets still work.
- **AI usage:** After I located line 73 by reading the function, I used AI to confirm that
  Python's `datetime.weekday()` returns 6 for Sunday (vs `isoweekday()` which returns 7),
  which verified the clause was in fact singling out Sunday. Diagnosis and the control-run
  verification were done by reading/running the code myself.

### RCA — Issue #5: Last song in a playlist never shows up

- **How I reproduced it:** Called `GET /playlists/<id>/songs` for each of the three seeded
  playlists and compared the returned count to the number of `playlist_entries` rows. Every
  playlist had **7** entries but the endpoint returned **6** songs, and the missing one was
  always the entry with the highest `position`. `tests/test_playlists.py` failed identically
  (`test_playlist_returns_all_songs` expected 5 songs, got 4;
  `test_playlist_returns_songs_in_order` expected Track 5 present).
- **How I found the root cause:** Traced `GET /playlists/<id>/songs` →
  `routes/playlists.py::get_songs()` → `playlist_service.get_playlist_songs()`. The SQL in
  that function is correct — it joins `playlist_entries`, filters by playlist, and orders by
  `position` ascending. The `return` statement was the giveaway: `songs[:-1]`. The moment I
  saw the slice I knew it was the cause, because "always missing the last item, in an
  otherwise correctly ordered list" is the exact symptom of dropping the final element.
- **The root cause:** [playlist_service.py:66](services/playlist_service.py#L66) returned
  `[song.to_dict() for song in songs[:-1]]`. The list comprehension iterates `songs[:-1]`,
  which is every element **except the last**. Because `songs` is ordered ascending by
  `position`, the last element is the highest-position (most recently added) song — so that
  song is silently omitted from every non-empty playlist. The query fetched all songs
  correctly; the slice threw one away.
- **My fix and side-effect check:** Changed `songs[:-1]` to `songs` so all fetched songs are
  returned. Side-effect check: ran `test_playlists.py` — all 3 pass, including
  `test_empty_playlist_returns_empty_list` (an empty playlist still returns `[]`, and note
  the old `[:-1]` would also have wrongly returned `[]` for a single-song playlist) and
  `test_playlist_returns_songs_in_order` (ordering by `position` is preserved). The ordering
  and the not-found (`ValueError` → 404) paths are unchanged.
- **AI usage:** None needed — the slice was self-evident once I read the return line. I
  verified by rerunning the tests myself.

### RCA — Issue #4: Notified when a friend adds my song to a playlist, but not when they rate it

- **How I reproduced it:** As user `darius`, issued
  `POST /songs/<song_id>/rate` with `{"user_id": darius, "score": 5}` on a song shared by
  `simone`, then counted simone's `Notification` rows. The request returned **HTTP 201**
  and the `Rating` was saved, but simone's notification count stayed at **0** — no
  notification of any type was created. By contrast, adding the same song to a playlist
  (`POST /playlists/<id>/songs`) did create a `song_added_to_playlist` notification, which
  matched the issue title exactly (playlist-add works, rating doesn't).
- **How I found the root cause:** The issue itself pointed at the contrast between two
  actions, so I read both handlers in the same file. Trace for the working path:
  `POST /playlists/<id>/songs` → `routes/playlists.py::add_song()` →
  `notification_service.add_to_playlist()`, which ends with a `create_notification(...)`
  addressed to `song.shared_by`. Trace for the broken path:
  `POST /songs/<id>/rate` → `routes/songs.py::rate()` →
  `notification_service.rate_song()`. Reading `rate_song()` end to end, it validates the
  score, upserts the `Rating`, commits, and returns — with **no `create_notification` call
  anywhere**. Putting the two functions side by side made it certain: the notification step
  present in `add_to_playlist` is simply absent from `rate_song`.
- **The root cause:** `rate_song()` had no notification logic at all. It is not a wrong
  comparison or a boundary error — it is a missing side-effect. The design (confirmed by
  `add_to_playlist` and by the `notification_type` docstring listing `'song_rated'`) is that
  interacting with a song someone shared should notify that sharer. `rate_song` implemented
  the rating persistence but never performed that notification, so sharers were never told
  their songs had been rated.
- **My fix and side-effect check:** After the rating commit in `rate_song()`
  ([notification_service.py:108](services/notification_service.py#L108)), added the same
  notify-the-sharer pattern used by `add_to_playlist`: if `song.shared_by != user_id`
  (don't notify yourself for rating your own song), call `create_notification(...)` with
  type `song_rated` and a body naming the rater, song, and score. I reused the existing
  `rater`/`song` objects already loaded above, so no extra queries. Side-effect checks
  (scripted against the real routes on a freshly seeded DB): (1) friend rating → exactly one
  `song_rated` notification with a correct body; (2) **self-rating creates no notification**
  (guard works); (3) re-rating an already-rated song still returns 201 and updates the
  score (the upsert branch is untouched); (4) the existing `song_added_to_playlist`
  notification path still fires. Full suite: **13 passed** (up from 10 pre-fix — the two
  previously-failing playlist tests and the streak test now pass, and nothing regressed).
- **AI usage:** I used AI to sanity-check that reusing the already-fetched `rater` and
  `song` objects (rather than re-querying) was safe given the session was still open after
  the commit. Locating the missing call was done by reading the two handlers side by side
  myself.

### RCA — Issue #2: "Friends Listening Now" shows people from yesterday

- **How I reproduced it:** Called `get_friends_listening_now()` (via the real
  `GET /feed/<id>/listening-now` route) for every seeded user and computed how long ago each
  listed friend actually listened. The bug is viewer-dependent: for `nova` all three friends
  genuinely listened <30 min ago (so nothing looked wrong), but for `darius`, `simone`, and
  `kenji` the feed listed `nova`, who last listened **2.1 hours ago** — clearly not
  "listening now." That confirmed the endpoint includes people who stopped listening hours
  ago.
- **How I found the root cause:** Traced `GET /feed/<id>/listening-now` →
  `routes/feed.py::listening_now()` → `feed_service.get_friends_listening_now()`. The query
  itself is reasonable (friends' events since a `cutoff`, ordered desc, deduped to one per
  friend). The only thing that defines "recent" is `cutoff = now - RECENT_THRESHOLD`, so I
  looked at `RECENT_THRESHOLD` at the top of the file — `timedelta(hours=24)`. A 24-hour
  window means "listened at any point in the last day" qualifies as "listening now," which
  is exactly the reported symptom. The seed file confirmed the intended contract: recent
  events are seeded "within the past 30 minutes — should appear" and older ones "should NOT
  appear after fix."
- **The root cause:** `RECENT_THRESHOLD = timedelta(hours=24)`. "Friends Listening Now" is
  meant to show who is listening *right now* (a few minutes), but the recency cutoff was set
  to a full day. Any friend whose most recent listen was within the last 24 hours —
  including yesterday — passed the `ListeningEvent.listened_at >= cutoff` filter and was
  shown as currently listening.
- **My fix and side-effect check:** Changed `RECENT_THRESHOLD` to `timedelta(minutes=30)`
  ([feed_service.py:13](services/feed_service.py#L13)), matching the seed's documented
  "past 30 minutes" contract. Boundary check on both sides: an event **25 minutes** old is
  included, an event **35 minutes** old is excluded. Per-viewer check: `nova` (2.1h) no
  longer appears in anyone's "listening now," while friends who listened 10–20 min ago still
  appear. Side-effect check: `get_activity_feed()` intentionally does **not** use
  `RECENT_THRESHOLD` (it returns the most recent N events regardless of age), and I
  confirmed it still returns older events after the change — so history/activity is
  unaffected, only the live feed tightened. All 13 tests still pass.
- **AI usage:** None for diagnosis — the constant was the single knob controlling recency
  and reading it was enough. I used the seed file's comments (not AI) to confirm 30 minutes
  was the intended window.

### RCA — Issue #3: The same song keeps showing up twice in search

- **How I reproduced it:** First attempt via the real route: `GET /songs/search?q=` for
  every multi-tag song (Crown, Harlem, Lagos, After Hours) returned each song exactly
  **once, zero duplicates** — the reported bug did **not** surface. Rather than fix blind, I
  investigated *why* it didn't reproduce, then reproduced the underlying defect at the SQL
  level: running the service's query but selecting a column (`Song.id`) instead of the
  entity returned **3 rows** for every 3-tag song. So the duplication is real in the query;
  it was only being hidden on the way out.
- **How I found the root cause:** Traced `GET /songs/search` → `routes/songs.py::search()`
  → `search_service.search_songs()`. The query does
  `db.session.query(Song).outerjoin(song_tags, ...).filter(title/artist ilike).all()`. A
  `song_tags` join produces one row per (song, tag) pair, so a song with 3 tags yields 3
  rows — the classic join-fan-out cause of duplicate search results. The reason it didn't
  show up in the JSON is that SQLAlchemy's legacy `Query.all()` de-duplicates identical ORM
  entities by identity map, collapsing the 3 rows back to one `Song` object. I confirmed
  this by selecting `Song.id` (a column, which is **not** entity-deduplicated) and seeing
  the 3 duplicate ids. That made me confident the `outerjoin` is the true root cause: it
  fans out rows, and the only thing preventing user-visible duplicates today is an
  implementation detail of the ORM that would break the moment this query is paginated,
  counted at the SQL level, or rewritten in 2.0 `select()` style.
- **The root cause:** The `.outerjoin(song_tags, Song.id == song_tags.c.song_id)` is both
  unnecessary and harmful. It is unnecessary because the filter matches only `Song.title`
  and `Song.artist` (never a tag column) and tags are loaded independently via the
  `Song.tags` relationship inside `to_dict()`. It is harmful because it multiplies result
  rows by each song's tag count, which is precisely how "the same song shows up twice (or
  three times)" happens — inconsistently, because it only affects songs that have multiple
  tags.
- **My fix and side-effect check:** Removed the `outerjoin(song_tags, ...)` so the query
  selects matching songs directly ([search_service.py:25](services/search_service.py#L25)),
  and dropped the now-unused `Tag`/`song_tags` imports. This eliminates the fan-out at the
  source rather than relying on ORM entity-dedup to mask it. (An alternative one-liner would
  be adding `.distinct()`, but that keeps a pointless join and only papers over the
  duplication; removing the join fixes the actual cause.) Side-effect checks: search still
  returns every matching song, each **once** (`q="a"` → 13 rows, 0 dupes); tags are still
  present and complete in each result (e.g. Crown → `['rap','hip-hop','boom bap']`), proving
  removing the join didn't drop tag data; `tests/test_search.py` and the full suite pass
  (13/13).
- **AI usage:** I used AI to confirm the behavioral difference between SQLAlchemy's legacy
  `Query.all()` (deduplicates ORM entities) and 2.0-style `select()` execution (does not,
  without `.unique()`), which explained why the bug was latent here. I verified the fan-out
  itself by running the column-select probe (3 rows) and the fixed query (1 row) myself.

### Final verification

- `pytest tests/` → **13 passed** (baseline was 10 passed / 3 failed).
- **All five issues fixed.** Manual reproduction of every original symptom no longer occurs:
  - #1 — streaks extend across Saturday→Sunday.
  - #2 — "Friends Listening Now" excludes anyone who last listened >30 min ago.
  - #3 — search returns each matching song once, tags intact (no join fan-out).
  - #4 — rating a friend's song produces a `song_rated` notification.
  - #5 — playlists return all 7 songs, in position order.
- Each fix is an isolated commit on `bugfix/mixtape`:
  - `fix: remove Sunday special-case that reset listening streaks` (Issue #1)
  - `fix: return all playlist songs instead of dropping the last one` (Issue #5)
  - `fix: notify song sharer when their song is rated` (Issue #4)
  - `fix: narrow "listening now" window from 24h to 30m` (Issue #2)
  - `fix: drop song_tags join that duplicated multi-tag search results` (Issue #3)

---

## Setup / run notes (verified on Windows)

```powershell
# from repo root
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python seed_data.py

$env:FLASK_APP = "app:create_app"
flask run   # serves http://127.0.0.1:5000
```

Confirmed: server starts and `GET /songs/search?q=night` returns HTTP 200 with 3 results.
Working branch `bugfix/mixtape` is checked out.
```

pytest tests/   # run the test suites
```
