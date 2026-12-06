# Retensive API by Screen: Postman test suite

Automated tests for `https://api.retensive.com/api/v1`, organised by the app screen that calls each endpoint. The endpoints, queries and response shapes come from the screen-by-screen capture in `../api-capture`, and the request bodies and response schemas come from Retensive's OpenAPI spec.

## Files

| File | What it is |
|---|---|
| `Retensive-API-by-Screen.postman_collection.json` | The collection: 14 screen folders, 97 positive and 244 negative requests |
| `Retensive.postman_environment.json` | `base_url`, `email`, `tenant_slug`, an empty secret `password`, and `max_response_ms` (500) |
| `run.ps1` / `run.js` | Newman runner. Prompts for the password and writes a report with no secrets in it |
| `tools/generate-collection.js` | Regenerates the collection from the spec and the capture (`npm run generate`) |
| `results/` | `summary.md`, `summary.json` and `junit.xml` after a run |

## Run it

**Newman (command line):**

```powershell
cd C:\Users\Afzal\Retensive\postman
powershell -ExecutionPolicy Bypass -File .\run.ps1                    # everything
powershell -ExecutionPolicy Bypass -File .\run.ps1 "01 Dashboard"     # one folder
```

The first run installs Newman 6.2.1 from npm into `node_modules`.

**Postman app:** import both JSON files, then set `password` in the environment's **current value** only. Leave the initial value empty so it never syncs. Run the collection with the Collection Runner, in order.

## How it works

- **Auth.** `00 Auth & Session / Login` posts `{{email}}`, `{{password}}` and `{{tenant_slug}}` to `/auth/login` and stores `{{access_token}}` as a collection variable. The collection uses Bearer `{{access_token}}` for every request.
- **Chaining.** List requests save real IDs for the detail requests that follow (`contact_id`, `list_id`, `segment_id`, `completed_campaign_id`, `template_id`, `suppression_source_id`). Create requests save `qa_*_id` for read, update and delete. A detail request is skipped if its ID was never set.
- **Assertions on every request:** status code, response time under `{{max_response_ms}}`, `Content-Type: application/json`, valid JSON, the OpenAPI response schema, required top-level fields, and non-null core fields with the right types. Create, read and update steps also check that the value written is the value read back.
- **Negative tests in each folder:**
  - no token → 401, invalid token → 401
  - unknown id → 404
  - `limit=abc` and `limit=-1` → 400/422
  - missing required field → 400/422
  - wrong data types → 400/422
  - login with a wrong password, a missing field or a wrongly typed field
- **Write safety:**
  - Writes only touch records the run creates, all named `QA_AUTO_*`.
  - Each folder's **Cleanup** step deletes the draft campaign and archives the contact, list, segment and template.
  - If a request that should fail creates a record anyway, its test deletes that record.
  - Nothing is launched or test-sent, and real records are never modified.
- **Known-bug check.** `[BUG-RS-01]` in `06 Campaign Builder` asserts that `validate` blocks launch when no test send exists and the physical address is missing. It is expected to fail until the bug is fixed.

## Note

Contacts, lists, segments and templates are soft-deleted (archived) by the API. Each run leaves one archived `QA_AUTO_*` record of each type behind.
