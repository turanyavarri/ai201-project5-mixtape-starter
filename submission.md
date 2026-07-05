# Mixtape Bug Hunt — Submission

## AI Usage

I used Claude throughout this project for codebase orientation and debugging support, not for blind code generation.

**Orientation:** I pasted `models.py` and all five service files, and Claude helped me summarize each file's responsibility and trace the "user rates a song" data flow for my codebase map. This was useful for quickly identifying that `notification_service.py` owned logic (rating, playlist-adding) that seemed like it belonged elsewhere — a pattern I later relied on when investigating bug #4.

**Investigation:** For each bug, Claude pushed me to reproduce it live (via `flask shell` and HTTP requests) before proposing any fix, rather than jumping straight to a diagnosis. For the streak bug (#1), I initially didn't understand why `today.weekday() != 6` caused a reset instead of an increment — Claude walked me through Python's `weekday()` numbering step by step until I could explain the root cause myself, rather than just handing me the fix.

**Where I had to do the real work / verify things myself:** When my notification fix for bug #4 appeared not to work, Claude didn't just assume the code was wrong — it asked me to verify the file on disk actually matched what I intended, and I discovered the actual problem was environmental: my Flask dev server hadn't reloaded the edited file since I hadn't started it in debug mode. Restarting it fixed the issue. This was a good reminder that not every "bug" is in the code being tested.

**What Claude didn't do:** Claude did not tell me which lines were buggy before I'd read the code and reproduced the issue myself — for bug #5, I noticed the `songs[:-1]` slice on my own while reading `playlist_service.py`, and Claude had me verify it against the query logic and the function's docstring before confirming it as the root cause.

---

## Codebase Map

### Main Files

- **models.py** — Defines 7 SQLAlchemy models: User, Tag, Song, ListeningEvent, Rating, Playlist, Notification. Three association tables handle many-to-many relationships: `friendships` (symmetric User↔User), `song_tags` (Song↔Tag), and `playlist_entries` (Playlist↔Song — notably carries extra columns: `position`, `added_by`, `added_at`, so playlist membership is ordered and attributed, not just a plain join).
- **routes/songs.py** — Search, song detail, rating, and listening endpoints. Delegates to `search_service`, `notification_service`, and `streak_service`.
- **routes/playlists.py** — Playlist creation, detail, song listing, and adding songs. Delegates to `playlist_service` and `notification_service`.
- **routes/users.py** — User profile, streak lookup, and notification retrieval/read-marking. Delegates to `streak_service` and `notification_service`.
- **routes/feed.py** — "Listening now" and general activity feed. Delegates to `feed_service`.
- **services/streak_service.py** — Owns listening-streak increment/reset logic based on calendar-day gaps between listens.
- **services/feed_service.py** — Two feed functions: `get_friends_listening_now` (last 24 hours, deduped to one song per friend) and `get_activity_feed` (most recent N events, no recency filter).
- **services/search_service.py** — Song search by title/artist substring match, outer-joined against tags.
- **services/notification_service.py** — Central notification creation/retrieval. Also owns `rate_song` and `add_to_playlist` — rating and playlist-adding logic live here rather than in their "own" services.
- **services/playlist_service.py** — Playlist creation and retrieval, including ordered song listing via `playlist_entries.position`.

### Data Flow — User rates a song

`POST /songs/<song_id>/rate` in `routes/songs.py` calls `notification_service.rate_song(user_id, song_id, score)`. That function validates the score (1–5), looks up the Song and User, checks for an existing Rating (unique per user+song via a DB constraint), and creates or updates the Rating row. Unlike `add_to_playlist()` in the same file, `rate_song()` never calls `create_notification()` — so rating a song produces no notification to the original sharer. *(This gap became Issue #4 — see Bug Fixes below for the fix.)*

### Patterns Noticed

Routes are thin — they parse input, call one service function, and format the response as JSON, with a consistent `ValueError → 400/404` error pattern. All business logic and validation lives in `services/`. One inconsistency: `notification_service.py` is a bit of a grab-bag, owning rating and playlist-adding logic in addition to notification creation, rather than those living in `search_service.py` or `playlist_service.py` respectively.

---

## Bug Fixes

### Issue #5: The last song in a playlist never shows up

**How I reproduced it:** Queried the `Late Night Vibes` playlist directly via `flask shell`, confirming 7 songs existed in `playlist_entries`. Hit `GET /playlists/<id>/songs` and got back only 6 songs (`"count":6`) — missing "Free Throws."

**How I found the root cause:** Traced the route to `playlist_service.get_playlist_songs()`. The SQLAlchemy query correctly joins `playlist_entries`, filters by playlist ID, and orders by `position` ascending — so the ordering logic itself was fine. The final line, `return [song.to_dict() for song in songs[:-1]]`, slices off the last element of that already-correct list before returning it. The function's own docstring states "This function returns all songs in the playlist," directly contradicting the `[:-1]` slice — confirming this was a mistake, not intentional truncation.

**The root cause:** The query builds a fully correct, position-ordered list of every song in the playlist. The return statement then discards the last item in that list via Python slicing (`songs[:-1]`), so the song in the highest position is always silently excluded from the response, regardless of playlist size.

**My fix and side-effect check:** Changed `songs[:-1]` to `songs`, returning the full list. The existing test suite (`tests/test_playlists.py`) already encoded the correct expected behavior — `test_playlist_returns_all_songs` (asserting `len == 5`) and `test_playlist_returns_songs_in_order` were failing before the fix and passed afterward. Ran the full suite (`pytest tests/`) to confirm no other tests regressed, and re-verified against the live `/playlists/<id>/songs` endpoint that all 7 songs, including "Free Throws," now appear.

---

### Issue #1: My listening streak keeps resetting

**How I reproduced it:** The existing test `test_streak_increments_on_sunday` in `tests/test_streaks.py` already encoded a clean reproduction: it calls `update_listening_streak()` for a Saturday listen (streak → 1), then a Sunday listen the next day, and asserts the streak increments to 2. Running the suite showed this test failing with `assert 1 == 2` — the streak was reset instead of incremented.

**How I found the root cause:** Read `update_listening_streak()` in `streak_service.py` and traced the exact branch taken for `days_since_last == 1`. Found the condition also required `today.weekday() != 6`. Checked Python's `datetime.weekday()` numbering and confirmed Sunday returns `6`, meaning the check evaluates to `False` specifically on Sundays — the one day it seemed designed to special-case.

**The root cause:** The `elif` branch that increments the streak required both `days_since_last == 1` and `today.weekday() != 6`. Since Sunday's `weekday()` value is exactly `6`, any consecutive-day listen that happens to fall on a Sunday fails this second condition and falls through to the `else` branch, which resets the streak to 1 instead of incrementing it — even though the user listened on consecutive days.

**My fix and side-effect check:** Removed the `and today.weekday() != 6` clause entirely, since no documented streak rule (per the function's docstring) treats Sunday differently from any other day. Ran `pytest tests/test_streaks.py`, confirming all 5 tests pass, including the previously-failing Sunday test. Ran the full suite (`pytest tests/`) to confirm no regressions elsewhere.

---

### Issue #4: Missing notification when a friend rates your song

**How I reproduced it:** Used `flask shell` to check notifications for a song's sharer before rating (1 existing notification, from a playlist add). Submitted a rating via `POST /songs/<id>/rate` as a different user, using `Invoke-RestMethod` (PowerShell's native equivalent to curl). The rating succeeded (returned a valid `Rating` object), but re-checking notifications showed the count unchanged at 1 — no new notification was created.

**How I found the root cause:** Compared `rate_song()` to `add_to_playlist()` in `notification_service.py`, since both should notify the song's original sharer after a friend interacts with their song. `add_to_playlist()` calls `create_notification()` after committing its main change, guarded by a `song.shared_by != added_by_user_id` check. `rate_song()` performs its main action (saving the `Rating`) and commits, but never calls `create_notification()` at all — confirmed by reading the function start to finish with no such call present.

**The root cause:** `rate_song()` is missing a notification step entirely. It's not a logic error in an existing condition — the function simply never had the "notify the sharer" behavior implemented, unlike its sibling function `add_to_playlist()`, which follows an established pattern in the same file.

**My fix and side-effect check:** Added a `create_notification()` call after `db.session.commit()` in `rate_song()`, mirroring `add_to_playlist()`'s pattern: guarded by `song.shared_by != user_id` so a user isn't notified for rating their own song, with a `notification_type` of `"song_rated"`. Chose to fire the notification on both new ratings and updates to an existing rating, since a friend re-rating a song is still a meaningful interaction worth notifying about. Ran the full test suite (`pytest tests/`) — all 13 tests passed, confirming no regressions. Verified live: rated a song as a different user, confirmed a new `song_rated` notification appeared for the sharer with the correct body text. (Note: initially the fix appeared not to take effect — the running `flask run` server hadn't reloaded the edited file since debug mode wasn't enabled. Restarting the server resolved this.)