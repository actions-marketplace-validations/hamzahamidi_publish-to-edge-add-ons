# Trust and security of the Edge action

Every request the action makes, what it never does, the code it runs and how it is checked.

## Every request the action makes

`{base}` is `https://api.addons.microsoftedge.microsoft.com`. Every request carries `Authorization: ApiKey <api-key>` and `X-ClientID: <client-id>`. A dry run sends none.

| When | Request | Body | Timeout |
| --- | --- | --- | --- |
| Unless a dry run | `POST {base}/v1/products/{product-id}/submissions/draft/package` with `Content-Type: application/zip`, once | The ZIP, as read from disk | 600 s |
| While the upload is processing | `GET {base}/v1/products/{product-id}/submissions/draft/package/operations/{upload operation ID}`, first 10 s after the upload is accepted, then every 10 s, at most 60 times | None | 120 s each |
| After the upload succeeded, unless `publish` is `false` | `POST {base}/v1/products/{product-id}/submissions`, once | With `certification-notes`: `notes=<text>` as `application/x-www-form-urlencoded;charset=UTF-8`. Without: empty, with no `Content-Type` | 120 s |
| While the submission is being created | `GET {base}/v1/products/{product-id}/submissions/operations/{publish operation ID}`, on the same schedule | None | 120 s each |

A release makes at least 4 requests and at most 122. A POST is never repeated within a run, even after a timeout or a 5xx, because a lost answer can hide a request Microsoft accepted; re-running the job is the retry.

The host is fixed in the code. There is no input to change it, redirects are refused rather than followed, and the test settings described under [Development](../CONTRIBUTING.md#development) only accept loopback addresses. The operation ID in `Location` is accepted only as a bare GUID and used only as a path segment under the fixed host. `product-id` and every operation ID are checked as GUIDs before they are placed in a URL.

## What it does not do

- It does not print credentials. `api-key` and `client-id` are masked before the first log line. It derives no token, so there is nothing else to mask.
- It does not print the certification notes, only their length.
- It does not return credentials. The outputs are `result`, `version` and `error-code`, and `error-code` is written only when it is a plain word of letters and digits.
- It writes no file other than its step outputs, starts no process and sends no telemetry.
- It has no runtime dependencies. TypeScript and `@types/node` are development dependencies that type-check the code in CI; the runner never installs them.

## The code

| File | Lines | Role |
| --- | --- | --- |
| [`src/main.ts`](../src/main.ts) | ~110 | Reads and checks inputs, masks the credentials, reads the ZIP, sets outputs |
| [`src/store.ts`](../src/store.ts) | ~360 | The four requests, the polling, the decisions on Microsoft's answers and the hints |
| [`src/zip.ts`](../src/zip.ts) | ~130 | Reads `manifest.json` from the ZIP, with checksum verification |
| [`src/runner.ts`](../src/runner.ts) | ~50 | GitHub Actions inputs, outputs, masking and annotations |
| [`src/errors.ts`](../src/errors.ts) | ~20 | The error type for failures shown as an error annotation, and network error wording |

`src/zip.ts`, `src/runner.ts` and `src/errors.ts` are copies of the files in the Chrome action.

## How it is checked

- Every pull request type-checks the code and runs the tests on Linux, Windows and macOS with a coverage floor of 95% of lines. The tests run the action's entry point against a mock of the Edge Add-ons API that answers the way Microsoft was seen answering, such as `403 Client ID is Invalid` with an empty body, and a separate job runs the action from `action.yml` in four scenarios: submitted, upload only, a review in progress, and a dry run. See [ci.yml](../.github/workflows/ci.yml).
- [OpenSSF Scorecard](../.github/workflows/scorecard.yml) checks the repository's security practices on every push to `main` and weekly, and publishes the result.
- [CodeQL](../.github/workflows/codeql.yml) scans the JavaScript and the workflows on every pull request, every push to `main` and weekly. Dependabot keeps the workflow actions current.
- Releases are immutable: once `v1.0.0` is published, its tag and contents cannot change. `v1` points at the newest `1.x` release. [The workflow that moves it](../.github/workflows/major-tag.yml) always points `v1` at the highest `1.x.y` release, refuses one that is not immutable, and runs one release at a time. If your organization requires full commit SHAs, pin the commit of a release.

## Your side

- The API key and the client ID most likely publish to every extension of the Partner Center account. Keep them in an environment with a required reviewer and a tag rule, used only by the Edge job.
- Delete a leaked key on the Publish API page. Rotation and revocation are the same steps.
- Microsoft's certification is the last gate, and an approved submission goes live without a hold.

Report a vulnerability as described in [SECURITY.md](../SECURITY.md).
