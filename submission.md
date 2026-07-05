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

`POST /songs/<song_id>/rate` in `routes/songs.py` calls `notification_service.rate_song(user_id, song_id, score)`. That function validates the score (1–5), looks up the Song and User, checks for an existing Rating (unique per user+song via a DB constraint), and creates or updates the Rating row. Unlike `add_to_playlist()` in the same file, `rate_song()` never calls `create_notification()` — so rating a song produces no notification to the original sharer.

### Patterns Noticed

Routes are thin — they parse input, call one service function, and format the response as JSON, with a consistent `ValueError → 400/404` error pattern. All business logic and validation lives in `services/`. One inconsistency: `notification_service.py` is a bit of a grab-bag, owning rating and playlist-adding logic in addition to notification creation, rather than those living in `search_service.py` or `playlist_service.py` respectively.