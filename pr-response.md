# PR Response Doc — CineLog Watchlist Feature

## AI Usage
I used Claude Code for this project, and used it deliberately in the order the assignment recommends: I had it read `models.py`, `services/collection_service.py`, and `tests/test_collection.py` in full *before* looking at any of the six review comments, so the naming convention (`verb_to_noun`), the dedup pattern (`AlreadyInCollectionError` + a `filter_by(...).first()` check before insert), and the fixture structure (`app` / `sample_user` / `sample_film`) were already understood before Comments 1–3 were addressed — each fix and the new test file are directly modeled on that existing code, not generated from a generic template.

For Comments 4 and 5, I made sure every factual claim in the argument was checked against the actual code rather than asserted generically: before writing the Comment 4 position, I re-read `get_watchlist()` to confirm it really does return every entry regardless of `public` (it does — the field is serialized but never filtered on), which is the load-bearing fact of that argument. Before Comment 5, I confirmed `date_added` is already present in `get_watchlist()`'s output dict, which is what makes "leave recency-sorting to the client" a real option rather than a hand-wave. Both arguments are grounded in what this specific codebase does today, not general privacy/UX advice.

Claude Code also handled the git mechanics — the rebase onto `upstream/main`, resolving the `.gitignore` conflict and the silent `WatchlistEntry`/UUID gap, and the final interactive rebase (reorder + reword + squash) that produced the 10-commit history below. I reviewed the resulting diffs and commit messages for accuracy rather than accepting them uninspected.

## Comment 1 — Rename
**What I did:** Renamed `save_to_watchlist()` to `add_to_watchlist()` in `services/watchlist_service.py` to match the `verb_to_noun` convention already used by `add_to_collection()` / `remove_from_collection()` / `get_collection()` in `collection_service.py`. Updated the one call site in `routes/watchlist/watchlist.py` (both the import line and the function call in `add_film`).

**How I verified:** Ran `grep -rn "save_to_watchlist" --include="*.py" .` across the repo after the rename — zero matches remained. Ran the full test suite (`pytest tests/ -v`) to confirm nothing else referenced the old name.

## Comment 2 — Deduplication
**What I did:** Added an `AlreadyInWatchlistError` exception (mirroring `AlreadyInCollectionError`) and a duplicate check in `add_to_watchlist()` that queries `WatchlistEntry.query.filter_by(user_id=..., film_id=...).first()` before inserting — exactly the pattern `add_to_collection()` uses. Also updated the `/watchlist/<user_id>/add` route to catch `FilmNotFoundError` (404) and `AlreadyInWatchlistError` (409), matching how `routes/collection.py` handles the same two error cases for collections.

**How I verified:** Wrote `test_add_to_watchlist_duplicate_raises` (Comment 3 test file) which adds the same film twice and asserts the second call raises `AlreadyInWatchlistError` and that only one row exists in the table afterward. Full suite passes.

## Comment 3 — Missing test
**What I did:** Created `tests/test_watchlist.py` using the same `app` / `sample_user` / `sample_film` fixtures as `tests/test_collection.py`. Added `test_add_to_watchlist_nonexistent_film_raises`, modeled directly on `test_add_to_collection_nonexistent_film_raises` — same fake-UUID approach, same `pytest.raises(FilmNotFoundError)` assertion. I also included the happy-path and duplicate tests in the same file since `CONTRIBUTING.md` states new service functions need all three (happy path, conflict, nonexistent ID).

**How I verified:** `pytest tests/test_watchlist.py -v` — all 3 tests pass. Then `pytest tests/ -v` to confirm the full suite (7 tests) is green.

## Comment 4 — Default visibility
**My position:** Keep `public=True` as the default for now, but I'm adding an explicit `public` parameter to `add_to_watchlist()` and the `/add` endpoint (see Stretch Features) so callers can override it — the default shouldn't be the *only* way to set visibility.

**Reasoning:** I looked at how the `public` field is actually used before deciding, and it isn't used at all yet — `get_watchlist()` returns every `WatchlistEntry` for a `user_id` regardless of its `public` value; the field is stored and serialized in `to_dict()`, but nothing in the current code path filters on it. There's no route today that lets one user view another user's watchlist, and no auth/session layer that would even know who "the viewer" is. Given that, defaulting to `False` right now would be misleading: it would look like a privacy control while doing nothing, since a private entry and a public entry are returned identically by every existing code path. `public=True` at least reflects reality — CineLog's existing behavior for `CollectionEntry` (already-watched films) has no visibility field at all and is implicitly public, so `WatchlistEntry` defaulting to `True` keeps the two entities consistent with each other and with how the rest of the app currently behaves.

**Tradeoff acknowledged:** This is a "safe because unenforced" argument, not a "correct forever" one. A watchlist can reveal more about a user's current interests/taste than a completed-viewing log does (e.g., surfacing that someone wants to watch something before they've watched or reviewed it), so once a real cross-user viewing endpoint and auth layer exist, I'd expect this default to be revisited alongside actual enforcement in `get_watchlist()` — flipping the default without also filtering on it would just move the misleading-privacy problem in the other direction (users who never touch the flag would silently get `True` while believing entries default to hidden). I'm not closing that door — I'm just not solving an access-control problem with a default value when no access control exists yet.

## Comment 5 — Sort order
**My position:** I'm keeping the existing alphabetical (`Film.title.asc()`) order as the default rather than switching to `date_added` descending. I want to push back on this one rather than just comply.

**Reasoning:** `CollectionEntry` and `WatchlistEntry` model different real-world actions, and I don't think the same sort convention automatically transfers between them. A collection is a log of films *already watched* — it's inherently chronological, so "newest first" matches the mental model of a diary. A watchlist is a *queue of intent* that a user builds up over weeks or months and returns to repeatedly to decide what to watch next — that's closer to a reference list than a timeline. For a list someone re-scans regularly, a stable alphabetical order makes it faster to check "is X already on here?" or find a specific title, whereas date-added order reshuffles every time something new is added and pushes older (but still unwatched) entries further down — the same "buried at the bottom" problem that plagues recency-sorted to-do and reading-list apps.

**Engagement with reviewer's point:** You're right that most users want to see what they added recently, and for a long watchlist that's a real cost of alphabetical order — I'm not dismissing that. But `get_watchlist()` already returns `date_added` in every film dict (`film_dict["date_added"] = entry.date_added.isoformat()`), so that information isn't lost — any client (or a future `?sort=` query param) can already re-sort by recency without a backend change, whereas the reverse (recovering alphabetical order after hard-coding date-added) would require the same amount of work. Given that a real distinction exists between the two entities' domain semantics, and the data needed for either sort is already in the payload, I'd rather keep the backend default aligned with the watchlist's "queue you scan" usage pattern and leave recency-sorting as a client-side or opt-in concern rather than hard-coding it as the only order. Happy to revisit if usage data says otherwise once there's a real frontend.

## Comment 6 — Rebase
**What conflicted:** I ran `git fetch upstream && git rebase upstream/main`. Two things came up:

1. A textual conflict in `.gitignore` — main had already gained its own `chore: add .gitignore` commit (with a `.pytest_cache/` entry I didn't have) while I'd independently added my own `.gitignore` at the start of this branch. Git flagged this as a normal add/add conflict.
2. A *silent* conflict that git did not flag at all: `main`'s refactor (`refactor: migrate film IDs from integer to UUID`) changed `Film.id` and `CollectionEntry.film_id` from `Integer` to `String(36)`, and — because `WatchlistEntry` didn't exist on `main` yet — the refactor commit's diff to `models.py` never touched it. None of my commits on `feature/watchlist` touch `models.py` either (I only ever edited `services/watchlist_service.py`, the watchlist routes, and tests). So when git replayed my commits on top of the new `main`, there was no patch hunk for `models.py` to conflict — my branch just quietly inherited `main`'s version of the file, which has no `WatchlistEntry` class at all. The rebase reported "Successfully rebased" with zero conflicts, but `pytest` immediately failed on `ImportError: cannot import name 'WatchlistEntry' from 'models'`.

**How I resolved it:**
- For `.gitignore`: merged both versions by hand, keeping every entry from both sides (`.pytest_cache/` from main's commit plus `.venv/`, `venv/`, `*.db`, etc. from mine).
- For the model gap: re-added the `WatchlistEntry` class to `models.py` after the rebase completed, this time with `film_id = db.Column(db.String(36), db.ForeignKey("film.id"), nullable=False)` to match the new UUID `Film.id`, instead of the old `db.Integer` column. I also fixed the now-stale `film_id (int): ID of the film. (Note: integer — pre-refactor)` docstring in `add_to_watchlist()` to say `film_id (str): UUID of the film.`, and updated the example request bodies in `routes/watchlist/watchlist.py`'s docstrings from `{"film_id": <int>}` to `{"film_id": "<uuid>"}` so the endpoint docs match reality.
- `services/watchlist_service.py` itself needed no logic changes beyond the docstring — it already passed `film_id` straight through to `db.session.get(Film, film_id)` and `WatchlistEntry(...)` without ever assuming it was an int, so switching the column type underneath it was enough.

**How I verified no conflict remains:** `git status` shows a clean rebase with no `.orig` files or leftover conflict markers. `git log --oneline --merges upstream/main..HEAD` returns nothing — no merge commits, linear history. `pytest tests/ -v` passes all 10 tests (including the watchlist tests, which now create `WatchlistEntry` rows with UUID `film_id` values pulled from the `Film` fixture). I also ran `python -c "from app import create_app; create_app()"` to confirm the app still boots and `db.create_all()` doesn't error against the new schema.

## Stretch Features

### remove_from_watchlist()
Added `remove_from_watchlist(user_id, film_id)` to `services/watchlist_service.py`, following the exact pattern of `remove_from_collection()`: look up the entry with `filter_by(user_id=..., film_id=...).first()`, raise a dedicated error (`NotInWatchlistError`, mirroring `NotInCollectionError`) if it's not found, otherwise delete and commit and return `True`. Wired up a `DELETE /watchlist/<user_id>/remove` route in `routes/watchlist/watchlist.py`, matching `routes/collection.py`'s `/remove` route (same body shape, same 404-on-not-found behavior). Tests: `test_remove_from_watchlist_deletes_entry` and `test_remove_from_watchlist_not_present_raises` in `tests/test_watchlist.py`.

### Additional test
Added `test_get_watchlist_empty_for_user_with_no_entries`. I picked this edge case because every other test in the file exercises a watchlist with at least one entry already added — but the actual first state of any real user is an *empty* watchlist, and `get_watchlist()`'s query/loop-and-append pattern could plausibly return `None` instead of `[]` if the implementation changed (e.g., someone "optimizes" the query into a `.first()` somewhere upstream). It's a cheap test that guards a real, common state that wasn't otherwise covered.

### Visibility toggle parameter
Added an optional `public` parameter to `add_to_watchlist(user_id, film_id, public=True)` and to the `POST /watchlist/<user_id>/add` request body (`data.get("public", True)`). This directly supports the Comment 4 position: I'm keeping `True` as the default, but a default should never be the *only* way to set a value — callers who do want a private entry can now say so explicitly instead of the system silently deciding for them.

## PR Description

**What this feature does:** Adds a watchlist to CineLog so users can save films they want to watch later, separate from their collection of already-watched films. It introduces a `WatchlistEntry` model and three endpoints: `GET /watchlist/<user_id>` (view the list, alphabetical by title), `POST /watchlist/<user_id>/add` (add a film, with duplicate and nonexistent-film checks, and an optional `public` flag), and `DELETE /watchlist/<user_id>/remove` (remove a film, raising a 404 if it isn't on the list).

**Design decisions made:**
- **Default visibility (Comment 4):** `public` defaults to `True` on new watchlist entries. Nothing in the current codebase actually filters or enforces this flag (there's no cross-user viewing endpoint or auth layer yet), so a `False` default would imply a privacy guarantee the system doesn't back up. `True` also keeps `WatchlistEntry` consistent with `CollectionEntry`, which has no visibility concept at all and is implicitly public. Added an explicit `public` parameter/request field so callers aren't stuck with the default when they do want a private entry.
- **Sort order (Comment 5):** Kept the default sort alphabetical by title rather than switching to date-added-descending. A watchlist is a queue of intent a user re-scans over weeks/months (better served by a stable, look-up-friendly order), unlike a collection, which is a chronological log of things already watched. `date_added` is still returned in every entry, so a client can already re-sort by recency without a backend change.

**How to manually test:**
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python app.py   # starts at http://127.0.0.1:5000
```
In another terminal:
```bash
# Create a user and a film first via the collection/film endpoints, or use existing seed data,
# then grab their UUIDs for <user_id> / <film_id> below.

# Add a film to the watchlist (defaults to public=True)
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
  -H "Content-Type: application/json" \
  -d '{"film_id": "<film_id>"}'

# Add a film as private
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
  -H "Content-Type: application/json" \
  -d '{"film_id": "<film_id_2>", "public": false}'

# Adding the same film twice returns 409 Conflict
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
  -H "Content-Type: application/json" \
  -d '{"film_id": "<film_id>"}'

# View the watchlist (alphabetical by title)
curl http://127.0.0.1:5000/watchlist/<user_id>

# Remove a film
curl -X DELETE http://127.0.0.1:5000/watchlist/<user_id>/remove \
  -H "Content-Type: application/json" \
  -d '{"film_id": "<film_id>"}'

# Removing a film not on the list returns 404
curl -X DELETE http://127.0.0.1:5000/watchlist/<user_id>/remove \
  -H "Content-Type: application/json" \
  -d '{"film_id": "<film_id>"}'
```
Or run the automated suite: `pytest tests/ -v` (10 tests, all passing).

## Commit History

Screenshot of `git log --oneline` on `feature/watchlist` (taken before committing this screenshot itself, so this doc-screenshot commit is not shown — the standard "you can't screenshot your own commit" case):

![git log --oneline on feature/watchlist](commit-history.png)

Text version of the same log:

```
eb3a0b6 docs: add pr-response.md covering all six review comments and stretch features
d8e81db fix: restore WatchlistEntry model with UUID film_id after main's ID refactor
52d266f test: add tests for remove_from_watchlist and empty watchlist edge case
ed4a919 feat: add remove_from_watchlist service function and DELETE endpoint
1784a9d feat: add public visibility parameter to add_to_watchlist
79af4fb test: add tests for add_to_watchlist happy path, dedup, and nonexistent film
947490c fix: add deduplication check to add_to_watchlist
92b20f8 fix: rename save_to_watchlist to add_to_watchlist per naming convention
b304bb5 fix: update film retrieval method to use db.session.get in collection and watchlist services
ce3a1fc feat: add watchlist model and add_to_watchlist endpoint
```
All commits use conventional-commit format (`feat:` / `fix:` / `test:` / `docs:`), each is one logical change, no merge commits (verified with `git log --oneline --merges upstream/main..HEAD`, which returns nothing). The one commit added after this screenshot — `docs: add git log screenshot to pr-response` — also follows the same format.
