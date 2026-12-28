# How the Edge action compares

Credentials, waiting and certification notes in three tools that publish to Edge.

Checked on 26 September 2026 from the source of [wdzeng/edge-addon](https://github.com/wdzeng/edge-addon/blob/main/src/lib.ts) on `main` and of the npm package [publish-browser-extension](https://github.com/aklinker1/publish-browser-extension) 6.1.1.

| Tool | Credentials | Waits for the upload operation | Waits for the publish operation | Certification notes |
| --- | --- | --- | --- | --- |
| This action | API key and client ID | Yes, every 10 s, up to 60 checks | Yes, every 10 s, up to 60 checks | Form field `notes` |
| wdzeng/edge-addon | API key and client ID | Yes, every 10 s, up to 10 minutes | Yes, every 10 s, up to 10 minutes | The raw text as the request body |
| publish-browser-extension 6.1.1 | API key and client ID | Yes | No | Not sent: the body is `{}` as JSON |

## Why this action

- **Two secrets, one of which expires.** Edge accepts only an API key and a client ID, and Microsoft expires the key 72 days after it is created. [Rotating the API key](credentials.md#rotating-the-api-key) replaces it before a release fails. No secretless route exists today.
- **Reports only what Microsoft answered.** The API has no endpoint that reads the product or its review, so the action decides from the answers to its own requests and says what it could not check.
- **Safe to re-run.** It never repeats a POST within a run and never cancels or replaces a submission in review. A re-run during a review fails with `InProgressSubmission` and a message that says which case means nothing is wrong, or ends `skipped` with a warning if Microsoft answers `NoModulesUpdated`.
- **Auditable.** About 680 lines of TypeScript with no runtime dependencies and no build step, sending credentials to one Microsoft host.
- **Same shape as the Chrome action.** The inputs `zip`, `publish` and `dry-run` and the outputs `result` and `version` have the same names as in [publish-to-chrome-web-store](https://github.com/hamzahamidi/publish-to-chrome-web-store), so the two jobs sit side by side. A dry run here checks less, as [the table](with-chrome.md) shows.
- **Errors keep Microsoft's reason phrase.** Some failures carry their only detail in the HTTP status line and arrive with an empty body, such as `403 Client ID is Invalid`. Every failed request is reported with its reason phrase, and each error code Microsoft documents gets its own hint.
- **The API leaves the checks to you.** The publish call submits whatever the draft holds and returns nothing to read back. The action always uploads first, waits until Microsoft has processed each step, and handles `InProgressSubmission` and `NoModulesUpdated` explicitly. See [Re-running a release](re-running-a-release.md).
- **Narrow by construction.** One fixed host, redirects refused, the operation ID in `Location` accepted only as a bare GUID and never requested as a URL, no runtime packages, and the code Node runs is the code in `src/`.
