# AquaLens

Point a camera at a fish and get back 25 structured fields: species, family, habitat,
whether it is safe to eat, how dangerous it is, how to cook it, how to catch it.

React Native on the front, Flask and PostgreSQL behind it, and a vision model doing the
identification. The interesting parts are what happens when that model is unavailable, and
what happens when it does not actually know.

---

## It says when it does not know

The prompt gives the model exactly one way to fail:

```json
{"identified": false, "confidence": 0.0}
```

No fish in the photo, or a species it cannot pin down, and that is the answer. It does not
return a plausible-sounding guess.

This matters more here than in most apps, because two of the fields are **edible** and
**danger_level**. A confident wrong answer about whether a fish is safe to eat is not a bad
user experience. It is a person in hospital. The app would rather say nothing.

---

## Three providers, because one will have a bad afternoon

Identification tries **Claude, then Gemini, then OpenAI**, in that order, and returns on
the first that succeeds.

```python
# Auto: try in order of preference
result = _identify_with_claude(image)
if result is None:
    result = _identify_with_gemini(image)
if result is None:
    result = _identify_with_openai(image)
```

Any single provider can be forced with `VISION_AI_PROVIDER=claude|gemini|openai`, which is
how you test one path without touching the others.

Gemini has a second chain nested inside it: several API keys, and for each key three models
tried in turn (`gemini-2.0-flash-lite`, then `gemini-2.0-flash`, then `gemini-2.0-flash-exp`).
Free-tier keys hit quota, and a rate limit on one model does not mean the next is also
exhausted.

An app whose core feature dies because a vendor is having an outage is not a product. It is
a demo with a dependency.

---

## The database going down should not take the API with it

In August the free Postgres instance behind this was suspended at the end of its 30-day
trial, and the entire web service went down with it. Not degraded. Down.

The cause was `db.create_all()` running at import time, so a database that would not answer
meant the application could not finish starting. Every route died, including the ones that
never touch the database.

The fix was to stop treating the database as a precondition for the process existing.
Routes that need it fail honestly when it is missing; routes that do not, keep working.

Same instinct as the provider chain: decide in advance what the system does when a
dependency is not there, because it will not be there eventually.

---

## Running it

```bash
cd backend
pip install -r requirements.txt
cp .env.example .env     # add at least one provider key
flask run
```

```bash
cd FishApp
npm install
npx expo start
```

At least one of `ANTHROPIC_API_KEY`, `GEMINI_API_KEY` or `OPENAI_API_KEY` must be set. The
chain is best with all three.

---

## Tests

```bash
cd backend && pytest
```

48 tests across authentication, the fish routes and the prediction path.

---

## What is here

| | |
|---|---|
| `backend/vision_ai.py` | The provider chain, the prompt, and the parsing |
| `backend/fish_routes.py` | Identification and lookup endpoints |
| `backend/auth.py` | JWT authentication |
| `backend/tests/` | 48 tests |
| `FishApp/` | React Native client, Expo |
| `fish-image-classification-97-research.ipynb` | The research notebook behind the approach |

Images go to Cloudinary. Reference photos are pulled from Wikipedia so a user can compare
what they caught against what the app thinks it is.
