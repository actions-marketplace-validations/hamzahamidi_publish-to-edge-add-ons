# How the Edge action works

What each run sends, how it reads the answers from Microsoft, and its limits.

## What it does

1. Masks the API key and the client ID, then checks every input and reads `manifest.json` from the ZIP, before any request.
2. On a dry run, prints what a real run would do and stops.
3. Uploads the ZIP into the product's draft. Microsoft answers with an operation ID in `Location`.
4. Checks the upload operation every 10 seconds, up to 60 times, until Microsoft reports `Succeeded` or `Failed`. A check that fails with a network error, a response cut off, or HTTP 429, 500, 502, 503 or 504 counts as one of the 60, and three such failures in a row end the run. HTTP 401, 403, 404 or 410 ends it at once.
5. With `publish: false`, stops with `result` set to `uploaded`.
6. Submits the draft for certification, with the notes when given.
7. Checks the publish operation the same way, and decides:

   | Microsoft reports | What the action does |
   | --- | --- |
   | `Succeeded` | Succeeds with `submitted`: the version is in certification, and Microsoft publishes it once approved |
   | `Failed`, `NoModulesUpdated` | Succeeds with `skipped` and a warning |
   | `Failed`, `InProgressSubmission` | Fails, naming the case where nothing is wrong |
   | `Failed`, `CreateNotAllowed` | Fails: publish the first version in Partner Center |
   | `Failed`, `UnpublishInProgress` | Fails: wait until the unpublish finishes, then decide in Partner Center |
   | `Failed`, `ModuleStateUnPublishable` | Fails, naming the sections of the submission to fix in Partner Center |
   | `Failed`, `SubmissionValidationError` | Fails, listing Microsoft's validation errors |
   | `Failed` without a code, or an answer without a status | Fails: re-run later, and report it to Microsoft with the operation ID if it repeats |

An upload operation that fails is reported the same way, with its code, Microsoft's message and a hint. A failed request is reported with the method, the path, the HTTP status and reason phrase, and Microsoft's message. A failed operation is reported with Microsoft's code and message, up to 20 lines of its `errors` list and the operation ID for a support request. Both carry a hint when the cause is known.

## Limits

What this action does not do:

- It does not notice a competing writer. A package uploaded by someone else between this run's upload and its publish request is submitted under this run's name.
- It does not compare the version with the published one or tell which version is in review, because it has nothing to read them from.
- It has no publish-only mode: every run uploads its ZIP before it submits the draft.
- It does not repeat a POST within a run, and waits at most 60 checks, about 10 minutes, per operation.
- It refuses ZIP64 archives and ZIPs over 2 GiB, and gives the upload request 10 minutes to finish.

What Microsoft imposes on any publishing tool:

- Update only. The API cannot create a product or change its metadata, such as the description ([Using the API endpoints](https://learn.microsoft.com/en-us/microsoft-edge/extensions/update/api/using-addons-api?tabs=v1-1#using-the-api-endpoints)).
- No endpoint reads the product or review state without an operation ID ([microsoft/MicrosoftEdge-Extensions#696](https://github.com/microsoft/MicrosoftEdge-Extensions/issues/696)), and none cancels a submission or unpublishes ([#531](https://github.com/microsoft/MicrosoftEdge-Extensions/issues/531)).
- Certification of up to 7 business days, after which an approved version is published without a hold ([#292](https://github.com/microsoft/MicrosoftEdge-Extensions/issues/292)). No skip-review path ([#718](https://github.com/microsoft/MicrosoftEdge-Extensions/issues/718)) and no staged rollout.
- API keys expire after 72 days and are replaced only by hand in Partner Center ([#311](https://github.com/microsoft/MicrosoftEdge-Extensions/issues/311), [#272](https://github.com/microsoft/MicrosoftEdge-Extensions/issues/272)). No OIDC or trusted publisher route ([#272](https://github.com/microsoft/MicrosoftEdge-Extensions/issues/272)).
- A certification notes format that Microsoft's own pages disagree on.
- HTTP 429 when throttled, with no published quota; the [reference](https://learn.microsoft.com/en-us/microsoft-edge/extensions/update/api/addons-api-reference?tabs=v1-1#error-codes) names no `Retry-After` header.
