# Changelog

All notable changes to the Make app will be documented in this file. Make app versions are majors; changes inside a major are listed by date. Earlier changes are not listed.

## Unreleased (app version 1)

- Modules that start paid work (**Extract a URL**, **Start an extraction job**, **Start a batch extraction**, **Start a crawl**, **Search website URLs** and the three "wait for completion" modules) and **Make an API call** now report a 408, 500, 502, 503 or 504 as `RuntimeError` instead of `ConnectionError`. Make re-runs a module after a `ConnectionError` when the scenario stores incomplete executions, and the first request may already have run and been billed, so a re-run could bill twice.

- The "wait for completion" modules fail when the job did not finish well. Before, they returned the job as a success when it had failed or was still running after the module's wait time, and the scenario went on with empty data. Now **Extract a URL (wait for completion)** fails unless the job is `completed`, and the batch and crawl modules fail unless the batch or crawl is `completed` (a completed batch or crawl with some failed pages still returns its results). The error names the job ID, so the job can be checked later with **Get an extraction job**, **Get a batch** or **Get a crawl**. Errors while checking the job (408, 429, 5xx) also name the job ID and are not retried, because a retry would start a new job.

- The "wait for completion" modules count their own status checks and stop after 7. Before, Make's `repeat` limit ended the loop, and at that limit Make fails the module with its own "Maximum number of repeats exceeded" and skips the last request, so a job that was still running gave an error without the job ID. Now the module reads the job once more and fails with the job ID.

- **Wait timeout** in the three "wait for completion" modules now goes up to 10000 ms instead of 30000. The module waits about 20 seconds in total, so a longer page wait could never finish inside it: the job ran and was billed while the module failed.

- **Extract a URL** sends `timeout: 35000`, so the API stops the request before Make's 40-second request limit and returns a clear 504. The API does not bill a request it stopped this way.

- **Job ID** in **Get a batch**, **Cancel a batch**, **Get a crawl**, **Cancel a crawl** and **Get an extraction job** accepts only letters, digits, `-` and `_`. The ID goes into the request path, so a value like `../statistics` used to reach another API route; for the cancel modules that was a DELETE. Make now rejects such a value before sending the request when it is typed in. Make does not check a value mapped from another module, so the ID is also URL-encoded in the path: `../statistics` is sent as one path segment and gets a 404. Real job IDs are UUIDs and still pass.

- Error types are set the way Make reads them. `response.error.type` was a map of status codes, which Make does not accept (it wants one type), so Make used its defaults. Now each status has its own entry: 400 and 422 are `DataError`, 401 is `InvalidAccessTokenError` and 408 is `RuntimeError` in the app (a timed-out **Search website URLs** is already billed, so it must not be re-run); 401 and 403 are `InvalidAccessTokenError` in the connection. Other statuses keep Make's defaults: `RuntimeError` for 4xx, `RateLimitError` for 429 and `ConnectionError` for 5xx. Messages are unchanged.

- Changes for Make's app review. **Search extraction jobs** no longer has the **URL** filter, because the API dropped it on purpose and answers 400 when it is set. A scenario that had the URL filter set now gets its jobs unfiltered, up to **Limit**, instead of a 400. Its pagination now uses Make's `{{pagination.page}}`. **Limit** fields on the two search modules default to 10 and use Make's standard help text. **Search website URLs** now leaves **Include subdomains** off by default, like the API. Labels are in sentence case and output labels match the inputs. Every input has help text. Module keys, field keys and the connection are unchanged, so existing scenarios keep working, and existing modules keep the values they were saved with.

- Error messages read the API's `error.code` and `error.message`, which a failed **Extract a URL** returns, so Make no longer shows "Unknown error" for them. They now look like `[400] message (error code: CODE)`, as Make recommends. The error code part is left out when the API sends no code, for example for a 422 with only `detail` or a 502 that is not JSON.

- An empty start or end date is no longer sent. Before, it went through `formatDate`, and a date mapped to an empty value could reach the API as `start_date=`, which it rejects with 422.

- Outputs no longer list `retry_count` or the batch `data.links` field, because the API does not return them.

- The connection's API key field is labelled "API key" and links to the Geonode dashboard. The app description uses the approved Make copy.

- README and guide: the sign-up link is `/signup`, the guide is titled "Geonode for Make.com", and the note on download endpoints is up to date.

- Error messages show the API's validation message. A 422 for a bad input comes back as `{"detail": [{"msg": ...}]}` without `code` or `message`, so Make used to show "[422] ERROR: Unknown error". Now it shows the first `detail` message, or `detail` itself when it is a plain string.

- The publisher uploads the app logo (`assets/make-logo.png`, the Geonode mark) and prints the app's review state on every run, dry runs included.

- New **Make an API call** module (`make-api-call`). It sends any request to a path on `https://scraper.geonode.io` with the connection's API key and returns the status code, headers and body.

- The three wait modules now use Make's `repeat` directive. They check the job every 3 seconds for up to about 20 seconds, to stay inside Make's 40-second module limit. If the job is still running, they return its current status and job ID instead of an error. The **Poll Interval** and **Max Poll Attempts** inputs are gone, because Make needs fixed values for `repeat`.

- Module labels and descriptions follow Make's naming rules: sentence case, a verb first, and "Search" for list modules with filters. Module, connection and field keys are unchanged, so existing scenarios keep working.

- Date inputs of **Get usage statistics** and **Search extraction jobs** are sent as ISO 8601 UTC dates with `formatDate`.

- The connection check hides the API key in Make's logs, like the app base already does.

- The app label is now "Geonode" and the theme colour is `#0d0c21`, the colour of the Geonode symbol.

- `scripts/publish.py` no longer creates a new Make app when it cannot find the existing one. It stops with an error, unless `MAKE_ALLOW_CREATE=1` is set. `MAKE_DRY_RUN=1` works like `--dry-run`, and the publisher now also syncs labels and descriptions of existing modules. The `Publish` workflow runs as a dry run unless it is started by hand with **dry_run** unticked, or the `MAKE_PUBLISH_ON_PUSH` variable is `true`.

- README and guide: new module names, a clearer private-app note, and a fixed link in the guide.

- The integrations page link and package homepage point to this integration's own page.

- Removed the internal repository preparation notes and links to the old monorepo.

- README: the base URL note now matches `base.imljson`, and a step about Basic Auth is gone. The connection sends only `X-Api-Key`, which is all the API needs.

## 2026-10-19 (app version 1)

- Every request, including the connection check, sends `X-Geonode-Client: make/1`, so the API can tell Make traffic apart. Make sets its own User-Agent, which is why this is a separate header. `scripts/test_client_header.py` keeps the header equal to the app version in `metadata.json`.
